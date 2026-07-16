# Autoscaling

## 1. What Autoscaling Is

Autoscaling automatically changes computing capacity in response to measured or predicted demand while respecting availability, performance, cost, and dependency limits.

It is a feedback-control loop:

~~~mermaid
flowchart LR
    M["Measure demand/saturation"] --> P["Evaluate policy"]
    P --> D["Change desired capacity"]
    D --> W["Provision and warm"]
    W --> O["Observe result"]
    O --> M
~~~

Autoscaling does not create capacity instantly and does not fix inefficient code or a non-scalable dependency.

## 2. The Problem Before Autoscaling

Fixed capacity creates a dilemma:

- Provision for average traffic: overload during peaks.
- Provision for peak traffic: waste cost during quiet periods.
- Add servers manually: response is slow and error-prone.

Autoscaling adjusts capacity as workload changes and can replace failed instances, but adds metric selection, control-loop, startup, and dependency risks.

## 3. Scaling Dimensions

### Horizontal scaling

Change number of instances/Pods/workers:

~~~text
4 replicas -> 12 replicas
~~~

Best for stateless or partitionable workloads.

### Vertical scaling

Change CPU, memory, IOPS, or size of one resource:

~~~text
2 CPU / 4 GiB -> 8 CPU / 16 GiB
~~~

Useful for stateful/single-node workloads but may require restart and has a ceiling.

### Partition/shard scaling

Add partitions/shards to distribute data or work. This is not the same as adding stateless replicas; rebalancing and key distribution matter.

## 4. Reactive, Scheduled, and Predictive

### Reactive

Responds to current metrics. Handles unexpected changes but is delayed by measurement and startup.

### Scheduled

Pre-scales for known events:

~~~text
weekday 08:45 -> minimum capacity 20
~~~

### Predictive

Forecasts repeated patterns and provisions before demand.

Use scheduled/predictive for known slow-start workloads and reactive policies for deviations.

## 5. Minimum, Desired, and Maximum

~~~text
minimum: 3
desired: 8
maximum: 40
~~~

- **Minimum:** baseline availability and warm capacity.
- **Desired:** current target selected by controller/operator.
- **Maximum:** cost/quota/downstream safety boundary.

Minimum should survive expected instance/zone disruption. Maximum must not exceed database connections, third-party rate, subnet IPs, licenses, or budget.

A high maximum can turn a retry loop or attack into a large bill and dependency outage.

## 6. Choosing a Metric

A useful horizontal metric generally:

- Correlates with work/capacity need.
- Changes promptly.
- Is available reliably.
- Decreases per instance when instances are added.
- Is hard to game with idle/blocked work.

Examples:

| Workload | Candidate metric |
|---|---|
| CPU-bound API | CPU per instance |
| Request service | requests per ready target/concurrency |
| Queue worker | backlog age or backlog per effective worker |
| Streaming consumer | consumer lag per partition/group |
| Memory-heavy processor | memory/concurrency with workload signal |
| Scheduled batch | remaining work and deadline |

Scale on the resource that limits throughput, not the easiest dashboard metric.

## 7. CPU and Memory Metrics

CPU is useful when:

- Work is CPU-bound.
- Request distribution is balanced.
- CPU rises before latency failure.

CPU is misleading when instances wait on database/network/locks. They may be overloaded with low CPU.

Memory is useful for bounded caches/worksets, but:

- Memory leaks cause endless scale-out without repair.
- JVM/Node/runtime heap behavior may not fall after load.
- A high percentage near limit risks OOM before new capacity is ready.

Combine workload, saturation, and user-latency signals.

## 8. Request Rate and Concurrency

If one healthy instance safely serves 200 requests/second at target latency:

~~~text
expected peak = 2,000 requests/second
base replicas = ceil(2,000 / 200) = 10
with failure/headroom -> perhaps 13 or more
~~~

Validate with load tests and production mix. Request cost varies by endpoint/payload/cache state.

Concurrency often captures slow I/O better than CPU:

~~~text
active requests per instance
~~~

Use load shedding/concurrency limits so autoscaling lag does not allow unbounded queues inside each instance.

## 9. Queue-Based Scaling

Queue depth alone ignores arrival rate, worker throughput, and message age.

If:

~~~text
backlog = 60,000 messages
target drain time = 300 seconds
one worker = 20 messages/second
required workers ~= 60,000 / (300 * 20) = 10
~~~

Also account for new arrivals and safe dependency concurrency.

Good signals:

- Age of oldest message
- Backlog per worker
- Consumer lag
- Processing time
- Arrival versus completion rate
- Deadline/SLO

Scale-in only after work/leases are drained safely.

## 10. Target Tracking

Target tracking tries to maintain a metric near a target:

~~~text
keep requests per target near 150/second
keep average CPU near 55%
~~~

