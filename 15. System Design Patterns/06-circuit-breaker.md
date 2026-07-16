# Circuit Breaker Pattern

## 1. What a Circuit Breaker Is

A circuit breaker wraps a remote/resource call, observes failures or excessive latency, and temporarily rejects new calls when the dependency appears persistently unhealthy.

It has three main states:

- **Closed:** calls flow normally; outcomes are measured.
- **Open:** calls fail fast without contacting dependency.
- **Half-open:** a limited number of probes test recovery.

~~~mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure/slow threshold exceeded
    Open --> HalfOpen: open duration expires
    HalfOpen --> Closed: enough successful probes
    HalfOpen --> Open: probe fails
~~~

## 2. The Problem Before Circuit Breaker

When a dependency is slow or down:

- Requests wait until timeout.
- Caller threads/connections/concurrency remain occupied.
- Retries multiply traffic.
- Queues grow.
- Users retry.
- Caller itself becomes unavailable.
- Dependency receives more work while trying to recover.

After enough evidence, failing fast protects caller resources and gives the dependency breathing room.

### Benefits

- Persistent failures are rejected quickly instead of consuming the full timeout repeatedly.
- Caller resources are protected and the dependency receives less recovery-time traffic.
- State and metrics make degraded dependency behavior explicit.

### Costs and New Problems

- Thresholds, windows, and half-open probes require tuning.
- A false opening rejects calls that might have succeeded, while a slow opening reacts too late.
- Fallback may be unavailable, misleading, stale, or another overload path.

## 3. What It Solves

- Prevents repeated likely-futile calls
- Reduces timeout resource consumption
- Limits cascading failure
- Gives fast degraded response
- Provides explicit dependency health state
- Allows controlled recovery probing

It does not repair the dependency or guarantee successful fallback.

## 4. Closed State

Calls execute with:

- Deadline/timeout
- Outcome classification
- Sliding-window metrics
- Optional limited retry

Breaker opens when policy sees enough evidence, such as:

~~~text
minimum 20 calls
and failure rate >= 50% in last 30 seconds
~~~

Using a minimum sample avoids opening after one failure on a normally low-traffic endpoint.

## 5. Open State

When open:

- Do not call dependency.
- Return fast failure or safe fallback.
- Record rejection separately.
- Remain open for bounded period.
- Continue observing out-of-band dependency signals if available.

Open rejections should not be counted as new dependency failures; otherwise the breaker can keep itself open forever.

## 6. Half-Open State

After the open duration:

- Permit a small bounded probe set.
- Reject/queue other calls according to policy.
- Close after enough representative success.
- Reopen immediately or by threshold after failure.

If every caller sends a probe simultaneously, recovery traffic can overwhelm the dependency. Limit probes and add jitter for distributed instances.

## 7. Failure Classification

Count failures that indicate dependency inability:

- Connection failure
- Timeout
- Server unavailable/overloaded
- Selected `5xx`
- Excessive latency above slow-call threshold

Usually do not count:

- Valid business rejection (`card declined`)
- Caller validation error
- Authorization denial caused by caller
- `404` when expected domain result
- Caller cancellation before dependency problem

Classification is operation-specific. A `429` may indicate overload and should influence breaker/retry behavior.

## 8. Timeout Is Required

A breaker cannot protect resources if a call can hang forever.

~~~text
deadline/timeout bounds one attempt
circuit breaker bounds repeated attempts across calls
~~~

Timeout must be shorter than remaining upstream deadline and based on dependency SLO/operation.

## 9. Retry Interaction

Retry handles short transient failure. Circuit breaker handles persistent failure.

Safe ordering often:

~~~text
request -> breaker -> one operation with limited retry -> dependency
~~~

But libraries differ. Define:

- Which layer owns retry
- Whether each attempt counts
- Total deadline
- Idempotency
- Backoff/jitter

Three retries per call can make a 50-call window send 150 dependency attempts. Observe both logical calls and physical attempts.

## 10. Breaker Scope

Do not use one breaker for an entire internet.

Possible key:

- Dependency service
- Endpoint/operation
- Region
- Tenant/provider
- Database shard

Too broad: one slow report opens critical payment calls.  
Too narrow: thousands of breakers lack enough samples and consume memory.

Group calls with similar failure, latency, and fallback behavior.

