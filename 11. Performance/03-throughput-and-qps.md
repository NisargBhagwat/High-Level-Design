# Throughput and QPS

## 1. What Throughput Means

Throughput is the amount of useful work a system completes per unit of time.

Common units:

- Requests per second (RPS)
- Queries per second (QPS)
- Transactions per second (TPS)
- Messages or events per second
- Jobs per minute
- Records per hour
- Bytes per second

QPS is a throughput unit commonly used for database or search queries. RPS is commonly used for APIs. TPS should define what one transaction means; a business checkout and a database transaction are not automatically the same.

## 2. The Problem Before Throughput Measurement

Knowing that one request takes 20 ms does not prove the system can handle 5,000 requests per second.

A single-request benchmark misses:

- Contention between concurrent requests
- Connection-pool limits
- Database capacity
- Locking and serialization
- Network bandwidth
- Queue growth
- Cache behavior at scale
- Runtime pauses

Throughput measurement shows how much work completes as concurrency and offered load increase.

## 3. Arrival Rate, Throughput, and Goodput

These terms must be separated.

### Offered load or arrival rate

Work attempted by clients, such as 10,000 requests/second.

### Accepted rate

Work the service admits into its queues or processing path.

### Completed throughput

Work that reaches some completion state, including possible failures.

### Goodput

Useful, correct work completed within the required latency or deadline.

Example:

| Measurement | Rate |
|---|---:|
| Client attempts | 10,000 RPS |
| Server accepts | 9,500 RPS |
| Responses complete | 9,000 RPS |
| Successful responses | 8,600 RPS |
| Successful within 500 ms | 7,200 RPS |

The system's useful capacity for this objective is 7,200 RPS, not 10,000 RPS.

## 4. Retries Can Inflate Traffic

If clients attempt 5,000 logical operations per second and 20% make one retry:

~~~text
physical request rate = 5,000 + (0.20 x 5,000) = 6,000 RPS
~~~

Dashboards should distinguish:

- Logical business operations
- Initial attempts
- Retry attempts
- Successful outcomes
- Duplicate or deduplicated outcomes

Otherwise an outage can appear to increase throughput while actual goodput falls.

## 5. Read/Write and Operation Mix

"The database handles 20,000 QPS" is incomplete. Capacity depends on workload:

- Point read versus full scan
- Cached read versus disk read
- Small insert versus indexed update
- One-row transaction versus multi-row transaction
- 1 KB versus 1 MB payload
- Uniform keys versus one hot partition
- Simple response versus expensive join/aggregation

A representative model might be:

| Operation | Traffic share | Relative cost |
|---|---:|---:|
| Product read | 70% | 1 unit |
| Search | 15% | 5 units |
| Cart update | 10% | 3 units |
| Checkout | 5% | 12 units |

Record both operation rates and resource-weighted demand. A traffic shift toward checkout can overload the system even when total RPS is unchanged.

## 6. Concurrency and Little's Law

For a stable system:

~~~text
L = lambda x W
~~~

Where:

- L is average work in the system, such as in-flight requests.
- lambda is average arrival/completion rate.
- W is average time in the system.

Example:

~~~text
Throughput = 2,000 requests/second
Average response time = 0.15 seconds
Average concurrency = 2,000 x 0.15 = 300 requests
~~~

If latency rises to 1.5 seconds at the same arrival rate, in-flight work grows to 3,000. This consumes sockets, memory, worker slots, and database connections.

Little's Law describes a stable relationship. It does not promise that increasing concurrency increases throughput.

## 7. Service Time, Wait Time, and Response Time

~~~text
response time = queue/wait time + service/processing time
~~~

A request may need only 20 ms of CPU but wait 500 ms for a worker or connection.

Throughput can plateau even when response time keeps increasing because the bottleneck is already completing work at its maximum rate.

## 8. Open and Closed Workload Models

### Closed model

A fixed number of virtual users sends a new request after the previous one completes, often with think time.

~~~text
slow server -> users wait -> generated arrival rate decreases
~~~

Useful for modeling a limited concurrent population, but it can hide overload for independently arriving traffic.

### Open model

Requests are scheduled at a target arrival rate regardless of previous response completion.

