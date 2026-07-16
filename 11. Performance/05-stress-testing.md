# Stress Testing

## 1. What Stress Testing Is

Stress testing applies traffic beyond normal expected operating load to discover system limits, degradation behavior, failure modes, and recovery.

It answers:

- Where does the system stop meeting objectives?
- Which component is the first bottleneck?
- Does overload produce graceful rejection or cascading failure?
- What happens when autoscaling and quotas reach their limits?
- Does the system recover when load is reduced?

Some teams call a progressive test to complete failure a breakpoint test. Terminology varies; state the target workload and objective rather than relying only on the label.

## 2. The Problem Before Stress Testing

An average-load test proves expected demand can be served today. It does not reveal:

- Margin for unexpected growth
- Safe autoscaling limits
- Hard service or database quotas
- Collapse caused by retry amplification
- Queue and memory behavior after saturation
- Recovery after overload
- The next bottleneck after scaling

Production traffic eventually exceeds forecasts. Stress testing makes overload an engineered state instead of a surprise.

## 3. Load Testing vs Stress Testing

| Dimension | Load test | Stress test |
|---|---|---|
| Main goal | Validate expected traffic | Find limits and overload behavior |
| Load | Normal and expected peak | Beyond normal, often progressive |
| Pass focus | SLOs and correctness | Safe degradation, limit, and recovery |
| Typical outcome | Capacity evidence | Bottleneck and breaking-point evidence |
| Production suitability | Controlled tests may be possible | Usually isolated/nonproduction |

A stress test is not merely "a bigger load test." It deliberately explores the region where objectives fail.

## 4. Breaking Point, Knee, and Sustainable Limit

These are different:

- **Capacity knee:** latency/queueing begins to rise disproportionately.
- **SLO limit:** highest load that still meets stated objectives.
- **Breaking point:** errors, collapse, unbounded queueing, or loss of service.
- **Maximum observed throughput:** highest completion rate, which may violate latency or correctness.
- **Sustainable capacity:** continuously supportable goodput with required headroom and recovery behavior.

The breaking point is not the recommended production capacity.

## 5. Progressive Stress Profile

Use steps with holds:

~~~text
Baseline:       2,000 RPS for 10 min
Expected peak:  4,000 RPS for 15 min
Stress step 1:  5,000 RPS for 10 min
Stress step 2:  6,000 RPS for 10 min
Stress step 3:  7,000 RPS for 10 min
Recovery:       2,000 RPS for 15 min
~~~

~~~mermaid
flowchart LR
    B["Baseline"] --> P["Expected peak"]
    P --> S1["Stress step 1"]
    S1 --> S2["Stress step 2"]
    S2 --> S3["Stop at safety limit"]
    S3 --> R["Reduce load and verify recovery"]
~~~

Hold each step long enough to distinguish a transient scaling response from a stable limit.

## 6. Define Stop Conditions Before the Test

Do not discover safety policy during overload.

Examples:

- Critical business error rate exceeds 5%.
- Database storage or replication health is threatened.
- Queue age exceeds recoverable duration.
- Data corruption, duplication, or loss is detected.
- The generator cannot achieve the intended rate.
- A dependency enters an unsafe state.
- Production traffic or another team is affected.
- Maximum approved cost or load is reached.

Automate abort thresholds where possible, and keep a human operator for destructive or production-adjacent tests.

## 7. The Performance Curve

At each step, plot:

- Offered load
- Accepted rate
- Completed throughput
- Successful goodput
- p50/p95/p99 latency
- Errors, timeouts, and rejections
- Queue depth and age
- Resource and dependency saturation
- Retry traffic

Interpretation example:

| Offered RPS | Goodput | p99 | Errors | Observation |
|---:|---:|---:|---:|---|
| 4,000 | 3,995 | 300 ms | 0.1% | Healthy |
| 5,000 | 4,980 | 450 ms | 0.2% | Near knee |
| 6,000 | 5,300 | 2.5 s | 4% | DB saturated |
| 7,000 | 3,900 | 9 s | 30% | Retry-driven collapse |

At 7,000 offered RPS, completed useful work is lower than at 6,000. This is throughput collapse.

## 8. Graceful Degradation

Healthy overload behavior may include:

- Reject excess traffic quickly.
- Rate-limit by tenant or priority.
- Disable optional recommendation/personalization work.
- Serve cached or stale reads when allowed.
- Queue finite asynchronous work.
- Protect critical checkout/payment paths from lower-priority traffic.
- Preserve data integrity and idempotency.

The goal is not zero errors at impossible load. It is controlled behavior that preserves critical goodput and supports recovery.

## 9. Queue and Retry Failure

Unbounded queues delay failure:

~~~text
arrival rate > service rate -> queue grows -> latency rises -> clients time out
-> retries create more arrivals -> queue grows faster
~~~

Mitigations:

- Bounded queues
- Admission control
- End-to-end deadlines and cancellation
- Exponential backoff with jitter
- Retry budgets
- Idempotency and deduplication
- Load shedding before shared dependencies collapse

A queue is useful for a finite burst only when there is a recovery plan and enough storage.

## 10. Autoscaling Under Stress

Validate:

- Metric used to scale
- Detection and evaluation window
- Provisioning and application startup time
- Readiness and warm-up
- Maximum instance count
- Service quotas
- Downstream capacity
- Scale-in delay and connection draining

