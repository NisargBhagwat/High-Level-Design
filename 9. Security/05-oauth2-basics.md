# OAuth 2 Basics

## 1. Definition

OAuth 2 is an authorization framework that lets a client obtain limited access to a protected resource, often on behalf of a user, without giving the client the user's password.

OAuth is primarily about delegated authorization. OpenID Connect (OIDC) adds a standardized authentication/identity layer.

## 2. The Problem Before OAuth

Before delegated tokens, a third-party application might ask for a user's account password to access another service.

Problems:

- Client receives full credentials and privileges.
- User cannot grant narrow scope.
- Revoking one client may require password change.
- Password/MFA details are exposed to every integration.

OAuth replaces password sharing with scoped, bounded tokens issued by an authorization server.

## 3. Roles

- **Resource owner:** user/entity granting access
- **Client:** application requesting access
- **Authorization server:** authenticates/obtains consent and issues tokens
- **Resource server:** API that accepts access token

The same organization can operate authorization and resource servers, but their responsibilities remain distinct.

## 4. Authorization Code Flow With PKCE

```mermaid
sequenceDiagram
    participant U as User/browser
    participant C as Client
    participant AS as Authorization server
    participant API as Resource server
    C->>C: Generate verifier + challenge + state
    C->>AS: Authorization request, challenge, redirect URI, state
    AS->>U: Authenticate and request consent
    AS-->>C: Redirect with one-time code + state
    C->>AS: Code + verifier + client authentication if confidential
    AS-->>C: Access token, optional refresh token
    C->>API: Access token
    API-->>C: Authorized resource
```

PKCE binds the authorization code to the client instance that initiated the flow.

## 5. Public vs Confidential Clients

- **Confidential client:** can keep a client credential, such as server-side backend.
- **Public client:** cannot safely keep a static secret, such as browser/mobile installed app.

Putting a client secret in JavaScript/mobile code does not make it confidential; users can extract it.

## 6. Authorization Code

The code is short-lived, one-time, and exchanged through a back channel. Validate exact redirect URI, client, PKCE verifier, and reuse.

Do not treat the code as an access token or log it.

## 7. PKCE

Client creates a high-entropy `code_verifier`, sends a derived `code_challenge`, and later proves possession during token exchange.

Use the secure challenge method supported by current standards/provider (normally `S256`). PKCE protects code interception; it does not replace redirect validation, `state`, client authentication, or secure token storage.

## 8. State and Nonce

- `state` binds response to initiating client transaction and helps prevent login CSRF/mix-up.
- OIDC `nonce` binds the ID token to the authentication request and mitigates replay.

Generate unpredictable values, store them in transaction state, compare exactly, and expire after use.

## 9. Redirect URI Security

Register exact redirect URIs and avoid wildcards/open redirects. Authorization codes/tokens delivered to attacker-controlled redirect locations enable account takeover.

Native apps should use secure claimed HTTPS/app links or platform-appropriate redirect mechanisms according to current guidance.

## 10. Access Token

The access token represents delegated permission for a resource server.

Resource server validates:

- Issuer/trust
- Audience/resource
- Expiration/status
- Scope/authorization details
- Token type/signature or introspection result

Bearer access tokens can be replayed by whoever steals them.

## 11. Refresh Token

A refresh token obtains new access tokens and is sent only to the authorization server.

Protect it more strongly than a short access token. Use rotation/reuse detection or sender constraint where supported, bind to client/session, store server-side or in secure platform storage, and revoke the token family on theft/logout.

## 12. Scope

Scopes describe delegated capabilities, for example:

```text
orders.read orders.create profile.read
```

Use least privilege and clear resource-specific meaning. A scope is not sufficient for object ownership: `orders.read` does not permit reading every customer's order.

## 13. Consent

Consent should identify client, requested capability, resource, duration where relevant, and how to revoke. First-party/trusted enterprise scenarios may use administrative policy rather than repeated end-user consent.

Consent is not a substitute for authorization-server policy.

## 14. Client Credentials Grant

Used for service-to-service access where the client acts as itself, not as a user.

```text
service authenticates to token endpoint -> scoped access token -> API
```

Prefer private-key/mTLS/workload identity over broadly distributed static client secrets where possible.

## 15. Device Authorization Grant

Useful for devices with limited input/browser capability. Device displays a user code and user authorizes on another device.

Clients must poll with instructed interval/backoff and protect against code phishing. Use provider/standard guidance rather than inventing a device flow.

## 16. Flows to Avoid for New Designs

Current OAuth security guidance deprecates/avoids older patterns such as the implicit grant and resource-owner password credentials grant for new systems.

Use authorization code with PKCE for browser/native clients and client credentials for true machine-to-machine scenarios.

## 17. OAuth vs OIDC

OAuth access token answers: "May this client call this resource with this scope?"

OIDC ID token/user-info answers: "What authentication event/user identity did the client receive?"

Do not use an access token as a login identity token or an ID token as a generic API authorization token.

## 18. Token Format

