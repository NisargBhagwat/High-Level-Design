# Latency vs Throughput

## 1. Why These Metrics Matter

System performance cannot be described by saying only that a system is "fast." At minimum, designers must distinguish:

- **Latency:** how long one operation takes
- **Throughput:** how many operations the system completes per unit of time

A system can have low latency but low throughput, or high throughput but poor latency. Good system design starts with measurable requirements for both.

## 2. Latency

Latency is the elapsed time between the beginning of an operation and the relevant completion point.

Examples:

- An API responds in 120 milliseconds.
- A queue message waits 4 seconds before processing begins.
- A video starts playing 800 milliseconds after the user presses play.
- A database query completes in 15 milliseconds.

The exact start and end points must be stated. "API latency" may mean server processing time, load-balancer-to-server time, or full user-observed round trip. These are not the same measurement.

## 3. Components of End-to-End Latency

For a web request, total latency can include:

```text
DNS lookup
+ connection establishment
+ TLS handshake
+ network travel
+ load balancer and gateway processing
+ queue waiting
+ application processing
+ cache/database/dependency calls
+ response transfer
+ client rendering
= user-observed latency
```

```mermaid
flowchart LR
    U["User"] -->|Network| E["Edge"]
    E -->|Routing| A["Application"]
    A -->|Dependency call| C["Cache"]
    A -->|Dependency call| D[("Database")]
    A -->|Response| U
```

Optimizing only application code may have little effect if most time is spent waiting for the database or crossing a distant network.

## 4. Related Time Measurements

### Response time

Usually the time the caller observes from request submission to response receipt. It includes waiting and service time.

### Service time

Time actively spent processing the operation once the necessary resource begins work.

### Queue time

Time waiting before processing starts. Queue time often rises sharply as a system approaches saturation.

### Time to first byte (TTFB)

Time until the first response byte arrives. Useful for web pages and streaming responses.

### Time to last byte

Time until the complete response arrives. Large downloads may have low TTFB but high completion time.

### End-to-end latency

The latency experienced across the complete user or business journey, not only one service hop.

## 5. Latency Percentiles

An average hides slow requests. Production systems commonly examine percentiles:

- **p50:** half of requests are faster and half are slower.
- **p95:** 95% are at or below this value; 5% are slower.
- **p99:** 99% are at or below this value; 1% are slower.
- **p99.9:** highlights rare but serious tail behavior.

Example:

| Percentile | Latency |
|---|---:|
| p50 | 80 ms |
| p95 | 220 ms |
| p99 | 1,400 ms |

An average near 100 ms could hide the fact that one user in every hundred waits more than a second.

Percentiles should include the measurement period, endpoint, region, and success/error policy. A p99 without context is ambiguous.

## 6. Tail Latency

**Tail latency** describes unusually slow requests near the high percentiles.

Common causes include:

- Garbage collection pauses
- Cache misses
- Slow database queries
- Lock contention
- Disk or network variability
- Queue buildup
- Retries
- Cold starts
- Noisy neighbors
- One slow downstream service
- Large payloads

Tail latency matters even more when one user request fans out to many dependencies. If a page waits for 50 parallel calls, the page completion time depends on one of the slowest calls, not the average call.

## 7. Throughput

Throughput is the amount of successful work completed per unit of time.

Common units:

- Requests per second (RPS)
- Queries per second (QPS)
- Transactions per second (TPS)
- Messages per second
- Events per second
- Jobs per minute
- Megabytes or gigabytes per second

Always define what counts as completed work. "10,000 RPS" is unclear unless it states request type, success criteria, payload size, and workload mix.

## 8. Traffic Rate vs Completed Throughput

**Arrival rate** is how much work enters the system. **Throughput** is how much work completes.

If 20,000 requests per second arrive but only 15,000 complete:

- Queue depth may grow.
- Timeouts and errors may increase.
- Memory may fill.
- Latency may rise continuously.

A system is not successfully handling 20,000 RPS merely because it accepts connections at that rate.

## 9. The Relationship Between Latency and Throughput

Latency and throughput are related but not interchangeable.

### Low latency, low throughput

One worker processes a request in 5 ms but only one at a time. Individual operations are fast, yet total throughput is limited.

### High throughput, high latency

A batch processor handles one million records per hour efficiently, but each record waits several minutes for the next batch.

### Low latency, high throughput

Possible with efficient code, parallel capacity, caching, partitioning, and sufficient resources, but it becomes more expensive and complex as scale rises.

### Saturation effect

As utilization approaches a resource's capacity, new requests wait in queues. Throughput eventually stops increasing while latency rises sharply.

```text
Low load:       little queueing, low latency
Near capacity:  queueing grows, latency rises
Over capacity:  throughput plateaus, timeouts/errors increase
```

This is why operating permanently at 100% utilization is unsafe for latency-sensitive services.

## 10. Concurrency and Little's Law

For a stable system, Little's Law provides a useful relationship:

```text
L = lambda x W
```

Where:

- `L` = average number of operations in the system
- `lambda` = average completion or arrival rate
- `W` = average time each operation spends in the system

Example:

```text
Throughput = 1,000 requests/second
Average latency = 0.2 seconds
Average in-flight requests = 1,000 x 0.2 = 200
```

If latency rises to 2 seconds at the same rate, average in-flight work rises to 2,000. That consumes more connections, memory, and concurrency slots, which can amplify overload.

Little's Law is a capacity-planning model, not proof that increasing concurrency always improves throughput. Beyond the bottleneck, extra concurrency increases contention and queueing.

## 11. Bottlenecks Determine Throughput

The slowest constrained resource limits sustainable throughput. Potential bottlenecks include:

- CPU
- Memory or garbage collection
- Disk IOPS or bandwidth
- Network bandwidth
- Database connections
- Database locks
- A single serialized critical section
- An external API quota
- Queue partitions
- Thread or worker count

Adding application servers will not help if all of them wait on one saturated database. Measure the whole request path before choosing a scaling action.

## 12. Latency Budgets

An end-to-end target can be divided into budgets.

Suppose p95 checkout latency must be below 1 second:

| Component | p95 budget |
|---|---:|
| Client and network | 200 ms |
| Edge and gateway | 50 ms |
| Checkout service work | 100 ms |
| Inventory dependency | 200 ms |
| Payment dependency | 300 ms |
| Safety margin | 150 ms |

Budgets force teams to discuss how many dependencies are allowed, whether calls can run in parallel, and how much time remains for retries.

Percentiles do not add perfectly, especially for parallel or correlated work, so validate the complete path with measurement.

## 13. Improving Latency

### Reduce work

- Remove unnecessary calls and computation.
- Return only required fields.
- Use efficient algorithms and data structures.
- Create appropriate database indexes.

### Move work closer

- Use a CDN or edge cache.
- Place services near users or dependencies.
- Avoid unnecessary cross-region calls.

### Avoid repeated work

- Cache expensive reads.
- Reuse connections.
- Precompute common results.

### Reduce waiting

- Eliminate lock contention.
- Size connection and worker pools appropriately.
- Apply admission control before queues become unbounded.
- Separate slow work from latency-sensitive requests.

### Parallelize independent work

If two dependency calls are independent, execute them concurrently. However, parallel fanout increases downstream load and can worsen tail latency.

### Make slow work asynchronous

Return `202 Accepted` and complete non-immediate work using a queue. This improves request latency but changes the product contract from immediate completion to eventual completion.

## 14. Improving Throughput

- Add parallel workers or service instances.
- Partition independent work.
- Batch operations where latency requirements permit.
- Use connection pooling.
- Reduce per-operation CPU and I/O.
- Cache repeated reads.
- Use asynchronous I/O for wait-heavy workloads.
- Compress when network is the bottleneck and CPU is available.
- Increase database capacity or distribute data access.
- Remove globally serialized coordination.

Every optimization should target the measured bottleneck.

## 15. Batching Trade-Off

Batching improves throughput by sharing overhead:

```text
100 individual database writes
vs
1 batch containing 100 writes
```

Benefits:

- Fewer network round trips
- Fewer transaction or protocol setup costs
- Better sequential I/O and compression

Costs:

- Items wait for the batch to fill.
- One large batch can cause memory spikes.
- Retry and partial failure are harder.
- Large batches can monopolize resources.

Batching usually exchanges some latency and complexity for higher throughput.

## 16. Caching Trade-Off

Caching may improve both latency and throughput by avoiding database work. It introduces:

- Stale data
- Invalidation complexity
- Hot keys
- Cache stampedes
- Memory cost
- A new dependency

It should be used when the consistency requirements allow it, not simply because cache access is fast.

## 17. Queueing Trade-Off

A queue allows producers to continue during traffic bursts while workers process at a controlled rate.

Benefits:

- Burst absorption
- Better throughput utilization
- Producer-consumer decoupling

New problems:

- Queue waiting adds end-to-end latency.
- A sustained arrival rate above processing capacity creates an ever-growing backlog.
- Retries, duplicates, ordering, and dead-letter handling are needed.

Queue depth is not capacity. A queue delays overload; it does not fix insufficient long-term throughput.

## 18. Load Testing Both Metrics

A useful performance test increases traffic while observing:

- p50, p95, p99 latency
- Successful throughput
- Error and timeout rate
- CPU, memory, disk, network, and pool saturation
- Queue depth
- Dependency performance

The sustainable capacity is below the point where latency and errors become unacceptable, not merely the maximum request count reached before crashing.

Avoid sending a new request only after the previous one completes when testing intended open traffic. That can hide overload because the generator slows down as the system slows down.

## 19. Real-World Example: Image Processing

An upload API accepts images and creates thumbnails.

### Synchronous design

The request waits for all thumbnails. User latency is high, and request servers spend resources waiting or processing.

