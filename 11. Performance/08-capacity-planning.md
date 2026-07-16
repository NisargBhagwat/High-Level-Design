# Capacity Planning

## 1. What Capacity Planning Is

Capacity planning estimates how much compute, storage, network, database, cache, queue, and external-service capacity a system needs to meet demand and service objectives with appropriate headroom.

It connects:

~~~text
business forecast
-> workload forecast
-> resource demand
-> architecture capacity
-> cost and scaling plan
~~~

The output is not merely an instance count. It is a set of assumptions, limits, failure scenarios, scaling actions, and validation evidence.

## 2. The Problem Before Capacity Planning

Without capacity planning, teams react after:

- A product launch overloads the database.
- An Availability Zone failure removes one-third of capacity.
- Autoscaling reaches a quota.
- Storage fills faster than expected.
- A queue takes days to recover.
- A third-party API rejects traffic.
- Costs rise because every resource is heavily overprovisioned.

Autoscaling changes capacity over time, but it does not know future business events, remove startup delay, increase every downstream limit, or guarantee capacity during failure.

## 3. What It Solves and What It Adds

### What capacity planning solves

- Converts growth and peak demand into resource needs.
- Identifies the limiting component before production failure.
- Preserves failure and burst headroom.
- Informs budgets, reservations, quotas, and scaling.
- Produces timelines for data/storage growth.

### New problems

- Forecasts are uncertain.
- Benchmarks may not represent production.
- Resource demand can be nonlinear near saturation.
- Architecture and workload mix change.
- Extra headroom costs money.
- One plan quickly becomes stale.

Capacity planning is a recurring measurement process, not a yearly spreadsheet.

## 4. Define Demand in Business Terms

Start with business events:

- Daily/monthly active users
- Sessions per user
- Reads, writes, searches, uploads, and messages per session
- Payload sizes
- Retention duration
- Geographic distribution
- Expected growth
- Daily/weekly seasonality
- Marketing, launch, or holiday peaks
- Failover traffic

Example:

~~~text
2 million daily active users
x 20 product reads/user/day
= 40 million product reads/day
~~~

Average:

~~~text
40,000,000 / 86,400 ~= 463 reads/second
~~~

If peak is 8 times average:

~~~text
peak ~= 3,704 reads/second
~~~

Planning from the daily average alone would understate peak capacity by 8x.

## 5. Use a Workload Vector, Not One RPS Number

Capacity depends on work type:

~~~text
Workload = {
  product_reads: 4,000 RPS,
  searches: 800 RPS,
  cart_writes: 300 RPS,
  checkouts: 100 RPS,
  image_egress: 2 GB/s,
  events: 5,000 messages/s
}
~~~

Include:

- Operation mix
- Read/write ratio
- Payload and result size
- Cache hit/miss ratio
- Key distribution and hot keys
- Fan-out count
- Background/batch load
- Retry factor
- Consistency level
- Data volume and index size

One expensive search may consume more capacity than hundreds of point reads.

## 6. Forecast Peaks and Scenarios

Create at least:

| Scenario | Purpose |
|---|---|
| Normal peak | Regular daily/weekly high point |
| Growth | Forecast at 3, 6, 12 months |
| Planned event | Launch, promotion, migration |
| Unexpected burst | Risk-based spike |
| One-zone failure | Surviving capacity requirement |
| Region failover | Traffic and data-path shift |
| Dependency degradation | Slower calls increase concurrency |
| Recovery | Queue/replication catch-up plus live traffic |

Use low, expected, and high forecasts. A single precise prediction hides uncertainty.

## 7. From Benchmark to Instance Count

Suppose a representative load test shows:

~~~text
One service instance:
- begins latency degradation at 900 RPS
- safely sustains 650 RPS while meeting p99/error objectives
~~~

Expected peak:

~~~text
8,000 RPS
~~~

Basic count:

~~~text
ceil(8,000 / 650) = 13 instances
~~~

If one of three Availability Zones may be lost, the remaining two-thirds must serve peak:

~~~text
required total count >= ceil(13 / (2/3)) = 20 instances
~~~

Twenty instances distributed approximately 7/7/6 leave 13 after the largest zone of 7 fails.

This calculation still needs startup, load-balancing, dependency, quota, and workload-skew validation.

## 8. Headroom

Headroom is unused safe capacity reserved for:

- Traffic variation
- Forecast error
- Autoscaling delay
- Instance replacement/deployment
- Zone or dependency failure
- Retry amplification
- Recovery processing
- Performance variance

Do not express headroom only as "30% CPU." Different resources saturate differently.

Useful definitions:

~~~text
capacity headroom = safe capacity - current demand
headroom percentage = (safe capacity - demand) / safe capacity x 100
~~~

If safe database write capacity is 10,000 TPS and peak demand is 8,000:

~~~text
headroom = 2,000 TPS = 20% of safe capacity
~~~

If failure removes 30% of capacity, that headroom is insufficient unless demand can be shed.

## 9. N+1, Failure Headroom, and Static Stability

### N+1

The system can lose one unit and still meet requirements.

### Zone-failure planning

