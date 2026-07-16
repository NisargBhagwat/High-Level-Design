# Rate Limiting for Abuse Prevention

## 1. Definition

Security rate limiting restricts how frequently an actor can attempt an operation. It raises the cost of brute force, credential stuffing, scraping, spam, enumeration, token guessing, and automated abuse.

It differs from capacity-only throttling because attackers distribute identities, vary requests, and target business outcomes.

## 2. Threats

- Password/OTP/recovery-code guessing
- Credential stuffing/password spraying
- Account/email enumeration
- Fake account creation
- Scraping and inventory/ticket scalping
- SMS/email/payment cost abuse
- Comment/message spam
- API key/token probing
- Expensive search/export denial of service

## 3. Multi-Dimensional Keys

Combine limits by:

- Account/user/tenant/API key
- Source IP/prefix/ASN
- Device/session/fingerprint
- Endpoint/action/business object
- Destination email/phone/payment instrument
- Global and regional service

IP-only blocking harms users behind NAT and attackers rotate addresses. Account-only limits permit denial of service. Layer several signals.

## 4. Algorithms

- Token bucket: sustained rate plus bounded burst
- Sliding-window counter/log: rolling attempts
- Fixed window: simple but boundary burst
- Concurrency limit: in-flight expensive work

Use atomic distributed updates where shared accuracy matters. Exact global coordination may reduce availability; bounded regional overshoot is often acceptable.

## 5. Login Example

```mermaid
flowchart TD
    R["Login attempt"] --> G{"Global/IP/device budget?"}
    G -->|"no"| X["Delay/challenge/reject"]
    G -->|"yes"| A{"Account budget?"}
    A -->|"no"| X
    A -->|"yes"| V["Verify password"]
    V --> S{"Result/risk"}
    S -->|"suspicious"| M["MFA/bot challenge/alert"]
    S -->|"normal"| O["Continue"]
```

Rate-limit before expensive password hashing where possible without revealing account existence, while still doing timing-safe dummy work/policy as needed.

## 6. Progressive Responses

Instead of binary permanent lockout:

1. Small randomized delay
2. Stronger rate reduction
3. Bot/risk challenge
4. MFA/reverification
5. Temporary account/action hold
6. Manual review for high-value abuse

Notify users about suspicious attempts without giving attackers a notification-spam tool.

## 7. Generic Responses

Keep unknown account, wrong password, limited account, and reset request externally similar where appropriate. `429` can reveal throttling but not account validity.

Use `Retry-After` only when useful; add jitter and avoid teaching attackers exact thresholds.

## 8. OTP and Recovery Limits

OTP often has small keyspace and short lifetime. Limit:

- Attempts per issued challenge
- Sends/resends per destination/account/device
- Global provider cost
- Challenge lifetime and single use
- Concurrent valid challenges

Invalidate or supersede old codes safely and never log them.

## 9. Sensitive Business Flows

Being authenticated does not make automation legitimate. Limit per user/payment instrument/address/event for ticket purchase, coupon redemption, invites, reviews, follows, exports, password reset, and high-value transactions.

Define business invariant and attacker profit, not only requests/second.

## 10. Distributed and Multi-Region Design

Options: regional budgets, home-region account limiter, globally coordinated counter, or local fast limit plus eventual abuse aggregation.

For login/high-value actions, combine local fast denial with shared account state. Define behavior during limiter-store outage: conservative local fallback, challenge, or fail closed by risk.

## 11. Redis Concept

Use atomic script/function for token/window update, TTL inactive keys, and key hashing to avoid sensitive raw identifiers. Protect hot keys/global counters and cardinality attacks.

Limiter data itself is sensitive security telemetry; restrict access and retention.

## 12. Evasion and False Positives

Attackers use botnets, residential proxies, new accounts, and low-and-slow behavior. Defenses combine rate, reputation, device/risk, behavioral signals, MFA/passkeys, and business anomaly detection.

Provide accessible recovery for legitimate shared networks/users and monitor conversion impact.

## 13. CAPTCHA

CAPTCHA is friction/automation signal, not primary authentication. It can be outsourced, inaccessible, privacy-sensitive, and bypassed.

Trigger adaptively after risk/limits rather than for every user, and retain server-side limits.

## 14. Rate Limit vs Load Shedding

- Abuse limiting identifies malicious/unfair behavior and business-flow automation.
- Load shedding protects current saturation regardless of intent.

