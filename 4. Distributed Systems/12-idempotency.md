# Idempotency

## 1. What Idempotency Means

An operation is idempotent when repeating the same logical operation has the same intended final effect as performing it once.

Mathematically:

```text
f(f(x)) = f(x)
```

In distributed systems, the practical definition is:

> If a client retries because the outcome is uncertain, the system does not apply the business effect more than once for that logical request.

Examples:

- Set a user's language to English.
- Mark order `123` as cancelled, if valid.
- Create one payment for checkout attempt `abc`.
- Process event `evt-77` only once for a consumer effect.

## 2. Why Idempotency Is Necessary

Network responses can be lost after the server commits.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Payment service
    participant D as Database

    C->>S: Charge 500, key=K1
    S->>D: Commit charge
    D-->>S: Success
    S--xC: Response lost
    Note over C: Outcome unknown
    C->>S: Retry charge 500, key=K1
```

Without idempotency, the retry can charge twice. The client cannot safely infer that a timeout means failure.

## 3. Naturally Idempotent Operations

### Set a Value

```text
SET status = "CANCELLED"
```

Repeated execution leads to the same state, assuming side effects are not repeated.

### Delete a Resource

After repeated delete attempts, the resource remains absent.

The first call might return `204` and later calls `404`, so responses can differ while the final state effect remains idempotent.

### Replace With PUT

Replacing the full resource at the same URI with identical content is normally idempotent.

But server-generated side effects, timestamps, version increments, or repeated events can make an implementation non-idempotent even when HTTP semantics suggest idempotency.

## 4. Naturally Non-Idempotent Operations

Examples:

```text
balance = balance - 500
counter = counter + 1
append item to list
send email
create a new resource with generated ID
```

Repeating changes the result again. These operations need a stable logical request identity or redesign.

## 5. Idempotency Key

An idempotency key uniquely identifies one logical operation.

```http
POST /payments
Idempotency-Key: checkout-9d4d6f...
Content-Type: application/json

{"orderId":"o-42","amount":500,"currency":"INR"}
```

The client retries with the **same key and same semantic request**.

The server stores the outcome and returns it for repeated attempts rather than executing the effect again.

## 6. Key Scope

Keys need a defined namespace:

```text
(tenant_id, endpoint/operation, idempotency_key)
```

Why scope matters:

- Two tenants may generate the same UUID.
- One key should not accidentally collide across unrelated endpoints.
- Security must prevent another user from discovering a result using a guessed key.

A database unique constraint should enforce the scope.

## 7. Key Generation

Good keys are:

- Generated before the first attempt
- Stable across retries
- Highly unique
- Opaque
- Bound to authenticated caller/operation

Options:

- Random UUID
- Checkout/session attempt ID
- Domain natural key such as `(account, billing_period)`
- Producer ID plus sequence number

Do not generate a new key for every retry; that turns each retry into a new operation.

## 8. Bind the Key to the Request

A client might accidentally reuse a key with different payload.

Store a canonical request fingerprint:

```text
hash(method + route + canonical_body + relevant_identity)
```

Behavior:

- Same key, same fingerprint: return/infer original outcome.
- Same key, different fingerprint: reject with conflict/validation error.

Do not silently return the old payment response for a different amount.

Canonicalization must be stable. Structured serialization, normalized fields, and explicit versioning are safer than hashing raw JSON text whose field order may vary.

## 9. Idempotency Record State Machine

A robust record tracks execution state:

```mermaid
stateDiagram-v2
    [*] --> PROCESSING: reserve key
    PROCESSING --> SUCCEEDED: commit effect and result
    PROCESSING --> FAILED_RETRYABLE: known retryable failure
    PROCESSING --> FAILED_FINAL: known final failure
    FAILED_RETRYABLE --> PROCESSING: controlled retry
    SUCCEEDED --> SUCCEEDED: replay stored result
    FAILED_FINAL --> FAILED_FINAL: replay final result
```

Possible fields:

```text
scope
idempotency_key
request_hash
status
resource_id
response_code
response_body/reference
created_at
updated_at
expires_at
owner/attempt metadata
```

## 10. Atomic Reservation

Two identical attempts can arrive concurrently. This is unsafe:

```text
if key not found:
    perform payment
    insert key
