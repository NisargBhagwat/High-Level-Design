# Circuit Breaker Pattern

## 1. Definition

A circuit breaker is a client-side resilience pattern that temporarily stops calls to a dependency when recent calls show that the dependency is unlikely to respond successfully.

It fails fast instead of repeatedly spending connections, threads, memory, and user time on calls that are expected to fail.

## 2. The Problem Before It

Suppose the checkout service calls a recommendation service with a 5-second timeout. Recommendation becomes slow, but checkout keeps calling it.

Consequences:

- Checkout requests wait for the timeout.
- Connection pools and worker concurrency fill.
- Queues grow and latency rises.
- Retries add more calls.
- A noncritical failure causes checkout itself to fail.

This is a cascading failure: dependency failure consumes the caller's resources until the caller also fails.

## 3. What It Solves

- Prevents repeated calls to a dependency that is currently unhealthy
- Preserves caller resources through fast failure
- Gives the dependency time to recover
- Limits cascading failure
- Creates an explicit place for fallback/degradation
- Supports controlled probes before traffic resumes

## 4. State Machine

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure/slow-call threshold exceeded
    Open --> HalfOpen: open interval elapsed
    HalfOpen --> Closed: limited probes succeed
    HalfOpen --> Open: probe fails
```

### Closed

Calls flow normally. The breaker records outcomes in a rolling window.

### Open

Calls fail immediately without contacting the dependency.

### Half-open

Only a small number of probe calls are allowed. Success closes the breaker; failure reopens it.

## 5. What Counts as Failure

Classify outcomes by dependency contract:

- Connection failure or reset
- Timeout
- `5xx` unavailable errors
- Explicit overload response
- Excessive slow-call latency
- Invalid response indicating dependency failure

Do not count normal business responses such as `404 product not found` or `402 payment declined` as infrastructure failures.

## 6. Failure Rate vs Consecutive Failures

A breaker based only on consecutive failures can be noisy. A common policy uses:

- Rolling count or time window
- Minimum request volume
- Failure-rate threshold
- Slow-call threshold/rate

Example:

```text
minimum calls = 20
window = last 100 calls
open if failures >= 50% or slow calls >= 60%
```

The minimum prevents one failure out of one request from opening a low-traffic circuit.

## 7. Slow Calls Matter

A dependency can return `200 OK` after 20 seconds and still destabilize the caller.

Track calls above a meaningful latency threshold as unhealthy. This detects gray failure before error codes appear.

## 8. Breaker Scope

Choose a scope that isolates the actual failure:

- Per dependency
- Per operation/endpoint
- Per destination host or shard
- Per tenant when failure is tenant-specific
- Per Region/AZ

One global breaker for every operation can disable healthy functionality because one endpoint is failing.

Example: separate circuits for payment authorization and payment history.

## 9. Local vs Shared Breaker

### Local breaker

Each application instance measures its own calls.

- Fast and no network dependency
- Natural staggering between instances
- Decisions may differ temporarily

### Shared/distributed breaker

Instances coordinate through shared state.

- Consistent global decision
- Shared store becomes a dependency and synchronization point
- One noisy caller can disable all callers

Local breakers are usually preferred. Global operational controls can separately disable a dependency when required.

## 10. Half-Open Probes

Allow only limited probes, not the full waiting traffic surge.

Good half-open behavior:

- One or a few concurrent probes
- Representative, safe operation
- Normal timeout/deadline
- Success requirement over several probes if needed
- Randomized/open intervals across instances

Releasing all requests at once can immediately overload a recovering dependency.

## 11. Open Duration

The open interval should be long enough to reduce pressure but short enough to detect recovery.

Options:

- Fixed cooldown
- Increasing cooldown after repeated failed probes
- Dependency-provided `Retry-After`
- Operationally forced open/closed state

Add jitter so thousands of application instances do not probe simultaneously.

## 12. Fallbacks

When the circuit is open, the caller can:

- Return cached/stale data
- Omit an optional feature
- Use a safe default
- Queue work for later
- Switch to an independent provider
- Return a clear fast error

A fallback must preserve business correctness. Never fabricate a successful payment or stale authorization decision.

## 13. E-Commerce Example

Checkout calls:

- Inventory: correctness-critical
- Payment: correctness-critical
- Recommendations: optional

If recommendations fail, its breaker opens and checkout omits that section. If payment fails, checkout returns a retryable failure or pending state; it must not pretend success.

The same pattern has different fallback policy per dependency.

## 14. Interaction With Timeout

Timeout and circuit breaker solve different problems:

- Timeout limits one call's waiting time.
- Circuit breaker uses recent outcomes to avoid likely-bad calls.

Every remote call still needs a timeout. Without it, calls may never complete, so the breaker receives no outcome and resources remain occupied.

## 15. Interaction With Retry

Retries should obey the breaker:

1. Attempt only if the breaker permits.
2. Apply per-attempt timeout.
3. Record meaningful result.
4. Retry only transient, idempotent operations within budget.
5. Stop when circuit opens.

Do not retry `CircuitOpen` immediately; that defeats fast failure.

## 16. Interaction With Bulkhead

A circuit breaker limits calls based on health history. A bulkhead limits how many resources a dependency can consume right now.

Use both:

- Bulkhead prevents a slow dependency from taking every worker/connection.
- Circuit breaker opens when failures/slow calls persist.

## 17. Interaction With Rate Limiting and Load Shedding

- Rate limiting enforces traffic quotas before overload.
- Load shedding rejects excess work during saturation.
- Circuit breaker protects a caller from a specific unhealthy dependency.

They are complementary and can all appear in one request path.

## 18. Node.js Conceptual Implementation

Production systems normally use a tested resilience library, but this simplified code shows the state machine:

```js
class CircuitBreaker {
  constructor({ minimumCalls = 20, failureRate = 0.5, openMs = 10_000 }) {
    this.minimumCalls = minimumCalls;
    this.failureRate = failureRate;
    this.openMs = openMs;
    this.state = "CLOSED";
    this.results = [];
    this.openedAt = 0;
    this.probeInFlight = false;
  }