~~~text
slow server -> arrivals continue -> concurrency and queues increase
~~~

Useful for APIs, events, and traffic where new users do not stop arriving because existing users are slow.

Choose the model that represents production. Also record whether the generator achieved the requested rate.

## 9. Throughput Curves and the Capacity Knee

During a progressive test:

1. Offered load rises.
2. Completed throughput initially rises with it.
3. A resource approaches saturation.
4. Latency and queues rise.
5. Goodput plateaus.
6. Errors, timeouts, retries, or throughput collapse may follow.

~~~text
Work rate
  ^
  |              offered load /
  |                          /
  |       goodput  _________/
  |              /
  |             /
  +----------------------------> test step
                capacity knee
~~~

Sustainable capacity is below the breaking point. It is the load the system can serve continuously while meeting latency, error, correctness, and recovery objectives with required headroom.

## 10. Bottlenecks Determine Throughput

The narrowest constrained stage limits end-to-end throughput.

Potential bottlenecks:

- CPU cores or runtime event loop
- Memory bandwidth or garbage collection
- Disk IOPS, latency, or bandwidth
- Network packets or bytes per second
- Load-balancer or gateway quotas
- Worker/thread pools
- Database connections, locks, IOPS, or replicas
- Cache node or hot key
- Queue partition count
- External provider quota
- A serialized critical section

Adding stateless application instances will not increase throughput if all instances wait for the same saturated database.

## 11. Scaling Efficiency

Ideal horizontal scaling is linear:

~~~text
1 instance  = 1,000 RPS
4 instances = 4,000 RPS
~~~

Real systems often show:

~~~text
1 instance  = 1,000 RPS
4 instances = 3,300 RPS
~~~

Scaling efficiency:

~~~text
efficiency = measured throughput / ideal throughput
           = 3,300 / 4,000
           = 82.5%
~~~

Reasons for sublinear scaling include shared databases, coordination, locks, cache coherence, network limits, skew, and load-balancing imbalance.

## 12. Amdahl's Law Intuition

If part of a workload is serial, parallel capacity cannot accelerate that part.

If 10% of request work is strictly serialized, infinite parallelism still cannot provide more than a theoretical 10x speedup.

The HLD lesson:

- Find shared serialized stages.
- Reduce coordination and critical sections.
- Partition independent work.
- Do not predict capacity by multiplying instance benchmarks alone.

## 13. Batching

Batching combines multiple operations to reduce fixed overhead:

- Fewer network round trips
- Better compression
- More efficient sequential I/O
- Fewer transaction commits
- Higher device utilization

Trade-offs:

- An item waits for the batch to fill.
- Large batches use more memory.
- One failure can complicate partial retry.
- Oversized transactions increase locks and tail latency.
- Batch size needs limits.

Use size and time thresholds:

~~~text
flush when 100 items collected OR 20 ms elapsed
~~~

This bounds added latency while improving throughput.

## 14. Backpressure and Queueing

When arrival rate exceeds service capacity, backlog grows:

~~~text
backlog growth per second = arrival rate - completion rate
~~~

If 12,000 events/second arrive and consumers complete 10,000:

~~~text
backlog grows by 2,000 events/second
one hour adds 7.2 million events
~~~

Backpressure asks upstream to slow down. When that is impossible, use:

- Bounded queues
- Admission control
- Rate limiting
- Load shedding
- Autoscaling with headroom
- Priority classes
- Durable buffering for finite bursts

A queue absorbs a temporary mismatch; it does not create processing capacity.

## 15. Scaling Options and Their New Problems

### Optimize one instance

Improve algorithms, queries, caching, allocation, I/O, and batching.

**New problem:** one instance still has finite capacity and is a failure domain.

### Scale vertically

Use more CPU, memory, network, or faster storage.

**New problem:** hardware ceilings, cost jumps, and larger failure impact.

### Scale stateless services horizontally

Add instances behind a load balancer.

**New problem:** shared state, database/cache bottlenecks, skew, deployment and coordination complexity.

### Partition data and work

Distribute keys, queue partitions, or tenants.

**New problem:** hot partitions, rebalancing, cross-partition operations, ordering, and consistency.

### Add asynchronous processing

Buffer and process noninteractive work later.

