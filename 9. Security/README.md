# Security for High-Level System Design

Security protects the confidentiality, integrity, availability, authenticity, and accountability of a system against mistakes and deliberate adversaries.

A secure HLD does not begin with JWT, encryption, or a firewall. It begins with assets, actors, trust boundaries, abuse cases, and business impact, then selects controls with explicit failure behavior.

This module is cloud-neutral. AWS services are examples, not substitutes for security design.

## 1. Learning Path

### Stage 1: Identity and Request Continuity

1. [Authentication](./01-authentication.md)
2. [Authorization](./02-authorization.md)
3. [JSON Web Tokens](./03-jwt.md)
4. [Sessions](./04-sessions.md)
5. [OAuth 2 Basics](./05-oauth2-basics.md)
6. [API Keys](./06-api-keys.md)

Learn who a caller is, what it may do, and how identity/delegation is carried across requests.

### Stage 2: Access-Control Models

7. [Role-Based Access Control](./07-rbac.md)
8. [Attribute-Based Access Control](./08-abac.md)

Learn role/permission grouping, dynamic context, tenant/object scope, policy freshness, and default-deny enforcement.

### Stage 3: Cryptography and Credential Operations

9. [Encryption in Transit](./09-encryption-in-transit.md)
10. [Encryption at Rest](./10-encryption-at-rest.md)
11. [Hashing](./11-hashing.md)
12. [Password Hashing](./12-password-hashing.md)
13. [Secrets Management](./13-secrets-management.md)
14. [Identity and Access Management](./14-iam.md)

Learn which security property each primitive provides and how key/credential lifecycle determines real security.

### Stage 4: Application and Abuse Defenses

15. [Cross-Site Request Forgery](./15-csrf.md)
16. [Cross-Site Scripting](./16-xss.md)
17. [SQL Injection](./17-sql-injection.md)
18. [Rate Limiting for Abuse Prevention](./18-rate-limiting-for-abuse-prevention.md)
19. [Audit Logs](./19-audit-logs.md)

Learn exploit preconditions, primary defenses, defense-in-depth limits, adversarial automation, and forensic evidence.

## 2. Security Objectives

| Objective | Question | Example control |
|---|---|---|
| Confidentiality | Who can read it? | Authorization, encryption, minimization |
| Integrity | Who can alter it, and can alteration be detected? | Transactions, signatures/MAC, authorization |
| Availability | Can legitimate users use it during attack/failure? | Limits, isolation, resilience |
| Authentication | Who is the principal? | MFA, passkey, workload identity |
| Authorization | May this principal do this action here? | RBAC/ABAC/object policy |
| Accountability | Can actions be attributed/reconstructed? | Protected audit logs |
| Privacy | Is collection/use/retention appropriate? | Minimization, purpose, deletion, access |

Encryption does not provide all of these. Signed data is not confidential; encrypted storage does not enforce application authorization.

## 3. Threat-Model Method

For each major flow:

1. Identify assets: accounts, tokens, money, personal data, keys, availability.
2. Identify actors: users, admins, services, vendors, attackers, insiders.
3. Draw trust boundaries: browser, edge, service, database, Region/account, third party.
4. Map data and credential movement.
5. Ask how identity can be spoofed, data altered/disclosed, action denied, or evidence removed.
6. Rank likelihood and impact.
7. Add preventive, detective, containment, and recovery controls.
8. Define behavior when each control/dependency fails.
9. Test abuse cases, not only happy paths.

```mermaid
flowchart LR
    A["Assets and actors"] --> T["Trust boundaries and threats"]
    T --> C["Prevent/detect/contain/recover controls"]
    C --> V["Verification and monitoring"]
    V --> R["Review and improve"]
    R --> A
```

## 4. Identity Chain

```text
credential evidence -> authentication -> principal/session/token
principal + action + resource + context -> authorization decision
decision + business outcome -> audit event
```

Keep these stages distinct:

- Authentication does not imply every permission.
- Token validation does not imply object ownership.
- UI visibility does not enforce access.
- A request audit event is not proof the transaction committed.

## 5. Credential Selection

| Scenario | Strong starting pattern | Main concern |
|---|---|---|
| Browser web app | Secure HttpOnly cookie session/BFF | CSRF, XSS, session store |
| Mobile/native user | OAuth/OIDC code + PKCE | Redirect/token secure storage |
| Third-party delegated API | OAuth scoped access/refresh | Consent, scope, revocation |
| Internal cloud workload | Workload role/short-lived identity | Trust and least privilege |
| Controlled external server integration | OAuth client credentials, mTLS, or scoped API key | Rotation/replay/scope |
| Human cloud administration | Federated MFA + temporary role | Privilege elevation/audit |

Do not choose JWT merely because services are distributed. Compare revocation, freshness, client storage, and operational needs.