  async execute(operation) {
    if (this.state === "OPEN") {
      if (Date.now() - this.openedAt < this.openMs) {
        throw new Error("CircuitOpen");
      }
      this.state = "HALF_OPEN";
    }

    if (this.state === "HALF_OPEN" && this.probeInFlight) {
      throw new Error("CircuitOpen");
    }

    this.probeInFlight = this.state === "HALF_OPEN";

    try {
      const value = await operation();
      this.record(true);
      if (this.state === "HALF_OPEN") this.close();
      return value;
    } catch (error) {
      this.record(false);
      if (this.state === "HALF_OPEN" || this.shouldOpen()) this.open();
      throw error;
    } finally {
      this.probeInFlight = false;
    }
  }

  record(success) {
    this.results.push(success);
    if (this.results.length > 100) this.results.shift();
  }

  shouldOpen() {
    if (this.results.length < this.minimumCalls) return false;
    const failures = this.results.filter((success) => !success).length;
    return failures / this.results.length >= this.failureRate;
  }

  open() {
    this.state = "OPEN";
    this.openedAt = Date.now();
  }

  close() {
    this.state = "CLOSED";
    this.results = [];
  }
}
```

Real implementations need concurrency safety, rolling time buckets, slow-call classification, metrics, cancellation, and careful error policy.

## 19. Usage With a Fallback

```js
const breaker = new CircuitBreaker({
  minimumCalls: 20,
  failureRate: 0.5,
  openMs: 15_000
});

