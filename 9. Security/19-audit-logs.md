# Audit Logs

## 1. Definition

An audit log is an append-oriented record of security- and business-significant actions used for accountability, detection, investigation, compliance, and reconstruction.

Audit logs differ from debug logs: they answer who did what to which resource, when, from where, under which authority, and with what result.

## 2. Events to Audit

- Authentication success/failure, MFA, recovery
- Session/token/key issuance and revocation
- Authorization denials and privileged allows
- Role/policy/permission/secret/key changes
- Sensitive data read/export/delete
- Financial/business state transitions
- Administrative impersonation/break-glass
- Audit configuration/retention/access changes

Focus on security-relevant intent/outcome; logging every read may be costly/privacy-sensitive.

## 3. Event Schema

```json
{
  "eventId": "unique-id",
  "occurredAt": "2026-07-14T10:20:30.123Z",
  "actor": { "type": "user", "id": "u-42", "sessionId": "reference" },
  "action": "order.refund",
  "resource": { "type": "order", "id": "o-99", "tenantId": "t-7" },
  "decision": "allowed",
  "outcome": "success",
  "reason": "policy-17",
  "requestId": "trace-id",
  "source": { "service": "orders", "region": "ap-south-1" }
}
```

Use consistent versioned structured schema and synchronized UTC timestamps.

## 4. Before, Decision, and Outcome

For sensitive workflows distinguish:

- Request/attempt
- Authorization decision
- Business commit success/failure

Logging "refund requested" is not proof refund completed. Use event IDs/request IDs to correlate stages without duplicating effects.

## 5. What Not to Log

- Passwords, OTPs, recovery codes
- Session IDs/access/refresh/API tokens
- Private keys/secrets
- Full payment data
- Unnecessary personal/health content
- Raw request/response bodies by default

Redact/tokenize/minimize. Hashing low-entropy personal data may remain identifiable.

## 6. Log Injection

Attackers can insert newlines/control characters or forged fields into logs. Use structured serialization, escaping, schema validation, size limits, and trusted fields for actor/source.

Log viewers must encode output to prevent stored XSS.

## 7. Reliable Delivery

```mermaid
flowchart LR
    A["Application/security event"] --> B["Local durable/bounded collector"]
    B --> S["Central append log/stream"]
    S --> H["Hot search/SIEM"]
    S --> I["Immutable archive"]
    H --> D["Detection/alerts"]
```

Avoid synchronous remote logging on every request if its outage would stop the service unexpectedly. For legally critical events, define transactional/outbox/durable delivery semantics.

## 8. Tamper Resistance

- Separate security/logging account and credentials
- Append-only/WORM/immutable retention
- Restrict deletion and policy changes
- Encrypt in transit/at rest
- Hash chains/signatures where threat model requires
- Monitor missing sequences and configuration changes

Cryptographic chaining detects modification but does not prevent deletion unless anchored/replicated independently.

## 9. Access Control

Audit logs are highly sensitive. Separate writers, readers, administrators, and deletion/retention roles. Production administrators should not be able to erase evidence of their own actions.

Audit access to audit logs themselves.

## 10. Time and Ordering

Synchronize clocks, record event occurrence and ingestion times, include service/Region/sequence where available, and tolerate delayed/out-of-order distributed events.

Do not claim one global order from timestamps alone.

## 11. Correlation and Identity

Carry request/trace/operation ID, actor, effective role, delegated service, tenant, session reference, and idempotency/business operation ID.

Distinguish human actor from service acting on behalf of user and from administrator impersonation.

## 12. Privacy and Retention

Define purpose, fields, access, residency, retention, legal hold, deletion, and subject-right obligations. Keep security value without collecting excessive content.

Different event classes may need different retention tiers.

## 13. Detection and Alerting

Examples:

- Impossible login/role-assumption pattern
- Repeated authorization denials
- New privileged grant or root use
- Secret/key access spike
- Large sensitive export
- Audit pipeline disabled or event volume drops

Tune alerts with baselines and response runbooks; an unowned alert is not a control.

## 14. AWS-Oriented Example

AWS CloudTrail records AWS API activity. Centralize organization trails into a dedicated security/log archive account and protected S3 storage; use CloudWatch/SIEM/detection services for analysis.

