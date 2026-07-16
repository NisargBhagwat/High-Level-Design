# Password Hashing

## 1. Definition

Password hashing stores a salted, adaptive verifier rather than plaintext or reversible encrypted password.

At login, the server runs the same password-hashing function using parameters encoded in the stored verifier and compares the result.

## 2. Threat Model

If the credential database is stolen, the attacker can guess passwords offline without rate limits. Human passwords have limited entropy.

Password hashing makes every guess computationally and preferably memory expensive, increasing attack cost.

## 3. Why Plain Hashing Fails

Fast hashes such as SHA-256 are designed for speed. GPUs/ASICs can test enormous numbers of guesses.

Repeated hashing by hand is easy to misconfigure. Use dedicated password hashing/KDF libraries.

## 4. Recommended Algorithm Direction

Use current security guidance and platform-approved libraries. Argon2id is commonly preferred when available because it is configurable and memory-hard. Alternatives include scrypt, bcrypt for legacy compatibility, and PBKDF2 where required by compliance/platform.

Do not invent a scheme or freeze parameters forever.

## 5. Salt

Generate a unique random salt for every password. Modern password hashing libraries normally create/store it in the encoded verifier.

Salt:

- Prevents same password from producing same verifier
- Prevents one precomputed table covering all users
- Is not secret
- Must not be reused globally

## 6. Work Factors

Tune time, memory, and parallelism so verification is expensive for attackers but sustainable for login capacity.

Benchmark on production-like hardware, set an authentication latency/capacity budget, and increase parameters over time as hardware improves.

## 7. Encoded Verifier

A stored value should include algorithm/version, parameters, salt, and output:

```text
$argon2id$v=...$m=...,t=...,p=...$salt$hash
```

This enables verification and gradual migration. It is safe to store salt/parameters with the hash.

## 8. Pepper

Optional pepper adds a server secret stored separately in a secrets manager/HSM.

Benefits:

- Database-only breach lacks pepper.

Costs:

- Pepper compromise/rotation is difficult because plaintext passwords are unavailable.
- Pepper availability becomes login dependency.

Use only with clear lifecycle and not as a substitute for strong hashing.

## 9. Login Verification

```mermaid
sequenceDiagram
    participant U as User
    participant A as Auth service
    participant D as Credential DB
    U->>A: Password over TLS
    A->>D: Load encoded verifier
    A->>A: Password-KDF using stored params/salt
    A->>A: Constant-time library verification
    A-->>U: Generic success/failure
```

Do not log password or intermediate values.

## 10. Node.js Argon2 Example

```js
const argon2 = require("argon2");

async function createPasswordVerifier(password) {
  return argon2.hash(password, {
    type: argon2.argon2id
    // Set memory/time/parallelism from measured security policy.
  });
}

async function verifyPassword(storedVerifier, suppliedPassword) {
  return argon2.verify(storedVerifier, suppliedPassword);
}
```

Use a maintained package, set resource limits, and benchmark parameters rather than copying unreviewed constants.

## 11. Rehash on Login

When verifier uses old algorithm/parameters:

1. Verify with old encoded settings.
2. If successful, hash supplied password using current settings.
3. Atomically replace verifier.

Inactive accounts will not migrate; plan forced reset or staged policy for high-risk legacy hashes.

## 12. Legacy Migration

Options:

- Rehash after successful login
- Force password reset
- Wrap legacy hash inside new KDF temporarily (careful design)
- Invalidate accounts after risk/time threshold

Do not decrypt old passwords; well-designed storage cannot.

## 13. Denial-of-Service Risk

Expensive hashing can be abused by sending many login attempts. Protect with:

- Per-account/network/device rate limits
- Global concurrency/bulkhead
- Bot/risk controls
- Bounded input length and request size
- Autoscaling within cost limits

Do not lower work factor automatically under attack.

## 14. Maximum Password Length

Allow long passphrases but bound extreme input to prevent memory/CPU denial of service. Be aware of algorithm/library input truncation (notably legacy bcrypt behavior) and Unicode/byte semantics.

Do not silently truncate user passwords.

## 15. Password Policy

Modern guidance emphasizes sufficient length, compromised/common-password blocklists, password-manager/paste support, no arbitrary periodic changes absent compromise, and rate limiting over complex composition rules.

Exact requirements depend on current policy/regulation and assurance level.

## 16. Generic Responses and Timing

Unknown-user and wrong-password responses should be externally similar. A dummy verifier operation for unknown users can reduce obvious timing differences while rate limiting controls bulk probing.

Do not reveal whether an account exists through reset/login APIs.

## 17. Password Reset

Reset token should be random, single-use, short-lived, stored as digest, bound to account/purpose, and delivered through verified channel.

