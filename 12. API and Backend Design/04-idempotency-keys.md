# Idempotency Keys

## 1. What an Idempotency Key Is

An idempotency key is a client-generated identifier for one logical mutation. The client reuses the same key when retrying an attempt whose outcome is unknown.

~~~http
POST /payments
Idempotency-Key: 7b45f672-9f5d-4b03-9f75-cc94cbb32278
Content-Type: application/json

{
  "orderId": "ord_847",
  "amount": 2500,
  "currency": "INR"
}
~~~

The server uses the key to ensure the logical payment effect is not applied twice.

## 2. The Problem: Unknown Outcomes

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as Payment API
    participant D as Database
    C->>A: POST payment, key K
    A->>D: Commit payment
    D-->>A: Committed
    A--xC: Response lost
    Note over C: Timeout does not reveal outcome
    C->>A: Retry same request, key K
~~~

If the client uses a new key or no key, the retry can create another payment.

A timeout means "the client did not receive a response," not "the server did nothing."

## 3. HTTP Idempotency vs Idempotency Keys

HTTP defines methods such as PUT, DELETE, and safe methods as idempotent in their intended effect.

However:

- POST is often used for non-idempotent creation.
- A nominally idempotent method can emit repeated side effects if implemented badly.
- A PUT may still duplicate notifications or billing events.
- Two requests with the same payload may represent two intended purchases.

An idempotency key identifies one logical operation, independent of payload equality alone.

## 4. Client Responsibilities

The client must:

1. Generate the key before the first attempt.
2. Use a high-entropy unique value or stable domain operation ID.
3. Reuse the exact key for retries of the same logical operation.
4. Use a new key for a genuinely new operation.
5. Keep the request semantically identical.
6. Stop retrying according to deadline/backoff policy.

Generating a new UUID for each retry disables deduplication.

## 5. Key Scope

Define the uniqueness namespace:

~~~text
(tenant_or_principal, operation, idempotency_key)
~~~

Why:

- Different tenants may generate the same random value.
- One key used for `/payments` should not collide with `/refunds`.
- A user must not retrieve another user's stored response by guessing a key.

Enforce scope with a database unique constraint, not only an application check.

## 6. Bind the Key to the Request

Accidental reuse:

~~~text
K + amount 2500
K + amount 9000
~~~

Store a canonical request fingerprint:

~~~text
hash(operation + canonical semantic fields + principal)
~~~

Behavior:

- Same key and fingerprint: replay or report original outcome.
- Same key and different fingerprint: return a conflict/validation error.

Do not hash irrelevant transport details such as header order. Do include fields that change the business effect.

## 7. Idempotency Record

Possible schema:

~~~sql
CREATE TABLE idempotency_records (
  tenant_id       TEXT NOT NULL,
  operation       TEXT NOT NULL,
  key             TEXT NOT NULL,
  request_hash    TEXT NOT NULL,
  status          TEXT NOT NULL,
  resource_id     TEXT,
  response_code   INTEGER,
  response_body   JSONB,
  created_at      TIMESTAMP NOT NULL,
  updated_at      TIMESTAMP NOT NULL,
  expires_at      TIMESTAMP NOT NULL,
  PRIMARY KEY (tenant_id, operation, key)
);
~~~

Statuses might be:

~~~text
PROCESSING -> SUCCEEDED
PROCESSING -> FAILED_FINAL
PROCESSING -> FAILED_RETRYABLE or expired/recovered
~~~

The exact state machine must define crash recovery.

## 8. Concurrent Duplicate Requests

Two retries can arrive together.

Unsafe:

~~~text
SELECT key -> not found
request A executes
request B executes
both INSERT later
~~~

Safe reservation:

~~~sql
INSERT INTO idempotency_records (...)
VALUES (...)
ON CONFLICT DO NOTHING;
~~~

Only the request that successfully reserves the unique key becomes the owner. Others read the existing record.

Possible duplicate behavior:

- If succeeded: return stored result.
- If processing: return 409/202 with retry guidance, or wait briefly.
- If final failure: replay the stable failure.
- If stale processing: apply a documented recovery/lease policy.

## 9. Atomic Effect and Record

The strongest design writes the business effect and idempotency outcome in one database transaction:

~~~mermaid
flowchart LR
    R["Reserve key"] --> T["Database transaction"]
    T --> B["Create payment/order"]
    B --> O["Mark idempotency SUCCEEDED"]
    O --> C["Commit both"]
~~~

If the idempotency record commits but the payment does not, the server may falsely replay success. If payment commits but the record does not, a retry may execute again.

One transaction eliminates this gap when both live in the same transactional store.

## 10. External Side Effects

An external payment provider cannot join the local database transaction.

Options:

### Provider idempotency

Pass a stable provider idempotency key.

### Durable workflow

Persist local operation state, call provider, record provider operation ID, and reconcile uncertain results.

### Outbox

Commit business intent plus an outbox event; an idempotent worker performs the external effect.

### Natural business uniqueness

Enforce one charge per `(order_id, payment_attempt_id)` where the domain permits it.

Exactly-once network delivery is not assumed. Correctness comes from stable identity, durable state, idempotent effects, and reconciliation.

## 11. What Response to Store

Options:

- Full response status, headers, and body
- Resource ID plus deterministic reconstruction
- Minimal outcome/reference

Full response gives faithful replay but costs storage and may retain sensitive data.

Store only safe, bounded fields. Do not store volatile headers, secrets, or huge bodies. Re-authorize every retry before returning a stored outcome.

## 12. Status Codes

Possible contract:

| Situation | Example response |
|---|---|
| First execution succeeds | 201/200 and resource |
| Same key and request succeeded earlier | Replay original success |
| Same key with different request | 409 Conflict or 422 |
| Same key still processing | 409, 202, or bounded wait |
| Key expired | Treat as new only if contract permits; otherwise explicit error |
| Invalid/missing required key | 400/422 |

There is no universal status mapping. Consistency and documented retry behavior matter.

## 13. Failure Classification

Do not cache every transient 500 forever.

### Final deterministic failure

Examples: invalid state, insufficient funds, duplicate domain constraint.

Can be replayed if the same logical request should remain final.

### Retryable infrastructure failure before effect

The key may allow controlled re-execution.

### Unknown outcome

Requires reconciliation before retrying the effect.

### Client error

Often detected before reserving the key, but repeated identical invalid input should remain predictably invalid.

Define this state machine explicitly.

## 14. TTL and Retention

Idempotency records cannot grow forever.

TTL must exceed:

- Maximum client retry window
- Queue/redelivery delay
- Offline mobile retry duration
- Provider retry/reconciliation duration
- Business dispute window where duplicate effect remains dangerous

If a key is forgotten too early, a late retry can execute again.

For permanent domain uniqueness, use a durable business constraint instead of relying only on temporary idempotency records.

## 15. Cleanup

Cleanup options:

- Database TTL feature
- Partition by creation date and drop old partitions
- Background deletion in bounded batches
- Archive minimal audit records

Cleanup must not:

- Lock the hot table for long periods.
- Delete active PROCESSING records.
- Race with retry/reconciliation.
- Remove records before contractual expiry.

Monitor record count, storage, expiry lag, conflict rate, and stuck processing states.

## 16. Multi-Region Design

If two Regions accept the same key concurrently, local uniqueness in each Region is insufficient.

Options:

- Route a principal/key consistently to one home Region.
- Use a globally consistent conditional-write store.
- Allow region-local attempts but enforce global business uniqueness later.
- Use active-passive writes.

Trade-offs involve latency, availability during partition, global consistency, and duplicate risk. The idempotency guarantee must state its geographic scope.

## 17. Security

- Scope key to authenticated identity and operation.
- Re-run authorization on every request/replay.
- Use high-entropy keys to prevent guessing.
- Limit key and payload size.
- Do not log full sensitive responses.
- Rate-limit key probing and conflicts.
- Store request hashes and response data with appropriate encryption/access controls.
- Avoid revealing whether another tenant used a key.

An idempotency key is not authentication.

## 18. Node.js Service Pseudocode

This illustrates flow; the repository and business mutation must share a transaction where possible.

