# Bottleneck Analysis

## 1. What a Bottleneck Is

A bottleneck is the stage or resource that currently limits end-to-end throughput, latency, or scalability.

In a pipeline:

~~~text
gateway:     20,000 RPS capacity
application: 15,000 RPS capacity
database:     8,000 RPS capacity
payment API: 10,000 RPS quota
~~~

The path cannot sustainably exceed the database's safe capacity of 8,000 RPS, even if application instances are added.

After the database is improved, another stage becomes the next bottleneck. Bottleneck analysis is iterative.

## 2. The Problem Before Systematic Analysis

When p99 rises, teams often guess:

- Add more application servers.
- Increase the database pool.
- Add a cache.
- Rewrite code.

These actions can waste money or worsen the failure. Increasing a connection pool may overload the database; adding application servers may create more database connections; caching may not help a write-heavy path.

Bottleneck analysis replaces intuition-only optimization with measured localization and controlled experiments.

## 3. Symptom vs Root Cause

Examples:

| Symptom | Possible root causes |
|---|---|
| High CPU | useful work, busy loop, serialization, retry storm, GC |
| High latency | queueing, downstream wait, lock, network, overload |
| Low CPU and low throughput | I/O wait, lock, pool, quota, single thread |
| Database CPU high | expensive query, missing index, too many retries, traffic shift |
| Queue depth high | insufficient consumer capacity, poison retries, downstream slowdown |

A resource metric is evidence, not a complete diagnosis.

## 4. A Repeatable Analysis Method

1. Define the user-visible symptom and time window.
2. Confirm correctness, traffic, and workload mix.
3. Reproduce or isolate a representative case.
4. Map the complete critical path.
5. Split latency into queue and service/dependency time.
6. Compare demand, throughput, and saturation at each stage.
7. Form one testable hypothesis.
8. Change one variable or use a controlled experiment.
9. Verify user-level improvement and no regression.
10. Re-run to find the next bottleneck.

~~~mermaid
flowchart LR
    S["User symptom"] --> M["Map critical path"]
    M --> E["Collect evidence"]
    E --> H["Hypothesis"]
    H --> X["Controlled change"]
    X --> V["Verify end-to-end"]
    V -->|"Still limited"| M
~~~

## 5. Start with Workload Validity

Before blaming the system, verify:

- Target and achieved arrival rate
- Operation/read-write mix
- Payload and result sizes
- Key/tenant distribution
- Cache/data state
- Retry rate
- Background jobs
- Software/configuration version
- Geographic path
- Load-generator health

An unexpected workload shift can be the cause. For example, total RPS is unchanged but search traffic doubles.

## 6. RED, USE, and Golden Signals

### RED for request-driven services

- Rate
- Errors
- Duration

### USE for resources

- Utilization
- Saturation
- Errors

### Golden signals

- Latency
- Traffic
- Errors
- Saturation

Use them together:

~~~text
user latency rises
-> service queue time rises
-> database pool is saturated
-> database lock wait is high
-> trace/query evidence identifies one transaction path
~~~

Utilization says how busy a resource is. Saturation says work is waiting because the resource cannot immediately serve it.

## 7. Decompose Response Time

~~~text
response time =
  network/intermediary time
  + queue time
  + application CPU time
  + lock/pool wait
  + dependency time
  + response transfer
~~~

Instrument boundaries with:

- Server and client timers
- Queue/pool wait metrics
- Distributed traces
- Database query/lock telemetry
- Runtime profiles

Optimize the largest relevant part of the critical path, not the largest code function that happens to be visible.

## 8. Queueing Localizes Saturation

Queueing can occur at:

- Load balancer
- Server accept queue
- Worker/event-loop queue
- Thread pool
- Database connection pool
- Database lock
- Disk/device queue
- Queue broker partition
- External provider

Measure wait time and queue age at each boundary. An application CPU of 20% does not mean spare capacity if all workers wait for a database connection.

Bound queues. An unbounded queue hides the exact overload point and converts rejection into long latency and memory pressure.

## 9. CPU Bottlenecks

Evidence:

- CPU utilization or throttling approaches limit.
- Run queue grows.
- Throughput scales with added CPU.
- CPU profile shows hot code.
- Event-loop lag rises for a single-threaded runtime.

Possible causes:

- Inefficient algorithm
- Serialization/deserialization
- Compression/encryption
- Regex or parsing
- Excessive allocation and GC
- Busy polling
- Logging/telemetry
- Too many context switches

Actions:

- Profile representative load.
- Improve algorithm/data structure.
- Cache/precompute where correctness allows.
- Batch/vectorize work.
- Reduce copies/allocation.
- Move expensive noncritical work asynchronously.
- Scale across cores/instances if work is parallelizable.

High CPU can be healthy when goodput and latency objectives are met with headroom.

## 10. Memory and Garbage-Collection Bottlenecks

Evidence:

- Rising heap/RSS
- Frequent or long GC pauses
- Allocation rate increases
- Swapping or memory reclaim
- OOM kills/restarts
- p99 correlates with pauses

