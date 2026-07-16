# Timeouts and Deadlines

## 1. Definition

A timeout limits how long one operation may wait. A deadline is the absolute point in time by which the overall operation must finish.

```text
timeout = wait at most 300 ms from now
deadline = finish before 12:00:00.500 UTC
```

Deadlines are better for multi-hop systems because every service can calculate the same remaining budget.

## 2. The Problem Before Timeouts

Without a bound, a remote call can wait indefinitely for:

- Connection establishment
- DNS/TLS handshake
- Response headers/body
- Connection from a pool
- Queue/worker admission
- Database lock or query

Hanging calls occupy finite resources. Enough hanging calls cause queues, memory growth, latency, and cascading failure.

## 3. What Timeouts Solve

- Bound resource occupancy
- Bound part of user-visible latency
- Free callers to degrade, retry, or return an error
- Expose slow dependencies as measurable failures
- Prevent unbounded queue/connection waits

A timeout does not cancel a remote side effect automatically and does not prove the operation failed.

## 4. Timeout vs Deadline

In this call chain:

```text
Client -> API -> Order -> Payment -> Bank
```

Giving each hop a fresh 5-second timeout can make a 5-second user request run much longer internally.

Instead, API establishes an end-to-end deadline. Each downstream call receives the remaining time and reserves enough budget to return a response.

## 5. End-to-End Budget

Example user SLO: checkout returns in `2 seconds`.

```text
edge and parsing          100 ms
inventory                 300 ms
payment                  1000 ms
persistence/events        300 ms
response reserve          300 ms
total                    2000 ms
```

Budgets can overlap for independent parallel calls. They should be based on measured latency, critical path, and business priority.

## 6. Timeout Types

### DNS timeout

Bounds name resolution.

### Connection timeout

Bounds TCP connection establishment.

### TLS handshake timeout

Bounds secure-session negotiation.

### Pool acquisition timeout

Bounds waiting for a reusable HTTP/database connection.

### Request/write timeout

Bounds sending a request body.

### Response/read timeout

Bounds waiting for response data. Define whether it is total or resets after each byte.

### Idle timeout

Closes inactive keep-alive/stream connections.

### Queue timeout

Bounds waiting before work begins.

### Processing/query/lock timeout

Bounds server-side computation, query, or lock wait.

One generic socket timeout may not cover all these phases.

## 7. Connect vs Request Timeout

A short connection timeout can fail over quickly from an unreachable host. A request timeout reflects the operation's expected processing time.

Example:

```text
connect timeout = 100 ms
request timeout = 500 ms
overall deadline = 700 ms
```

Do not let each phase consume the full overall deadline independently.

## 8. Timeout Does Not Mean Rollback

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Payment service
    participant D as Database
    C->>P: Charge, idempotency key K
    P->>D: Commit charge
    D-->>P: Success
    P--xC: Response arrives after deadline
    Note over C: Outcome is unknown, not failed