~~~javascript
async function createPayment(request, principal) {
  const key = requireHeader(request, "Idempotency-Key");
  const hash = fingerprintPayment(request.body, principal.tenantId);

  return database.transaction(async (tx) => {
    const reserved = await tx.idempotency.insertIfAbsent({
      tenantId: principal.tenantId,
      operation: "create-payment",
      key,
      requestHash: hash,
      status: "PROCESSING",
    });

    const record = reserved
      ? reserved
      : await tx.idempotency.getForUpdate(
          principal.tenantId,
          "create-payment",
          key
        );

    if (record.requestHash !== hash) {
      throw new ConflictError("IDEMPOTENCY_KEY_REUSED");
    }

    if (record.status === "SUCCEEDED") {
      return record.storedResponse;
    }

    if (!reserved) {
      throw new ConflictError("REQUEST_STILL_PROCESSING");
    }

    const payment = await tx.payments.create(request.body);
    const response = { status: 201, body: payment };

    await tx.idempotency.markSucceeded(record, {
      resourceId: payment.id,
      storedResponse: response,
    });

    return response;
  });
}
~~~

Do not hold a local database transaction open during a slow external provider call. Use provider idempotency plus a durable workflow/reconciliation design.

## 19. Real-World Payment Flow

1. Checkout service generates `paymentAttemptId`.
2. Client/server sends it as the payment idempotency key.
3. Payment service reserves `(merchant, create-payment, key)`.
4. Request hash binds order, amount, currency, and payer.
5. Payment intent is stored durably.
6. Provider receives the same stable key.
7. Unknown provider timeout moves operation to reconciliation, not blind re-charge.
8. Success stores provider transaction ID and local outcome.
9. Duplicate calls replay the same logical result.
10. A reconciliation job resolves uncertain attempts.

New problems:

- Stuck processing leases
- Retention and cleanup
- Provider/local state disagreement
- Multi-Region key ownership
- Sensitive stored responses

## 20. AWS Example

DynamoDB conditional writes can reserve a scoped key atomically, and TTL can clean expired records. A transaction can couple the idempotency item with application records when they share supported transactional boundaries.

For asynchronous processing, SQS delivery is at-least-once, so consumers still need message/business idempotency. Managed services do not remove the need for request fingerprints and reconciliation.

## 21. Idempotency Checklist

- Client generates key before first attempt and reuses it.
- Key scope includes authenticated principal/tenant and operation.
- Unique constraint/conditional write reserves the key.
- Request fingerprint detects conflicting reuse.
- Concurrent duplicate behavior is defined.
- Business effect and outcome record are atomic where possible.
- External effects use stable provider identity and reconciliation.
- Final, retryable, and unknown failures are distinct.
- Response storage is bounded and safe.
- TTL exceeds all retry/redelivery windows.
- Multi-Region guarantee is explicit.
- Metrics cover replay, conflict, stuck, expiry, and reconciliation.

## 22. Popular Interview Questions

1. **Why are idempotency keys needed?**  
   Expected answer points: response can be lost after commit; timeout is unknown; safe retry without duplicate business effect.
2. **Who generates the idempotency key?**  
   Expected answer points: caller before first attempt; stable across retries; new key for new logical operation.
3. **Why not deduplicate only by request payload?**  
   Expected answer points: two identical purchases may be intentional; canonicalization; key identifies operation and hash detects misuse.
4. **How do you handle two concurrent requests with the same key?**  
   Expected answer points: unique conditional reservation; one owner; replay/wait/conflict for duplicate.
5. **Why bind the key to a request hash?**  
   Expected answer points: reject same key with changed amount/resource/identity; avoid replaying wrong outcome.
6. **How do you avoid the payment-record crash gap?**  
   Expected answer points: one transaction if local; provider idempotency, durable state/outbox, reconciliation if external.
7. **What do you store for a key?**  
   Expected answer points: scope, hash, state, resource/outcome, bounded response/reference, timestamps/expiry.
8. **How do you choose idempotency TTL?**  
   Expected answer points: longer than retries, queues, offline clients, provider reconciliation; durable business constraint if permanent.
9. **Should a transient 500 be replayed forever?**  
   Expected answer points: no; classify final/retryable/unknown; state machine and controlled recovery.
10. **How does idempotency work across Regions?**  
    Expected answer points: home routing, globally consistent conditional store, active-passive, domain uniqueness; state guarantee.
11. **Is an idempotency key authentication?**  
    Expected answer points: no; still authenticate/authorize, scope key, prevent probing and cross-tenant replay.
12. **Does idempotency provide exactly-once delivery?**  
    Expected answer points: no; retries/redelivery still occur; it provides one logical effect through deduplication/state/reconciliation.

