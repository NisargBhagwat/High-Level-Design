# Performance for High-Level System Design

System performance is the ability to complete useful work within latency, throughput, correctness, reliability, and cost requirements as demand changes.

"Make it fast" is not a requirement. An interview-ready design states:

~~~text
who performs which operation,
at what workload and payload,
within which latency/error objective,
under which peak and failure conditions,
at what sustainable cost.
~~~

This module is cloud-neutral. AWS services appear only as concrete examples.

## 1. Learning Path

### Stage 1: Measure User Experience and Work

1. [p50, p95, and p99 Latency](./01-latency-percentiles.md)
2. [Tail Latency](./02-tail-latency.md)
3. [Throughput and QPS](./03-throughput-and-qps.md)

Learn distributions, percentile traps, fan-out amplification, queueing, goodput, concurrency, and sustainable capacity.

### Stage 2: Validate Different Workload Risks

4. [Load Testing](./04-load-testing.md)
5. [Stress Testing](./05-stress-testing.md)
6. [Spike Testing](./06-spike-testing.md)
7. [Soak Testing](./07-soak-testing.md)

The same business scenario can be tested with different load shapes. The correct test depends on whether the risk is expected demand, overload, sudden transition, or long duration.

### Stage 3: Plan and Improve

8. [Capacity Planning](./08-capacity-planning.md)
9. [Bottleneck Analysis](./09-bottleneck-analysis.md)
10. [Profiling Basics](./10-profiling-basics.md)

Forecast all constrained resources, locate the actual limiting stage, inspect code/runtime activity, then verify the improvement end to end.

## 2. The Performance Mental Model

Use five connected questions:

| Dimension | Question |
|---|---|
| Latency | How long does one valid operation take, including the tail? |
| Throughput | How much useful work completes per unit time? |
| Correctness | Did the intended business outcome occur exactly as required? |
| Saturation | Which resource has work waiting because capacity is unavailable? |
| Cost | What resources and money are required per useful outcome? |

Performance is not simply maximizing throughput or minimizing one function's runtime.

A robust objective might be:

~~~text
At a peak of 5,000 logical checkout attempts/second,
99% complete within 800 ms,
technical error rate remains below 0.1%,
accepted orders are durable and not duplicated,
one Availability Zone may fail,
and cost remains within the approved budget.
~~~

## 3. From One Server to a Performance Engineering System

### Level 0: single request on one server

Measure one response and optimize obvious code.

**Problem:** no concurrency, tail, shared dependency, or production workload evidence.

### Level 1: latency distribution and throughput

Track p50/p95/p99, request rate, errors, and successful completion.

**Solves:** makes normal and slow experience visible.  
**New problem:** metrics show symptoms but do not prove capacity or cause.

### Level 2: representative load tests

Replay realistic journeys at expected traffic.

**Solves:** validates integrated behavior and regressions.  
**New problem:** expected load does not show overload, sudden transition, or time degradation.

### Level 3: stress, spike, and soak tests

Explore limits, transitions, and lifecycle failures.

**Solves:** engineers degradation and recovery.  
**New problem:** findings need a capacity and prioritization model.

### Level 4: capacity planning

Forecast demand, failure headroom, resource limits, queue drain, storage growth, quotas, and cost.

**Solves:** connects business growth to architecture.  
**New problem:** forecasts and benchmarks become stale.

### Level 5: continuous bottleneck analysis and profiling

Use production signals and repeatable tests to localize and verify improvements.

**Solves:** adapts as traffic, data, code, and dependencies evolve.  
**New problem:** performance engineering requires ongoing ownership and governance.

## 4. Test-Type Decision Matrix

| Test | Load shape | Primary question | Typical failure found |
|---|---|---|---|
| Smoke | Minimal | Is the script/system basically valid? | Script, auth, data, basic correctness |
| Load | Expected average/peak | Do SLOs hold for normal demand? | Pools, DB, cache, integrated limits |
| Stress | Progressive beyond normal | Where is the knee/limit and how does it fail? | Saturation, retries, collapse, quotas |
| Breakpoint | Progressive until defined break | What is the maximum/breaking point? | Hard limit and failure mode |
| Spike | Sudden rise/fall | Can capacity react to a surge? | Scaling lag, cold path, stampede |
| Soak | Representative long hold | Does it degrade over time/cycles? | Leaks, drift, bloat, rotation/expiry |

Choose the test from the risk:

~~~mermaid
flowchart TD
    Q["What risk are we validating?"] --> N{"Expected traffic?"}
    N -->|"Yes"| L["Load test"]
    N -->|"No"| O{"Beyond safe load?"}
    O -->|"Yes"| S["Stress / breakpoint test"]
    O -->|"No"| R{"Sudden transition?"}
    R -->|"Yes"| P["Spike test"]
    R -->|"No"| T{"Long-duration degradation?"}
    T -->|"Yes"| K["Soak test"]
    T -->|"No"| X["Clarify risk and workload"]
~~~

Tests overlap, but one huge mixed test is harder to diagnose. Reuse business scenarios with separate, explicit load profiles.

## 5. Core Terms That Must Not Be Mixed

| Term | Meaning |
|---|---|
| Service time | Active processing time at a resource |
| Queue time | Waiting before resource/service begins |
| Response time | Queue plus service and other elapsed waits |
| Arrival/offered rate | Work attempted by callers |
| Accepted rate | Work admitted by system |
| Throughput | Work completed per unit time |
| Goodput | Correct useful work completed within objective |
| Concurrency | Work simultaneously in the system |
| Utilization | Fraction of a resource busy |
| Saturation | Work waits because resource capacity is unavailable |
| Capacity | Sustainable load within all stated objectives |
| Breaking point | Load where failure/collapse criterion is reached |

Interview answers become ambiguous when "RPS" is used for attempted, successful, and useful work without distinction.

## 6. Essential Equations

### Little's Law

For a stable system:

~~~text
L = lambda x W
~~~

- L: average in-flight work
- lambda: average arrival/completion rate
- W: average time in the system

At 2,000 RPS and 250 ms:

~~~text
L = 2,000 x 0.25 = 500 concurrent requests
~~~

### Fan-out tail probability

If each of N required calls independently has slow probability p:

~~~text
P(at least one slow) = 1 - (1 - p) ^ N
~~~

The independence assumption may be optimistic because shared failures create correlation.

### Instance count

~~~text
base instances = ceil(peak demand / measured safe capacity per instance)
~~~

Then add explicit failure, deployment, skew, and scaling-delay headroom.

### Queue growth

~~~text
backlog growth rate = arrival rate - completion rate
backlog added = growth rate x duration
~~~

### Queue drain

~~~text
drain rate = processing capacity - continuing arrival rate
drain time = backlog / drain rate
~~~

Drain rate must be positive.

### Network throughput

~~~text
bytes/second = operations/second x average bytes/operation
~~~

Plan peak and high-percentile payload sizes, protocol overhead, retries, and replication.

### Scaling efficiency

~~~text
efficiency = measured scaled throughput / ideal linear throughput
~~~

Shared and serialized stages usually make scaling sublinear.

## 7. Percentile Rules

1. p99 means about 99% are at or below the value; it is not the maximum.
2. Always state operation, boundary, window, count, segment, and error policy.
3. Never average percentiles across servers or windows.
4. Aggregate raw observations or compatible histogram distributions.
5. Separate successful and failed latency.
6. Track errors and business completion with latency.
7. High percentiles need enough observations.
8. Compare client and server measurements.
9. Watch for coordinated omission in load generators.
10. Place histogram buckets around meaningful SLO thresholds.

## 8. Why Tail Latency Becomes an Architecture Problem

One request may depend on many branches:

~~~mermaid
flowchart LR
    U["User"] --> G["Gateway"]
    G --> O["Order service"]
    O --> I["Inventory"]
    O --> P["Payment"]
    O --> F["Fraud"]
    O --> N["Notification"]
    I --> D1[("Inventory DB")]
    P --> D2["Payment provider"]
    F --> D3[("Feature store")]
~~~

If every branch is required and serial timeouts stack, one slow dependency controls user latency.

Tail-aware tools:

- Parallelize only independent calls.
- Remove unnecessary synchronous dependencies.
- Set and propagate end-to-end deadlines.
- Bound concurrency and queues.
- Isolate critical and optional traffic.
- Cache/precompute valid data.
- Return partial/stale results where product semantics allow.
- Use delayed, budgeted hedges for suitable idempotent reads.
- Load-shed before shared dependencies collapse.
- Remove variance at the source.

Each tool introduces cost, staleness, duplicate work, complexity, or partial results. State the trade-off.

## 9. Workload Modeling Framework

Build a workload vector:

~~~text
operation | arrival rate | concurrency | payload/result
read/write | cache state | key distribution | fan-out
geography | think time | retry behavior | background work
~~~

Sources:

- Production telemetry
- Business forecasts and campaign plans
- Product analytics
- Incident history
- Dependency quotas/contracts
- Data growth and retention

Avoid:

- One endpoint standing in for the entire product
- Uniform keys when production has hot keys
- One payload size
- Unrealistic permanent warm cache
- Ignoring writes and side effects
- Fixed users when independent arrivals continue during slowdown

## 10. Open vs Closed Workload Selection

### Closed model

Fixed virtual users wait for completion, often followed by think time.

Use for a genuinely bounded concurrent population. Risk: slowdown lowers generated traffic and can omit the impact of continuing arrivals.

### Open model

Schedules arrivals independently at a target rate.

Use for APIs/events/large populations whose new work continues during slowdown. Risk: requires enough generator concurrency and may drop scheduled iterations if undersized.

Report:

- Target and achieved rate
- Dropped iterations
- Generator CPU/memory/network
- In-flight concurrency

## 11. Performance Test Architecture

~~~mermaid
flowchart TB
    C["Test controller"] --> G1["Load generator A"]
    C --> G2["Load generator B"]
    C --> G3["Browser cohort"]
    G1 --> E["Gateway / system under test"]
    G2 --> E
    G3 --> E
    E --> S["Services"]
    S --> D[("Databases / caches / queues")]
    O["Metrics / traces / profiles / logs"] --> A["Analysis and report"]
    G1 --> O
    G2 --> O
    G3 --> O
    E --> O
    S --> O
    D --> O
~~~

The load generator is part of the measured system. If it cannot achieve the arrival schedule, target results are invalid.

For websites, most backend load can be protocol-level while a smaller browser cohort measures rendering and user behavior.

## 12. Universal Test Lifecycle

1. Define risk and measurable acceptance criteria.
2. Derive representative workload and data.
3. Choose environment and document differences from production.
4. Add correctness checks and business invariants.
5. Instrument the whole path and generator.
6. Smoke-test the script at minimal load.
7. Warm up intentionally.
8. Execute the chosen load profile with stop conditions.
9. Observe recovery and reconcile durable state.
10. Analyze against baseline and form bottleneck hypotheses.
11. Make one justified change.
12. Repeat under comparable conditions.

## 13. Performance Acceptance Criteria

A complete gate includes:

~~~text
Workload:
  4,000 logical product reads/s
  200 checkouts/s
  representative payload, keys, and regions

User outcomes:
  product-read p99 < 300 ms
  checkout p99 < 900 ms
  technical error rate < 0.1%

Business correctness:
  every accepted checkout produces exactly one durable order
  no oversold inventory

System health:
  queue oldest age < 10 s
  no unbounded resource growth
  no dependency exceeds safe limit

Resilience:
  one-zone failure and recovery behavior meet objectives
~~~

Peak RPS alone is not a pass condition.

## 14. Bottleneck Investigation Framework

Use this order:

1. **Verify the workload.** Mix, payload, retries, keys, cache, generator.
2. **Verify the symptom.** User latency, errors, goodput, time window.
3. **Map the path.** Required, optional, serial, parallel, and async stages.
4. **Split time.** Queue, CPU, lock, pool, dependency, network.
5. **Inspect saturation.** Compute, memory/GC, disk, network, DB, cache, queues, quotas.
6. **Use traces.** Find critical path and affected cohorts.
7. **Use profiles.** Attribute code/runtime cost after localizing component.
8. **Form a falsifiable hypothesis.**
9. **Change one variable.**
10. **Verify end-to-end and retest.**

The optimization cycle continues because improving one stage reveals the next constraint.

## 15. Profiling Selection Guide

| Symptom | First profiling/evidence direction |
|---|---|
| CPU high | Sampling CPU profile and event-loop/run-queue evidence |
| Latency high, CPU low | Traces, pool/lock/I/O wait, wall/off-CPU evidence |
| Memory grows | Heap/native split, allocation profile, snapshots/retaining paths |
| GC pauses | Allocation rate, heap baseline, object lifetime |
| Low scaling efficiency | Locks, serialized stages, shared dependencies |
| Database dominates | Query plan/total time, locks, connections, I/O |

Use metrics to determine prevalence, traces to locate the distributed path, and profiles to inspect the selected process.

## 16. Capacity Planning Framework

For each component, record:

| Field | Example |
|---|---|
| Demand unit | checkout transactions/second |
| Current peak | 1,000 TPS |
| Forecast peak | 1,600 TPS |
| Safe measured capacity | 2,000 TPS |
| Failure capacity | 1,400 TPS after one-zone loss |
| Autoscale reaction | 150 seconds |
| Quota/hard limit | 2,500 TPS |
| Lead time | 10 business days |
| Degradation | waiting room and optional-feature shedding |
| Owner/action | increase DB capacity before launch |

