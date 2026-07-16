# Retry Safety

## 1. What Retry Safety Means

Retry safety is the property that a failed, timed-out, throttled, or interrupted operation can be attempted again without creating unacceptable duplicate effects, violating ordering, overwhelming dependencies, or exceeding the caller's deadline.

A retry policy is not just "try three times." It must answer:

- Is this failure transient?
- Did the previous attempt possibly succeed?
- Is the operation idempotent?
- How long should the caller wait?
- How are retries spread out?
- What total retry load can the system afford?
- What happens after attempts are exhausted?

## 2. Why Retries Exist

Distributed requests fail transiently because of:

- Packet loss
- Connection reset
- Instance restart
- Leader election
- Temporary overload
- Rate limiting
- Short dependency outage
- DNS/routing transition

A retry can convert a brief fault into a successful request without user intervention.

## 3. Why Retries Are Dangerous

### Duplicate Side Effect

The first request committed but its response was lost.

### Retry Storm

Thousands of clients retry an unhealthy service simultaneously.

### Latency Amplification

Each layer retries, so one user request causes many downstream attempts.

### Reordering

An older attempt completes after a newer command.

### Overload Persistence

Retries add load to a service already failing from load.

### Deadline Violation

Retry finishes after caller no longer needs the result.

Retries improve availability only when they are selective, bounded, idempotent, and load-aware.

## 4. The Ambiguous Timeout

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Order service
    participant D as Database

    C->>S: Create order, key=K
    S->>D: Commit order
    D-->>S: Success
    S--xC: Response lost
    Note over C: Timeout does not mean failure