Application business actions still require application audit events; infrastructure logs cannot explain an order refund's domain outcome.

## 15. Availability and Backpressure

Use bounded local buffering/durable queues, batch/compress, retry with jitter, disk quotas, priority, and alerts. Decide behavior if audit pipeline is unavailable:

- Low-risk request may continue with durable buffering.
- High-risk regulated action may fail closed if event cannot be durably recorded.

Never let unbounded audit queues crash the service.

## 16. Verification and Testing

Periodically verify event completeness against source transactions, restore/query archived logs, retention/immutability, access controls, clock drift, schema compatibility, alert firing, redaction, injection safety, regional outage, and pipeline backpressure.

Tabletop incident reconstruction validates whether logs answer real questions.

## 17. Advantages

- Accountability and forensic reconstruction
- Detection and incident response
- Compliance evidence and access review
- Business dispute/reconciliation support

## 18. Limitations and New Problems

- Sensitive data concentration/privacy
- Storage/search cost and alert noise
- Delivery loss/duplication/order
- Tamper/deletion by privileged actors
- Application latency if tightly coupled

## 19. Common Mistakes

- Tokens/passwords/raw sensitive bodies logged
- Unstructured free text
- Request logged as successful outcome
- Logs only on local application disk
- Same admins can alter action and delete evidence
- No clock/correlation/delegated identity
- Log viewer XSS/injection
- Retain forever without purpose
- Pipeline failure unnoticed

## 20. Design Checklist

- Which events are security/business significant?
- Does schema capture actor, action, resource, decision, outcome, context, correlation?
- Are secrets/PII minimized/redacted?
- What delivery guarantees and failure policy?
- How are logs centralized, immutable, encrypted, and access-separated?
- How are clock/order/duplicates handled?
- What retention/residency/legal-hold policy?
- Which detections/runbooks consume events?
- Are completeness, restore, tamper, and pipeline outage tested?

## 21. Interview Summary

Audit logs are structured, append-oriented evidence of security and business actions. Capture actor, delegated identity, action, resource, tenant, authorization decision, committed outcome, time, source, and correlation IDs while excluding credentials and unnecessary sensitive content. Deliver centrally with defined durability/backpressure, separate access and immutable retention from production admins, handle distributed clocks/order, detect pipeline tampering/failure, and connect alerts to response runbooks. Infrastructure and application audit are both required.

## 22. Popular Interview Questions

### 1. Audit vs application debug log?

Expected answer points:

- Audit is durable structured evidence for accountable security/business actions.
- Debug is operational detail and may be sampled/changed/short-lived.

### 2. What fields should an audit event have?

Expected answer points:

- Unique/time, actor/delegation, action/resource/tenant, decision/outcome/reason.
- Request/trace/operation source and schema version.

### 3. What must never be logged?

Expected answer points:

- Passwords/OTP/tokens/private keys/secrets/payment data.
- Minimize/redact personal/raw content.

### 4. How make logs tamper resistant?

Expected answer points:

- Separate account/roles, append-only immutable storage, encryption, monitor deletion/config.
- Optional hash chaining with independent anchoring.

### 5. Attempt vs outcome?

Expected answer points:

- Request/authorization does not prove business commit.
- Correlate decision and final state transition.

### 6. How handle audit pipeline outage?

Expected answer points:

- Bounded durable buffering/retry/alerts; no unbounded resource use.
- Risk policy: regulated critical action may fail closed.

### 7. How handle distributed ordering?

Expected answer points:

- UTC synchronized clocks plus occurrence/ingest time, IDs/sequence/source.
- Tolerate delayed/out-of-order; no timestamp-only global order claim.

### 8. How prevent log injection?

Expected answer points:

- Structured serialization/schema/escaping/size limits.
- Encode in viewers to prevent stored XSS.

### 9. Why separate log account?

Expected answer points:

- Production compromise/admin cannot erase evidence easily.
- Independent retention/access/monitoring boundary.

### 10. How validate audit system?

Expected answer points:

- Completeness reconciliation, restore/query, immutability/access tests.
- Redaction/injection, alerts/runbooks, outage/backpressure, incident reconstruction.
