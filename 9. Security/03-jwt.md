# JSON Web Tokens (JWT)

## 1. Definition

A JSON Web Token is a compact claims container defined by RFC 7519. A JWT can be signed/MAC-protected (commonly JWS) and can also be encrypted (JWE).

JWT is a token format, not an authentication protocol, session strategy, or encryption guarantee.

## 2. Structure

A commonly signed JWT has three Base64url-encoded parts:

```text
base64url(header).base64url(payload).base64url(signature)
```

- Header: token type/key/algorithm metadata
- Payload: claims
- Signature/MAC: integrity and issuer authenticity

Base64url is encoding, not encryption. Anyone holding a normal signed JWT can read its claims.

## 3. Example Claims

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "orders-api",
  "exp": 1784000000,
  "iat": 1783999400,
  "jti": "token-unique-id",
  "scope": "orders:read orders:create"
}
```

Do not put passwords, secrets, payment data, or unnecessary personal data in the payload.

## 4. Problem It Solves

JWT can let a trusted issuer communicate verifiable claims to resource servers without a session-store lookup on every request.

It supports distributed verification, federation, multiple audiences, and key rotation through published public keys.

## 5. New Problems It Creates

- Revocation is not immediate by default
- Claims become stale
- Token theft enables replay
- Larger request headers
- Key/algorithm/claim validation complexity
- Sensitive payload exposure
- Logging/URL leakage
- Confusion between ID, access, and refresh tokens

## 6. Signed vs Encrypted JWT

### Signed/MAC JWT

Protects integrity and issuer authenticity. Payload remains readable.

### Encrypted JWT (JWE)

Protects confidentiality and integrity for intended recipient. It adds key management, processing, size, and debugging complexity.

Most access tokens should contain minimal nonsensitive claims and rely on TLS rather than adding JWE automatically.

## 7. Symmetric vs Asymmetric Signing

### HMAC (symmetric)

Issuer and verifier share one secret. Every verifier that can validate can also mint tokens if compromised.

### RSA/ECDSA/EdDSA-style asymmetric

Issuer holds private key; services verify with public key. Better separation for many verifiers.

Use algorithms supported and configured securely by the selected library/provider. Never accept an algorithm supplied by token without an allowlist.

## 8. Validation Checklist

Validate all relevant properties:

1. Expected token type/use
2. Allowed algorithm
3. Signature with trusted key
4. Exact issuer (`iss`)
5. Intended audience (`aud`)
6. Expiration (`exp`)
7. Not-before (`nbf`) if used
8. Subject/client/scope required by operation
9. Token/key status and bounded clock skew

Parsing/decoding a JWT is not validation.

## 9. Key Identification and Rotation

An issuer can publish public keys through a trusted JWKS endpoint. The `kid` selects a key, but must not become an arbitrary file/URL/query input.

Safe rotation:

- Publish new verification key before use.
- Sign new tokens with it.
- Retain old public key until all old tokens expire.
- Remove old key afterward.
- Cache keys with refresh-on-unknown-key and bounded failure behavior.

## 10. Access, ID, and Refresh Tokens

- **Access token:** authorizes API access for audience/scope.
- **ID token:** tells an OAuth/OIDC client about authentication; not a generic API access token.
- **Refresh token:** credential used at authorization server to obtain new access tokens.

They are not interchangeable, even if all happen to be JWT-shaped.

## 11. Access Token Lifetime

Short-lived access tokens reduce stolen-token and stale-permission windows. The right lifetime depends on risk, refresh mechanism, device/client type, and revocation requirements.

A long expiry improves convenience/availability but increases compromise impact.

## 12. Revocation Strategies

- Short access-token expiry
- Revoke/rotate refresh token/session family
- User/session security version checked online or cached
- Denylist by `jti` until expiration for emergency cases
- Key rotation for broad compromise (large blast radius)
- Online token introspection for high-risk APIs

Storing every access token in Redis often removes JWT's independent-validation benefit. Store server-side session/refresh-family state when revocation requires it.

## 13. Claims and Authorization

Claims can carry coarse roles/scopes, but APIs still check action, resource ownership, tenant, and current business state.

Do not put a huge dynamic permission graph into tokens. Claims are snapshots and remain valid until expiry unless an online control intervenes.

## 14. Token Storage in Browsers

For browser applications, secure `HttpOnly; Secure; SameSite` cookies or a Backend-for-Frontend often reduce direct JavaScript token exposure.

`localStorage`/`sessionStorage` tokens are readable by any successful XSS in the origin. Cookies reduce token exfiltration via JavaScript but require CSRF-aware design.

## 15. Replay and Sender Constraining

A bearer token can be used by whoever possesses it. Mitigate with TLS, short lifetime, secure storage, audience/scope restriction, anomaly detection, and refresh rotation.

Higher-risk designs may use sender-constrained tokens (for example, proof-of-possession/mTLS mechanisms) where ecosystem support exists.

## 16. Logout

Deleting the browser token prevents that browser from sending it, but does not invalidate stolen copies.

Logout should usually revoke the refresh/session family and clear cookies. Existing access tokens may remain valid until short expiration unless checked against revocation state.

## 17. Size and Performance

JWT claims are sent on every request and often pass through proxies. Large tokens increase bandwidth, header parsing, and can exceed header limits.

Keep claims minimal. Cache trusted verification keys; do not call the IdP on every JWT verification unless using intentional introspection.

## 18. Common Attacks

- Accepting `alg=none` or algorithm confusion
- Weak HMAC secret
- Skipping issuer/audience/expiry checks
- Trusting unverified payload
- Attacker-controlled key URL/`kid`
- Token substitution across APIs/types
- Logging token or placing it in URL
- XSS theft or insecure storage

Use a mature library with explicit verification configuration.

## 19. Node.js Verification Example

```js
const jwt = require("jsonwebtoken");