**New problem:** backlog, staleness, retries, duplicate handling, and operational delay.

Every scaling step moves or changes the bottleneck. Re-measure the complete system.

## 16. How to Measure Throughput Correctly

Report:

- Offered, accepted, completed, successful, and goodput rates
- Workload and payload mix
- Latency percentiles and errors
- Concurrency and queue depth/age
- Resource saturation at every major stage
- Retry and duplicate rates
- Test environment and software version
- Cache/data state
- Achieved generator rate and generator resource usage
- Duration, warm-up, and steady-state window

A single peak number without these conditions is not reusable capacity evidence.

## 17. Real-World Example: Order API

Requirement:

~~~text
Peak logical checkout rate: 1,200 orders/second
p99 completion latency: below 800 ms
Error rate: below 0.1%
One Availability Zone must be allowed to fail
~~~

Test result:

- Three service instances each handle 550 RPS in isolation.
- Shared database reaches safe write capacity at 1,350 TPS.
- At 1,400 orders/second, lock wait and p99 rise sharply.

Conclusion:

- Multiplying service instances suggests 1,650 RPS, but database safe capacity is 1,350.
- Required peak 1,200 leaves only 11% database margin and no room for one-zone failure.
- Add database/write-path capacity, reduce transaction cost, or partition the write workload before claiming the requirement is met.

## 18. AWS Example

An AWS architecture could measure:

- Application Load Balancer requests and target latency
- ECS/EKS/EC2 task or instance saturation
- Lambda concurrency and throttles
- RDS/Aurora transactions, locks, I/O, and connections
- DynamoDB consumed capacity and throttles
- SQS arrival, deletion, backlog, and oldest-message age
- ElastiCache operations, CPU, network, and hot keys

The principle is service-independent: compare useful completion rate with offered load, latency, errors, and the saturation of every shared dependency.

## 19. Design Checklist

- Define the unit of work.
- Separate logical operations from physical attempts.
- Track goodput, not only accepted RPS.
- Use a representative operation and payload mix.
- Match open or closed workload model to production.
- Measure queue time and service time.
- Find the capacity knee and keep operational headroom.
- Include dependency and quota limits.
- Validate scaling efficiency rather than assuming linear scaling.
- Bound concurrency and queues.
- Make overload behavior intentional.
- Re-test after every bottleneck optimization.

## 20. Popular Interview Questions

1. **What is the difference between throughput, QPS, and goodput?**  
   Expected answer points: work/time; QPS is query unit; goodput is correct useful work within objective.
2. **How can a system accept 10,000 RPS but have only 7,000 RPS capacity?**  
   Expected answer points: queues, failures, timeouts, rejected work; accepted load is not successful timely completion.
3. **Explain Little's Law with an example.**  
   Expected answer points: L equals lambda times W; stable averages; estimate in-flight work/connections; not a scaling guarantee.
4. **Why does latency rise before throughput collapses?**  
   Expected answer points: bottleneck saturation; queueing; throughput plateaus while waiting grows.
5. **What is an open workload model?**  
   Expected answer points: independent scheduled arrivals; arrivals continue during slowdown; exposes queueing and overload.
6. **Why can a closed-loop load test understate production pain?**  
   Expected answer points: slow responses reduce generated rate; coordinated omission; real arrivals may continue.
7. **Why is a total QPS number ambiguous?**  
   Expected answer points: operation mix, payload, read/write, cache state, skew, success criteria.
8. **What limits horizontal scaling efficiency?**  
   Expected answer points: shared database, serialized work, coordination, locks, network, hot partitions, imbalance.
9. **How does batching improve throughput and hurt latency?**  
   Expected answer points: amortizes overhead; waits to fill; memory/failure/transaction trade-offs; size/time bounds.
10. **Does a queue solve a sustained throughput shortage?**  
    Expected answer points: no; absorbs finite bursts; backlog grows when arrival exceeds completion; add capacity or reduce load.
11. **How would you find sustainable capacity?**  
    Expected answer points: progressive representative test; SLO/error/correctness constraints; saturation knee; steady state; headroom.
12. **Why can retries make a throughput dashboard misleading?**  
    Expected answer points: physical attempts rise while logical goodput falls; label attempts; use idempotency and retry budgets.

