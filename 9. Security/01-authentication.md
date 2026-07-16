# Authentication

## 1. Definition

Authentication verifies that an entity is who it claims to be. The entity can be a human, service, device, workload, or administrator.

Authentication answers:

> Who are you, and what evidence proves it?

It does not answer what the entity may do; that is authorization.

## 2. The Problem Before Authentication

Without authentication, a server cannot distinguish Alice from an attacker claiming to be Alice. Any identity supplied in a request, such as `userId=42`, is untrusted until linked to valid evidence.

Authentication establishes a trusted principal for later authorization, auditing, personalization, and abuse control.

## 3. Authentication Factors

- **Knowledge:** password or PIN
- **Possession:** phone, security key, authenticator, private key
- **Inherence:** biometric characteristic

Multi-factor authentication uses independent factor categories. Two passwords are not two factors.

## 4. Common Authenticators

- Password
- Passkey/WebAuthn credential
- Time-based one-time password (TOTP)
- Hardware security key
- Push approval
- One-time recovery code
- Client certificate or workload key
- Federated assertion from an identity provider

SMS/email codes can be useful but have interception, account-recovery, and phishing risks. Choose by threat model.

## 5. Basic Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant I as Identity store
    U->>A: Identifier + authenticator
    A->>I: Verify evidence and account state
    I-->>A: Authenticated principal + assurance context
    A-->>U: Session/token or failure
