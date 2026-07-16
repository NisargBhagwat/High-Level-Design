# API Keys

## 1. Definition

An API key is a credential issued to identify and authenticate a calling application, integration, project, or customer account.

It is commonly an opaque high-entropy string sent with a request. It usually identifies the client, not the human user operating it.

## 2. Problem It Solves

Public APIs need to attribute calls, apply quotas, revoke integrations, and sometimes authorize simple machine access.

Without a client credential, every call is anonymous and one consumer can abuse shared capacity without accountability.

## 3. What It Does Not Solve

API key alone usually does not provide:

- End-user identity/MFA
- Fine-grained object authorization
- Request integrity/replay protection
- Confidentiality
- Safe use in public browser/mobile code

Combine it with TLS and appropriate user/service authentication.

## 4. Basic Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API gateway/service
    participant K as Key store
    C->>G: Request + API key
    G->>K: Lookup hash/prefix, validate status/scope
    K-->>G: Client identity and policy
    G->>G: Authorize, quota, audit
    G-->>C: Result
```

## 5. Key Generation

Use a cryptographically secure random generator and enough entropy. Include a nonsecret prefix/ID for lookup and operational identification:

```text
live_ab12.<random-secret>
```

Never derive keys from user IDs, timestamps, or predictable sequences.

## 6. Storage

Treat API keys like passwords:

- Show full secret only at creation where possible.
- Store a one-way hash/MAC for verification if key need not be recovered.
- Store identifier/prefix separately for lookup.
- Encrypt only when plaintext retrieval is required.
- Restrict and audit access.

Because keys are high entropy, a fast cryptographic hash can be acceptable; passwords need slow password hashing because humans choose low-entropy values.

## 7. Transport

Send keys only over TLS, preferably in an authorization/custom header. Avoid query strings because URLs are commonly logged, cached, copied, and leaked through referrers.

Never log the full key. Redact headers and request diagnostics.

## 8. Scope and Least Privilege

Bind a key to:

- Allowed APIs/actions
- Tenant/project
- Environment (`test` vs `live`)
- Quota and cost tier
- Expiration
- Optional network restrictions

Use separate keys per integration/environment so one compromise has limited impact.

## 9. Rotation

Support overlapping keys:

1. Issue second key.
2. Client deploys it.
3. Observe old-key usage.
4. Revoke old key.

Immediate replacement without overlap causes outages. Emergency revocation must still be available.

## 10. Expiration and Revocation

Keys should have owner, purpose, creation, last use, optional expiry, and status.

Revoke on leak, unused integration, employee/vendor departure, or policy change. Automated inventory should flag old/unused/orphaned keys.

## 11. Browser and Mobile Clients

Secrets embedded in SPA/mobile binaries can be extracted. Such a key can identify the shipped application/build for analytics or public quota, but cannot be trusted as a secret.

Use user OAuth/OIDC, backend mediation, platform attestation where appropriate, and server-side authorization for protected operations.

## 12. API Key vs OAuth Token

- API key commonly identifies client/project and is long-lived/static.
- OAuth access token represents bounded delegated authorization and is short-lived.

For third-party user-delegated access, OAuth is generally more appropriate. For simple server integration, an API key may be sufficient if risk and lifecycle are managed.

## 13. API Key vs Signed Request

An HMAC signed-request scheme uses a secret to authenticate method/path/body/timestamp/nonce, providing request integrity and bounded replay protection.

It is more complex than sending a bearer key. Prefer established protocols/provider SDKs instead of inventing canonicalization/signature formats.

## 14. Network Restrictions

IP allowlists, private networking, mTLS, or service endpoints add defense in depth but are not sole authentication. IPs change, NAT is shared, and internal networks can be compromised.

## 15. Rate Limits and Abuse

Apply limits per key, tenant, endpoint, cost, and global service. A leaked key should not provide unlimited expensive operations.

Detect sudden geography, volume, endpoint, error, or cost changes and allow customers to see usage.

## 16. Node.js Verification Concept

```js
async function authenticateApiKey(rawKey) {
  const [prefix] = rawKey.split(".", 1);
  const record = await keyStore.findByPrefix(prefix);
  if (!record || record.status !== "active") return null;

  const supplied = hmacServerKey(rawKey);
  if (!constantTimeEqual(supplied, record.keyDigest)) return null;
  if (record.expiresAt && record.expiresAt <= new Date()) return null;

  return { clientId: record.clientId, scopes: record.scopes };
}
```

The HMAC server key belongs in a secrets manager, and comparisons must avoid obvious timing leaks.

## 17. Failure Behavior

Invalid/revoked key receives generic `401`; valid identity lacking action gets `403`. Do not reveal which part of a key was correct.

If key store is unavailable, protected operations normally fail closed. Bounded caches may improve availability but extend revocation delay.

## 18. AWS-Oriented Example

API Gateway API keys and usage plans can identify consumers and apply quotas, but AWS documentation and sound design treat API keys as quota/consumer controls rather than complete user authorization.

Use IAM/OAuth/custom authorization for protected resources as appropriate.

## 19. Observability and Testing

Audit creation, viewing (if allowed), rotation, revocation, policy changes, and unusual usage. Metrics use key ID/prefix, never secret.

Test random guessing, prefix collision, timing behavior, revoked/expired keys, environment separation, quota bypass, cache revocation lag, log redaction, and rotation overlap.

## 20. Advantages

- Simple client identification
- Easy quota/accounting/revocation
- Good for controlled server integrations
- Low protocol overhead

## 21. Limitations and New Problems

- Long-lived bearer secret theft
- Weak user/delegation semantics
- Rotation/inventory burden
- Unsafe in public clients
- No request integrity/replay protection by itself

## 22. Common Mistakes

- Key in URL or logs
- Key embedded in frontend/mobile and treated secret
- Plaintext recoverable store without need
- One key for all customers/environments
- No expiry/owner/last-use/rotation
- API key treated as end-user authorization
- No quota/anomaly monitoring
- Comparing secrets carelessly

## 23. Design Checklist

- What principal does the key identify?
- Is a static bearer key appropriate versus OAuth/role/mTLS?
- How much entropy and what prefix/lookup design?
- Is only a digest stored?
- What scopes, tenant, environment, quota, expiry apply?
- How are keys delivered, rotated, revoked, and inventoried?
- Can the client actually keep it secret?
- Are logs/URLs/redaction and abuse monitoring safe?
- What happens on key-store outage/cache lag?

## 24. Interview Summary

An API key is a high-entropy credential usually identifying an application/project, not a human user. Generate it securely, transmit only over TLS in headers, store a digest where possible, scope it narrowly, apply quotas, support overlapping rotation and rapid revocation, and never expose it in logs or public client code. Use OAuth, workload identity, mTLS, or request signatures when richer delegation, short lifetime, or integrity is required.

## 25. Popular Interview Questions

### 1. What does an API key identify?

Expected answer points:

- Usually application/integration/project/customer, not end-user assurance.
- Still needs authorization and often user identity.

### 2. How should keys be generated/stored?

Expected answer points:

- CSPRNG high entropy; identifier/prefix for lookup.
- Store digest/MAC where plaintext recovery unnecessary.

### 3. Where should a key be sent?

Expected answer points:

- Header over TLS.
- Avoid URL/query/logs/referrers.

### 4. Can an SPA keep an API key secret?

Expected answer points:

- No; shipped code/runtime can reveal it.
- Treat as public identifier or use backend/user auth.

### 5. API key vs OAuth token?

Expected answer points:

- Static client identity versus short-lived delegated scopes.
- OAuth better for user delegation and richer lifecycle.

### 6. Why hash API keys?

Expected answer points:

- Store can verify without retaining reusable credential.
- High-entropy key differs from low-entropy password hashing needs.

### 7. How do you rotate without outage?

Expected answer points:

- Overlap old/new, deploy new, observe, revoke old.
- Emergency revoke path remains.

### 8. Are IP restrictions enough?

Expected answer points:

- No; NAT/change/spoofing/internal compromise limitations.
- Defense in depth with credential and authorization.

### 9. What status for invalid vs unauthorized key?

Expected answer points:

- Invalid/missing authentication normally `401`; valid principal forbidden `403`.
- Generic messages avoid leakage.

### 10. What should be monitored?

Expected answer points:

- Lifecycle events, use by ID, volume/cost/geography/endpoints, quota and failures.
- Never log full secret.
