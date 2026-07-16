# Bulkhead Pattern

## 1. Definition

The bulkhead pattern divides finite resources into isolated pools so failure or overload in one workload cannot consume every resource used by the system.

The name comes from compartments that limit flooding. In software, compartments can be thread pools, connection pools, semaphores, queues, processes, nodes, cells, tenants, or Regions.

## 2. The Problem Before Bulkheads

Suppose one API worker pool serves:

- Checkout
- Product search
- Report export

A reporting dependency becomes slow. Reports occupy all workers and database connections. Checkout and search then fail even though their own dependencies are healthy.

Shared resources create shared fate.

## 3. What It Solves

- Limits blast radius of slow/failing work
- Reserves capacity for critical traffic
- Prevents one dependency or tenant from starving others
- Makes overload behavior predictable
- Enables independent timeouts, queues, and concurrency limits
- Supports graceful degradation

## 4. Basic Architecture

```mermaid
flowchart TB
    R["Incoming requests"] --> C["Checkout pool: 100"]
    R --> S["Search pool: 200"]
    R --> B["Report pool: 20"]
    C --> DC["Checkout dependencies"]
    S --> DS["Search dependencies"]
    B --> DR["Reporting dependencies"]
```

If reporting saturates its pool, checkout retains its reserved resources.

## 5. Isolation Dimensions

Bulkheads can be defined by:

- Dependency
- Operation/feature
- Tenant/customer tier
- Request priority
- Synchronous vs background work
- Region/AZ/cell/shard
- Trusted vs untrusted traffic
- Expensive vs inexpensive request

Choose the dimension that matches expected failure and business priority.

## 6. Semaphore Isolation

A semaphore allows at most `N` concurrent calls while using the caller's existing worker/event loop.

Good for:

- Async I/O clients
- Low overhead
- Bounding calls to one dependency

Limitation: CPU blocking or synchronous calls can still block the caller's execution resources.

## 7. Thread/Worker Pool Isolation

Dedicated worker pools isolate blocking execution.

Good for:

- Legacy/blocking clients
- CPU-heavy or untrusted work
- Stronger interruption/resource isolation

Costs:

- Threads/processes consume memory
- Queueing and context switching
- More pools to size and operate

## 8. Connection Pool Isolation

Separate connection pools prevent one operation from consuming all database/HTTP connections.

Example:

```text
checkout DB pool = 60 connections
admin reports DB pool = 10 connections
background jobs DB pool = 20 connections
```

The total must remain below database capacity. Creating more isolated pools does not create more backend capacity.

## 9. Queue Isolation

Separate bounded queues prevent a large low-priority backlog from delaying urgent work.

Examples:

- Password-reset email vs marketing email
- Payment commands vs analytics events
- Interactive image resize vs batch reprocessing

Unbounded queues are not a bulkhead; they move overload into memory and latency.

## 10. Process, Pod, and Node Isolation

Run risky workloads in separate processes, deployments, or node groups when stronger isolation is needed.

Benefits:

- Independent CPU/memory limits
- Independent autoscaling
- Separate deployment blast radius
- Failure does not crash the same process

Cost and operational complexity are higher than in-process semaphores.

## 11. Cell-Based Architecture

A cell is a complete slice of compute and data that serves a subset of tenants.

```mermaid
flowchart LR
    T["Tenant router"] --> A["Cell A: app + cache + data"]
    T --> B["Cell B: app + cache + data"]
    T --> C["Cell C: app + cache + data"]
```

A cell failure affects only assigned tenants. Cells are large-scale bulkheads, but routing, tenant movement, capacity, and operational tooling become more complex.

## 12. Tenant Isolation

A noisy tenant can exhaust shared concurrency. Controls include:

- Per-tenant semaphore/concurrency cap
- Per-tenant queue or fair scheduler
- Dedicated pool for large tenants
- Token bucket quota
- Weighted fair sharing

Avoid a physical pool per tiny tenant if that creates thousands of mostly idle pools. Use dynamic/fair limits instead.

## 13. Priority Isolation

Reserve resources for high-value operations:

```text
critical checkout reserve = 50
normal traffic pool = 100
background pool = 20
```

Priority must not allow starvation forever. Background work may need a minimum share or age-based promotion.

## 14. Shared Pool vs Dedicated Pool