A sophisticated attacker may stay below each security limit while aggregate load still requires shedding.

## 15. AWS-Oriented Example

AWS WAF rate-based rules can limit matching edge traffic, while API Gateway and application/Redis limits enforce API-key, account, destination, and business-flow policies.

Edge IP rate limits cannot understand account or payment-instrument abuse alone.

## 16. Observability and Privacy

Measure allowed/limited/challenged attempts, unique accounts/IPs/devices, distributed low-rate patterns, OTP/provider cost, false-positive/support impact, bypass signals, and limiter health.

Avoid raw passwords/tokens and minimize/hash/pseudonymize network/device identifiers according to privacy policy.

## 17. Testing

Test single-source brute force, distributed password spraying, NAT/shared IP, account-lockout DoS, window boundaries, store outage, Region partition, concurrent atomicity, OTP resend/guess, key cardinality/hotspot, client retry, and accessibility/false positives.

## 18. Advantages

- Raises automated attack cost
- Protects credentials and paid provider resources
- Supports fairness and business-flow integrity
- Provides anomaly signals and response time

## 19. Limitations and New Problems

- Distributed attackers and low-and-slow evasion
- False positives/lockout denial of service
- Shared state/hot keys/privacy
- Threshold discovery and operational tuning
- Does not fix weak authentication/business logic

## 20. Common Mistakes

- IP-only or account-only limit
- Permanent easy lockout
- Exact same deterministic retry time
- Rate limiting only at edge
- No OTP resend/destination/global cost limit
- Fail open with no fallback
- Raw identifiers/secrets in limiter logs/keys
- CAPTCHA as sole defense
- Ignoring authenticated business abuse

## 21. Design Checklist

- What attack/business outcome is limited?
- Which account/network/device/destination/global dimensions?
- What burst, sustained rate, concurrency, and challenge lifecycle?
- What progressive response avoids lockout DoS?
- How are distributed/low-and-slow attacks detected?
- What happens during store/Region failure?
- Are expensive password/OTP/provider calls protected early?
- How are privacy, accessibility, and false positives handled?
- Are metrics separate from capacity shedding?

## 22. Interview Summary

Abuse rate limiting protects identities and business flows, not just server capacity. Layer account, network, device, destination, operation, and global budgets with atomic token/sliding-window/concurrency controls. Use progressive delay/challenge/MFA/temporary holds instead of easy permanent lockout, protect OTP send and verify paths, detect distributed low-and-slow behavior, and retain load shedding separately. Design failure policy, privacy, accessibility, false-positive monitoring, and attacker-evasion tests.

## 23. Popular Interview Questions

### 1. Why is IP-only limiting insufficient?

Expected answer points:

- NAT harms legitimate groups; botnets rotate IPs.
- Combine account/device/destination/business/global dimensions.

### 2. How stop credential stuffing?

Expected answer points:

- Account/network/device risk limits, compromised-password detection, MFA/passkeys.
- Distributed pattern monitoring and generic responses.

### 3. Avoid lockout DoS?

Expected answer points:

- Progressive delay/challenge/temporary limits instead of simple permanent lock.
- Multi-dimensional risk and user recovery/notification.

### 4. How limit OTP?

Expected answer points:

- Attempts per challenge, sends per destination/account/device, global cost.
- Short expiry, single-use/supersession, no logging.

### 5. Security rate limit vs capacity throttle?

Expected answer points:

- Abuse/business identity and adversarial behavior versus resource protection.
- Both coexist with load shedding.

### 6. Which algorithm?

Expected answer points:

- Token bucket for burst+sustained; sliding window for rolling attempts; concurrency for cost.
- Choice follows threat and distributed precision.

### 7. What if Redis limiter fails?

Expected answer points:

- Risk-based conservative local fallback/challenge/fail closed.
- Do not silently remove protection for sensitive actions.

### 8. Does CAPTCHA solve bots?

Expected answer points:

- No; bypass/outsource/accessibility/privacy issues.
- Adaptive defense in depth with server limits/risk.

### 9. How detect low-and-slow attack?

Expected answer points:

- Aggregate across accounts/IPs/devices/credentials/time and behavioral/reputation signals.
- Central security analytics beyond per-key counters.

### 10. What should be monitored?

Expected answer points:

- Allowed/limited/challenged, distributed patterns, false positives, provider cost.
- Limiter latency/outage/hot keys and business conversion/security outcomes.
