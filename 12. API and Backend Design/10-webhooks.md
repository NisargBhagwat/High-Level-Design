# Webhooks

## 1. What a Webhook Is

A webhook is an outbound HTTP callback sent by a provider when an event occurs.

~~~text
Traditional polling:
consumer -> provider: "Anything changed?"

Webhook:
provider -> consumer endpoint: "Order was confirmed."
~~~

The consumer registers an HTTPS endpoint and event subscriptions. The provider delivers event envelopes to it.

## 2. The Problem Before Webhooks

Without push notification, consumers poll:

~~~http
GET /payments/pay_123
~~~

every few seconds.

Polling creates:

- Repeated requests when nothing changed
- Detection delay tied to polling interval
- Provider read load
- Consumer scheduling/state complexity
- Poor scale for many resources

Webhooks reduce empty polling and improve notification latency.

New problems:

- Consumer endpoint can be unavailable.
- Delivery can be duplicated, delayed, or out of order.
- Provider must call untrusted URLs safely.
- Payloads need authentication and versioning.
- Retry and redelivery need durable state.

## 3. High-Level Delivery Architecture

Do not deliver directly inside the business transaction:

~~~mermaid
flowchart LR
    B["Business transaction"] --> O[("Outbox / event record")]
    O --> Q["Delivery queue"]
    Q --> W["Webhook workers"]
    W --> E["Consumer endpoint"]
    W --> H[("Delivery history")]
    W --> D["Retry / DLQ"]
~~~

The business transaction records an event durably. Delivery workers handle network variability independently.

If a provider sends HTTP before commit, the consumer may receive an event for state that later rolls back. If it sends after commit without durable event recording, a crash can lose the webhook.

## 4. Delivery Semantics

Internet delivery is normally **at least once**:

- Provider may retry after timeout.
- Consumer may process the event but lose its response.
- Manual redelivery creates another attempt.
- Queue redelivery can repeat work.

Therefore:

- Every event needs a stable event/delivery identity.
- Consumer processing must be idempotent.
- Provider must retain delivery state for its promised window.

"Exactly once webhook" is not a realistic transport guarantee across independent systems.

## 5. Event Envelope

~~~json
{
  "id": "evt_01J...",
  "type": "order.confirmed",
  "schemaVersion": 2,
  "occurredAt": "2026-07-16T10:30:00Z",
  "subject": "order/ord_847",
  "sequence": 19,
  "data": {
    "orderId": "ord_847",
    "status": "CONFIRMED"
  }
}
~~~

Useful fields:

- Stable event ID
- Event type
- Schema/API version
- Event occurrence time
- Subject/resource ID
- Optional per-subject sequence/version
- Trace/correlation ID
- Payload data

Delivery-attempt ID may be different from event ID. Retries of the same event keep the event ID stable.

## 6. Thin vs Fat Events

### Thin event

~~~json
{
  "id": "evt_1",
  "type": "order.updated",
  "orderId": "ord_847"
}
~~~

Consumer fetches current resource.

**Pros:** small, fewer stale fields, simpler privacy/versioning.  
**Cons:** extra API call, provider load, resource may have changed/deleted, auth required.

### Fat event

Contains a useful snapshot.

**Pros:** fewer calls, self-contained historical context.  
**Cons:** larger, sensitive data, schema evolution, snapshot may differ from current state.

Choose based on consumer need, privacy, load, and whether the event represents history or merely a change notification.

## 7. Subscription Model

A subscription may contain:

~~~json
{
  "url": "https://consumer.example.com/webhooks/orders",
  "events": ["order.confirmed", "order.cancelled"],
  "apiVersion": "2026-07-16",
  "enabled": true
}
~~~

Also track:

- Owner/tenant/application
- Secret/key ID
- Created/verified time
- Event filters
- Delivery policy
- Failure status
- Allowed content type
- Version

Use explicit lifecycle: pending verification, active, paused/disabled, deleted.

## 8. Endpoint Verification

Before activation, verify the registrant controls the endpoint.

Options:

- Send a random challenge and require it echoed.
- Require a signed verification response.
- Ask consumer to confirm a token through authenticated API.

