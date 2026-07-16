# Load Shedding

## 1. Definition

Load shedding deliberately rejects, drops, delays, or de-prioritizes work when a system lacks capacity to complete all offered work within its reliability objectives.

The goal is to preserve useful throughput, critical operations, and recovery ability instead of letting overload collapse the whole service.

## 2. The Problem Before It

When arrivals exceed service capacity:

- Requests queue.
- Latency rises.
- Clients time out and retry.
- Retries increase offered load.
- Pools, memory, CPU, and dependencies saturate.
- Even formerly fast requests fail.

Accepting every request does not mean serving every request. During overload, early rejection can complete more useful work.

## 3. Offered Load vs Goodput

- **Offered load:** all incoming attempts, including retries and work that will expire.
- **Throughput:** completed work per time.
- **Goodput:** useful, correct completions within required latency/quality.

After saturation, offered load can rise while goodput falls. Load shedding aims to keep the system near the useful operating region.

## 4. Collapse Feedback Loop

```mermaid
flowchart LR
    O["Overload"] --> Q["Queue and latency rise"]
    Q --> T["Client timeouts"]
    T --> R["Retries"]
    R --> O
    O --> S["Resource saturation"]
    S --> Q
```

Backoff, retry budgets, bounded queues, deadlines, and early shedding break this loop.

## 5. What It Solves

- Protects latency and goodput under overload
- Preserves resources for critical work
- Stops expired/low-value work early
- Prevents cascading failure
- Gives autoscaling and recovery time
- Keeps health/control paths responsive

## 6. Shed Early

Reject before expensive work:

```text
authentication/basic validation -> admission decision -> expensive DB/CPU/dependencies
```

Some identity/validation is required to prioritize safely. But rejecting after database writes and multiple remote calls saves little capacity and creates uncertain side effects.

## 7. Overload Signals

Possible signals:

- In-flight concurrency
- Bounded queue occupancy and age
- CPU/memory/event-loop lag
- Connection-pool utilization
- Dependency saturation
- Tail latency/error rate
- Deadline remaining
- Token/admission budget
- Autoscaling/capacity state

Use signals close to the actual bottleneck. CPU alone misses I/O, lock, pool, and downstream saturation.

## 8. Concurrency-Based Shedding

Reject when in-flight work reaches a safe limit.

Benefits:

- Directly bounds resource occupancy
- Automatically reacts when service time increases
- Simple per-instance implementation

Need:

- Global/backend capacity coordination
- Priority/fairness policy
- Correct release on timeout/cancellation

## 9. Queue-Based Shedding

Use a bounded queue and reject when full or when estimated queue wait exceeds deadline.

Better than only checking length:

```text
estimated_start_time + service_time > request_deadline -> reject now
```

Remove expired queued items before processing.

## 10. Latency-Based Adaptive Shedding

Reduce admission when measured/estimated latency crosses a target, and increase gradually after recovery.

Risks:

- Lagging/noisy metrics
- Oscillation
- Wrong signal during cold start

Use smoothing, hysteresis, minimum dwell time, and hard concurrency safety limits.

## 11. Priority-Based Shedding

Define classes such as:

1. Safety/control/health operations
2. Critical writes and checkout
3. Interactive reads
4. Optional enrichment
5. Batch/background work

Shed lower priority first. Verify that priority cannot be spoofed by clients and that low priority is not starved indefinitely during prolonged load.

## 12. Cost-Aware Admission

One expensive report may consume as much capacity as hundreds of reads. Admission can use cost units:

```text
simple read = 1
search = 5
report = 100
```

Estimate from measured CPU, I/O, memory, or dependency usage. Limit untrusted inputs that can make work unexpectedly expensive.

## 13. Deadline-Aware Shedding

Work that cannot finish before its deadline has zero interactive value and may still consume resources.

Reject when:

- Remaining time is below minimum processing time
- Queue wait already exceeds deadline
- Required downstream budget is unavailable

Propagate deadlines across services and discard expired asynchronous work only when business semantics allow.

## 14. Random/Probabilistic Shedding

When all requests have similar priority/cost, accept only a fraction during overload.

Example:

```text
estimated capacity = 8,000 rps
offered load = 10,000 rps
accept probability ~= 0.8
```

Combine with per-tenant fairness so a large client does not capture all accepted traffic.

## 15. Graceful Degradation Before/With Shedding

Reduce expensive optional work:

- Disable recommendations/personalization
- Return smaller pages
- Use cache/approximation
- Pause batch jobs
- Reduce media quality