If traffic is balanced across three zones, losing one removes about one-third of compute. Remaining zones must have enough compute and downstream connectivity.

### Static stability

A statically stable design can continue serving required traffic after a failure without immediately launching replacement capacity.

This matters because a regional or zonal event may also slow provisioning. Autoscaling can restore redundancy later, but surviving capacity handles the initial failure.

Trade-off: more idle capacity costs more. Use business impact, failure probability, recovery time, and allowed degradation to choose it.

## 10. Autoscaling Is a Control Loop

~~~mermaid
flowchart LR
    D["Demand changes"] --> M["Metric observes impact"]
    M --> E["Evaluation window"]
    E --> P["Provision capacity"]
    P --> R["Initialize and become ready"]
    R --> C["Capacity serves traffic"]
    C --> M
~~~

Total reaction time includes:

~~~text
metric delay + threshold window + scaling decision
+ provisioning + startup + readiness + warm-up
~~~

Plan baseline capacity and buffering for this interval.

Scaling metrics should lead the failure:

- CPU may work for CPU-bound services.
- Queue age/backlog per worker may work for consumers.
- Concurrency may work for request handlers.
- Database pool wait or custom demand may be earlier than CPU.

Avoid scaling on a metric that rises only after the SLO is already broken.

## 11. Little's Law for Concurrency Capacity

For a stable system:

~~~text
concurrency = throughput x average time in system
~~~

At 5,000 RPS and 200 ms:

~~~text
concurrency = 5,000 x 0.2 = 1,000 in-flight requests
~~~

If a dependency slowdown raises latency to 2 seconds:

~~~text
concurrency = 5,000 x 2 = 10,000
~~~

Plan socket, memory, worker, and pool limits for degradation, or use deadlines/load shedding to prevent unbounded growth.

Do not size a database connection pool equal to total request concurrency. Many requests may do non-database work, and too many database sessions can reduce database throughput.

## 12. Database Capacity

Plan:

- Read and write transactions per second
- Query/transaction latency and cost
- Connections and pool wait
- CPU, memory, IOPS, log throughput
- Locks and contention
- Storage and index growth
- Replication lag and failover
- Backup/maintenance load
- Hot partitions

Read replicas add read capacity but:

- Do not increase primary write capacity.
- Can lag.
- Require read-routing and consistency decisions.
- May add failover and connection complexity.

Sharding adds capacity but introduces key selection, skew, rebalancing, cross-shard operations, and operational complexity. Plan it when evidence shows a single database boundary is approaching a real limit, not as a default.

## 13. Cache Capacity

Estimate:

- Working-set bytes
- Object overhead and fragmentation
- Replication overhead
- Hit/miss traffic
- Operations and network bytes per second
- Hot-key concentration
- Eviction and TTL behavior
- Failure/rebalancing headroom

Example:

~~~text
20 million objects x average 1.5 KB payload = 30 GB raw
plus metadata, allocator overhead, fragmentation, replication, and headroom
~~~

Raw payload size is not provisioned memory. Measure actual memory per item and test the target engine.

Cache failure also shifts miss traffic to the database. Database capacity planning must include an allowed cache-degradation scenario or an intentional load-shedding policy.

## 14. Queue and Consumer Capacity

For a burst:

~~~text
backlog added = (arrival rate - processing rate) x burst duration
drain time = backlog / spare processing rate after burst
~~~

Example:

~~~text
arrival during burst = 15,000/s
processing = 10,000/s
duration = 600 s
backlog = 3,000,000

normal arrival after burst = 7,000/s
spare capacity = 10,000 - 7,000 = 3,000/s
minimum drain time = 1,000 s ~= 16.7 min
~~~

Plan by oldest acceptable age, storage, partition count, per-message cost, retry/DLQ rate, and downstream limits.

## 15. Storage Capacity

Estimate raw growth:

~~~text
daily bytes = writes/day x average stored bytes/write
retained bytes = daily bytes x retention days
~~~

Then add:

- Replication
- Indexes
- Metadata
- Compression ratio
- Versioning/tombstones
- Temporary space and compaction
- Backups and snapshots
- Growth/headroom

Example:

~~~text
100 million events/day x 1 KB = 100 GB/day raw
30 days = 3 TB raw
3 replicas = 9 TB before indexes/overhead/compression
~~~

For object storage also plan request rate, multipart behavior, network egress, lifecycle transition, and restore time, not only bytes.

## 16. Network Capacity

~~~text
bandwidth = request rate x average bytes transferred
~~~

At 20,000 responses/second and 50 KB each:

~~~text
1,000,000 KB/s ~= 1 GB/s ~= 8 Gb/s before protocol overhead
~~~

Consider:

- Ingress and egress
- Cross-zone/Region traffic
- Replication
- Retries
- Compression
- Packets per second
- NAT/port/connection limits
- Load-generator network capacity
- Cost

Average payload can hide p99 payloads that create bandwidth bursts.

## 17. External Dependencies and Quotas

Inventory every hard or soft limit:

- Payment/email/SMS provider rate
- Cloud API/service quota
- Database/storage connection or request limit
- Queue partition limit
- DNS and certificate endpoints
- Identity provider token rate
- Organizational spend limit