Dedicated pools improve isolation but reduce statistical multiplexing: idle capacity in one pool may not be usable by another.

A practical hybrid:

- Guaranteed minimum/reserved pool per critical class
- Shared overflow capacity with strict maximum
- Global backend limit
- Fair admission policy

This balances utilization and isolation.

## 15. Sizing a Bulkhead

For an I/O dependency, Little's Law gives a useful first approximation:

```text
concurrency ~= throughput * average service time
```

At `500 requests/s` and `100 ms` average dependency time:

```text
concurrency ~= 500 * 0.1 = 50
```

Then account for tail latency, bursts, backend capacity, timeout, and headroom. Load-test rather than trusting the formula alone.

## 16. Queue Size

A large queue increases wait rather than throughput when the dependency is saturated.

Set a bounded queue from:

- Accepted waiting-time budget
- Service rate
- Burst tolerance
- Memory per request
- Priority policy

Reject early when work cannot complete before its deadline.

## 17. Head-of-Line Blocking

One slow request at the front of a shared queue delays later fast requests.

Mitigations:

- Separate expensive/cheap operations
- Shortest-deadline/priority scheduling where fair
- Per-key queues
- Concurrency with strict caps
- Timeouts and cancellation

## 18. Bulkhead Rejection

When a pool is full:

- Fail fast with `429`/`503`
- Return stale/fallback data
- Queue durably if the work remains useful
- Shed low-priority work
- Ask the client to retry with backoff/jitter

Do not wait in an unbounded hidden queue.

## 19. Dependency Example

An order API calls tax, payment, and recommendations.

Use separate concurrency limits:

```text
payment = 100
tax = 50
recommendations = 20
```

If recommendations hang, only 20 calls wait. The feature can be omitted while payment/order processing continues.

## 20. Database Example

Reports can run long queries. Give them a separate small connection pool and query timeout. Transactional traffic retains its pool.

Also consider a read replica/warehouse because connection isolation alone does not isolate CPU, I/O, locks, and buffer-cache pressure inside one database.

## 21. Event Consumer Example

One consumer handles image resize and metadata update. Large images occupy all workers, delaying metadata.

Separate topics/queues and consumer fleets. Scale and retry each independently, while enforcing downstream storage limits.

## 22. Bulkhead and Circuit Breaker

- Bulkhead limits concurrent resource use immediately.
- Circuit breaker stops calls when recent health is bad.

When a dependency slows, its bulkhead fills first and rejects excess calls. Repeated slow/fail outcomes can then open its circuit.

## 23. Bulkhead and Timeout

Concurrency limit assumes calls finish. Timeouts bound how long permits/connections remain occupied.

Include pool/queue wait in the deadline. Acquiring a permit after the client deadline is useless.

## 24. Bulkhead and Retry

Retries must acquire the same bulkhead and obey its rejection. Otherwise retries can bypass isolation.

Use backoff/jitter and a retry budget. A full bulkhead is evidence of saturation, not a reason for immediate retry.

## 25. Bulkhead and Autoscaling

Autoscaling adds capacity later; a bulkhead protects current capacity now.

Scaling caller instances also multiplies their local concurrency. For example, `100 pods * 50 calls = 5,000` downstream calls. Coordinate per-instance limits with global dependency capacity.

## 26. Node.js Semaphore Example

```js
class Semaphore {
  constructor(limit) {
    this.limit = limit;
    this.active = 0;
  }

  async run(operation) {
    if (this.active >= this.limit) {
      const error = new Error("BulkheadFull");
      error.code = "BULKHEAD_FULL";
      throw error;
    }

    this.active += 1;
    try {
      return await operation();
    } finally {
      this.active -= 1;
    }
  }
}

const recommendationBulkhead = new Semaphore(20);

async function getRecommendations(productId) {
  try {
    return await recommendationBulkhead.run(() =>
      fetchWithTimeout(`/recommendations/${productId}`, 300)
    );
  } catch (error) {
    if (error.code === "BULKHEAD_FULL") return [];
    throw error;
  }
}
```

This intentionally rejects instead of adding an unbounded queue. Production libraries should support metrics, bounded waiting, cancellation, and fairness.

## 27. Choosing Granularity

Too coarse:

- One failing feature still affects unrelated traffic.

Too fine:

- Idle capacity, many configurations, and operational burden.
- Small pools may become unstable at low traffic.

Start with criticality/dependency boundaries and split further when measurements show shared-fate risk.

## 28. Observability

Measure by bulkhead:

- Active and maximum concurrency
- Queue length/wait time and capacity
- Admission/rejection count
- Execution latency and timeout
- Utilization over time
- Tenant/priority fairness
- Downstream saturation
- Fallback outcomes

Alert before sustained saturation creates user impact.

## 29. Testing

Test:

- One dependency hangs
- One tenant floods traffic
- Background backlog spikes
- Pool reaches capacity under tail latency
- Retry pressure after rejection
- Caller autoscaling multiplies concurrency
- Fallback/rejection correctness
- Recovery and queue draining
- Fairness/starvation behavior

## 30. Advantages

- Contains resource exhaustion and blast radius
- Protects critical traffic
- Improves predictable overload behavior
- Enables independent scaling/tuning
- Reduces cross-feature and cross-tenant interference

## 31. Limitations and New Problems

- Lower utilization from reserved idle capacity
- Pool sizing and fairness complexity
- More deployment/configuration/metrics
- Too many local limits can exceed global backend capacity
- Isolation at one layer may not isolate shared database/network internals

## 32. Common Mistakes

- Unbounded queue behind a semaphore
- Dedicated pool for every tiny category
- Sum of pools exceeds backend capacity
- Ignoring per-instance limit multiplication
- No timeout/cancellation while holding permit
- Retrying immediately after rejection
- Isolating connections but not database CPU/I/O/locks
- No reserved path for health/control operations

## 33. Design Checklist

- Which workload can fail or become noisy independently?
- Which finite resource must be protected?
- What isolation granularity is appropriate?
- What are concurrency and queue limits?
- Is critical capacity reserved?
- What happens when admission fails?
- Do timeouts/cancellation release resources?
- Do retries use the same limit?
- Does the total local limit fit global backend capacity?
- Are fairness, saturation, and recovery tested?

## 34. Interview Summary

The bulkhead pattern isolates finite resources by dependency, feature, tenant, priority, or cell so one failure cannot exhaust the whole system. Implement it with bounded semaphores, worker/connection pools, queues, deployments, or cells. Size from traffic, service time, tail behavior, and backend capacity. Combine it with timeouts, circuit breakers, bounded retries, rate limits, and load shedding; reject early rather than hiding overload in an unbounded queue.

## 35. Popular Interview Questions

### 1. What problem does the bulkhead pattern solve?

Expected answer points:

- Prevents one workload/dependency from consuming all shared resources.
- Contains blast radius and reserves critical capacity.

### 2. Give examples of software bulkheads.

Expected answer points:

- Semaphore, worker/thread pool, connection pool, bounded queue.
- Process/pod/node, tenant cell, AZ/Region isolation.

### 3. Semaphore vs thread-pool isolation?

Expected answer points:

- Semaphore cheaply limits async concurrency on caller execution context.
- Dedicated workers isolate blocking/CPU work but cost more.

### 4. How do you size a bulkhead?

Expected answer points:

- Traffic * service time as starting concurrency, then tail/bursts/headroom.
- Respect backend capacity and validate with load tests.

### 5. Why must the queue be bounded?

Expected answer points:

- Unbounded queues convert overload into memory use and stale latency.
- Reject work that cannot finish within deadline.

### 6. How is a bulkhead different from a circuit breaker?

Expected answer points:

- Bulkhead limits concurrent resource consumption.
- Breaker stops calls based on recent dependency health.

### 7. How does autoscaling affect bulkheads?

Expected answer points:

- More instances multiply local limits and may overload dependency.
- Coordinate local, global, quota, and backend capacity.

### 8. How do you isolate noisy tenants?

Expected answer points:

- Per-tenant concurrency/quota, fair queue, dedicated pool for large tenants.
- Avoid one physical pool per small tenant when impractical.

### 9. What should happen when a bulkhead is full?

Expected answer points:

- Fast `429`/`503`, safe fallback, or durable queue if still useful.
- Backoff/jitter; no immediate retry or unbounded wait.

### 10. What are bulkhead trade-offs?

Expected answer points:

- Isolation and predictable critical capacity versus idle resources/config complexity.
- Isolation at one layer may not protect shared backend internals.