Verification does not replace per-delivery signatures. Endpoint ownership and message authenticity are different concerns.

## 9. SSRF and Endpoint Safety

A webhook provider accepts a URL and makes server-side network requests. Attackers may register:

~~~text
http://127.0.0.1/admin
http://169.254.169.254/...
http://internal-service/
~~~

This is an SSRF risk.

Protect delivery infrastructure:

- Require HTTPS and approved ports/schemes.
- Resolve DNS and reject private, loopback, link-local, metadata, and reserved ranges.
- Re-check resolved IP on redirects and delivery to address DNS rebinding.
- Limit or disable redirects.
- Use a restricted egress proxy/network.
- Set short connect/read deadlines and response-size limits.
- Do not send cloud credentials from delivery workers.
- Isolate workers from sensitive internal networks.

An allowlist may be appropriate for partner-only webhooks.

## 10. Signature Authentication

Common design:

~~~text
signature = HMAC-SHA256(secret, timestamp + "." + raw_body)
~~~

Headers:

~~~http
Webhook-Id: evt_01J...
Webhook-Timestamp: 1784197800
Webhook-Signature: v1=hex-or-base64-signature
~~~

Consumer:

1. Reads exact raw body bytes.
2. Checks timestamp within tolerance.
3. Computes HMAC with active secret.
4. Compares in constant time.
5. Rejects before business processing if invalid.

Parsing/re-serializing JSON before verification may change whitespace/order and break the signature.

## 11. Replay Protection

A valid signed payload can be captured and sent again.

Use:

- Signed timestamp with bounded tolerance
- Deduplication by stable event ID
- Optional nonce/delivery ID
- HTTPS
- Secret rotation

Timestamp alone does not prevent replay inside the tolerance window. Event deduplication is still required.

Clock synchronization matters; tolerate realistic skew without accepting very old payloads.

## 12. Secret Rotation

Safe rotation:

1. Create new secret/key ID.
2. Sign deliveries with new key.
3. Consumer verifies current and previous key during overlap.
4. Monitor successful verification.
5. Retire previous key after delivery/retry window.

Options:

- Send multiple signatures over the same payload.
- Include signature version/key ID.

Do not rotate so quickly that queued retries become unverifiable.

## 13. Provider Retry Policy

Retry transient failures:

- Network/connect timeout
- 408/429/5xx according to contract

Usually do not retry permanent consumer errors indefinitely:

- Invalid endpoint
- 401/403 caused by bad configuration
- Unsupported event/version

Use:

- Exponential backoff with jitter
- Maximum attempts or maximum delivery age
- Per-endpoint concurrency/rate
- Retry-After when trusted and bounded
- DLQ/failed state

Document exact policy. Providers differ; some automatically retry while others require manual/API redelivery.

## 14. Fast Acknowledgement on the Consumer

Consumer endpoint should:

~~~mermaid
flowchart LR
    H["Receive HTTPS"] --> V["Verify signature, size, event ID"]
    V --> P[("Persist/enqueue durably")]
    P --> A["Return 2xx quickly"]
    P --> W["Async business worker"]
~~~

Do not perform a 30-second business workflow before responding. A provider timeout can trigger duplicates while the first attempt continues.

Return 2xx only after durable acceptance if loss is unacceptable. Acknowledging before persistence can lose the event after a crash.

## 15. Consumer Deduplication

Use a unique event ID:

~~~sql
INSERT INTO consumed_webhook_events (provider, event_id, received_at)
VALUES (:provider, :event_id, now())
ON CONFLICT DO NOTHING;
~~~

Couple dedupe marker and business effect in one transaction when possible:

~~~text
begin
  reserve event ID
  apply state transition
  commit both
~~~

If an external side effect follows, use a local outbox or a stable downstream idempotency key.

## 16. Node.js Signature Verification

This simplified handler verifies raw bytes, timestamp, and HMAC before JSON parsing. Production code needs body-size limits, multiple signatures/key rotation, durable enqueue, and provider-specific header format.

~~~javascript
import crypto from "node:crypto";
import express from "express";