```

The output should include identity plus relevant context such as authentication time, MFA method, and assurance level.

## 6. Identity Lifecycle

Authentication design includes:

1. Enrollment and identity proofing
2. Credential issuance
3. Login/verification
4. Credential rotation or replacement
5. Account recovery
6. Revocation and termination

Account recovery is often the weakest authentication path. Protect it at least as strongly as normal login.

## 7. Password Authentication

For passwords:

- Use salted adaptive password hashing, never plaintext/reversible encryption.
- Permit password managers and long passphrases.
- Block known compromised/common passwords.
- Rate-limit failed attempts.
- Use generic failure messages.
- Reauthenticate for sensitive changes.

The password-hashing chapter covers storage in detail.

## 8. Passwordless and Passkeys

Passkeys/WebAuthn use public-key credentials bound to an origin. The server stores a public key; the private key remains with the authenticator.

Benefits include phishing resistance and no reusable password database. New concerns include device/account recovery, authenticator enrollment, synchronization policy, and fallback-path security.

## 9. Multi-Factor Authentication

MFA reduces risk from one compromised factor. Prefer phishing-resistant factors for privileged/high-risk access.

Design decisions:

- Who must enroll?
- When is MFA challenged?
- Which factors are accepted?
- How are devices and recovery codes managed?
- How are factor reset and support verified?

## 10. Step-Up Authentication

A normal login may be sufficient for browsing but not for changing bank details or deleting an account.

Step-up authentication requests stronger/recent evidence before a sensitive action. Authorization can require claims such as recent authentication and MFA assurance.

## 11. Risk-Based Authentication

Signals can include:

- New device/location/network
- Impossible travel or unusual velocity
- Known malicious IP/device
- Credential-stuffing pattern
- Sensitive action/value

Responses include MFA, reduced privileges, manual review, or rejection. Risk signals supplement secure authentication; they should not silently bypass required factors.

## 12. Human vs Workload Authentication

Humans normally use federation, passkeys/passwords, and MFA. Workloads should use short-lived machine identities, workload roles, certificates, or signed service tokens.

Avoid embedding long-lived API keys in application code. Machine credentials require rotation, audience restriction, and revocation just like human credentials.

## 13. Central Identity Provider

Centralizing authentication in an identity provider (IdP) provides consistent MFA, credential lifecycle, federation, and audit policy.

New problems:

- High-value shared dependency
- Token/signing-key distribution
- Tenant separation
- Outage and compromise blast radius

Applications still authorize locally; trusting an IdP token is not permission to every resource.

## 14. Login Enumeration

Different responses for unknown user and wrong password reveal registered accounts.

Use similar messages and timing, for example:

```text
Invalid email or password.
```

Operational logs can retain precise internal reason with access controls. Generic messages do not replace rate limiting.

## 15. Brute Force and Credential Stuffing

- Brute force guesses many passwords.
- Password spraying tries common passwords across many accounts.
- Credential stuffing uses leaked username/password pairs.

Defenses combine account/IP/device/risk limits, compromised-password checks, MFA/passkeys, bot detection, alerts, and secure password storage.

## 16. Account Lockout Trade-Off

Permanent lockout after a few attempts enables denial of service against known accounts. Prefer increasing delays, risk challenges, bounded temporary lockout, and user notification.

Apply limits by account plus network/device dimensions so attackers cannot distribute guesses easily.

## 17. Session Creation

After authentication, issue a session or tokens. The credential must be:

- Unpredictable or cryptographically protected
- Bound to correct issuer/audience/context
- Sent only over TLS
- Stored safely by the client
- Short enough in lifetime
- Revocable where business risk requires

Authentication happens at login; session/token validation authenticates subsequent requests.

## 18. Reauthentication and Credential Changes

Require current evidence before changing password, email, MFA, payout details, or recovery methods. After credential compromise/change:

- Revoke relevant sessions/tokens
- Notify the account owner
- Record audit events
- Review high-risk recent actions

Do not trust only an old browser session for account takeover-sensitive changes.

## 19. Failure Handling

Fail securely when:

- Identity provider is unavailable
- Clock/key validation fails
- Account is disabled
- Required assurance is missing
- Credential status is uncertain

Public read-only features may remain available, but privileged actions should not bypass authentication for availability.

## 20. AWS-Oriented Example

Amazon Cognito or an external IdP can authenticate application users. AWS IAM Identity Center/federation can authenticate workforce users, while IAM roles provide temporary workload credentials.

These services implement mechanisms; the application still defines enrollment, recovery, assurance, session, and authorization policy.

## 21. Observability and Audit

Record safely:

- Login success/failure and reason category
- MFA enrollment/challenge/reset
- Credential and recovery-method changes
- Session/token issuance and revocation
- Risk/lockout decisions
- Administrative impersonation

Never log passwords, OTPs, tokens, recovery codes, or raw secrets.

## 22. Testing

Test valid and invalid credentials, enumeration/timing, distributed brute force, session fixation, credential reset, factor replacement, revoked/disabled users, IdP outage, clock skew, and privileged reauthentication.

## 23. Advantages

- Establishes accountable identity
- Enables authorization and personalized state
- Reduces impersonation
- Supports security monitoring and nonrepudiation goals

## 24. Limitations and New Problems

- Credential theft/phishing
- Recovery and support-channel attacks
- Authentication service availability
- Privacy and biometric concerns
- User friction and lockout
- Authenticated users can still be unauthorized or malicious

## 25. Common Mistakes

- Confusing authentication with authorization
- Trusting client-supplied user IDs
- Weak recovery path
- Logging credentials/tokens
- Permanent easy-to-trigger lockout
- No MFA for privileged operations
- Long-lived embedded workload credentials
- Treating successful login as permanent trust

## 26. Design Checklist

- Which principal types exist?
- What threat/assurance level is required?
- Which factors and recovery mechanisms are allowed?
- How are credentials stored, rotated, revoked, and audited?
- How are enumeration and automated guessing mitigated?
- Which actions require recent/step-up authentication?
- What session/token is issued and where stored?
- What happens during IdP/key service failure?
- Are human and workload identities separated?

## 27. Interview Summary

Authentication verifies identity using evidence such as passwords, passkeys, MFA, certificates, or federated assertions. Cover the complete credential lifecycle, especially recovery and revocation. Protect login from enumeration and automated guessing, use strong password storage and TLS, issue bounded sessions/tokens, require step-up authentication for sensitive actions, and separate human from workload identity. Authentication establishes a principal; every protected operation still needs authorization.

## 28. Popular Interview Questions

### 1. Authentication vs authorization?

Expected answer points:

- Authentication proves identity; authorization decides allowed action/resource.
- Both are enforced server-side for protected requests.

### 2. What are authentication factors?

Expected answer points:

- Knowledge, possession, inherence.
- MFA needs independent categories, not two knowledge secrets.

### 3. Why is account recovery critical?

Expected answer points:

- It can replace credentials and bypass normal login strength.
- Protect reset/enrollment with strong verification, notification, limits, and audit.

### 4. How do you stop credential stuffing?

Expected answer points:

- Per-account/network/device rate/risk controls and compromised-password blocking.
- MFA/passkeys, alerting, and generic responses.

### 5. Why avoid permanent lockout?

Expected answer points:

- Attackers can deny service to known accounts.
- Use progressive delay, temporary controls, risk challenges, and notification.

### 6. What is step-up authentication?

Expected answer points:

- Stronger/recent evidence for sensitive action.
- Check authentication time and assurance/MFA context.

### 7. Human vs service authentication?

Expected answer points:

- Humans use federation/MFA/passkeys; workloads use roles/certs/short-lived credentials.
- Avoid shared long-lived embedded secrets.

### 8. How do you prevent user enumeration?

Expected answer points:

- Similar external messages/timing for unknown/wrong credential.
- Internal precise audit plus rate limiting.

### 9. What if the IdP is unavailable?

Expected answer points:

- Existing locally validated bounded tokens may continue by policy.
- Do not bypass authentication; degrade public/nonprivileged paths and restore safely.

### 10. What authentication events should be audited?

Expected answer points:

- Success/failure, MFA/recovery/credential changes, issuance/revocation, admin actions.
- Never log authenticators or tokens.