If the reduced core still exceeds capacity, shed requests. Degradation reduces cost per request; shedding reduces request count.

## 16. Rate Limiting vs Load Shedding

### Rate limiting

- Planned quota over time
- Usually keyed by user/tenant/API/IP
- Enforces fairness/product/security policy

### Load shedding

- Adaptive response to current saturation
- Based on capacity, priority, deadline, and cost
- Protects system survival/goodput

Both should reject before expensive work and give sensible client behavior.

## 17. Autoscaling vs Load Shedding

Autoscaling is delayed and may fail because of:

- Startup/warmup time
- Quotas or unavailable capacity
- Database/third-party bottleneck
- Metric delay
- Traffic rises faster than scale

Load shedding protects the system until capacity arrives and remains necessary at maximum capacity.

## 18. Circuit Breaker vs Load Shedding

- Circuit breaker stops calls to a specific unhealthy dependency based on recent failures.
- Load shedding rejects incoming work because the current system/request path is overloaded.

An overloaded service can shed before it calls dependencies; its callers may also open circuits if it remains unhealthy.

## 19. Bulkhead vs Load Shedding

Bulkheads reserve/limit resource pools. When a bulkhead is full, its admission rejection is a form of localized load shedding.

Separate pools let the service shed optional traffic while preserving critical traffic.

## 20. Retry Behavior

Bad client behavior can defeat shedding. Responses should indicate:

- `429` for quota/throttling semantics
- `503` for temporary capacity/unavailability
- `Retry-After` when there is a meaningful estimate

Clients must use bounded exponential backoff with jitter and a retry budget. Sometimes the correct instruction is not to retry within the original request deadline.

## 21. Edge, Gateway, and Service Shedding

### Edge

Blocks obvious abuse/geographic/size patterns cheaply.

### Gateway

Uses identity, endpoint, and broad quotas.

### Service

Knows operation cost, dependency condition, priority, and deadline.

### Dependency client

Uses bulkhead/circuit breaker to shed calls to one resource.

Layer controls so traffic rejected upstream never reaches expensive downstream work.

## 22. Database Protection

When the database saturates:

- Cap application DB concurrency/connection pool
- Reject expensive reports
- Route safe reads to replicas/cache
- Reduce page/result size
- Pause background scans/backfills
- Apply query/lock deadlines

Adding application instances can worsen database overload by adding connections and requests.

## 23. Queue and Stream Protection

For asynchronous work:

- Stop/pause low-priority producers where possible
- Bound backlog by age/bytes/count
- Expire obsolete events only if semantics allow
- Move poison work to quarantine/DLQ
- Allocate consumer capacity by priority
- Scale consumers without overwhelming dependencies

Durable queue absorbs a finite burst; it does not create infinite processing capacity.

## 24. Admission Control Placement

Preserve a small reserved path for:

- Health checks
- Leader/lease renewal
- Cancellation
- Recovery/control operations
- Authentication needed for prioritization

If health checks share a saturated worker pool, the load balancer may remove every instance and worsen the incident.

## 25. Fairness

Global random shedding may disproportionately affect small tenants while a large tenant dominates arrivals.

Use:

- Per-tenant floors/ceilings
- Weighted fair queues
- Reserved critical tier
- Separate bulkheads
- Maximum concurrency per identity

Fairness policy should match paid tier and business criticality without allowing one tenant to collapse shared service.

## 26. Multi-Region Overload

Regional evacuation shifts load and may overload the survivor.

Prepare with:

- Surviving-site capacity target
- Traffic priorities and regional quotas
- Degraded regional mode
- Gradual routing weights
- Local admission decisions
- Dependency/quota validation

Do not shift 100% traffic before confirming the destination can accept it.

## 27. Recovery

After load falls or capacity returns:

- Increase admission gradually
- Keep retry limits active
- Drain queues by age/priority
- Discard obsolete work safely
- Re-enable optional features in stages
- Watch tail latency and dependency saturation

Rapidly reopening can cause another collapse.

## 28. Error Budget and Business Policy

Shedding is an explicit choice about which requests fail so more important work succeeds. Define with product owners:

- Critical journeys/tenants
- Acceptable rejection rate
- Fairness and compliance requirements
- User-visible response/retry behavior
- Maximum degraded duration

Do not let implementation order accidentally determine business priority.

## 29. AWS-Oriented Examples

- AWS WAF and API Gateway can reject traffic at edge/gateway boundaries.
- Application Load Balancer distributes accepted traffic but does not understand every business priority.
- SQS can buffer asynchronous bursts, while consumer concurrency protects databases/providers.
- Auto Scaling adds capacity, while application admission/load shedding protects during the delay and at limits.