Plan compute, database, cache, queue, storage, network, telemetry, and external dependencies. Overall capacity is limited by the smallest safe stage on the required path.

## 17. End-to-End Example: Flash-Sale Checkout

### Requirements

~~~text
Normal peak: 1,500 checkout attempts/s
Event peak: 8,000 attempts/s within 30 seconds
p99 admitted checkout latency: < 1 second
Technical error rate for admitted traffic: < 0.1%
No duplicate payment or oversold inventory
One Availability Zone may fail
~~~

### Initial architecture

~~~mermaid
flowchart LR
    U["Users"] --> CDN["CDN"]
    CDN --> G["Gateway / load balancer"]
    G --> C["Checkout instances"]
    C --> R[("Redis cache")]
    C --> DB[("Order and inventory DB")]
    C --> P["Payment provider"]
    C --> Q["Event queue"]
    Q --> N["Notification workers"]
~~~

### Measured limits

| Component | Safe capacity |
|---|---:|
| Gateway | 30,000 RPS |
| Checkout compute | 12,000 RPS with healthy DB |
| Inventory transaction path | 4,500 TPS |
| Payment provider approved quota | 5,000 TPS |
| Queue producers | 20,000 events/s |

The checkout is limited by the inventory transaction path at 4,500 TPS, not compute.

### What each test reveals

- **Load test at 1,500/s:** validates normal p99, correctness, and stable queues.
- **Stress test:** finds lock-wait knee near 4,000/s and collapse near 5,200/s.
- **Spike test to 8,000/s:** shows autoscaling and DB cannot activate fast enough.
- **Soak test:** finds idempotency records expire before delayed retries complete.

### Architecture response

1. Add admission/waiting-room control capped below safe purchase capacity.
2. Separate browse traffic from purchase capacity.
3. Pre-scale known event capacity.
4. Optimize inventory transaction/index/lock order.
5. Require idempotency keys for payment/order.
6. Use bounded retries with jitter and propagated deadlines.
7. Queue notifications asynchronously.
8. Preserve failure headroom or reduce admission during zone loss.
9. Show product-approved status to waiting/rejected users.

### New problems

- Waiting-room fairness and token expiry
- Capacity reservation cost
- Idempotency retention/storage
- Queue reconciliation
- More complex operational controls

A strong interview answer names both improvement and the new trade-off.

## 18. Performance and Reliability Interaction

Performance failures often become reliability failures:

~~~text
slowness -> queueing -> timeouts -> retries -> more load
-> saturation -> errors -> cascading failure
~~~

Reliability controls that affect performance:

- Timeouts and deadlines
- Retry budgets, exponential backoff, and jitter
- Circuit breakers
- Bulkheads/isolation
- Rate limiting and admission control
- Load shedding
- Graceful degradation
- Failover capacity

Performance testing should verify these controls under pressure, not disable them for a cleaner benchmark.

## 19. Common Interview Mistakes

- Giving only average latency
- Treating p99 as the maximum
- Averaging percentiles
- Saying QPS without defining useful operation/success
- Ignoring payload and workload mix
- Assuming application horizontal scaling fixes a database bottleneck
- Treating queues as infinite throughput
- Treating autoscaling as instantaneous
- Omitting the load generator
- Testing only status codes, not business outcomes
- Calling maximum observed throughput safe capacity
- Ignoring failure and recovery
- Optimizing code before locating the critical path
- Giving a solution without its new problem/trade-off

## 20. Interview Answer Method

When asked to improve or test performance:

1. **Clarify the operation and user.** Read, write, search, stream, batch?
2. **Quantify the requirement.** Peak arrivals, payload, p95/p99, errors, correctness, region/failure.
3. **Draw the critical path.** Mark serial, parallel, optional, and async work.
4. **Define measurements.** Client/server latency, goodput, queues, saturation, dependencies.
5. **Identify likely limits, but call them hypotheses.**
6. **Choose the test profile from the risk.**
7. **Describe controlled diagnosis and safety.**
8. **Propose the smallest evidence-based change.**
9. **State trade-offs and new failure modes.**
10. **Verify with repeatable tests, recovery, and production signals.**

This method is stronger than listing caches, replicas, and queues without connecting them to a measured problem.

## 21. Test Plan Template

~~~text
Business journey and risk:
Performance/correctness requirements:
Expected, peak, failure, and growth workload:
Operation/payload/key/geography mix:
Open or closed arrival model and reason:
Environment/build/topology/data:
Cache and starting state:
Third-party/stub policy:
Test type, phases, duration, and repetitions:
Target and achieved load:
Pass/fail and automatic stop conditions:
Signals from client, generator, services, and dependencies:
Data cleanup/reconciliation:
Cost and safety approvals:
Recovery checks:
Baseline comparison and report owner:
~~~