It is often a good default because the controller estimates the capacity change.

Multiple policies:

- Scale out when any safety/load metric requires more.
- Scale in conservatively only when policies agree according to platform behavior.

Understand actual controller semantics; combining policies can create unexpected desired capacity.

## 11. Step Scaling

Step scaling chooses actions based on severity:

| Queue age | Action |
|---|---:|
| 30-60 seconds | Add 2 workers |
| 60-180 seconds | Add 10 workers |
| Above 180 seconds | Add 25 workers |

Useful when:

- Load-to-capacity relationship is known.
- Severe overload needs stronger response.
- Different scale-out/in behavior is required.

Poor thresholds create oscillation or slow recovery.

## 12. Scaling Delay

Total response time:

~~~text
metric delay
+ evaluation interval
+ provisioning/scheduling
+ image pull/startup
+ readiness/warm-up
+ load-balancer convergence
= effective capacity delay
~~~

If effective delay is five minutes and traffic doubles in one minute, reactive scaling is too late.

Use:

- Headroom
- Scheduled/predictive pre-scaling
- Smaller/faster images
- Warm pools/minimum replicas
- Queue buffering
- Load shedding
- Faster startup

## 13. Cooldown, Stabilization, and Hysteresis

Without control:

~~~text
scale out -> metric falls -> scale in -> metric rises -> repeat
~~~

Use:

- Different out/in thresholds
- Stabilization window
- Cooldown/warm-up accounting
- Minimum time before scale-in
- Small conservative scale-in steps

Scale out is often faster; scale in is slower because excess capacity costs money while insufficient capacity harms users.

## 14. Statelessness and Load Distribution

Horizontal scaling works best when:

- Any instance can serve any request.
- Session/workflow state is external or portable.
- Load balancer distributes work fairly.
- Local cache is optional and rebuildable.
- Instance startup and shutdown are safe.

Sticky sessions and hot tenants cause uneven load. Average CPU can look healthy while one instance is saturated.

Measure per-instance distributions and route by cost/tenant when necessary.

## 15. Graceful Scale-In

Removing capacity:

1. Mark instance unavailable for new work.
2. Drain requests/connections/messages.
3. Handle connection/lease deadlines.
4. Close resources.
5. Terminate.

Protect:

- Long-lived connections
- Queue work
- Local ephemeral outputs
- Singleton schedules

Scale-in that kills active workers can increase retries and backlog, causing immediate scale-out.

## 16. Downstream Bottlenecks

Adding app instances adds:

- Database/cache connections
- Queries and lock contention
- Broker consumers
- Third-party requests
- Network/storage I/O

Example:

~~~text
100 app replicas * 30 DB pool connections = 3,000 connections
database safe maximum = 1,000
~~~

Use connection budgets, poolers/proxies, concurrency limits, queues, rate limits, caching, and a maximum replica bound.

Autoscaling moves the bottleneck; it does not remove it.

## 17. Hot Keys and Partitions

A workload can be globally scalable but locally overloaded:

~~~text
one celebrity account -> one cache shard / database partition
~~~

Adding generic replicas may not redistribute the hot key.

Solutions depend on data/work:

- Replicate/cache hot reads
- Split/fan out counters
- Better partition key
- Dedicated queue/tenant isolation
- Request coalescing/rate limit
- Repartition

Observe per-key/partition/tenant skew, not only fleet averages.

## 18. HPA and Node Autoscaler Interaction

In Kubernetes:

1. HPA increases desired Pods.
2. Scheduler tries to place them.
3. If no capacity, Pods remain Pending.
4. Node autoscaler adds nodes.
5. Nodes join, images pull, Pods start/readiness.

Risks:

- CPU targets depend on accurate requests.
- Startup metrics distort HPA.
- Strict affinity prevents scheduling.
- Node provisioning is slower than Pod creation.
- HPA max exceeds node/subnet quota.
- Node scale-in disrupts workloads.

Use topology, disruption budgets, priority, and capacity limits intentionally.

## 19. Vertical Autoscaling

Vertical recommendations can right-size requests and improve scheduling/cost.

Changing resources may require restart/eviction. Combining VPA with HPA on the same CPU/memory signal can produce conflicting control loops.

Patterns:

- VPA recommendation-only plus human/automation review
- HPA on external/workload metric, VPA on resource sizing
- Vertical for stateful/low-replica workload with maintenance strategy

Test restart and capacity impact.

## 20. Scale to Zero

Useful for:

- Infrequent jobs
- Development environments
- Event-driven/serverless workloads

Costs:

- Cold-start latency
- No warm connections/cache
- First request may time out
- Scale trigger must exist outside workload
- Availability checks may look different

Do not scale a latency-critical API to zero without an explicit cold-start SLO.

## 21. Availability and Failure

Autoscaling should not reduce below availability requirement:

- Minimum replicas across zones
- Enough capacity during one-instance/zone loss
- Surge for deployment
- Control-plane/metric availability
- Safe maximum and quota

If metrics disappear, define policy:

- Hold current capacity
- Block scale-in
- Alert
- Use secondary metric

Missing metrics should rarely trigger aggressive scale-in.

## 22. Cost and Efficiency

Optimize:

~~~text
cost per successful request/job
~~~

not just low instance count.

Include:

- Idle headroom
- Startup/warm pool
- Failed/retried work
- Cross-zone/network
- Per-instance sidecars/licenses
- Database/cache scaling
- Observability

Aggressive scale-in can cost more through cold starts, cache misses, retries, and incidents.

## 23. Testing Autoscaling

Test:

- Gradual and sudden load
- Metric delay/missing data
- Maximum reached
- Node/subnet/quota exhaustion
- Slow image/startup/readiness
- Downstream saturation
- Hot partition/tenant
- Scale-in with long requests/queue work
- Deployment while scaling
- Zone/node failure
- Traffic drop and oscillation

Record time from demand change to ready effective capacity.

## 24. AWS Example

Possible layers:

- EC2 Auto Scaling groups
- ECS Service Auto Scaling
- EKS HPA plus node autoscaling
- Lambda concurrency scaling
- DynamoDB capacity modes/auto scaling
- Aurora/RDS read replica scaling where supported
- SQS queue metrics for workers

Example worker target:

~~~text
SQS age of oldest message SLO: < 60 seconds
scale ECS workers from 2 to 100
max constrained by payment API concurrency and DB connection budget
scheduled pre-scale before known sale
~~~

## 25. Common Mistakes

- Scale only on average CPU
- No startup/capacity-delay calculation
- Maximum ignores downstream limits/cost
- Scale-in too aggressive
- Missing metrics interpreted as zero
- Memory leak "fixed" by scale-out
- Queue depth without age/throughput
- HPA requests incorrect
- Autoscaling and rollout fight
- Session/local state prevents balancing
- No graceful scale-in
- Fleet averages hide hot partition/tenant

## 26. Autoscaling Checklist

- Scaling dimension matches workload and bottleneck.
- Metric correlates with demand per capacity unit.
- Safe per-instance throughput is load tested.
- Effective capacity delay and burst rate are known.
- Minimum meets baseline/zone/deployment availability.
- Maximum respects cost, quota, IP, connection, and dependency limits.
- Scale-out is prompt and scale-in stabilized/conservative.
- Instances are stateless/balanced and drain safely.
- Queue policies use age/lag/arrival/throughput, not depth alone.
- HPA/node/rollout/vertical controllers do not conflict.
- Missing metrics, max reached, and dependency saturation alert clearly.
- Spike, hot-key, scale-in, and failure behavior are tested.

## 27. Popular Interview Questions

1. **What is autoscaling?**  
   Expected answer points: feedback control changes capacity from demand/prediction within availability, cost, quota, and dependency bounds.
2. **Horizontal versus vertical scaling?**  
   Expected answer points: add/remove instances versus resize one; stateless distribution versus restart/ceiling/state simplicity.
3. **What makes a good autoscaling metric?**  
   Expected answer points: correlates with work, timely/reliable, per-capacity value falls when replicas added, reflects limiting resource.
4. **Why can CPU be a bad metric?**  
   Expected answer points: I/O/lock/database-bound service saturates with low CPU; use concurrency/request/dependency/latency signals.
5. **How do you scale queue workers?**  
   Expected answer points: oldest age/backlog per worker/arrival-service rate/deadline; worker throughput and downstream concurrency.
6. **What are cooldown and stabilization?**  
   Expected answer points: prevent oscillation and count warming capacity; fast scale-out, conservative scale-in/hysteresis.
7. **Why does autoscaling fail during spikes?**  
   Expected answer points: metric/evaluation/provision/image/startup/readiness lag; headroom, pre-scale, queue/load shed, faster startup.
8. **How do downstream services limit scaling?**  
   Expected answer points: added replicas multiply connections/queries/API calls; cap, pool/proxy, concurrency/rate limits and backpressure.
9. **How do HPA and node autoscaling interact?**  
   Expected answer points: HPA creates desired Pods, Pending triggers node capacity, then startup; requests/constraints/quota/delay matter.
10. **What happens when scaling metrics are missing?**  
    Expected answer points: hold/block scale-in or secondary signal and alert; do not treat missing as zero.
11. **Why is graceful scale-in important?**  
    Expected answer points: stop new work, drain requests/connections/leases, avoid duplicate/retry/backlog and data loss.
12. **Does autoscaling solve hot keys?**  
    Expected answer points: not necessarily; one partition/shard/tenant remains hot, needs data/routing/cache/rate/repartition strategy.