Provider services are controls, not a substitute for end-to-end overload policy.

## 30. Observability

Measure:

- Offered load, accepted load, and goodput
- Shed count/rate by reason, priority, tenant, operation
- In-flight concurrency and queue age/depth
- CPU/memory/event-loop/pool/dependency saturation
- Deadline-expired work
- Retry volume and amplification
- Core-journey success and latency
- Recovery/reopen rate and oscillation

Metrics should distinguish policy rate-limit rejection from overload shedding.

## 31. Testing

Load-test beyond the knee of the capacity curve:

- Sudden spike and sustained overload
- Slow dependency that increases service time
- Retry storm
- Noisy tenant/expensive request mix
- Queue expiry and cancellation
- Autoscaling delay/quota failure
- Region evacuation
- Priority fairness and health/control path
- Gradual recovery without oscillation

Verify goodput and critical SLO, not only total throughput.

## 32. Advantages

- Prevents overload collapse
- Preserves useful throughput and critical operations
- Bounds queues/resource occupancy
- Supports fair and predictable failure
- Provides time for scaling/recovery

## 33. Limitations and New Problems

- Intentionally rejects valid work
- Priority/cost estimation can be wrong
- Adaptive controls may oscillate
- Client retries can defeat protection
- Fairness and business policy are complex
- Requires realistic capacity and overload testing

## 34. Common Mistakes

- Accept everything into an unbounded queue
- Shed after expensive work is done
- Use CPU as the only overload signal
- Treat autoscaling as immediate/infinite
- Return retry guidance that synchronizes clients
- Let retries bypass admission
- No tenant/priority fairness
- Remove health/control traffic with user traffic
- Reopen all traffic instantly
- Measure throughput but not goodput/deadline success

## 35. Design Checklist

- What resource is the bottleneck?
- What is safe operating concurrency/rate?
- Which work is critical, optional, expensive, or expired?
- Where can rejection happen earliest?
- Are queues bounded and deadlines propagated?
- How is fairness enforced?
- What response/retry guidance is returned?
- Do retries pass through the same admission control?
- Can survivors handle failover traffic?
- How is admission restored gradually?
- Has the system been tested past saturation?

## 36. Interview Summary

Load shedding deliberately rejects work during overload to preserve goodput, critical traffic, and recovery. Admit based on concurrency, queue/deadline, cost, priority, and current dependency health; reject before expensive work. It complements rate limits, bulkheads, timeouts, circuit breakers, degradation, retry budgets, and autoscaling. Use bounded queues, protect control paths, return sensible retry semantics, ensure fairness, and test beyond saturation through recovery.

## 37. Popular Interview Questions

### 1. What is load shedding?

Expected answer points:

- Deliberate rejection/deprioritization when capacity cannot meet offered work.
- Preserves goodput, latency, critical work, and recovery.

### 2. Why can accepting every request reduce throughput?

Expected answer points:

- Queues/resource contention/timeouts/retries cause collapse.
- Expired work consumes resources without useful completion.

### 3. What is goodput?

Expected answer points:

- Correct useful completions within required latency/quality.
- More attempts/throughput do not necessarily mean more goodput.

### 4. Where should load shedding happen?

Expected answer points:

- As early as identity/priority/cost can be safely known.
- Layer edge, gateway, service, and dependency admission.

### 5. Which signals can trigger shedding?

Expected answer points:

- Concurrency, queue age/depth, deadline, tail latency, pools/dependencies.
- Use signals near the bottleneck, with hard safety limits.

### 6. Rate limiting vs load shedding?

Expected answer points:

- Planned identity/time quota versus adaptive current-capacity protection.
- Both may coexist and return different reason/metrics.

### 7. Why is autoscaling insufficient?

Expected answer points:

- Delayed, bounded by quotas/startup and downstream bottlenecks.
- Shedding protects before/at maximum capacity.

### 8. How should clients retry a shed request?

Expected answer points:

- Only when useful, honor bounded `Retry-After`, exponential backoff/jitter.
- Deadline and retry budget; no immediate retry storm.

### 9. How do you protect priority traffic fairly?

Expected answer points:

- Reserved bulkheads, tenant limits, weighted fairness, priority classes.
- Prevent spoofing and permanent starvation.

### 10. How would you test load shedding?

Expected answer points:

- Go beyond saturation with spikes, slow dependency, retry storm, noisy tenant.
- Verify goodput/core SLO, queue bounds, fairness, and stable recovery.