## 11. Local vs Shared Breaker State

### Instance-local

Each caller instance tracks its own state.

**Pros:** fast, no shared dependency, natural isolation.  
**Cons:** inconsistent state and every instance probes/fails before opening.

### Shared

State/health coordinated centrally.

**Pros:** fleet learns quickly, controlled probes.  
**Cons:** shared latency/availability/control-plane problem and stale state.

Common design uses local breakers plus service-discovery/load-balancer health and fleet metrics. Do not add remote lookup to every call merely to share breaker state.

## 12. Threshold Models

### Consecutive failures

Simple but sensitive to bursts and ignores traffic volume.

### Failure rate in count window

Example: last 100 calls. Stable volume basis but time can be long at low traffic.

### Failure rate in time window

Example: last 30 seconds. Responsive but needs buckets/minimum calls.

### Slow-call rate

Opens before hard timeouts when latency is causing resource exhaustion.

Use minimum samples and separate critical operations.

## 13. Open Duration

Too short:

- Repeated probes hammer dependency.
- Breaker flaps.

Too long:

- Healthy dependency remains unused.
- Degraded behavior persists.

Use:

- Dependency recovery characteristics
- Exponential open duration with cap for repeated failure
- Jitter
- Active health signal where trusted
- Manual override with audit/expiry

## 14. Fallback

Possible fallback:

- Cached stale data with freshness label
- Omit optional recommendation
- Queue operation for later
- Default static response
- Alternate provider
- Fail clearly

Fallback must preserve truth:

~~~text
payment service unavailable
!= payment succeeded
~~~

Fallback can also overload cache/alternate provider. Capacity plan and monitor it.

## 15. Simple JavaScript Example

~~~javascript
class CircuitBreaker {
  constructor({ minimumCalls = 20, failureThreshold = 0.5, openMs = 10000 }) {
    this.minimumCalls = minimumCalls;
    this.failureThreshold = failureThreshold;
    this.openMs = openMs;
    this.state = "CLOSED";
    this.outcomes = [];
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
      const result = await operation();
      this.record(true);
      if (this.state === "HALF_OPEN") this.close();
      return result;
    } catch (error) {
      this.record(false);
      if (this.state === "HALF_OPEN" || this.shouldOpen()) this.open();
      throw error;
    } finally {
      this.probeInFlight = false;
    }
  }

  record(success) {
    this.outcomes.push(success);
    if (this.outcomes.length > 100) this.outcomes.shift();
  }

  shouldOpen() {
    if (this.outcomes.length < this.minimumCalls) return false;
    const failures = this.outcomes.filter((success) => !success).length;
    return failures / this.outcomes.length >= this.failureThreshold;
  }

  open() {
    this.state = "OPEN";
    this.openedAt = Date.now();
  }

  close() {
    this.state = "CLOSED";
    this.outcomes = [];
  }
}
~~~

This demonstrates state transitions, not a production library. It lacks time buckets, distributed probes, error classification, metrics, cancellation, concurrency safety, and slow-call handling. Prefer a mature resilience library.

## 16. Concurrency and Thread Safety

Breaker state is accessed by many calls.

Production implementation needs:

- Atomic state transitions
- Bounded window storage
- Half-open probe permits
- No race that sends unlimited probes
- No timer leak
- Per-key eviction

Use proven libraries such as resilience frameworks available for the language/runtime.

## 17. Circuit Breaker vs Rate Limiter

### Circuit breaker

Rejects because dependency is unhealthy based on recent outcomes.

### Rate limiter

Rejects/delays because caller/tenant exceeds permitted request rate.

Both can return quickly but have different signals, ownership, and recovery.

## 18. Circuit Breaker vs Load Shedding

Load shedding rejects work because the local system is saturated.

Circuit breaker rejects work because a dependency path is unhealthy.

A service may use both:

~~~text
local concurrency full -> shed
payment breaker open -> fail/degrade payment operation
~~~

## 19. Circuit Breaker vs Health Check

Health check answers whether an instance should receive traffic/restart.

Breaker observes one caller-to-dependency operation and may open even when dependency is healthy for other operations.

Do not mark the entire caller unready because one optional downstream breaker opens.

## 20. Bulkhead Combination

Circuit breaker limits future calls after detected failure. Bulkhead limits resources consumed before detection.