async function getRecommendations(productId) {
  try {
    return await breaker.execute(() =>
      fetchRecommendations(productId, { timeoutMs: 300 })
    );
  } catch (error) {
    if (error.message === "CircuitOpen" || isTransient(error)) {
      return []; // Recommendations are optional.
    }
    throw error;
  }
}
```

The fallback is safe because recommendations are optional. Do not copy that policy to correctness-critical calls.

## 20. Parameter Selection

Derive parameters from:

- Normal request volume
- Error/latency SLO
- Dependency recovery behavior
- Caller resource limits
- Cost of false opening vs slow failure
- Per-operation criticality

Test with traffic distributions. Do not choose `5 failures and 30 seconds` only because it is a library default.

## 21. False Positives and Oscillation

An overly sensitive breaker opens during normal noise. An insensitive breaker opens after the caller is already saturated.

Reduce instability with:

- Minimum sample volume
- Rolling window
- Separate slow/failure thresholds
- Hysteresis: stricter evidence to close than one lucky response
- Limited half-open probes
- Jittered cooldown

## 22. Observability

Record by dependency and operation:

- Current state
- State transitions and reason
- Allowed/rejected/probe count
- Failure and slow-call rates
- Call latency and timeout count
- Fallback success/failure
- Time spent open
- Downstream and caller saturation

Alert on user impact and persistent open states, not every short transition.

## 23. Testing

Test:

- Fast failure and slow response
- Threshold/minimum-volume behavior
- Concurrent half-open probes
- Dependency recovery and reclosure
- Fallback correctness
- Retry interaction
- Multiple instances recovering together
- Bad classification of business errors
- Metrics and operational override

## 24. Advantages

- Fast failure during dependency outage
- Reduces cascading failure and wasted resources
- Gives dependency recovery time
- Improves user latency with valid fallbacks
- Makes dependency-health policy explicit

## 25. Limitations and New Problems

- Threshold tuning and false opens
- Local instances may disagree
- Fallback can hide stale/wrong behavior
- Half-open probes can cause a recovery surge
- Does not fix the dependency
- State/configuration adds operational complexity

## 26. Common Mistakes

- No timeout around the protected call
- One circuit for unrelated operations
- Counting business rejection as dependency failure
- Retrying immediately while circuit is open
- Sending all traffic in half-open state
- Treating fallback as always valid
- Believing circuit breaker replaces capacity/load controls

## 27. Design Checklist

- Which dependency and operation does this circuit isolate?
- Which outcomes count as failures or slow calls?
- What rolling window, minimum volume, and threshold apply?
- How long does it remain open?
- How many half-open probes are allowed?
- Is fallback correct and observable?
- Does every attempt have timeout/cancellation?
- Do retries obey the circuit and total deadline?
- Is resource usage separately bulkheaded?
- Are state transitions tested and monitored?

## 28. Interview Summary

A circuit breaker observes recent calls to a dependency and transitions through closed, open, and half-open states. It fails fast while the dependency is unhealthy and permits limited recovery probes later. Explain failure classification, window/threshold, breaker scope, fallback correctness, timeout/retry/bulkhead interaction, and observability. It prevents cascading failure; it does not repair the downstream service.

## 29. Popular Interview Questions

### 1. What problem does a circuit breaker solve?

Expected answer points:

- Prevents repeated slow/failing calls from exhausting caller resources.
- Fails fast and limits cascading failure.

### 2. Explain closed, open, and half-open states.

Expected answer points:

- Closed records normal calls; open rejects; half-open sends limited probes.
- Probe success closes and failure reopens.

### 3. Why does a breaker still need timeouts?

Expected answer points:

- Timeout bounds each call and produces an outcome.
- Without it, hanging calls consume resources indefinitely.

### 4. What errors should count toward opening?

Expected answer points:

- Transient infrastructure errors/timeouts/slow calls defined by contract.
- Exclude normal business responses and caller validation failures.

### 5. Why use a minimum request volume?

Expected answer points:

- A failure percentage from one or two calls is statistically noisy.
- Prevents low-traffic false opening.

### 6. Should breaker state be distributed?

Expected answer points:

- Usually local for speed/isolation/staggering.
- Shared state adds dependency/coupling; global kill switch is separate.

### 7. How is a circuit breaker different from a bulkhead?

Expected answer points:

- Breaker uses health history to stop calls.
- Bulkhead caps concurrent resources/blast radius.

### 8. What is a valid fallback?

Expected answer points:

- Stale cache, omit optional feature, queue, or explicit fast error.
- Must preserve business correctness and be observable.

### 9. How do you prevent a recovery surge?

Expected answer points:

- Limited half-open probes, jittered cooldown, gradual traffic.
- Keep retry and concurrency limits active.

### 10. What metrics would you monitor?

Expected answer points:

- State/transitions, rejects/probes, failure/slow rate, latency/timeouts.
- Fallback outcomes, caller saturation, and time open.