```

The caller knows only that no response arrived before its deadline. The operation may be:

- Not received
- Running
- Committed
- Failed before effect
- Failed after partial external effect

Retry with the same operation identity or query status. Never interpret timeout as guaranteed rollback.

## 5. Classify Operations Before Retrying

### Safe Read

`GET` normally has no business side effect and is retryable.

Exceptions: expensive reports, metered calls, or hidden mutations still need rate/load awareness.

### Naturally Idempotent Write

`PUT /users/42/preferences` setting a full state can be retried if same version/conditions are preserved.

### Keyed Idempotent Write

`POST /payments` is retryable only with a stable idempotency key and server-side enforcement.

### Non-Idempotent Write

`increment balance` or `send email` without identity/status lookup is unsafe to retry after ambiguous failure.

### Transactional Conditional Write

Compare-and-set can be retried after rereading/re-evaluating, but a stale expected version should return conflict rather than loop indefinitely.

## 6. Classify Failures

### Retryable/Transient

- Connection reset before response
- `408 Request Timeout`
- `429 Too Many Requests`, honoring `Retry-After`
- `502`, `503`, and sometimes `504`
- Leader election/unavailable quorum when recovery is expected
- Explicit broker redelivery

### Usually Non-Retryable Without Change

- Authentication/authorization failure (`401`, `403`)
- Invalid request (`400`, validation error)
- Resource conflict requiring user/state change (`409`)
- Not found when absence is final (`404`)
- Payload too large
- Business rejection such as insufficient funds

Status code alone is not enough. Define API-specific error codes and whether the operation could have taken effect.

## 7. Immediate Retry

An immediate retry may help when:

- Connection was routed to one failed instance and load balancer can choose another.
- A single packet/connection failed.
- Request has not reached the server, if transport can prove it.

Repeated immediate retries are harmful during sustained outage. Usually allow at most a small immediate retry, then back off.

## 8. Exponential Backoff

A common schedule:

```text
delay_n = min(cap, base * 2^n)
```

Example with `base=100 ms`, `cap=5 s`:

```text
100 ms, 200 ms, 400 ms, 800 ms, 1.6 s, 3.2 s, 5 s, 5 s...
```

Benefits:

- Reduces pressure during sustained failure.
- Gives dependencies time to recover.

Problem:

All clients following the same schedule remain synchronized.

## 9. Jitter

Jitter randomizes retry delay to spread requests.

### Full Jitter

```text
sleep = random(0, min(cap, base * 2^attempt))
```

### Equal Jitter

```text
max = min(cap, base * 2^attempt)
sleep = max/2 + random(0, max/2)
```

### Decorrelated Jitter

```text
sleep = min(cap, random(base, previous_sleep * 3))
```

Full or decorrelated jitter commonly spreads recovery load better than identical deterministic schedules.

## 10. Retry Deadline and Attempt Limit

Use both:

- Maximum number of attempts
- Total elapsed deadline/budget

Why both:

- Three slow attempts may exceed the user deadline.
- Many fast attempts can overload dependency.

Before an attempt:

```text
remaining_budget > connect_timeout + request_timeout + response_margin
```

Stop when the next useful attempt cannot complete within the caller's budget.

## 11. Timeout Hierarchy

In a call chain:

```text
Client -> API -> Service A -> Service B -> Database
```

Downstream timeouts should generally be shorter than remaining upstream deadlines, leaving time to return a response.

Propagate a deadline or remaining budget instead of giving every hop a fresh 30 seconds.

Bad design:

- Five layers each retry three times.
- One request creates up to `3^5 = 243` attempts in the worst arrangement.

Prefer one layer owning retries for a dependency call, with downstream libraries configured consistently.

## 12. Retry Amplification

Suppose:

- API retries Service A three times.
- Service A retries Service B three times.
- Service B retries database three times.

One API call can trigger up to 27 database attempts.

Mitigations:

- Retry at one appropriate boundary.
- Share attempt count/deadline metadata.
- Use retry budgets.
- Fail fast behind circuit breaker when dependency is broadly unhealthy.
- Rate-limit recovery traffic.

## 13. Retry Budget

A retry budget caps retries as a fraction of normal traffic or absolute rate.

Example:

```text
normal requests: 10,000/min
allowed retries: at most 1,000/min
```

Benefits:

- Prevents retries from dominating capacity.
- Preserves resources for fresh requests.
- Makes failure behavior predictable.

Budgets can be scoped per client, endpoint, dependency, region, or priority.

## 14. Server Hints

Honor explicit server feedback:

- `Retry-After`
- Rate-limit reset headers
- Retryable error code
- Leader redirect/location
- Operation-status URL
- Queue visibility timeout

Clients should cap and jitter even server-provided delays where protocol allows, while not retrying earlier than requested for rate limits.

## 15. Idempotency Key on Retries

For a logical write:

```text
attempt 1 key=K
attempt 2 key=K
attempt 3 key=K
```

Not:

```text
attempt 1 key=K1
attempt 2 key=K2
```

Server atomically reserves the key, binds it to request fingerprint, and replays/statuses the original operation.

The key must survive process restart and cross-region routing for the promised retry window.

## 16. Retry With Optimistic Concurrency

If an update fails because version changed:

1. Read new state.
2. Re-evaluate business intent.
3. Merge or ask user if needed.
4. Retry with new expected version.

Do not blindly resend stale absolute state because it can overwrite another user's update.

Automatic retries are safe only if merge/business rules are deterministic and bounded.

## 17. Retry and Ordering

Two requests:

```text
R1: set status=PROCESSING
R2: set status=SHIPPED
```

If delayed retry of `R1` arrives after `R2`, state can regress.

Protect with:

- Per-entity sequence/version
- Valid state-machine transitions
- Ordered queue partition
- Compare-and-set expected version
- Ignore stale command IDs

Idempotency of each request alone does not guarantee correct order among different requests.

## 18. Retrying Database Transactions

Transactions can abort because of:

- Deadlock victim selection
- Serialization failure
- Lock timeout
- Connection failover

Retry requirements:

- Entire transaction function must rerun from a clean state.
- All reads and decisions must be repeated.
- No external side effect inside retried transaction body.
- Attempts are bounded and jittered.
- Business request remains idempotent.

Do not retry only the last SQL statement from a failed transaction unless the database contract explicitly permits it.

## 19. Retrying Queue Messages

Typical flow:

1. Message becomes invisible while consumer processes it.
2. On success, consumer acknowledges/deletes it.
3. On failure or visibility timeout, message returns.

Design:

- Idempotent consumer/inbox
- Visibility timeout longer than expected processing or extend it safely
- Bounded immediate retries
- Delayed queues/backoff for transient dependency failure
- Maximum receive count
- Dead-letter queue for poison messages
- Replay tooling and alerting

DLQ messages are not automatically fixed; they need classification, correction, and controlled redrive.

## 20. Poison Messages

A message that deterministically fails can consume resources forever.

Examples:

- Invalid schema
- Missing required reference
- Unsupported event version
- Code bug for one payload

After bounded attempts:

- Move to DLQ/quarantine.
- Record error and original metadata.
- Alert the owning team.
- Fix data/code/configuration.
- Redrive idempotently.

Do not retry permanent failures indefinitely.

## 21. Circuit Breaker Versus Retry

- **Retry:** tries to overcome an individual transient failure.
- **Circuit breaker:** stops sending attempts when failures indicate dependency-wide trouble.

States:

```text
CLOSED -> failures exceed threshold -> OPEN
OPEN -> wait -> HALF_OPEN
HALF_OPEN -> limited probes -> CLOSED or OPEN
```

Retries without a breaker can amplify an outage. A breaker without retry may fail on every isolated transient error. They are complementary.

## 22. Hedged Requests

For high-tail-latency idempotent reads, send a duplicate request after a delay to another replica and use the first valid response.

Benefits:

- Reduces p99 latency from one straggler.

Costs:

- Increases load.
- Can worsen overload.
- Responses may have different freshness.
- Unsafe for non-idempotent writes without strong dedupe.

Use only for selected read paths with a hedge budget and cancellation where possible.

## 23. Load Shedding and Priority

During overload, retrying every rejected request prevents recovery.

Servers should:

- Reject early before consuming expensive resources.
- Return retryable/throttle signal with backoff guidance.
- Prioritize critical traffic.
- Bound queues.
- Shed optional work.

Clients should:

- Respect rate limits.
- Add jitter.
- Drop stale work whose deadline expired.
- Limit concurrency.

## 24. Example: Payment API

```mermaid
flowchart TD
    A["Create payment with key K"] --> B{"Response?"}
    B -->|"Success"| C["Return payment"]
    B -->|"Validation/business rejection"| D["Do not retry unchanged"]
    B -->|"Timeout/503"| E["Check remaining deadline"]
    E --> F["Backoff with jitter"]
    F --> G["Retry same key K or query status"]
    G --> B