```

The caller should retry/query using the same idempotency key. A new operation ID can double-charge.

## 9. Cancellation

After the caller times out, continuing useless work wastes capacity. Propagate cancellation/deadline so downstream layers can stop:

- Abort HTTP request
- Cancel database query if supported
- Stop CPU work cooperatively
- Remove queued work before execution
- Avoid publishing an obsolete result

Cancellation is best-effort. Correctness still requires idempotency and status reconciliation.

## 10. Deadline Propagation

Pass an absolute deadline or trusted remaining budget in RPC metadata.

At each hop:

```text
remaining = deadline - current_time
if remaining <= response_reserve: reject immediately
downstream_timeout = min(operation_limit, remaining - reserve)
```

Protect metadata from untrusted clients. The edge should clamp user-supplied values to service policy.

## 11. Clock Skew

Absolute deadlines across machines depend on clocks. Use synchronized clocks and include tolerance. Some RPC frameworks encode a relative remaining duration to reduce wall-clock ambiguity.

Within one process, use a monotonic clock for elapsed duration; wall clocks can jump.

## 12. Choosing a Timeout

Base it on:

- End-to-end SLO and remaining budget
- Observed latency distribution by operation/Region
- Acceptable false timeout rate
- Dependency recovery/failover behavior
- Resource capacity and concurrency
- Cold connection/deployment behavior
- Business criticality

A common starting point is a high percentile such as `p99.9` plus realistic network/handshake allowance, then validate against the caller SLO. This is not a universal formula.

## 13. Why Percentiles Matter

Average latency hides the tail.

Example:

```text
p50 = 40 ms
p95 = 90 ms
p99 = 250 ms
p99.9 = 900 ms
```

A `100 ms` timeout appears generous relative to the average but falsely times out more than 1% of calls.

## 14. Timeout Too High

- Resources remain occupied too long
- User waits beyond useful limit
- Queues and retry backlog grow
- Failure detection/recovery slows
- Cascades become more likely

## 15. Timeout Too Low

- Healthy slow-tail calls are canceled
- Retries increase load
- Cold starts/handshakes fail disproportionately
- Partial work and unknown outcomes increase
- Effective availability falls

Timeout tuning is a reliability and capacity decision, not only a latency setting.

## 16. Tight Latency Distributions

When `p99.9` is close to `p50`, a small network change can produce many false timeouts. Add a modest safety margin and monitor by route/Region.

Do not add an arbitrary huge margin that defeats the resource bound.

## 17. Cold Connections and Deployments

Timeouts may work for reused connections but fail after:

- New instance deployment
- TLS session cache loss
- DNS refresh
- Autoscaling/cold process
- First request/JIT initialization

Warm critical connections before accepting traffic or include handshake in the measured budget.

## 18. Streaming and Large Bodies

For streams distinguish:

- Time to first byte
- Idle time between bytes/messages
- Maximum total duration
- Maximum body size

An idle timeout that resets forever on tiny progress permits a slow client to hold resources indefinitely. Apply total/deadline and size limits where appropriate.

## 19. Database Timeouts

Useful separate controls include:

- Pool acquisition timeout
- Connection timeout
- Statement/query timeout
- Lock wait timeout
- Transaction deadline

Canceling the HTTP request without canceling the database query can leave expensive work running after the user is gone.

## 20. Queue Deadlines

Work can expire while waiting in a queue. Put an enqueue timestamp/deadline on the item and reject/drop obsolete work before expensive processing.

Examples:

- A search request queued beyond its client deadline has no value.
- A notification may remain useful for hours.
- A payment workflow must not simply be discarded; it needs durable status/reconciliation.

## 21. Timeout and Retry Budget

Retries must fit inside the end-to-end deadline.

Example:

```text
total remaining = 900 ms
attempt 1 timeout = 300 ms
backoff = up to 100 ms
attempt 2 timeout = 300 ms
response reserve = 200 ms
```

Stop before starting an attempt that cannot finish usefully. Avoid retrying at every layer.

## 22. Timeout and Circuit Breaker

- Timeout produces bounded slow-call failures.
- Circuit breaker aggregates recent failures and fails future calls fast.
- Bulkhead caps concurrent calls while they are pending.
- Retry may recover selected transient failures within deadline.

These patterns form a coordinated policy.

## 23. Node.js Fetch Example

```js
async function fetchJson(url, { timeoutMs, parentSignal } = {}) {
  const timeoutSignal = AbortSignal.timeout(timeoutMs);
  const signal = parentSignal
    ? AbortSignal.any([parentSignal, timeoutSignal])
    : timeoutSignal;

  const response = await fetch(url, { signal });

  if (!response.ok) {
    throw new Error(`dependency returned ${response.status}`);
  }

  return response.json();
}

const product = await fetchJson("https://product.internal/items/42", {
  timeoutMs: 300,
  parentSignal: request.signal
});
```

Use a Node.js version that supports these APIs or the equivalent cancellation mechanism in the selected HTTP client.

## 24. Deadline Utility Example

```js
function remainingMs(deadlineEpochMs, reserveMs = 50) {
  return Math.max(0, deadlineEpochMs - Date.now() - reserveMs);
}