const app = express();
const secret = Buffer.from(process.env.WEBHOOK_SECRET, "utf8");

app.post(
  "/webhooks/orders",
  express.raw({ type: "application/json", limit: "1mb" }),
  async (request, response) => {
    const timestamp = request.get("Webhook-Timestamp");
    const supplied = request.get("Webhook-Signature");
    const eventId = request.get("Webhook-Id");

    if (!timestamp || !supplied || !eventId) {
      response.status(400).end();
      return;
    }

    const ageSeconds = Math.abs(Date.now() / 1000 - Number(timestamp));
    if (!Number.isFinite(ageSeconds) || ageSeconds > 300) {
      response.status(401).end();
      return;
    }

    const expected = crypto
      .createHmac("sha256", secret)
      .update(timestamp)
      .update(".")
      .update(request.body)
      .digest();
    const actual = Buffer.from(supplied, "hex");

    if (
      expected.length !== actual.length ||
      !crypto.timingSafeEqual(expected, actual)
    ) {
      response.status(401).end();
      return;
    }

    await durableInbox.insertIfAbsent({
      provider: "order-platform",
      eventId,
      rawBody: request.body,
    });

    response.status(204).end();
  }
);
~~~

The exact signature construction must match the provider specification. Never invent a verifier that is "almost" compatible.

## 17. Ordering

Webhooks may arrive out of order due to:

- Parallel delivery
- Different retry delays
- Regional paths
- Manual redelivery

Strategies:

- Treat each event as independent/idempotent.
- Include resource version/sequence and reject stale transitions.
- Fetch current resource state.
- Buffer/reorder within a bounded window.
- Partition delivery by subject for ordered streams.

Global ordering is expensive and rarely necessary. Define ordering per resource/subject where business requires it.

## 18. Missing Events and Reconciliation

Webhooks are notifications, not necessarily the only source of truth.

Consumer recovery:

- Periodically list changes since checkpoint.
- Fetch current resource by ID.
- Use provider delivery history/redelivery API.
- Reconcile local state with provider state.

Provider can offer:

- Event list API with cursor
- Delivery attempts/status
- Manual or API redelivery
- Test event
- Replay window

Reconciliation handles bugs, outages, expired retries, and accidental subscription disablement.

## 19. Versioning

Options:

- Subscription pins schema/API version.
- Event envelope carries `schemaVersion`.
- Breaking event type gets a new major name/version.
- Add optional fields compatibly.

Do not mutate historical event payload semantics after storage. Replayed event should keep identifiable original schema.

Consumer should ignore compatible unknown fields and handle unknown event types safely.

## 20. Backpressure and Noisy Endpoints

One slow consumer must not block all deliveries.

Use:

- Queue partition by endpoint/tenant
- Per-endpoint concurrency
- Circuit breaker
- Retry scheduling without blocking workers
- Maximum response body read
- Endpoint pause after repeated failure
- Fair global worker allocation

A hot endpoint can also create a queue hot partition. Monitor lag by endpoint and event type.

## 21. Delivery Status and Developer Experience

Expose:

- Event ID/type/time
- Attempt number/time
- Response status
- Bounded response snippet/error
- Next retry
- Endpoint status
- Redeliver action
- Secret rotation/test controls

Redact response bodies and headers to avoid storing consumer secrets or personal data.

Clear visibility reduces support and makes consumer recovery possible.

## 22. Privacy and Data Minimization

Webhook payload leaves the provider's boundary.

- Send only subscribed/necessary fields.
- Avoid credentials/secrets.
- Respect tenant and data residency.
- Encrypt in transit.
- Define retention for payload/delivery history.
- Let subscriptions filter event types.
- Audit endpoint/secret changes.
- Consider reference/thin events for sensitive data.

Do not place sensitive data in URLs because URLs are widely logged.

## 23. Observability

Provider metrics:

- Events created and delivery lag
- Success/failure/timeout by bounded status class
- Retry and DLQ count
- Queue oldest age
- Endpoint pause/disable count
- Signature/config errors
- Worker saturation

Consumer metrics:

- Verification failure
- Duplicate rate
- Inbox lag
- Processing success/failure
- Stale/out-of-order events
- Reconciliation differences

Use event/trace IDs in logs/traces, not high-cardinality metric labels.

## 24. Testing

- Signature positive/negative/raw-body tests
- Timestamp/replay tests
- Duplicate delivery
- Out-of-order and missing event
- Consumer timeout/429/5xx/4xx
- Retry schedule and maximum age
- Secret rotation overlap
- Endpoint redirects/DNS/private-address SSRF tests
- Large/corrupt payload
- Queue backlog and per-endpoint fairness
- Manual redelivery
- Schema compatibility and old-event replay

## 25. Real-World Payment Example

Payment provider emits `payment.succeeded`.

Consumer:

1. Verifies raw-body HMAC and timestamp.
2. Persists event ID/payload in durable inbox.
3. Returns 204.
4. Worker transaction deduplicates event and marks invoice paid if provider payment ID matches.
5. Outbox emits internal `invoice.paid`.
6. Resource version prevents a late `payment.pending` from reverting paid state.
7. Reconciliation job fetches unresolved payments.

New problems:

- Secret rotation
- Old schema replay
- Provider delivery-window expiry
- Consumer queue backlog
- State-machine conflicts

## 26. AWS Example

An AWS provider implementation could commit an outbox, publish to EventBridge/SNS/SQS, and use Lambda/ECS workers to call HTTPS endpoints. A DLQ stores exhausted attempts; DynamoDB/RDS stores subscriptions and delivery history. EventBridge API Destinations is another managed outbound integration example.

The service selection does not eliminate signatures, SSRF controls, consumer idempotency, ordering, or reconciliation.

## 27. Webhook Checklist

- Business transaction durably records the event.
- Event ID/type/schema/time/subject are stable.
- Delivery is documented as at least once.
- Endpoint registration is verified and SSRF-safe.
- HTTPS and raw-body HMAC with timestamp are used.
- Secret rotation supports queued retries.
- Retries use backoff/jitter, limits, and per-endpoint isolation.
- Consumer durably accepts before quick 2xx.
- Consumer deduplicates and enforces state versions.
- Ordering and missing-event recovery are explicit.
- Subscription/version/privacy lifecycle is governed.
- Delivery history, redelivery, DLQ, and reconciliation exist.

## 28. Popular Interview Questions

1. **What is a webhook?**  
   Expected answer points: provider-initiated HTTP callback for event; alternative/complement to polling.
2. **Why are webhook deliveries usually at least once?**  
   Expected answer points: timeout/lost response/manual retry/queue redelivery; provider cannot know processing outcome.
3. **How should a webhook consumer acknowledge delivery?**  
   Expected answer points: verify, durably persist/enqueue, return 2xx quickly, process asynchronously.
4. **How do you authenticate a webhook?**  
   Expected answer points: HTTPS, HMAC over timestamp plus exact raw body, constant-time compare, secret management.
5. **Why include a timestamp in the signature?**  
   Expected answer points: reject old captured payloads; bounded replay window; clock skew; event dedupe still required.
6. **How does the consumer handle duplicates?**  
   Expected answer points: stable event ID, unique inbox/transaction with business effect, downstream idempotency.
7. **How do you handle out-of-order events?**  
   Expected answer points: resource version/sequence, state machine, fetch current state, bounded reorder if required.
8. **What SSRF risk does a webhook provider have?**  
   Expected answer points: attacker-controlled URL targets internal/metadata; DNS/IP/redirect checks and isolated egress.
9. **Thin versus fat webhook events?**  
   Expected answer points: reference/current fetch versus snapshot/self-contained; load, privacy, stale/version trade-offs.
10. **What happens after all retries fail?**  
    Expected answer points: failed/DLQ state, endpoint pause, delivery history, manual/API redelivery, reconciliation.
11. **How do you rotate webhook secrets?**  
    Expected answer points: overlap current/previous or multiple signatures, key version, monitor, retire after retry window.
12. **Are webhooks a source of truth?**  
    Expected answer points: often notification; provider API/event history and periodic reconciliation recover missing deliveries.