## 6. Authorization Layers

```mermaid
flowchart LR
    E["Edge: authenticate + broad scope"] --> S["Service: action/function policy"]
    S --> O["Object: tenant/owner/relationship"]
    O --> F["Field and workflow state"]
    F --> D["Scoped data operation"]
```

Use default deny and enforce server-side. A robust API checks:

- Valid principal and credential audience
- Function permission
- Exact object tenant/ownership/relationship
- Input/output property permissions
- Current workflow state and separation of duties
- Atomicity between final check and mutation

RBAC commonly grants coarse capabilities; ABAC/relationships constrain resource and context.

## 7. Cryptography Decision Table

| Need | Mechanism | Does not provide |
|---|---|---|
| Hide network traffic and authenticate server | TLS | Endpoint security/app authorization |
| Hide stored data at a boundary | Authenticated encryption + key management | Secure app/API by itself |
| Fingerprint data | Cryptographic hash | Confidentiality/authenticity alone |
| Authenticate message with shared key | HMAC | Confidentiality/asymmetric verification |
| Verify signer with public key | Digital signature | Confidentiality |
| Verify human password | Salted adaptive password KDF | Protection from phishing/session theft |

Use approved libraries/services and focus on key generation, scope, storage, rotation, revocation, backup, and audit.

## 8. Browser Threat Triangle

### XSS

Attacker executes code in trusted origin. Primary defense: contextual output encoding/safe APIs and sanitization for permitted HTML; CSP is defense in depth.

### CSRF

Attacker causes browser to send automatically authenticated request. Primary defense: CSRF token/signed double-submit, SameSite, exact origin/fetch-metadata/custom-header policy, safe methods.

### Token storage trade-off

- HttpOnly cookie reduces JavaScript token theft but needs CSRF design.
- Web storage avoids automatic cookie sending but exposes bearer token to XSS.
- BFF keeps OAuth tokens server-side and gives browser a bounded session.

No storage choice makes XSS harmless.

## 9. Injection Defense Pattern

Whenever untrusted data reaches an interpreter:

```text
structured API + parameter binding + allowlisted structure + least privilege
```

For SQL, bind values and map dynamic identifiers/operators from fixed allowlists. Apply the same mental model to NoSQL operators, shell commands, templates, LDAP, URLs, and search DSLs.

Input validation and WAF are defense in depth; they do not replace separation of code and data.

## 10. Secrets and IAM Evolution

### Level 0: hard-coded shared credential

Simple, but leaked, unscoped, unauditable, and difficult to rotate.

### Level 1: centralized secrets manager

Adds encryption, policy, inventory, versioning, rotation, and audit. New dependency: bootstrap and manager availability.

### Level 2: workload identity and temporary credentials

Removes many stored secrets and bounds lifetime. Requires trusted role assumption, least privilege, and identity-system resilience.

### Level 3: dynamic credentials and just-in-time privilege

Issues narrow short-lived database/service/admin access. Improves attribution and revocation but adds broker/workflow complexity.

Always retain leak response, break-glass, backup/recovery, and independent audit.

## 11. Abuse and Availability

Security controls must resist adversarial traffic:

1. Validate size/type cheaply.
2. Apply edge network/reputation limits.
3. Apply account/device/destination/business-flow limits.
4. Bound password hashing, database, provider, and queue concurrency.
5. Require MFA/bot/risk challenges progressively.
6. Shed excess load to preserve legitimate goodput.
7. Detect distributed low-and-slow behavior centrally.

Avoid permanent lockout from a few attacker-triggered failures.

## 12. End-to-End Secure Web/API Example

```mermaid
flowchart TB
    B["Browser"] -->|"TLS + secure session cookie"| E["Edge/WAF/gateway"]
    E --> A["Multi-AZ application"]
    A --> Z["Authorization policy"]
    A --> D["Database with parameterized tenant queries"]
    A --> S["Secrets manager via workload role"]
    A --> L["Central protected audit stream"]
    D --> K["Encrypted storage/backups via KMS"]
```

Request flow:

1. User authenticates with password/passkey and MFA as risk requires.
2. Server rotates random session ID and sets Secure/HttpOnly/SameSite cookie.
3. State-changing request supplies CSRF proof and exact origin policy.
4. Service authorizes action, tenant, object, fields, and workflow state.
5. Database query binds parameters and includes tenant/owner scope.
6. Workload obtains database credential through short-lived identity/secret manager.
7. TLS covers every network hop and storage/backups use appropriate encryption.
8. Attempt, decision, and committed outcome emit redacted audit events.
9. Layered account/device/IP/business limits detect automation and protect capacity.

## 13. Security Failure Questions

For every component ask:

- What if credential/token/key is stolen?
- What if permission changes while token/cache remains valid?
- What if identity/policy/secret/key service is unavailable?
- What if a service/admin is compromised?
- What if encryption key is disabled/deleted?
- What if logs are delayed, altered, or deleted?
- What if attackers distribute traffic below local limits?
- What if a valid user is malicious?

Specify containment, detection, revocation, reconciliation, and recovery.

## 14. Interview Approach

1. Classify public, authenticated, privileged, and service actors.
2. Identify sensitive assets and regulatory/privacy constraints.
3. Draw trust boundaries and data/credential flows.
4. Choose authentication and session/token model by client.
5. Define authorization at action/object/field/workflow layers.
6. Protect transport, storage, keys, secrets, and backups.
7. Address browser/injection/business abuse threats.
8. Add least privilege, quotas, monitoring, and tamper-resistant audit.
9. Explain revocation, key/credential rotation, compromise, and dependency outage.
10. Describe negative/security testing and incident recovery.

For each control say:

> What threat does it stop, what does it not stop, and what new failure does it create?

## 15. Production Checklist

- Threat model, data classification, trust boundaries, abuse cases
- MFA/passkeys/recovery and workload identity
- Secure session/token storage, lifetime, audience, rotation, revocation
- Default-deny action/object/property/tenant/workflow authorization
- TLS certificate validation and automated lifecycle on every hop
- At-rest encryption layer and KMS key scope/recovery
- Password KDF and login/reset abuse controls
- Central secrets with least privilege/live rotation/break-glass
- Parameterized queries and safe output encoding/sanitization
- CSRF, CORS, SameSite, CSP, security headers
- Account/device/destination/global abuse limits and load shedding
- Structured redacted immutable audit and detections/runbooks
- Dependency/supply-chain scanning and safe staged deployments
- Security tests, access reviews, key/restore/incident exercises

## 16. Official References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [NIST SP 800-63B Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [RFC 7519: JSON Web Token](https://datatracker.ietf.org/doc/rfc7519/)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)

## 17. Popular Interview Questions

### 1. Authentication vs authorization?

Expected answer points:

- Prove principal versus decide action/resource/context.
- Token/session validation still requires resource authorization.

### 2. JWT vs session?

Expected answer points:

- Local claims validation vs opaque centralized state/revocation.
- Compare client storage, stale permissions, scale, and failure behavior.

### 3. OAuth vs OIDC?

Expected answer points:

- Delegated authorization versus authentication identity layer.
- Access and ID tokens are not interchangeable.

### 4. RBAC vs ABAC?

Expected answer points:

- Roles bundle capabilities; attributes constrain dynamic subject/resource/context.
- Hybrid plus object/workflow enforcement is common.

### 5. Encryption vs hashing?

Expected answer points:

- Reversible keyed confidentiality versus one-way fingerprint.
- Passwords use specialized salted adaptive KDF.

### 6. How store passwords?

Expected answer points:

- Argon2id/current adaptive KDF, unique salt, benchmarked parameters, versioning/rehash.
- Rate limits, reset security, optional separate pepper.

### 7. Encryption in transit vs at rest?

Expected answer points:

- TLS protects network hops; storage encryption protects selected at-rest boundary.
- Neither replaces endpoint/application authorization.

### 8. How manage secrets at scale?

Expected answer points:

- Prefer workload identity/dynamic credentials; central manager with narrow policy.
- Runtime delivery, bounded cache, rotation/revocation, audit, DR/break-glass.

### 9. CSRF vs XSS?

Expected answer points:

- Forged cross-site authenticated request versus script execution in trusted origin.
- Tokens/SameSite/origin versus encoding/sanitization/CSP; XSS can bypass CSRF.

### 10. Prevent SQL injection?

Expected answer points:

- Parameterized queries and allowlisted dynamic identifiers.
- Least privilege/input validation/WAF are additional layers.

### 11. How secure a multi-tenant API?

Expected answer points:

- Trusted tenant claim plus per-action/object/field checks and tenant-scoped queries/cache/events.
- Negative cross-tenant tests and audit.

### 12. How prevent credential stuffing without user lockout?

Expected answer points:

- Layer account/IP/device/risk limits, progressive delay/challenge/MFA.
- Compromised-password detection, distributed analytics, recovery/notification.

### 13. What should audit logs contain?

Expected answer points:

- Actor/delegation, action/resource/tenant, decision/outcome/reason, time/source/correlation.
- No credentials; protected centralized immutable retention.

### 14. What if the IdP/KMS/secrets manager fails?

Expected answer points:

- Do not fail open; bounded valid token/key/secret cache by risk and public degradation.
- HA/DR, deadlines, break-glass, recovery tests and audit.

### 15. How approach security in HLD interview?

Expected answer points:

- Assets/actors/trust boundaries/threats, then identity/authz/crypto/app/abuse/audit controls.
- State what each control stops, misses, and its failure/recovery behavior.