After reset, revoke sessions/refresh tokens as policy requires, notify user, and audit. Security questions are usually weak reusable knowledge.

## 18. MFA Relationship

Strong password hashing limits damage after database theft; it does not prevent phishing, malware, or password reuse. MFA/passkeys provide independent defense.

The fallback/recovery path must not bypass MFA strength cheaply.

## 19. Breach Response

- Determine exposed verifier algorithm/parameters and pepper status
- Force reset/revoke sessions based on risk
- Notify according to legal/policy requirements
- Block known compromised passwords
- Increase KDF policy
- Rotate pepper if used and plan verifier migration
- Monitor credential stuffing elsewhere

## 20. AWS-Oriented Example

Application user passwords may be delegated to a managed IdP such as Cognito so the application does not handle verifiers directly. If implementing storage, use a maintained password-KDF library and store pepper in Secrets Manager/KMS-backed mechanism where chosen.

AWS IAM user passwords are infrastructure identity concerns, separate from application credential tables.

## 21. Observability and Testing

Track login latency, KDF version distribution, failed attempts, rate limits, resets, rehash success/failure, and resource saturation without logging credentials.

Test known/wrong/empty/very long/Unicode input, legacy verifier, parameter migration, concurrent rehash, unknown-user timing, pepper outage, reset token replay/expiry, and load attacks.

## 22. Advantages

- No reversible password storage
- Salts isolate users/precomputation
- Adaptive cost increases offline attack expense
- Versioned verifier supports migration

## 23. Limitations and New Problems

- Weak passwords can still be cracked
- KDF consumes server resources
- Parameter tuning/migration
- Pepper lifecycle/availability if used
- Phishing/reuse not solved

## 24. Common Mistakes

- Plaintext or reversible encryption
- MD5/SHA fast hash
- One global/fixed salt
- Homegrown KDF
- Hard-coded obsolete work factor
- Silent bcrypt/input truncation
- Logging password
- Unlimited expensive login attempts
- Weak reset/recovery path
- Claiming hashes cannot be cracked

## 25. Design Checklist

- Which current password-KDF/library is approved?
- What measured time/memory/parallelism policy?
- Are unique salts generated/stored automatically?
- Is pepper needed and can it rotate/recover?
- How does rehash/migration happen?
- Are long/Unicode inputs handled consistently without silent truncation?
- How are login/reset attempts rate/concurrency limited?
- Are compromised passwords and MFA/passkeys supported?
- Are reset, breach, and session-revocation procedures defined?

## 26. Interview Summary

Store passwords with a unique salt and adaptive, preferably memory-hard password KDF such as Argon2id according to current platform guidance. Encode algorithm/version/parameters/salt/output, benchmark work factors, and rehash after successful login when policy changes. Optional pepper belongs in separate secret storage but complicates rotation. Bound input and login concurrency to prevent DoS, block compromised passwords, protect reset/recovery, and remember hashing does not stop phishing or weak-password guessing.

## 27. Popular Interview Questions

### 1. Why hash rather than encrypt passwords?

Expected answer points:

- Verification does not need original; reversible key compromise exposes all.
- Dedicated KDF makes offline guesses expensive.

### 2. Why not SHA-256?

Expected answer points:

- It is fast and enables massive offline guesses.
- Use adaptive/memory-hard password function.

### 3. What is a salt?

Expected answer points:

- Unique random nonsecret per password.
- Prevents identical verifier and precomputed cross-user attacks.

### 4. What is a pepper?

Expected answer points:

- Separate server secret defense in depth.
- Adds availability and difficult rotation/reset concerns.

### 5. Why Argon2id?

Expected answer points:

- Modern configurable memory-hard password hashing commonly recommended.
- Use maintained library/current guidance and benchmark parameters.

### 6. How do you increase work factor?

Expected answer points:

- Encoded verifier identifies old parameters.
- Verify then rehash on successful login; force reset for remaining high-risk accounts.

### 7. Can password hashes be cracked?

Expected answer points:

- Yes by offline guessing, especially weak/reused passwords.
- KDF/salt/pepper increase cost but do not make impossible.

### 8. How can hashing cause DoS?

Expected answer points:

- Expensive KDF under unlimited login traffic consumes CPU/memory.
- Rate, concurrency, input, bot controls and capacity.

### 9. How secure password reset?

Expected answer points:

- Random single-use short token stored as digest, purpose/account-bound.
- Notify/audit and revoke sessions as policy; protect delivery channel.

### 10. What password policy is effective?

Expected answer points:

- Length/passphrases, password-manager support, compromised-password blocklist.
- Rate limiting/MFA; avoid counterproductive composition/periodic reset rules absent need.