### Asynchronous design

The API stores the original image, enqueues a job, and returns an upload ID. Workers process thumbnails in batches or parallel partitions.

Effects:

- API response latency decreases.
- Worker throughput can scale separately.
- End-to-end thumbnail readiness may still take seconds.
- The system now needs job status, retries, idempotency, and failure handling.

This demonstrates why API latency and business completion latency must be measured separately.

## 20. Common Mistakes and Misconceptions

### "The average latency is enough"

Outliers can dominate user experience and distributed fanout. Track percentiles and maximums with context.

### "Higher concurrency always increases throughput"

Only until a bottleneck saturates. Additional concurrency then increases queueing, contention, and timeouts.

### "A queue solves insufficient capacity"

It absorbs temporary bursts. Sustained input above processing throughput grows backlog indefinitely.

### "More servers reduce every latency"

They help when application capacity or queueing is the bottleneck. They do not reduce unavoidable network delay or a saturated shared database.

### "Fast API response means fast business completion"

An asynchronous API may respond quickly while work waits in a queue. Measure both.

### "Throughput means incoming traffic"

Throughput should describe completed useful work. Accepted or attempted traffic is the arrival rate.

## 21. Design Guidelines

- Define latency percentiles, not only averages.
- Define throughput using completed successful work.
- Measure end-to-end user or business latency.
- Establish latency and capacity targets before choosing architecture.
- Keep headroom for bursts and failures.
- Set timeouts from an end-to-end deadline budget.
- Bound queues, concurrency, and connection pools.
- Optimize the measured bottleneck.
- Separate interactive and batch workloads when they compete unfairly.
- Test realistic payloads, cache states, data sizes, dependencies, and traffic patterns.
- Monitor latency, traffic, errors, and saturation together.

## 22. Interview-Ready Summary

Latency is the time one operation takes; throughput is the amount of useful work completed per unit time. They are related through concurrency and queueing but are not opposites. As load approaches a bottleneck's capacity, throughput plateaus while latency and errors rise. Percentiles reveal tail behavior that averages hide. Improvements include reducing work, caching, connection reuse, partitioning, parallelism, batching, and asynchronous processing, each with trade-offs. Sustainable capacity is the throughput achieved while meeting latency and error objectives with operational headroom.

## 23. Popular Interview Questions

### 1. What is the difference between latency and throughput?

Expected answer: Latency measures the duration of one operation. Throughput measures completed operations or data per unit time.

### 2. Can a system have high throughput and high latency?

Expected answer: Yes. Batch systems process large volumes efficiently while individual items may wait a long time.

### 3. Why is average latency misleading?

Expected answer: A small percentage of very slow requests can be hidden. p95 and p99 expose tail experience and capacity problems.

### 4. What is tail latency?

Expected answer: Latency at high percentiles caused by outliers such as queueing, cache misses, pauses, contention, retries, or slow dependencies.

### 5. What happens as utilization approaches 100%?

Expected answer: Queueing delay grows sharply, throughput reaches its limit, and timeouts or errors rise. Latency-sensitive systems need headroom.

### 6. Explain Little's Law.

Expected answer: In a stable system, average in-flight work equals throughput multiplied by average time in the system: `L = lambda x W`.

### 7. How do you improve API latency?

Expected answer: Measure the critical path, remove work, cache safe reads, optimize storage, reuse connections, parallelize independent calls carefully, move slow non-immediate work to asynchronous processing, and control queueing.

### 8. How do you improve throughput?

Expected answer: Optimize the bottleneck, batch where acceptable, partition work, add bounded parallelism, scale instances, improve I/O, cache repeated work, and remove serialization.

### 9. What is the trade-off of batching?

Expected answer: It amortizes overhead and improves throughput but adds waiting latency, memory use, and partial-failure complexity.

### 10. Does adding a queue improve throughput?

Expected answer: It can smooth bursts and keep workers utilized, but sustainable throughput is still limited by consumers. A sustained excess arrival rate grows backlog.

### 11. How do you define a latency SLO?

Expected answer: Specify endpoint or journey, percentile, threshold, success population, region, and measurement window, such as "99% of successful reads complete within 300 ms over 28 days."

### 12. How do you identify a bottleneck?

Expected answer: Increase realistic load while correlating latency and completed throughput with CPU, memory, I/O, queues, connection pools, locks, and dependency metrics.

### 13. Why can fanout increase tail latency?

Expected answer: A parent request waits for many downstream calls and is likely to encounter at least one slow response; fanout also multiplies load.

### 14. What is a latency budget?

Expected answer: An allocation of the end-to-end target across network, gateways, services, dependencies, retries, and safety margin.

### 15. What performance metrics would you present in a system design interview?

Expected answer: p50/p95/p99 end-to-end latency, successful throughput, error/timeout rate, saturation, queue depth, concurrency, payload size, and capacity headroom under a stated workload.