~~~text
recommendation dependency
-> dedicated concurrency pool
-> timeout/retry
-> circuit breaker
-> fallback omit recommendations
~~~

Use both for high-risk dependencies.

## 21. Observability

Per breaker key:

- State and transitions
- Logical call rate
- Physical attempts/retries
- Success/failure/slow rate
- Open rejections
- Half-open probe count/result
- Time open
- Fallback success/failure
- Dependency latency
- Upstream user/business impact

Alert on sustained open and critical business impact, not every brief transition.

## 22. Testing

- Threshold/minimum-call behavior
- Error classification
- Timeout and slow calls
- Closed -> open -> half-open -> closed
- Failed half-open probe
- Concurrent probes
- Retry amplification
- Fallback failure/capacity
- Low traffic and burst traffic
- Dependency partial recovery
- Local instances opening independently
- Manual override and metrics

Use a controllable fake dependency and integration/load tests, not only unit state transitions.

## 23. AWS Example

Possible places:

- Resilience library in ECS/EKS/Lambda application
- App Mesh/service proxy features where supported
- API Gateway/ALB health and routing for different layers
- Step Functions workflow state for long-running integration circuit
- DynamoDB/ElastiCache only when shared breaker state is truly justified

AWS SDK retries do not automatically equal an application-level circuit breaker. Coordinate retry ownership.

## 24. Common Mistakes

- No timeout
- Business rejection counted as outage
- One global breaker for unrelated operations
- Breaker per request/user with no sample
- Every instance floods half-open probes
- Open rejections counted as dependency failures
- Infinite retry inside breaker
- Fallback lies about business success
- Fallback dependency has no capacity
- Breaker opens but queues continue growing
- Shared-state lookup adds a new critical dependency
- Hand-rolled state machine used without concurrency/load testing

## 25. Circuit Breaker Checklist

- Dependency operation is remote/slow-failure prone and worth protecting.
- Timeout/deadline exists independently.
- Failure and slow-call classification matches semantics.
- Breaker scope groups similar operation/failure/fallback.
- Window, minimum calls, threshold, and open duration are evidence-based.
- Half-open probes are bounded across concurrency/instances.
- Retry owner/attempt budget/idempotency are coordinated.
- Fallback is truthful, safe, capacity planned, and observable.
- Local/shared state trade-off is explicit.
- Bulkhead/load shedding protect resources before opening.
- Metrics include state, transitions, attempts, rejections and business impact.
- Recovery, low-volume, partial failure, race, and fallback are tested.

## 26. Popular Interview Questions

1. **What is the circuit breaker pattern?**  
   Expected answer points: stateful wrapper opens after persistent failures/slow calls, fails fast, half-open probes recovery.
2. **What are closed, open, and half-open states?**  
   Expected answer points: normal measured calls, immediate rejection, limited recovery probes leading close/reopen.
3. **Why is a timeout still required?**  
   Expected answer points: bounds individual call/resource occupancy; breaker only learns/blocks repeated calls.
4. **Circuit breaker versus retry?**  
   Expected answer points: transient per-operation recovery versus stop likely-futile calls during persistent failure; coordinate attempts/deadline.
5. **Which errors should open a breaker?**  
   Expected answer points: connection/timeouts/selected server overload/slow calls, not normal business or caller errors.
6. **How do you choose breaker scope?**  
   Expected answer points: operation/dependency/region with similar failure and fallback; avoid too broad or sample-starved too narrow.
7. **Local versus shared breaker?**  
   Expected answer points: local fast/isolated but inconsistent probes versus coordinated fleet state with new dependency/staleness.
8. **What happens in half-open?**  
   Expected answer points: small controlled representative probes; success closes after policy, failure reopens; prevent thundering herd.
9. **What makes a safe fallback?**  
   Expected answer points: truthful degraded behavior, freshness/capacity/security defined; fail clearly for required operations.
10. **Circuit breaker versus rate limiter?**  
    Expected answer points: dependency health outcome versus permitted caller rate/fairness.
11. **Why combine circuit breaker with bulkhead?**  
    Expected answer points: bulkhead bounds resource damage immediately; breaker stops future calls after evidence.
12. **What should be monitored?**  
    Expected answer points: states/transitions, logical/physical attempts, failure/slow, open rejects, probes, fallback and user impact.