Investigate:

- Retained object growth
- Unbounded cache/buffer/queue
- Large payload copies
- Per-request allocation
- Native memory
- Fragmentation
- Too-large heap causing long collection

Use allocation profiles and heap snapshots carefully. A large heap snapshot can pause the process and consume additional memory.

## 11. Disk and Storage Bottlenecks

Evidence:

- IOPS or bandwidth at limit
- Device queue and wait time rise
- Read/write latency rises
- Cache hit falls
- Spill/temp files grow
- Compaction/checkpoint overlaps traffic

Actions depend on the dimension:

- Add/fix index to reduce I/O.
- Batch/sequentialize writes.
- Increase IOPS/bandwidth.
- Cache hot reads.
- Partition/shard.
- Move large blobs to object storage.
- Schedule or tune maintenance.
- Reduce write amplification.

More storage capacity in GB does not automatically provide more IOPS or lower latency.

## 12. Network Bottlenecks

Evidence:

- Link bytes or packets approach limit
- Retransmissions/errors rise
- Client latency exceeds server latency
- Connection/TLS setup dominates
- Cross-zone/Region path is slow
- Large response classes correlate with tails

Actions:

- Compress where CPU trade-off is acceptable.
- Reduce payload/chattiness.
- Batch requests.
- Reuse connections.
- Use CDN/edge caching.
- Co-locate dependent services/data.
- Increase network class/capacity.
- Avoid unnecessary cross-zone/Region transfer.

Measure both bytes per second and packets/requests per second.

## 13. Database Bottlenecks

Evidence:

- Query latency and queue wait rise.
- Connections/pool wait reach limit.
- CPU, IOPS, write log, locks, or replication lag saturate.
- Slow-query and trace data identify expensive operations.

Diagnostic order:

1. Confirm query and transaction mix.
2. Find top total-time queries, not only slowest single query.
3. Inspect execution plans and indexes.
4. Check locks and transaction scope.
5. Check pool wait versus database active work.
6. Check data/key skew.
7. Measure cache/buffer hit and I/O.
8. Optimize, then consider replicas/partitioning/scaling.

Increasing the pool is useful only when the database has spare capacity and pool wait is the actual limit.

## 14. Locks and Serialized Work

Evidence:

- Low overall utilization but low throughput
- High lock/mutex wait
- One thread or partition busy
- Throughput does not scale with instances/cores
- Tail grows with concurrency

Actions:

- Reduce critical-section size.
- Avoid I/O while holding locks.
- Partition lock/state by key.
- Use optimistic concurrency where suitable.
- Remove global coordination.
- Make operations independent.
- Batch carefully.

Serialized fractions limit speedup even when most work is parallel.

## 15. Pool Bottlenecks

Pools bound expensive resources:

- Database connections
- Threads/workers
- HTTP connections
- File handles
- Runtime task pools

Too small:

- Excessive pool wait despite spare downstream capacity.

Too large:

- Downstream overload, lock contention, memory use, context switching, and tail latency.

Tune with:

- In-use count
- Queue length/wait time
- Acquisition timeout
- Downstream saturation
- Operation latency and throughput

The right pool size maximizes useful throughput within latency and downstream safety constraints.

## 16. Cache Bottlenecks

Possible issues:

- Hot key saturates one node/core/network path.
- Memory pressure causes eviction churn.
- Cache miss storm overloads origin.
- Large values consume network and memory.
- Client connections or serialization are limiting.
- Cluster rebalancing shifts load.

Do not rely only on global hit ratio. Measure per-operation/key class, origin load, evictions, node skew, latency, and bandwidth.

## 17. External Dependency Bottlenecks

Evidence:

- Trace critical path dominated by external call.
- Provider throttles or quota errors.
- Connection queue grows.
- Retry traffic rises.

Options:

- Cache valid responses.
- Batch calls.
- Increase approved quota.
- Use asynchronous workflow.
- Set deadline/circuit breaker.
- Degrade optional functionality.
- Add provider redundancy when semantics and contracts allow.

You cannot optimize another organization's code, so isolation and product behavior matter.

## 18. Load Generator as Bottleneck

A test can report a false plateau because the generator exhausts:

- CPU or memory
- Network bandwidth
- Sockets/ephemeral ports
- Virtual users
- DNS/TLS capacity
- Data generation or response parsing

Evidence:

- Achieved rate below target
- Generator CPU/network saturated
- Dropped iterations
- Target system remains unsaturated

Distribute generators, use efficient protocol clients, pre-create data, and monitor the test harness.

## 19. Coordinated Omission

A closed client waits for a slow response and stops generating expected arrivals. It omits requests that would have queued during the pause.

This can hide both latency and the bottleneck's queue behavior.

Use an open arrival model when production arrivals are independent, and report target/achieved rate and dropped schedules.

## 20. Amdahl's Law and Optimization Value

If a function consumes 5% of request time, making it infinitely fast improves total latency by at most about 5%.

Prioritize:

~~~text
impact ~= frequency x cost x critical-path importance
~~~

Top total-time queries or functions often matter more than the single slowest rare sample.

Also consider business criticality: a small checkout path may deserve priority over a high-volume optional path.

## 21. Controlled Experiments

Examples:

- Double application instances while holding workload constant.
- Increase CPU but not memory.
- Disable one optional dependency.
- Route a small cohort to a query/index change.
- Increase a pool slightly while watching database saturation.
- Replace real dependency with a calibrated stub.
- Compare hot and cold cache.

Change one variable when possible. Confirm the predicted metric:

~~~text
hypothesis: database pool is too small while DB has spare capacity
prediction: larger pool reduces pool wait and latency without increasing DB saturation beyond limit
~~~

If the prediction fails, revise the hypothesis.

## 22. Real-World Diagnosis: Checkout p99

Symptom:

- Checkout p99 rises from 700 ms to 4 seconds at 1,500 RPS.
- Application CPU is only 35%.

Evidence:

1. Traces show 70% of time waiting before the inventory query.
2. Database pool is fully in use; acquisition p99 is 2.8 seconds.
3. Database CPU is 92%; lock wait rises.
4. Slow-query report shows an update scanning too many rows.

Wrong first action:

- Increase pool from 100 to 500. This sends more concurrent work to an already saturated database.

Correct path:

1. Fix index/query and reduce transaction scope.
2. Retest pool wait and database saturation.
3. Tune pool only after the database has measured headroom.
4. Add admission control to prevent unbounded checkout queueing.
5. Verify p99, goodput, and inventory correctness.

## 23. Optimization Trade-offs

| Optimization | Possible new problem |
|---|---|
| Cache | staleness, invalidation, stampede |
| Batch | added waiting, partial failure |
| Parallel calls | more downstream load, fan-out tail |
| Larger pool | downstream contention |
| More instances | shared bottleneck pressure |
| Denormalization | write complexity and consistency |
| Compression | CPU cost |
| Replicas | lag and routing |
| Sharding | skew and cross-shard operations |

Performance optimization is architecture trade-off management, not a free improvement.

## 24. AWS Example

An AWS investigation might correlate CloudWatch/OpenTelemetry service metrics and traces with ECS/EKS/EC2 CPU/throttling, RDS/Aurora Performance Insights, DynamoDB throttles, ElastiCache node skew, SQS age, storage/network metrics, and load-balancer latency.

The products provide evidence; the method remains symptom, critical path, saturation, hypothesis, controlled change, and end-to-end verification.

## 25. Bottleneck Checklist

- Define exact user symptom, scope, and objective.
- Validate workload and generator.
- Compare offered load, goodput, latency, and errors.
- Map the complete critical path.
- Split queue, processing, and dependency time.
- Inspect utilization, saturation, and errors for every stage.
- Check pools, locks, quotas, hot keys, retries, and background jobs.
- Use traces for path, profiles for code/runtime, metrics for prevalence.
- Form a falsifiable hypothesis.
- Change one variable and predict the result.
- Verify business correctness and end-to-end improvement.
- Re-test because the bottleneck will move.

## 26. Popular Interview Questions

1. **What is a bottleneck?**  
   Expected answer points: current limiting stage/resource for end-to-end throughput/latency; moves after optimization.
2. **How do you investigate high p99 latency?**  
   Expected answer points: scope/workload; queue versus service; traces; saturation/pools/locks/dependencies; hypothesis and test.
3. **What is the difference between utilization and saturation?**  
   Expected answer points: busy fraction versus work waiting due to unavailable capacity; both needed.
4. **Can low CPU mean the service has spare capacity?**  
   Expected answer points: not necessarily; I/O, lock, event loop, pool, quota, single partition, downstream wait.
5. **Why can increasing a DB connection pool worsen performance?**  
   Expected answer points: more concurrent DB work, locks/context/memory, overload; verify DB headroom.
6. **How do you prove a database is the bottleneck?**  
   Expected answer points: throughput plateau, query/pool/lock wait, saturation, traces, plan, controlled capacity/query change.
7. **What is coordinated omission?**  
   Expected answer points: waiting generator suppresses arrivals; hides queueing/latency; open model and achieved-rate checks.
8. **Why might adding application instances not improve throughput?**  
   Expected answer points: shared DB/cache/external/serialized bottleneck; may increase pressure.
9. **Metrics versus traces versus profiles for diagnosis?**  
   Expected answer points: prevalence/trend, causal request path, code/resource hot spots; use together.
10. **How does Amdahl's Law guide optimization?**  
    Expected answer points: serial/limited fraction bounds speedup; prioritize total critical-path cost.
11. **What should you inspect when throughput plateaus but latency rises?**  
    Expected answer points: bottleneck saturation, queues/pools, goodput/errors/retries, resource and dependency limits.
12. **Why must you retest after fixing a bottleneck?**  
    Expected answer points: next limiting stage emerges; workload behavior/trade-offs may change; verify objective/correctness.