```

Both can miss the record and charge.

Reserve the key atomically with a unique constraint or conditional create:

```sql
CREATE TABLE idempotency_records (
    tenant_id       BIGINT NOT NULL,
    operation       VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(200) NOT NULL,
    request_hash    VARCHAR(128) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    resource_id     VARCHAR(200),
    response_code   INTEGER,
    created_at      TIMESTAMP NOT NULL,
    updated_at      TIMESTAMP NOT NULL,
    PRIMARY KEY (tenant_id, operation, idempotency_key)
);
```

Only one attempt becomes owner. Duplicates inspect the existing state.

## 11. Best Case: Effect and Idempotency Record in One Transaction

If the business state and idempotency table share one transactional database:

```text
BEGIN
  insert/reserve idempotency key
  create payment/order mutation
  mark idempotency SUCCEEDED with resource ID
COMMIT
```

This prevents:

- Effect committed but key absent
- Key marked successful but effect missing

The transaction should not remain open while calling a slow external service.

## 12. External Side Effects

You cannot normally atomically commit your database and an external payment/email API.

Use a state machine:

1. Atomically create operation record with idempotency key.
2. Call external provider using a stable provider-side idempotency key.
3. Record returned provider operation ID/result.
4. If timeout occurs, retry/query provider with same key.
5. Reconcile uncertain operations asynchronously.

If the provider lacks idempotency support, use a stable merchant reference and status lookup where possible. Absolute exactly-once external side effects may be impossible; design reconciliation.

## 13. Concurrent Duplicate Behavior

If duplicate request finds `PROCESSING`, choices include:

- Wait briefly for the original result
- Return `202 Accepted` with operation-status URL
- Return `409 Conflict`/retry-after contract
- Subscribe to completion notification

Do not run the business effect again merely because the first request is still processing.

For long operations, asynchronous operation resources are cleaner:

```http
POST /exports
Idempotency-Key: K

HTTP/1.1 202 Accepted
Location: /operations/op-73
```

## 14. Stuck `PROCESSING` Records

A worker can crash after reserving a key.

Recovery needs to distinguish:

- No external effect happened
- Effect committed locally
- External effect happened but result was not recorded
- Work is still active but slow

Techniques:

- Transactional atomicity for local effects
- Lease/heartbeat on operation ownership
- Provider status query by stable reference
- Reconciliation worker
- Manual review for irreconcilable high-risk cases

Do not simply expire and rerun a payment because `PROCESSING` is old.

## 15. Response Replay

For a succeeded key, return the original semantic result.

Options:

- Store exact response status/body/selected headers.
- Store resource ID and reconstruct current representation.
- Store a compact result reference.

Exact replay gives stable API behavior but consumes storage and may return old representation. Reconstructing saves storage but can differ as the resource changes.

Define the contract explicitly.

## 16. Failure Responses

Should failures be cached?

### Final Validation Failure

Example: invalid currency. Replaying the same final error is appropriate.

### Transient Failure Before Effect

Example: dependency unavailable before any side effect. A retry may be allowed using the same key.

### Unknown Outcome

Do not mark final failure. Keep an uncertain/processing state and reconcile.

### Server Bug

Caching every `500` forever can prevent recovery. Store enough state to know whether effect could have occurred and apply a documented retry policy.

## 17. Retention and Expiry

Idempotency records cannot always live forever. Retention must exceed the maximum retry/replay window.

If a key expires and the client retries later, the operation may execute again.

Choose TTL based on:

- Client retry behavior
- Queue redelivery/retention
- Offline client duration
- Payment dispute/reconciliation needs
- Business uniqueness period

Some natural keys, such as one invoice per account/month, should be preserved by a permanent unique constraint rather than temporary dedupe storage.

## 18. Idempotent Database Patterns

### Upsert by Stable Key

```sql
INSERT INTO user_preferences(user_id, theme)
VALUES (:user_id, :theme)
ON CONFLICT (user_id)
DO UPDATE SET theme = EXCLUDED.theme;
```

### Create With Natural Unique Key

```sql
INSERT INTO invoices(account_id, billing_period, ...)
VALUES (...)
ON CONFLICT (account_id, billing_period)
DO NOTHING;
```

### Conditional State Transition

```sql
UPDATE orders
SET status = 'CANCELLED'
WHERE id = :id AND status IN ('CREATED', 'CONFIRMED');
```

### Event Application by Version

```sql
UPDATE projections
SET value = :value, version = :version
WHERE id = :id AND version < :version;
```

Repeated or older updates do not regress state.

## 19. Idempotent Message Consumer

Use an inbox/deduplication table in the same transaction as the state change:

```text
BEGIN
  insert (consumer_name, event_id) if absent
  if already exists: COMMIT and acknowledge
  apply business state transition