```

Requirements:

- Stable key and payload binding
- Provider-side reference/idempotency
- Operation status lookup
- Bounded attempts/deadline
- Reconciliation of unknown outcomes
- No new payment identity on retry

## 25. Example: Read From Replicated Service

For an idempotent product read:

- Per-attempt timeout is based on observed latency.
- One retry may go to a different healthy replica.
- Total deadline is bounded.
- Retry respects freshness requirement.
- Hedging may be used only after a percentile delay.
- Retry budget prevents doubling load during outage.

If the read must be linearizable, retrying against a stale follower is not a valid success.

## 26. Example: File Upload

Large upload retrying from byte zero wastes bandwidth.

Use:

- Upload session ID
- Chunk IDs/checksums
- Resume from acknowledged parts
- Idempotent part number replacement
- Finalize operation with idempotency key
- Checksum verification

Retry design should match operation granularity, not only HTTP request granularity.

## 27. Node.js Retry Example

Conceptual implementation for an idempotent request:

```js
import crypto from "node:crypto";

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function retryRequest(operation, {
  deadlineMs = 5_000,
  maxAttempts = 4,
  baseDelayMs = 100,
  maxDelayMs = 1_500,
  isRetryable,
} = {}) {
  const startedAt = performance.now();

  for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
    const elapsed = performance.now() - startedAt;
    const remainingMs = deadlineMs - elapsed;

    if (remainingMs <= 0) {
      throw new Error("Retry deadline exceeded");
    }

    try {
      return await operation({
        attempt,
        timeoutMs: Math.min(1_000, remainingMs),
      });
    } catch (error) {
      const lastAttempt = attempt === maxAttempts - 1;
      if (lastAttempt || !isRetryable(error)) throw error;

      const ceiling = Math.min(maxDelayMs, baseDelayMs * (2 ** attempt));
      const jitteredDelay = crypto.randomInt(0, Math.max(1, ceiling + 1));

      if (jitteredDelay >= deadlineMs - (performance.now() - startedAt)) {
        throw error;
      }

      await sleep(jitteredDelay);
    }
  }
}
```

The caller must still:

- Use a stable idempotency key for writes.
- Classify errors correctly.
- Pass cancellation/deadline to underlying I/O.
- Respect server `Retry-After`.
- Emit attempt metrics.

## 28. Observability

Track:

- Attempts per logical request
- Retry success rate by attempt
- Error class causing retry
- Retry delay and total elapsed time
- Requests exceeding deadline
- Retry budget consumption
- Downstream amplification factor
- Idempotency replays and payload conflicts
- Queue receive count and DLQ rate
- Circuit breaker state/transitions
- Hedged-request rate and extra load

Use one logical request ID plus per-attempt IDs in tracing.

## 29. Testing Retry Safety

Inject failures at exact boundaries:

- Before server receives request
- After server receives but before commit
- After commit before response
- During response transfer
- During leader failover
- After local state but before external call record
- After consumer commit before broker acknowledgement

Verify:

- One business effect
- Correct final order/version
- Bounded attempts and time
- No permanent lost work
- Recovery after dependency returns
- No retry storm

## 30. Common Misconceptions

### "Retry on every error"

Permanent validation and authorization failures will not improve.

### "Three retries means four total requests"

Terminology varies. Define `maxAttempts` including the original request.

### "Timeout means the server did nothing"

False; outcome is often unknown.

### "Exponential backoff is enough"

Without jitter, clients remain synchronized. Without budgets/deadlines, load can still explode.

### "GET retries are always harmless"

They can amplify expensive work and return stale/inconsistent replicas.

### "Idempotency solves reordering"

It suppresses duplicate logical operations, not a stale different command arriving late.

### "DLQ is automatic recovery"

It is quarantine. Diagnosis, correction, and redrive workflow are required.

## 31. Design Checklist

- Is the operation safe/idempotent?
- Could the previous attempt have succeeded?
- Is the same idempotency key reused?
- Which errors are explicitly retryable?
- What is per-attempt timeout?
- What is total deadline and maximum attempts?
- Which backoff and jitter algorithm is used?
- Is `Retry-After` honored?
- Where in the call chain are retries owned?
- What is the retry budget?
- How are ordering and stale retries prevented?
- What happens after attempts are exhausted?
- Are DLQ, status lookup, and reconciliation available?
- How are retry storms tested?

## 32. AWS Example Without Product Dependence

An API client may retry a throttled AWS-hosted service with full-jitter exponential backoff, a total deadline, and the same idempotency key. A queue consumer uses visibility timeout, an inbox table, delayed retry, and DLQ after bounded receives. These are general distributed-system patterns, regardless of managed service.

## 33. Interview Summary

- Retries handle transient faults but can duplicate effects and amplify overload.
- Timeout means unknown outcome, not certain failure.
- Retry writes only with stable idempotency and ordering protection.
- Classify transient versus permanent errors.
- Use bounded exponential backoff with jitter.
- Enforce total deadlines, max attempts, and retry budgets.
- Avoid retries at every layer.
- Queue retries need visibility handling, idempotent consumers, and DLQ workflow.
- Circuit breakers, load shedding, and concurrency limits help dependencies recover.
- Test failures before and after commit boundaries.

## 34. Popular Interview Questions

### 1. Why are retries dangerous?

Expected answer points:

- Previous attempt may have succeeded.
- Duplicate side effects, load amplification, reordering, and deadline growth.

### 2. What does a timeout mean?

Expected answer points:

- Only that response did not arrive before deadline.
- Server may not have received, may be processing, or may have committed.
- Retry with same identity or query status.

### 3. Which errors should be retried?

Expected answer points:

- Explicit transient network, throttling, unavailable/gateway failures.
- Honor `Retry-After`.
- Do not retry validation, authorization, or permanent business errors unchanged.

### 4. Why use exponential backoff?

Expected answer points:

- Reduces repeated pressure during sustained outage.
- Gives dependency time to recover.
- Cap maximum delay.

### 5. Why add jitter?

Expected answer points:

- Prevent synchronized clients from retrying together.
- Spreads load and reduces recovery spikes.
- Mention full/equal/decorrelated jitter.

### 6. What is a retry budget?

Expected answer points:

- Caps retry traffic as rate/fraction.
- Prevents retries from consuming all capacity.
- Scope by dependency/client/priority.

### 7. How do nested retries amplify traffic?

Expected answer points:

- Attempts multiply across layers.
- Centralize retry ownership and propagate deadline/attempt metadata.

### 8. How do you safely retry a payment?

Expected answer points:

- Stable idempotency key and payload binding.
- Bounded backoff/deadline.
- Provider status lookup/reconciliation for uncertain outcome.

### 9. How should database transaction retries work?

Expected answer points:

- Rerun entire transaction from clean state after retryable abort.
- No external side effects in retry body.
- Bound attempts and preserve business idempotency.

### 10. How do queue retries work safely?

Expected answer points:

- Visibility timeout/redelivery, idempotent inbox consumer, delayed backoff.
- Max receives and DLQ for poison messages.
- Controlled redrive after correction.

### 11. Circuit breaker versus retry?

Expected answer points:

- Retry handles isolated transient attempts.
- Breaker stops traffic during dependency-wide failure.
- Use together with limits and recovery probes.

### 12. What is a hedged request?

Expected answer points:

- Send duplicate idempotent read after delay, take first valid response.
- Reduces tail latency but increases load.
- Use a hedge budget and correct freshness route.