For each limit, record:

~~~text
owner | current usage | safe limit | increase lead time
fallback | timeout | retry policy | degradation behavior
~~~

A capacity plan is incomplete if the weakest dependency is absent.

## 18. Cost and Performance Trade-offs

Options:

- Reserve more always-on capacity for lower risk.
- Autoscale for variable traffic but accept reaction time.
- Cache/precompute to reduce expensive work.
- Batch asynchronous operations.
- Use different service tiers.
- Shed optional work during peaks.
- Archive cold data.
- Optimize code/query before adding resources.

Track cost per useful unit:

~~~text
cost per million successful requests
cost per completed order
cost per GB processed
~~~

Cheapest per instance does not always mean cheapest per transaction.

## 19. Capacity Planning Process

1. Define business/SLO and failure requirements.
2. Build a workload vector from telemetry and forecasts.
3. Identify peak, growth, burst, failover, and recovery scenarios.
4. Benchmark representative units and integrated paths.
5. Build per-component capacity models.
6. Find the minimum safe capacity across the request path.
7. Add explicit failure and scaling-delay headroom.
8. Verify quotas and procurement/increase lead times.
9. Load/stress/spike/soak test the model.
10. Compare forecast to production actuals.
11. Alert on forecast exhaustion date.
12. Review after launches, incidents, architecture changes, and regularly.

## 20. Real-World Example: Image Upload Platform

Forecast:

- 1 million uploads/day now; 3 million/day in 12 months.
- Peak is 10 times average.
- Average compressed image is 4 MB.
- Each upload creates 5 derived images totaling 2 MB.
- Original and derivatives retained for one year.

Network at future average:

~~~text
3,000,000 x 4 MB / 86,400 ~= 139 MB/s upload average
peak ~= 1.39 GB/s before overhead/retry
~~~

Storage added per day:

~~~text
3,000,000 x (4 MB + 2 MB) = 18 TB/day
~~~

The design must consider object-storage request rate, upload bandwidth, asynchronous transformation capacity, queue drain time, CDN egress, metadata database writes, lifecycle retention, retry/idempotency, and regional failure.

This example shows why "number of API servers" is only one small part of capacity.

## 21. AWS Example

AWS examples include Auto Scaling/ECS/EKS/Lambda capacity, RDS/Aurora limits, DynamoDB capacity modes and throttles, ElastiCache memory/network, SQS backlog age, S3 request/storage, CloudFront egress, and CloudWatch forecasts/alarms.

Managed elasticity does not remove quotas, warm-up, data skew, database limits, failover headroom, or cost planning.

## 22. Capacity Review Checklist

- Business demand is translated into operation and byte rates.
- Normal, peak, growth, spike, failure, and recovery scenarios exist.
- Workload mix, payload, cache, skew, and retries are modeled.
- Safe per-unit capacity is measured under SLO constraints.
- Bottleneck component, not only application compute, is identified.
- Zone/Region failure headroom is explicit.
- Autoscaling reaction time and maximum are tested.
- Database, cache, queue, storage, and network models exist.
- External quotas and increase lead times have owners.
- Queue drain and replication catch-up are included.
- Cost per useful unit is tracked.
- Forecasts are compared to production and regularly updated.

## 23. Popular Interview Questions

1. **What is capacity planning?**  
   Expected answer points: forecast demand; translate into all resource needs; SLO, failure headroom, scaling, quota, cost.
2. **Why is average daily traffic insufficient?**  
   Expected answer points: peak-to-average ratio, seasonality, events, bursts, failover; capacity serves peaks.
3. **How do you calculate application instance count?**  
   Expected answer points: peak divided by measured safe per-instance goodput; round up; add failure/skew/deployment headroom.
4. **How would you plan for loss of one of three zones?**  
   Expected answer points: remaining two zones carry required load; N+1/static stability; downstream and network also survive.
5. **Why is autoscaling not a complete capacity plan?**  
   Expected answer points: detection/startup/warm-up delay, max/quotas, downstream bottlenecks, correlated failure, cost.
6. **How does Little's Law help capacity planning?**  
   Expected answer points: throughput times latency gives in-flight concurrency; size sockets/memory/pools and degradation bounds.
7. **How do you size queue consumers for a burst?**  
   Expected answer points: arrival-completion deficit, burst duration, backlog, spare drain rate, age objective, partitions/downstream.
8. **What should be included in database capacity?**  
   Expected answer points: operation mix, CPU/IOPS/log, connections, locks, data/index growth, replicas, maintenance, failover.
9. **How do retries affect capacity?**  
   Expected answer points: attempt amplification; lower goodput; network/DB load; model retry factor and budget.
10. **What is static stability?**  
    Expected answer points: surviving pre-existing capacity handles failure without immediate replacement; cost/reliability trade-off.
11. **How do you validate a capacity model?**  
    Expected answer points: representative tests, production comparison, stress knee, spike reaction, soak trends, update assumptions.
12. **How do you balance cost and headroom?**  
    Expected answer points: business impact/SLO, failure probability, scale delay, degradation, reserved versus elastic capacity, cost/unit.