OAuth does not require JWT. Access tokens may be:

- Opaque and introspected by resource server
- JWT and locally validated
- Sender-constrained token

Choose based on revocation, privacy, distribution, and operational requirements.

## 19. Browser Architecture

For browser applications, a Backend-for-Frontend can keep OAuth tokens server-side and give the browser an HttpOnly session cookie.

This reduces direct token exposure to JavaScript but requires CSRF defense and secure BFF/session design.

## 20. Common Attacks and Defenses

- Code interception: PKCE
- Redirect theft: exact registered redirect URI
- Login CSRF: `state`/transaction binding
- Token substitution: issuer/audience/type validation
- Authorization-server mix-up: issuer binding
- Refresh theft: secure storage, rotation/reuse detection
- Open redirect: strict URI controls
- Overbroad grants: least scopes/consent

## 21. Logout and Revocation

Application logout, authorization-server session logout, and token revocation are distinct.

Normally clear local session, revoke refresh token/family, and follow provider/OIDC logout behavior when required. Short-lived access tokens may remain usable until expiry unless introspected/revoked online.

## 22. AWS-Oriented Example

Amazon Cognito can act as an OAuth/OIDC authorization server. API Gateway or services validate access-token issuer/audience/scope, then enforce application object authorization.

An AWS service role is a better machine credential than embedding a client secret when native workload identity is available.

## 23. Observability and Testing

Audit authorization/consent, code exchange failure, token/refresh issuance and reuse, revocation, client/redirect changes, and anomalous scopes without logging tokens/codes/secrets.

Test redirect manipulation, missing/wrong state, PKCE mismatch, code reuse, wrong client/audience/issuer, refresh reuse, consent downgrade, malicious app links, and logout.

## 24. Advantages

- No user password sharing with clients
- Scoped/revocable delegated access
- Supports third-party, mobile, browser, and service clients
- Centralized authorization/consent/token policy

## 25. Limitations and New Problems

- Many roles/redirect/token types and attack surfaces
- Bearer-token theft/replay
- Secure browser/mobile storage challenges
- Authorization-server availability/compromise impact
- Scope and consent complexity

## 26. Common Mistakes

- Saying OAuth authenticates users by itself
- Client secret in SPA/mobile app
- Missing PKCE/state/exact redirect validation
- Using ID token at API or access token as identity proof
- Very broad scopes/long tokens
- Logging authorization code/token
- Inventing a custom flow
- Treating scope as object authorization

## 27. Design Checklist

- Which actors are resource owner, client, authorization server, API?
- Is the client public or confidential?
- Which standard grant fits?
- Are PKCE, state, nonce, and exact redirect rules applied?
- What are token audience, scope, lifetime, storage, and format?
- How are refresh rotation/reuse, revocation, and logout handled?
- How does resource server enforce object authorization?
- How are client registrations and signing keys managed?

## 28. Interview Summary

OAuth 2 provides delegated authorization through scoped access tokens rather than password sharing. Explain resource owner, client, authorization server, and resource server. For user-facing apps, use authorization code with PKCE, exact redirect URIs, transaction-bound `state`, and OIDC `nonce` where applicable. Protect and rotate refresh tokens, validate access-token audience/scope, and perform object authorization at the API. OAuth does not mandate JWT and does not itself define user authentication.

## 29. Popular Interview Questions

### 1. What problem does OAuth solve?

Expected answer points:

- Delegated limited access without sharing user's password.
- Scoped, bounded, revocable authorization through tokens.

### 2. OAuth vs OIDC?

Expected answer points:

- OAuth authorization; OIDC standardized authentication identity layer.
- Access token and ID token have different audiences/uses.

### 3. Explain authorization code with PKCE.

Expected answer points:

- Front-channel one-time code, back-channel exchange.
- Verifier/challenge binds code to initiating client.

### 4. What is `state`?

Expected answer points:

- Binds authorization response to client transaction and mitigates login CSRF/mix-up.
- Unpredictable, exact match, one-time/expiring.

### 5. Public vs confidential client?

Expected answer points:

- Ability to keep credential securely.
- SPA/mobile embedded secret is not confidential.

### 6. Access vs refresh token?

Expected answer points:

- Access token goes to resource server; refresh only to authorization server.
- Refresh is longer-lived/high value and needs rotation/revocation/storage.

### 7. Does OAuth require JWT?

Expected answer points:

- No; tokens can be opaque/introspected or JWT/local.
- Choose based on revocation/privacy/distribution.

### 8. Why avoid implicit/password grants?

Expected answer points:

- Current security guidance favors code + PKCE; implicit exposes front-channel tokens.
- Password grant asks client to handle user credentials and defeats federation/MFA design.

### 9. Is scope enough for authorization?

Expected answer points:

- No; scope is coarse delegated capability.
- API still checks tenant, object ownership, fields, and state.

### 10. How do you secure refresh tokens?

Expected answer points:

- Secure storage, client/session binding, rotation and reuse detection.
- Revoke family on theft/logout and use bounded lifetime.