function verifyAccessToken(token, publicKey) {
  return jwt.verify(token, publicKey, {
    algorithms: ["RS256"],
    issuer: "https://identity.example.com",
    audience: "orders-api",
    clockTolerance: 30
  });
}
```

Then enforce token type/scopes and resource authorization separately. In production, safely resolve and cache rotating issuer keys.

## 20. Issuance Example

```js
const accessToken = jwt.sign(
  {
    scope: "orders:read orders:create",
    tenantId: user.tenantId
  },
  privateKey,
  {
    algorithm: "RS256",
    issuer: "https://identity.example.com",
    audience: "orders-api",
    subject: user.id,
    expiresIn: "10m",
    jwtid: crypto.randomUUID()
  }
);
```

Never embed full user records or sensitive data merely to avoid database access.

## 21. JWT vs Opaque Session ID

| Dimension | JWT access token | Opaque session ID |
|---|---|---|
| Validation | Local signature/claims possible | Server/store lookup |
| Revocation/freshness | Harder until expiry | Immediate store update |
| Payload | Claims exposed to holder | No meaningful client data |
| Size | Larger | Small |
| Server state | Reduced for access validation | Required |
| Best fit | Distributed API/federation | Browser session, immediate control |

Hybrid designs commonly use opaque refresh/session state plus short-lived JWT access tokens.

## 22. AWS-Oriented Example

Amazon Cognito can issue signed tokens with published keys. An API validates issuer, audience/client semantics, signature, token use, expiry, and scopes before applying application authorization.

Managed issuance does not make unsafe browser storage or missing object authorization safe.

## 23. Observability and Testing

Log validation failure categories, issuer/key ID, audience mismatch, expired/replayed indicators, and request correlation without logging the raw token.

Test wrong algorithm/key/issuer/audience/type, expired/not-before, duplicate/malformed claims, unknown `kid`, key rotation/outage, oversized tokens, replay, logout, and permission changes.

## 24. Advantages

- Portable verifiable claims
- Local distributed validation
- Works well with federation and multiple services
- Asymmetric verification separates issuer private key from APIs

## 25. Limitations and New Problems

- Revocation/stale claims
- Bearer replay
- Complex secure validation/key rotation
- Payload visibility and token size
- Easy to misuse as complete auth/session solution

## 26. Common Mistakes

- Calling JWT encrypted by default
- Decoding without verifying
- Missing issuer/audience/type validation
- Any algorithm accepted
- Sensitive/full user data in claims
- Long-lived access token
- Access token in URL/log/local storage without threat analysis
- Using ID/refresh token as API access token
- Assuming role claim replaces object authorization

## 27. Design Checklist

- Why is JWT preferable to opaque state here?
- What token type, issuer, audience, and algorithm are expected?
- Which minimal claims are required?
- What are access/refresh lifetimes and revocation model?
- How are signing keys protected, published, cached, and rotated?
- Where is browser token stored and how are XSS/CSRF handled?
- How is replay limited?
- How are stale permissions handled?
- Are raw tokens excluded from URLs/logs?

## 28. Interview Summary

JWT is a signed or encrypted claims format, not an authentication protocol. Signed JWT payloads are readable. Validate algorithm, signature, issuer, audience, expiry, token type, and required claims with trusted keys. Keep access tokens short-lived and minimal, use server-side refresh/session state when revocation matters, protect browser storage, rotate keys safely, and enforce resource authorization after validation. Bearer tokens remain replayable if stolen.

## 29. Popular Interview Questions

### 1. Is JWT encrypted?

Expected answer points:

- Normal JWS JWT is signed, not encrypted; payload is Base64url-readable.
- JWE provides encryption but adds key/operational complexity.

### 2. What must be validated?

Expected answer points:

- Allowed algorithm/signature, issuer, audience, expiry/not-before, type/use.
- Required scope/claims and trusted key selection.

### 3. JWT vs session ID?

Expected answer points:

- Local verifiable claims vs opaque server lookup.
- JWT scales verification; session gives immediate central control/revocation.

### 4. How do you revoke JWT access tokens?

Expected answer points:

- Short expiry, revoke refresh/session, version/denylist/introspection for risk.
- Key rotation is broad and not normal per-user revocation.

### 5. Where store JWT in browser?

Expected answer points:

- Prefer secure HttpOnly cookie/BFF for many web apps; handle CSRF.
- Web storage is exposed to XSS; design depends on client/threat model.

### 6. What are access, ID, and refresh tokens?

Expected answer points:

- API authorization, client authentication information, token renewal credential.
- Not interchangeable even when JWT formatted.

### 7. Symmetric vs asymmetric signing?

Expected answer points:

- HMAC verifiers share minting secret; asymmetric verifiers hold public key only.
- Asymmetric suits many independently verifying services.

### 8. How does key rotation work?

Expected answer points:

- Publish new key, start signing, retain old verify key through token lifetime.
- Safe JWKS caching/unknown-key refresh and protected `kid` handling.

### 9. Can roles be stored in JWT?

Expected answer points:

- Coarse bounded claims can; they become stale until expiry/recheck.
- Still check tenant, object, action, and current business state.

### 10. What is the biggest JWT misconception?

Expected answer points:

- Encoding/signature does not hide payload and JWT does not solve auth alone.
- Secure lifecycle/storage/validation/authorization remain required.