COMMIT
acknowledge broker message
```

If the process crashes before broker acknowledgement, the message returns, but the inbox key prevents repeating the effect.

For external effects, pass the event ID as downstream idempotency key or record a durable outbox command.

## 20. Idempotency Versus Deduplication

- **Deduplication:** detects that the same identity was seen before and suppresses/reuses it within a scope/window.
- **Idempotency:** repeating the logical operation does not multiply the intended effect.

Deduplication is one implementation technique for idempotency.

An operation can be naturally idempotent without storing IDs. A dedupe cache can also fail after expiry, while a database invariant remains idempotent.

## 21. Idempotency Versus Exactly Once

"Exactly once" can refer to delivery, processing, state effect, or business outcome.

Networks can duplicate attempts and lose responses. A practical goal is:

```text
at-least-once attempts + durable identity + atomic/idempotent effect
= effectively-once business outcome within defined scope
```

Always state:

- Exactly once for what effect?
- Within which system boundary?
- For how long is identity remembered?
- What happens to external side effects?

## 22. Idempotency and HTTP Methods

Typical semantics:

- `GET`, `HEAD`: safe and idempotent, if implementation has no business side effect.
- `PUT`: idempotent replacement at known resource URI.
- `DELETE`: idempotent final resource absence.
- `POST`: not inherently idempotent; add key or client-selected resource ID.
- `PATCH`: may or may not be idempotent depending on operation (`set` versus `increment`).

Logging and metrics do not usually change resource semantics, but billing or sending notifications on every GET would violate safe expectations.

## 23. Security Considerations

- Scope keys to authenticated principal/tenant.
- Do not return another user's stored response.
- Limit key length and accepted characters.
- Rate-limit key creation to prevent storage abuse.
- Avoid storing sensitive full responses unnecessarily.
- Encrypt/protect records according to data classification.
- Reject payload mismatch.
- Do not let attackers infer resource existence through keys.

## 24. Example: Payment Creation

```mermaid
flowchart TD
    A["POST /payments with key K"] --> B{"Idempotency record?"}
    B -->|"SUCCEEDED, same hash"| C["Return original payment result"]
    B -->|"PROCESSING"| D["Return/wait for operation status"]
    B -->|"Same key, different hash"| E["Reject conflict"]
    B -->|"Absent"| F["Atomically reserve K"]
    F --> G["Create/call payment using stable reference"]
    G --> H["Persist outcome"]
    H --> C
