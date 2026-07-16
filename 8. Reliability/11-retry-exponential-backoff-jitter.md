# Retry With Exponential Backoff and Jitter

## 1. Definition

A retry repeats an operation after a failed or uncertain attempt. Exponential backoff increases the wait between attempts. Jitter randomizes that wait so many callers do not retry together.

Retries are safe only when they are selective, bounded, idempotent, deadline-aware, and load-aware.

## 2. Why Retries Exist

Distributed calls fail transiently because of:

- Packet loss or connection reset
- Instance restart
- Database leader election
- Brief network/routing change
- Temporary overload or rate limit
- Lock conflict/deadlock
- Short dependency outage

A well-placed retry can hide a brief fault from the user.

## 3. The Problem With Immediate Retry

If thousands of requests fail together and retry immediately:

- The unhealthy dependency receives more traffic.
- Clients remain synchronized.
- Recovery is delayed.
- Caller threads/connections stay busy.
- Latency and queues spread to upstream services.

Retries are additional load. They can turn a partial incident into a complete outage.

## 4. Failure Classification

### Usually transient

- Connection reset
- Temporary DNS/routing failure
- `408`, `429` with `Retry-After`
- `502`, `503`, and some `504` cases
- Leader election or serialization conflict

### Usually permanent until something changes

- Invalid input (`400`)
- Authentication/authorization (`401`, `403`)
- Unsupported operation/schema
- Business rejection such as insufficient funds
- Conflict requiring caller/user state change

Use dependency-specific error codes. Status code alone does not reveal whether a mutation already occurred.

## 5. Operation Classification

### Naturally safe/idempotent

- Read a resource
- Set full state with `PUT`
- Delete an already-identified resource when repeated delete has same result

### Safe with an idempotency key

- Create order
- Initiate payment
- Book reservation
- Publish a business command

### Unsafe without redesign

- Blindly increment balance
- Send email/SMS again
- Append another shipment
- Charge with a new request identity

HTTP method names are useful hints, not proof of business idempotency.

## 6. The Ambiguous Outcome

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order service
    participant D as Database
    C->>O: Create order, key K
    O->>D: Commit order K
    D-->>O: Committed
    O--xC: Response lost
    C->>O: Retry with same key K
    O-->>C: Return original result
```

A timeout means the caller does not know the outcome. It does not mean the operation rolled back.

## 7. Server-Side Idempotency

For a keyed mutation:

1. Client generates one stable key for the logical operation.
2. Server atomically claims/stores `(tenant, operation, key)`.
3. Server executes the business mutation once.
4. Server stores status/result.
5. Repeated calls return or continue the same operation.

The key and mutation should share a transaction where possible. A separate cache-only key can expire or be lost before the durable effect.

## 8. Exponential Backoff

Basic capped formula:

```text
maximum_delay(attempt) = min(cap, base * 2^attempt)
```

For `base=100 ms`, `cap=5 s`:

```text
100 ms, 200 ms, 400 ms, 800 ms, 1.6 s, 3.2 s, 5 s...
```

Backoff reduces repeated pressure and allows recovery. The cap prevents delays growing without bound.

## 9. Why Jitter Is Required

Deterministic backoff keeps callers synchronized:

```text
all fail at 0 s -> all retry at 1 s -> all retry at 3 s -> all retry at 7 s
```

Jitter spreads attempts over time and smooths load.

## 10. Full Jitter

```text
max_delay = min(cap, base * 2^attempt)
sleep = random(0, max_delay)
```

Full jitter is simple and generally effective at reducing synchronized bursts.

## 11. Equal Jitter

```text
max_delay = min(cap, base * 2^attempt)
sleep = max_delay / 2 + random(0, max_delay / 2)
```

It guarantees some delay but tends to retain more synchronization than full jitter.

## 12. Decorrelated Jitter

```text
sleep = min(cap, random(base, previous_sleep * 3))
```

It varies based on the previous delay and avoids a strictly doubling sequence. Pick one algorithm deliberately and test it; do not merely add a small constant random value.

## 13. Retry Limits

Use multiple bounds:

- Maximum attempts
- Maximum total elapsed time/deadline
- Maximum per-attempt timeout
- Retry load/budget
- Maximum backoff cap

Three attempts is not inherently correct. An interactive request may allow one retry; an asynchronous workflow may retry over hours with a queue.

## 14. Deadline-Aware Retry

Before another attempt:

```text
remaining deadline > backoff + attempt timeout + response reserve
```

If the user request has already expired, another synchronous attempt creates useless work.

## 15. Retry Amplification Across Layers

Suppose five layers each make up to three attempts:

```text
maximum deepest calls = 3^5 = 243
```

The exact count depends on control flow, but multiplication is the point.

Prefer one layer that has enough context to own retries. Lower layers should expose precise errors and honor the propagated deadline.

## 16. Retry Budget

A retry budget limits retries relative to useful traffic, for example:

```text
retry requests <= 10% of recent successful/original requests
```

When the budget is exhausted, fail fast or degrade. This prevents retries from dominating traffic during a large outage.

Local token buckets are commonly used so enforcement does not depend on a remote coordinator.

## 17. Honor Server Feedback

For `429` or `503`, honor a valid `Retry-After` or equivalent server hint, bounded by the caller deadline and client policy.

Still add jitter when many clients receive the same delay. Never trust unbounded retry instructions from an untrusted endpoint.

## 18. Immediate Retry

One immediate retry can help if a load balancer can select another healthy connection and the error proves no side effect occurred.

Repeated immediate retry is harmful. A reasonable pattern is:

- Zero or one fast retry for a narrow transport failure
- Then exponential backoff with jitter
- Stop at deadline/budget/attempt limit

## 19. Retrying Reads

Reads are usually safe but not free:

- Expensive queries increase load.
- A stale replica may return different data.
- Metered external calls may have cost.
- Repeated read can violate user deadline.

Use hedged requests only as a separate, carefully controlled tail-latency technique; they are concurrent duplicates, not ordinary retries.

## 20. Retrying Writes

For writes:

- Reuse the same idempotency key.
- Preserve expected version/precondition.
- Query operation status after ambiguous timeout.
- Do not retry validation/business rejection.
- Ensure downstream side effects also use stable identities.

An idempotent API that sends a non-idempotent provider call is not end-to-end safe.

## 21. Optimistic Concurrency Retry

A database serialization/deadlock failure may be retried by rerunning the complete transaction with fresh reads.

A version conflict caused by another user update should often return conflict rather than retry blindly. The caller may need to merge/reconfirm intent.

## 22. Async Retry

Long retries should leave the synchronous request path:

```mermaid
flowchart LR
    A["Service"] --> Q["Durable retry queue"]
    Q --> C["Worker"]
    C -->|"transient failure + delayed backoff"| Q
    C -->|"exhausted/permanent"| D["DLQ/quarantine"]