Scaling on CPU may be too late if the first limit is a database connection pool or queue age. Adding application instances may accelerate failure of a shared database.

## 11. Resource and Dependency Limits

Stress tests often reveal limits outside application CPU:

- Database maximum connections, locks, IOPS, write log
- Cache network bandwidth or hot key
- Queue partitions or consumer concurrency
- NAT/ephemeral ports and sockets
- Load-balancer/gateway quotas
- File descriptors and thread pools
- External API rate limits
- Disk space due to logs or spill files
- Telemetry pipeline capacity

Record both configured and observed limits. A hidden quota can look like an application bug.

## 12. Recovery Is Part of the Test

After reducing load, verify:

- Latency and errors return to baseline.
- Queues drain within the recovery objective.
- Autoscaling does not oscillate.
- Circuit breakers and health checks return to normal.
- Connection pools and worker counts are healthy.
- Retry traffic subsides.
- No messages, writes, or business actions were lost or duplicated.
- Replication lag catches up.
- Caches stabilize without another stampede.

A system that only recovers after manual restart has a different resilience profile from one that self-recovers.

## 13. Test Isolation and Data Safety

Stress testing may be destructive.

Use:

- Isolated accounts/projects and networks
- Disposable or restorable data
- Sandboxed external integrations
- Test payment/email/SMS providers
- Rate ceilings and emergency stop
- Backup and restore validation
- Owner notification and a runbook

Avoid destructive stress against production unless explicitly approved as a controlled game day with appropriate safeguards.

## 14. Real-World Example: Ticket Sale

Expected peak is 8,000 purchase attempts/second. The stress test ramps to 20,000.

Observed:

- At 9,000 RPS, database lock wait increases.
- At 11,000 RPS, clients retry timed-out purchases.
- At 13,000 RPS, physical attempts reach 19,000 RPS and goodput falls.
- Duplicate-payment protection remains correct.
- Queue recovery takes 45 minutes after traffic returns to normal.

Improvements:

1. Add admission control before the purchase database.
2. Use a waiting-room token to bound active buyers.
3. Return quick overload responses with retry guidance.
4. Enforce idempotency keys.
5. Separate browsing from purchase capacity.
6. Tune transaction scope and lock order.
7. Set a queue-age recovery objective.

New trade-offs:

- Some users wait or receive rejection.
- Fairness and token expiry need design.
- Reserved capacity costs more.
- Queue state becomes operationally important.

## 15. AWS Example

An AWS stress test might observe Application Load Balancer traffic, ECS/EKS/EC2 scaling, Lambda throttling, RDS/Aurora locks and connections, DynamoDB throttles, SQS age/backlog, and ElastiCache saturation.

Before high-volume tests, review cloud service quotas, provider testing policies, cost, generator bandwidth, and all shared dependencies. The architecture principle is cloud-neutral.

## 16. Stress-Test Checklist

- Define expected load, stress steps, and stop conditions.
- Use representative data and operation mix.
- Smoke-test the scenario first.
- Increase load progressively and hold each step.
- Measure goodput, not only request count.
- Observe queueing, retries, throttles, and every dependency.
- Validate graceful degradation and critical-path protection.
- Confirm autoscaling plus downstream capacity.
- Preserve correctness and idempotency.
- Include a recovery phase and recovery objective.
- Use isolated, authorized infrastructure.
- Record the knee, SLO limit, breaking point, and evidence separately.
- Turn findings into capacity or architecture actions.

## 17. Popular Interview Questions

1. **What is stress testing?**  
   Expected answer points: beyond expected load; find SLO limit, bottleneck, failure/degradation, and recovery.
2. **How is stress testing different from load testing?**  
   Expected answer points: expected behavior versus overload limits; pass criteria and risk differ.
3. **Is maximum throughput the same as safe capacity?**  
   Expected answer points: no; may violate latency/errors/correctness; sustainable capacity needs headroom.
4. **What is the capacity knee?**  
   Expected answer points: point where queueing/latency rises disproportionately as bottleneck saturates.
5. **Why use progressive steps?**  
   Expected answer points: locate threshold; observe steady state and autoscaling; safer diagnosis; stop before damage.
6. **What are good stress-test stop conditions?**  
   Expected answer points: data risk, critical error, unrecoverable queue, dependency health, approved load/cost, generator limit.
7. **What does graceful degradation mean under stress?**  
   Expected answer points: preserve critical goodput; quick rejection; optional feature reduction; bounded queues; data integrity.
8. **How can retries cause throughput collapse?**  
   Expected answer points: attempts amplify offered load; consume scarce capacity; timeouts trigger more retries; budgets/backoff/jitter.
9. **Why test recovery after reducing load?**  
   Expected answer points: backlog, lag, breakers, pools, autoscaling, and retry storms may keep system unhealthy.
10. **Can autoscaling solve every stress limit?**  
    Expected answer points: startup delay, max count, quotas, shared DB/cache/external bottlenecks, stateful limits.
11. **What evidence identifies the first bottleneck?**  
    Expected answer points: throughput plateau; queue/wait; saturation; traces/profiles; one-variable experiment.
12. **Would you stress-test production?**  
    Expected answer points: rarely and controlled; approvals, game day, low-risk window, aborts, isolation, rollback, operators.