async function getInventory(itemId, deadlineEpochMs, signal) {
  const timeoutMs = Math.min(300, remainingMs(deadlineEpochMs));

  if (timeoutMs <= 0) {
    throw new Error("DeadlineExceeded");
  }

  return fetchJson(`https://inventory.internal/items/${itemId}`, {
    timeoutMs,
    parentSignal: signal
  });
}
```

In production, standardize deadline metadata, monotonic elapsed measurement, error codes, and telemetry.

## 25. Server-Side Enforcement

The server should not trust callers to protect it. It also needs:

- Maximum processing deadlines
- Query/lock timeout
- Request body/read timeout
- Connection and concurrency limits
- Queue expiration
- Cancellation propagation
- Load shedding

Client timeout alone does not release server resources reliably.

## 26. Error Semantics

Differentiate:

- Client canceled
- Caller deadline exceeded before execution
- Dependency timeout
- Server processing timeout
- Unknown outcome after possible mutation

This improves retry decisions and observability. Avoid returning a generic `500` for every case.

## 27. Observability

Measure:

- Timeout count/rate by phase, dependency, operation, and Region
- Remaining budget at each hop
- Canceled work and cancellation latency
- Calls completing just after timeout
- Latency percentiles, queue wait, and pool acquisition
- Retry after timeout and duplicate/idempotency hit rate
- Resource saturation during slowdowns

Trace spans should include configured timeout and parent deadline.

## 28. Testing

Test:

- No response and slow response
- Slow DNS/connect/TLS/body separately
- Pool and lock wait
- Cancellation propagation
- Mutation commits just before timeout
- Retry within total deadline
- Cold connection/deployment behavior
- Clock skew/deadline parsing
- Large/slow streaming bodies

## 29. Advantages

- Bounds latency and finite-resource use
- Improves failure containment
- Enables predictable fallback/retry decisions
- Reveals tail latency and gray failure
- Supports end-to-end latency objectives

## 30. Limitations and New Problems

- False timeouts if too aggressive
- Ambiguous outcomes for side effects
- Retry load after timeout
- Inconsistent per-hop settings
- Cancellation may not stop remote work
- Tail behavior changes by traffic/Region/deployment

## 31. Common Mistakes

- No timeout or extremely high default
- One timeout that excludes DNS/TLS/pool wait
- Fresh full timeout at every hop
- Retrying a timed-out mutation with a new identity
- Ignoring cancellation downstream
- Choosing from average latency
- Allowing queued work after its deadline
- Treating timeout as proof of rollback

## 32. Design Checklist

- What is the end-to-end user deadline?
- Which phases need separate bounds?
- Are deadlines propagated and clamped?
- Is remaining response budget reserved?
- Can work be canceled at every expensive layer?
- Are mutations idempotent/reconcilable after timeout?
- Do retries fit total budget?
- Are cold paths and tail latency measured?
- Are errors classified clearly?
- Are queue/pool/query/lock waits included?

## 33. Interview Summary

Timeouts bound individual waits; deadlines bound the complete operation. Allocate an end-to-end latency budget, propagate remaining time, cover connection/pool/processing/read phases, and cancel obsolete work. A timeout makes a write's outcome unknown, not failed, so retries require idempotency or reconciliation. Tune using tail distributions and combine with circuit breakers, bulkheads, bounded retries, and load shedding.

## 34. Popular Interview Questions

### 1. What is the difference between timeout and deadline?

Expected answer points:

- Timeout is a relative wait for one operation.
- Deadline is an absolute end-to-end completion boundary.

### 2. Why does every remote call need a timeout?

Expected answer points:

- Networks/dependencies can hang; finite resources otherwise remain occupied.
- Timeouts bound latency and enable containment/fallback.

### 3. Does timeout mean a write failed?

Expected answer points:

- No, response may be lost after commit.
- Use stable idempotency key/status reconciliation.

### 4. How do you choose a timeout value?

Expected answer points:

- Caller SLO/budget, measured tail percentile, network/cold-path allowance.
- Balance false timeouts against resource occupancy.

### 5. Why propagate deadlines?

Expected answer points:

- Prevents each hop receiving a fresh full timeout.
- Stops obsolete work and preserves response budget.

### 6. Which timeout phases should be considered?

Expected answer points:

- DNS, connect, TLS, pool, write, read, idle, queue, query/lock.
- Ensure total deadline covers the complete operation.

### 7. How do timeout and retry interact?

Expected answer points:

- Per-attempt timeout plus total deadline/backoff budget.
- Retry only transient idempotent work, preferably at one layer.

### 8. Why is cancellation propagation important?

Expected answer points:

- Caller timeout otherwise leaves downstream CPU/query work running.
- Best-effort cancellation does not replace idempotency.

### 9. What is wrong with using average latency?

Expected answer points:

- It hides the tail; many healthy calls may exceed average-based timeout.
- Use operation-specific percentile distributions and SLO.

### 10. What would you monitor?

Expected answer points:

- Timeout by phase/operation, remaining budget, cancellation, late completion.
- Tail latency, queue/pool wait, retries, duplicates, and saturation.