```

Async retry needs durable attempt metadata, idempotent consumers, observability, and a controlled DLQ redrive process.

## 23. Ordering

Retry can reorder operations:

```text
update version 10 fails and waits
update version 11 succeeds
version 10 retries later
```

Protect with per-entity sequence/version checks, FIFO partitioning where needed, and rejection of stale commands.

## 24. Circuit Breaker Interaction

The breaker should reject attempts while a dependency is known unhealthy. Retrying `CircuitOpen` immediately is a configuration error.

When half-open, permit only limited probes; do not release every waiting retry.

## 25. Backpressure and Load Shedding

When failure is overload, retry may worsen it. Coordinate with:

- Concurrency/bulkhead limits
- Rate limits and `Retry-After`
- Retry budget/token bucket
- Load shedding
- Graceful degradation

The goal is to maximize useful completions, not total attempts.

## 26. Node.js Full-Jitter Example

```js
const sleep = (ms, signal) => new Promise((resolve, reject) => {
  const timer = setTimeout(resolve, ms);
  signal?.addEventListener("abort", () => {
    clearTimeout(timer);
    reject(signal.reason ?? new Error("Aborted"));
  }, { once: true });
});

async function retry(operation, {
  maxAttempts = 3,
  baseMs = 100,
  capMs = 2_000,
  deadlineMs,
  signal,
  isRetryable
}) {
  let lastError;

  for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
    try {
      return await operation({ attempt, signal });
    } catch (error) {
      lastError = error;
      const finalAttempt = attempt === maxAttempts - 1;
      if (finalAttempt || !isRetryable(error)) throw error;

      const maxDelay = Math.min(capMs, baseMs * (2 ** attempt));
      const delay = Math.floor(Math.random() * maxDelay);
      if (Date.now() + delay >= deadlineMs) throw error;
      await sleep(delay, signal);
    }
  }

  throw lastError;
}
```

Production code should also enforce per-attempt timeout, parse `Retry-After`, expose metrics, and use a retry budget.

## 27. Payment Usage Example

```js
const idempotencyKey = request.headers["idempotency-key"];
const deadlineMs = Date.now() + 1_500;