```

Critical details:

- Amount/currency/order are bound to key.
- Provider call uses same stable reference.
- Timeout triggers lookup/retry, not a new charge identity.
- Reconciliation handles uncertain state.

## 25. Example: Order Creation

The checkout UI creates a checkout-attempt ID before submission.

- API key scope is `(customer, create-order, checkout-attempt)`.
- Transaction inserts idempotency record and order.
- Unique key prevents concurrent duplicates.
- Retry returns same order ID.
- Inventory/payment steps each receive their own stable operation identity.

One top-level idempotency key does not automatically deduplicate every downstream call unless it is propagated or mapped to deterministic child keys.

## 26. Observability

Track:

- New versus replayed keys
- Payload mismatch attempts
- Concurrent duplicate requests
- `PROCESSING` age
- Reconciliation backlog
- Idempotency-store latency/errors
- Keys expiring while operations remain retryable
- Duplicate business effects detected after the fact
- Storage growth and cleanup

Logs should contain key hash/reference, operation scope, result state, and correlation ID without exposing sensitive payloads.

## 27. Common Misconceptions

### "POST cannot be idempotent"

HTTP does not make POST inherently idempotent, but application semantics can with an idempotency key.

### "A UUID prevents duplicate execution"

Only if the server durably enforces uniqueness and binds it to the request.

### "Returning 409 for every duplicate is enough"

The client may need the original result. Replay or operation status is often better.

### "Idempotency means identical response bytes"

The central property is one logical effect; response behavior should be separately defined.

### "Keep the key only in cache"

Cache eviction/failure can permit duplicate high-value effects. Use durable storage for critical operations.

### "The broker's exactly-once mode makes the whole workflow exactly once"

External database and API effects still need atomic/idempotent design.

## 28. Design Checklist

- What is the logical operation identity?
- Who generates the key and when?
- What is its tenant/endpoint scope?
- Is the key bound to a canonical request hash?
- Is reservation atomic under concurrent duplicates?
- Can the effect and record commit atomically?
- How are external side effects reconciled?
- What does a duplicate see while original is processing?
- Which failures are cached and which may retry?
- How long is the key retained?
- Are downstream child operations also idempotent?
- What metrics detect stuck or duplicated work?

## 29. AWS Example Without Product Dependence

An API can persist an idempotency record using a conditional write in a managed database, then use an outbox for downstream work. A queue consumer writes its event ID to an inbox table in the same transaction as the business update. AWS supplies possible services; correctness comes from identity, atomicity, retention, and reconciliation.

## 30. Interview Summary

- Idempotency prevents repeated logical requests from multiplying business effects.
- It is essential because timeouts create unknown outcomes.
- Stable client-generated keys must be reused across retries.
- Scope keys and bind them to a canonical request fingerprint.
- Reserve keys atomically and store an execution/result state machine.
- Commit the effect and record together when possible.
- External effects require provider idempotency, status lookup, and reconciliation.
- Retention defines how long the guarantee lasts.
- Idempotency is broader than deduplication and does not magically create global exactly-once behavior.

## 31. Popular Interview Questions

### 1. What is idempotency?

Expected answer points:

- Repeating one logical operation yields one intended final effect.
- Important for retries after ambiguous timeout.
- Give payment/order example.

### 2. What is an idempotency key?

Expected answer points:

- Stable unique identity generated before first attempt.
- Same key reused for retries.
- Scoped to principal/operation and stored durably.

### 3. Why bind a key to request payload?

Expected answer points:

- Prevent accidental/malicious reuse for a different amount or operation.
- Store canonical request hash and reject mismatch.

### 4. How do you handle two simultaneous requests with the same key?

Expected answer points:

- Atomic unique reservation/conditional insert.
- One owner executes; other waits or gets operation status/original result.

### 5. Where should the key be stored?

Expected answer points:

- Durable transactional store for critical effects.
- Cache alone can evict/lose identity.
- Unique database constraint enforces concurrency.

### 6. What if a worker crashes after marking `PROCESSING`?

Expected answer points:

- Determine whether effect occurred using transaction/status lookup.
- Lease/reconciliation, not blind re-execution.
- External provider needs stable reference.

### 7. How long should an idempotency key be retained?

Expected answer points:

- Longer than maximum retry/redelivery/offline window.
- Permanent business uniqueness should use a durable natural constraint.

### 8. Idempotency versus deduplication?

Expected answer points:

- Dedup detects repeated IDs in a scope/window.
- Idempotency is the semantic one-effect property.
- Dedupe is one possible implementation.

### 9. Idempotency versus exactly once?

Expected answer points:

- Exactly once must name boundary/effect.
- At-least-once attempts plus idempotent atomic effect gives effective one outcome.
- External systems still require their own support/reconciliation.

### 10. Which HTTP methods are idempotent?

Expected answer points:

- GET/HEAD/PUT/DELETE by intended semantics.
- PATCH depends on operation; POST needs application idempotency.
- Implementation side effects can violate semantics.

### 11. How do you make a message consumer idempotent?

Expected answer points:

- Inbox/event-ID uniqueness in same transaction as state change.
- Acknowledge only after commit.
- Propagate identity to external effects/outbox.

### 12. How would you design idempotent payments?

Expected answer points:

- Key bound to order/amount/currency.
- Durable operation state and provider-side stable key/reference.
- Status query and reconciliation for timeout.

