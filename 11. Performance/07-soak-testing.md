# Soak Testing

## 1. What Soak Testing Is

Soak testing, also called endurance testing, runs a representative workload for an extended period to discover performance and reliability degradation that short tests cannot reveal.

Depending on the system, "extended" may mean several hours, overnight, multiple days, or long enough to cross important operational cycles.

It answers:

- Does memory or resource usage grow over time?
- Do queues drift upward even when short tests look stable?
- Do scheduled jobs or rotations interfere with traffic?
- Does latency gradually degrade?
- Can the system remain healthy across credential, cache, and connection lifecycles?

## 2. The Problem Before Soak Testing

A 15-minute load test can pass while the production system fails after 12 hours due to:

- A small memory leak
- Unclosed sockets or file descriptors
- Database connection leakage
- Log or temporary-file growth
- Queue arrival rate being slightly higher than completion rate
- Cache fragmentation or churn
- Database table/index bloat
- Compaction, checkpoint, or backup cycles
- Token/certificate renewal bugs
- Daily batch jobs overlapping peak traffic

Soak testing makes time a test dimension.

## 3. Soak vs Other Performance Tests

| Test | Load shape | Main question |
|---|---|---|
| Load | Expected level for moderate duration | Are normal objectives met? |
| Stress | Progressive beyond-normal load | Where does behavior fail? |
| Spike | Sudden rise/fall | Can transient surge be handled? |
| Soak | Representative sustained load | Does behavior degrade over time? |

A soak test does not normally require extreme load. High but representative load can accelerate symptoms, but an unrealistic level may reveal only ordinary overload.

## 4. Choose Duration from Failure Cycles

Do not choose "8 hours" only because it is convenient. Include relevant cycles:

- Garbage-collection and heap growth period
- Cache expiration and refresh
- Database checkpoint/compaction/vacuum
- Log rotation and export
- Backup and snapshot
- Credential/token refresh
- Certificate reload
- Autoscaling and scheduled scaling
- Daily/weekly batch
- Deployment or instance replacement
- Data retention and cleanup job

If a failure appears after three daily cycles, a six-hour test cannot validate it.

## 5. Workload and Environment Stability

To detect a time trend, keep the workload controlled:

- Stable arrival rate and operation mix
- Representative data distribution
- Known background jobs
- Versioned deployment and configuration
- Stable generator capacity
- Consistent telemetry collection

Some variation should be intentional, such as day/night traffic cycles. Record it so a workload change is not mistaken for a leak.

## 6. Memory Leak Example

Suppose each request accidentally retains 200 bytes:

~~~text
request rate = 2,000 requests/second
retained memory = 200 bytes/request
growth = 400,000 bytes/second
       ~= 1.44 GB/hour
~~~

A ten-minute test adds about 240 MB and may pass. A four-hour test can exhaust a 4-8 GB process.

Symptoms:

- Heap baseline after full garbage collection rises.
- Garbage collection becomes more frequent/longer.
- p99 latency rises.
- Container restarts or is killed.

The important signal is the long-term post-GC baseline, not only a sawtooth heap graph.

## 7. Resource Leaks

Track counts and limits over time:

- Heap and resident memory
- Object/allocation classes
- File descriptors
- TCP connections and sockets
- Database connections
- Threads/workers
- Timers/listeners
- Temporary files
- Disk space and inodes
- Queue consumers and leases

A resource can leak slowly even when CPU and average latency are initially normal.

## 8. Queue Drift

If arrival and completion rates are close, a tiny deficit accumulates.

~~~text
arrival = 10,000 messages/second
completion = 9,990 messages/second
deficit = 10 messages/second
one day backlog = 864,000 messages
~~~

A short test may show a nearly flat queue. Measure:

- Arrival and completion rate
- Queue depth
- Oldest-message age
- Processing latency
- Retry/redelivery rate
- Partition-level lag

The system is at steady state only if backlog and age remain bounded for the intended cycle.

## 9. Database and Storage Degradation

Long-running workload may cause:

- Table and index growth
- Dead rows/tombstones
- Write amplification
- Compaction or vacuum pressure
- Checkpoint spikes
- Replication lag
- Lock buildup
- Temporary spill files
- Storage capacity or IOPS saturation
- Slow queries due to changing statistics/data distribution

Use production-scale data volume where possible. A database with 1,000 rows will not reproduce behavior at one billion rows.

## 10. Cache and Runtime Evolution

Over time:

- Cache hit ratio may rise during warm-up.
- Evictions and fragmentation may later increase.
- Hot keys may shift.
- TTL waves may synchronize.
- Just-in-time compilation may improve code.
- Heap fragmentation may degrade allocation.
- Background compaction may cause periodic tails.

Distinguish:

- Expected warm-up trend
- Stable periodic cycle
- Unbounded degradation

Do not label every rising graph as a leak. Prove that the resource is not released and correlate it with retained objects or handles.

## 11. Test Phases

~~~mermaid
flowchart LR
    S["Smoke"] --> W["Warm up"]
    W --> B["Record stable baseline"]
    B --> H["Long hold"]
    H --> C["Cross operational cycles"]
    C --> R["Reduce load and verify recovery"]
    R --> P["Profile and compare trends"]
~~~

Recommended process:

1. Validate script and correctness at minimal load.
2. Warm caches, connections, and runtime.
3. Establish the expected steady baseline.
4. Hold the target workload through relevant cycles.
5. Capture profiles/snapshots at planned intervals.
6. Stop on safety conditions.
7. Observe recovery and cleanup.

## 12. Trend and Slope Analysis

A soak test is about changes over time, not one final average.

For each important signal compare:

- Start of steady state
- Periodic intervals
- Before/after background cycles
- End of hold
- Recovery phase

Look for:

- Linear or accelerating growth
- Rising post-GC baseline
- Gradual p95/p99 increase
- Queue age slope
- Connection or descriptor count approaching limit
- Increasing retries or cache evictions
- Throughput/goodput decline at constant offered load

Use graphs with the full duration and shorter zoomed windows. A long window can hide short periodic spikes.

## 13. Correctness Over Time

Repeated execution can reveal:

- Duplicate processing after lease expiration
- Lost messages during consumer restart
- Idempotency record expiration too early
- Sequence/order problems
- Accumulating reconciliation differences
- Session/token renewal failure
- Stale caches after repeated updates
- Numeric drift or aggregation errors

Periodically verify durable business state, not only HTTP status.

## 14. Cost and Operational Safety

Soak tests can be expensive:

- Long-running compute and database capacity
- Load generator fleet
- Large telemetry volume
- Network transfer
- Third-party calls
- Test data storage

Control cost without destroying evidence:

- Keep high-cardinality logs sampled/limited.
- Preserve aggregate metrics and selected traces.
- Estimate telemetry retention before the run.
- Stub unapproved third parties.
- Use disposable environments and cleanup automation.
- Set budget and resource stop conditions.

Do not turn off the signals needed to diagnose the expected failure.

## 15. Profiling During a Soak Test

For suspected CPU or memory degradation:

1. Capture a baseline profile after warm-up.
2. Capture another before degradation.
3. Capture one during the symptom.
4. Compare allocation, retained objects, hot paths, and resource counts.

Profiling has overhead. Use sampling, limited windows, representative instances, and production-safe controls.

Heap snapshots can pause a process and require substantial memory. Prefer an isolated instance or controlled environment when the impact is unknown.

## 16. Recovery and Restart Behavior

After the hold:

- Reduce or stop offered load.
- Confirm queues drain.
- Confirm memory/resources return where expected.
- Verify scheduled cleanup.
- Check whether only restart restores health.
- Restart/replace one instance if lifecycle behavior is part of the design.
- Reconcile all durable outcomes.

If restart is the only practical mitigation, document restart interval and user impact while fixing the root cause. A restart policy is containment, not proof that the leak is acceptable.

## 17. Real-World Example: Notification Consumer

A consumer processes 5,000 notifications/second. A 30-minute test passes.

During a 24-hour soak:

- Connection count increases by 20 per hour.
- Oldest-message age rises slowly after every credential refresh.
- At hour 16, the connection pool reaches its limit.
- Processing falls to 4,500/second and backlog accelerates.

Root cause:

- Failed refresh creates a new client without closing the old connection pool.

Fix and verification:

1. Close old clients during credential rotation.
2. Add a bounded client lifecycle.
3. Alert on connection-count trend and pool wait.
4. Repeat through at least two refresh cycles.
5. Verify queue age returns to baseline.

## 18. AWS Example

An AWS soak test might observe ECS/EKS task memory, Lambda concurrency behavior, RDS connections and storage, DynamoDB throttles, ElastiCache evictions, SQS oldest age, disk/log growth, credential rotation, backups, and scheduled jobs through CloudWatch/OpenTelemetry.

Managed services reduce operational work but do not remove application leaks, data growth, quotas, retries, or lifecycle interactions.

## 19. Soak-Test Checklist

- Choose duration from known resource and operational cycles.
- Use representative sustained load and production-scale data.
- Stabilize/record workload, environment, and generator.
- Include warm-up, baseline, long hold, and recovery.
- Track post-GC memory, handles, connections, disk, and queues.
- Observe latency/goodput trends, not only final aggregate.
- Cross cache expiry, credential, backup, compaction, and batch cycles.
- Verify durable correctness periodically.
- Plan safe profiling/snapshot intervals.
- Budget telemetry and infrastructure cost.
- Define safety stop conditions.
- Confirm recovery, cleanup, and reconciliation.
- Repeat after the fix through the relevant failure cycle.

## 20. Popular Interview Questions

1. **What is soak testing?**  
   Expected answer points: representative prolonged load; detects time/cycle-dependent degradation and resource leaks.
2. **How is soak testing different from load testing?**  
   Expected answer points: duration and stability trend versus expected capacity over moderate window.
3. **How do you choose soak duration?**  
   Expected answer points: failure history and cycles such as token refresh, backup, cache TTL, compaction, daily jobs.
4. **Which metrics reveal a memory leak?**  
   Expected answer points: rising post-full-GC heap baseline, RSS, allocation/retention, GC frequency/duration, restarts.
5. **Why is queue age important in a soak test?**  
   Expected answer points: small throughput deficit accumulates; depth may be workload-dependent; age maps to user delay.
6. **How do you distinguish cache warm-up from a leak?**  
   Expected answer points: bounded plateau versus unbounded growth; post-GC/resource release; profiles and repeated cycles.
7. **Why might a short test miss a 0.1% capacity deficit?**  
   Expected answer points: backlog slope initially small; accumulation over hours/days; compare arrival/completion and age.
8. **What operational cycles should a soak test include?**  
   Expected answer points: backups, rotation, expiry, compaction/vacuum, batch, logs, autoscaling, deployment/restart.
9. **How do you profile safely during soak testing?**  
   Expected answer points: sampling, limited window/instance, baseline and symptom captures, overhead and snapshot memory/pause.
10. **What does recovery validation include?**  
    Expected answer points: queues drain, latency/resources normalize, cleanup occurs, no lost/duplicate business outcomes.
11. **Can restarts be considered a fix for a leak?**  
    Expected answer points: containment only; capacity/user impact; diagnose and repair root cause; validate long cycle.
12. **What makes a soak test result comparable?**  
    Expected answer points: same build/config, workload, data, environment, generator, cycles, telemetry, and phase definitions.