## 22. Test Report Template

~~~text
Decision requested:
Test date/build/configuration:
Environment and production differences:
Workload model and evidence source:
Target versus achieved load:
Latency distribution and threshold counts:
Errors, timeouts, rejection, and goodput:
Business correctness:
Queue, pool, and resource saturation:
Autoscaling and dependency behavior:
Recovery and reconciliation:
Bottleneck evidence and confidence:
Limitations/confounders:
Baseline comparison:
Recommended action, trade-off, owner, and deadline:
~~~

## 23. Production Performance Checklist

- User-facing p50/p95/p99 or threshold distributions exist.
- Latency boundaries, counts, and error policy are explicit.
- Offered load, throughput, and goodput are distinct.
- Queue and pool wait are measured.
- Workload/payload/key/cache mix is observable.
- Critical paths have traces and deadlines.
- Major resources expose utilization, saturation, and errors.
- Retries and duplicate attempts are visible and budgeted.
- Capacity includes growth, failure, scaling delay, and recovery.
- Quotas and increase lead times have owners.
- Average load tests run regularly.
- Stress/spike/soak tests run based on risk and change.
- Test generators and third parties are controlled.
- Profiling access and sensitive artifacts are governed.
- Every optimization is verified end to end.

## 24. Further Reading

- [Grafana k6 load-testing website guidance](https://grafana.com/docs/k6/latest/testing-guides/load-testing-websites/)
- [Grafana k6 automated performance-testing guidance](https://grafana.com/docs/k6/latest/testing-guides/automated-performance-testing/)
- [Grafana k6 glossary](https://grafana.com/docs/k6/latest/reference/glossary/)
- [AWS Well-Architected: Performance Efficiency](https://docs.aws.amazon.com/wellarchitected/latest/framework/a-performance-efficiency.html)
- [AWS Well-Architected: Test scalability and performance requirements](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_test_non_functional.html)
- [Node.js command-line profiling options](https://nodejs.org/api/cli.html)
- [Node.js Inspector API](https://nodejs.org/api/inspector.html)

## 25. Popular Interview Questions

1. **How do latency and throughput differ?**  
   Expected answer points: time per operation versus useful work/time; related through concurrency/queueing but not interchangeable.
2. **What do p50, p95, and p99 mean?**  
   Expected answer points: rank distribution; p50 median; percent at/below; p99 not maximum; state scope/window/count.
3. **Why does fan-out amplify tail latency?**  
   Expected answer points: slowest required branch controls completion; probability compounds; failures may be correlated.
4. **What is the difference between arrival rate, throughput, and goodput?**  
   Expected answer points: attempted, completed, and correct timely useful work; retries/errors distinguish them.
5. **Explain Little's Law in system design.**  
   Expected answer points: L equals lambda times W; stable average; estimates in-flight concurrency and resource need.
6. **Load, stress, spike, and soak testing differences?**  
   Expected answer points: expected level, overload limit, sudden transition, long duration; state workload shape and goal.
7. **How do you model production traffic?**  
   Expected answer points: journeys, operation/read-write mix, arrivals/concurrency, payload/keys, cache, geography, retries, background work.
8. **What is coordinated omission?**  
   Expected answer points: waiting client suppresses scheduled arrivals; understates queue/latency; open model and achieved-rate evidence.
9. **How do you identify a bottleneck?**  
   Expected answer points: validate workload; map critical path; split queue/service; saturation; traces/profiles; controlled hypothesis.
10. **Why can adding servers make performance worse?**  
    Expected answer points: shared DB/cache/external bottleneck; connection/retry pressure; coordination and contention.
11. **How do you calculate safe capacity?**  
    Expected answer points: representative safe unit goodput under SLO; bottleneck minimum; peak; failure/scaling/skew headroom; tests.
12. **Why is autoscaling not instantaneous capacity?**  
    Expected answer points: metric/evaluation/provision/start/readiness/warm-up delay; quotas and downstream limits.
13. **Metrics, traces, and profiles: when do you use each?**  
    Expected answer points: prevalence/trend, distributed critical path, process code/resource attribution; complementary.
14. **How should a system behave beyond capacity?**  
    Expected answer points: bounded queues/concurrency, admission/rate limit, quick shedding, priority/degradation, correctness, recovery.
15. **How do you prove a performance improvement is real?**  
    Expected answer points: same representative before/after conditions; profile/benchmark; end-to-end goodput, latency, errors, correctness, cost, repeatability.