const result = await retry(
  ({ signal }) => paymentClient.authorize({
    orderId: request.body.orderId,
    amount: request.body.amount,
    idempotencyKey,
    signal
  }),
  {
    maxAttempts: 2,
    baseMs: 100,
    capMs: 300,
    deadlineMs,
    signal: request.signal,
    isRetryable: (error) => ["ETIMEDOUT", "ECONNRESET", "THROTTLED"].includes(error.code)
  }
);
```

Both attempts carry the same business identity.

## 28. AWS-Oriented Examples

- AWS SDKs include retry behavior; applications should understand/tune it so retries are not duplicated at many layers.
- SQS visibility/redelivery supports at-least-once processing, so consumers must be idempotent.
- API Gateway or services may return `429`; clients should honor bounded retry guidance.

Managed retry does not make a non-idempotent business operation safe.

## 29. Observability

Monitor:

- Original attempts vs retry attempts
- Retry success rate by attempt number
- Error classification/reason
- Backoff delay and deadline exhaustion
- Retry budget/token availability
- Dependency traffic amplification
- Idempotency duplicate hits
- Circuit-open rejections
- User latency and final outcomes

## 30. Testing

Test:

- Connection failures before and after request send
- Commit followed by response loss
- `429`/`Retry-After`
- Sustained dependency outage
- Thousands of synchronized clients
- Deadline expiration during sleep/attempt
- Nested client-library retries
- Duplicate and out-of-order delivery
- Recovery without a retry surge

## 31. Advantages

- Masks brief transient failures
- Improves availability without user action
- Backoff gives dependencies recovery time
- Jitter spreads retry load
- Bounded policy makes behavior predictable

## 32. Limitations and New Problems

- Additional traffic and latency
- Duplicate/ambiguous side effects
- Reordering
- Retry storms and multi-layer amplification
- Can delay surfacing permanent errors
- Requires idempotency state and careful tuning

## 33. Common Mistakes

- Retry every error
- Immediate retry loop
- No jitter or only tiny fixed randomness
- Retry at every service layer
- No total deadline or retry budget
- New idempotency key per attempt
- Ignoring SDK/database built-in retries
- Retrying overload without reducing offered load
- Infinite message retry without quarantine

## 34. Design Checklist

- Which failures are transient?
- Is the operation end-to-end idempotent?
- What outcome is possible after timeout?
- Which single layer owns retry?
- What are attempt, elapsed, and backoff caps?
- Which jitter algorithm is used?
- Is `Retry-After` honored safely?
- Is there a retry budget/concurrency bound?
- How are ordering and duplicates handled?
- What happens after exhaustion?
- Are retry amplification and recovery tested?

## 35. Interview Summary

Retry only transient failures for operations that are safe or protected by a stable idempotency key. Use capped exponential backoff with real jitter, per-attempt timeout, a total deadline, attempt limit, and retry budget. Put retry ownership at one appropriate layer and coordinate with circuit breakers, bulkheads, rate limits, and load shedding. A timeout creates an unknown outcome, so never generate a new operation identity blindly.

## 36. Popular Interview Questions

### 1. Why use exponential backoff?

Expected answer points:

- Increasing delays reduce pressure during sustained failure.
- Cap the delay and overall elapsed time.

### 2. What is jitter and why is it needed?

Expected answer points:

- Randomizes retry timing to avoid synchronized client bursts.
- Full/equal/decorrelated are common variants.

### 3. Which errors should be retried?

Expected answer points:

- Explicit transient transport/overload/failover errors.
- Do not retry validation, authorization, or normal business rejection.

### 4. Is a timed-out write safe to retry?

Expected answer points:

- Only with stable idempotency/status reconciliation.
- Timeout does not prove rollback.

### 5. What is retry amplification?

Expected answer points:

- Retries at multiple layers multiply deepest dependency calls.
- Put retry ownership at one suitable layer and use budgets.

### 6. What is a retry budget?

Expected answer points:

- Caps retry traffic relative to useful/original traffic.
- Prevents retries dominating during broad outage.

### 7. How do retries interact with deadlines?

Expected answer points:

- Backoff and all attempts must fit the remaining end-to-end budget.
- Do not start an attempt that cannot complete usefully.

### 8. How do retries affect ordering?

Expected answer points:

- Older attempt may complete after newer command.
- Use version/sequence checks or ordered partitioning.

### 9. What should happen after retries are exhausted?

Expected answer points:

- Explicit error/fallback for sync work; DLQ/quarantine/workflow state for async.
- Alert and reconcile correctness-critical uncertain operations.

### 10. How would you test a retry policy?

Expected answer points:

- Response loss after commit, sustained outage, overload, `Retry-After`.
- Synchronized clients, deadline, nested retries, duplicates, and recovery surge.
