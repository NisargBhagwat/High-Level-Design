# Backpressure

## 1. What Backpressure Is

Backpressure is a system's controlled response when work arrives faster than a component can safely process it.

It answers:

> When consumers, databases, or dependencies are saturated, how does the system slow, buffer, reject, or degrade incoming work without collapsing?

Backpressure is not only a messaging concern. It applies to APIs, streams, databases, thread pools, sockets, and multi-stage pipelines.

## 2. The Problem Before Backpressure

Assume producers generate 10,000 messages per second, but consumers complete only 6,000 per second.

```text
arrival rate (lambda) = 10,000/s
service rate (mu)     =  6,000/s
backlog growth        =  4,000/s
```

After ten minutes, approximately 2.4 million additional messages are waiting, before retries and variable message cost.

If every layer accepts unlimited work:

- Memory queues grow until processes fail.
- Request latency becomes unbounded.
- Connection/thread pools exhaust.
- Timeouts trigger retries.
- Retries add more load.
- The dependency receives a traffic storm.
- The whole system can enter cascading failure.

## 3. A Queue Is a Buffer, Not a Cure

A durable queue absorbs temporary bursts and decouples producer availability from consumer availability.

It cannot solve sustained overload.

```mermaid
flowchart LR
    P["Producer: 10k/s"] --> Q["Queue backlog grows"]
    Q --> C["Consumer: 6k/s"]
```

If average arrival rate remains above average completion rate, the queue eventually reaches retention, storage, business-age, or cost limits.

The complete solution must reduce arrival rate, increase safe service rate, shed work, or change the product requirement.

## 4. What Backpressure Solves

Good backpressure:

- Keeps memory and concurrency bounded
- Protects downstream dependencies
- Converts uncontrolled failure into explicit behavior
- Preserves capacity for high-priority work
- Gives autoscaling time to react
- Prevents retry amplification
- Makes overload observable

It introduces trade-offs: more latency, rejected/deferred work, reduced features, or producer throttling.

## 5. Flow-Control Decision Hierarchy

When overloaded, a system can:

1. **Slow:** ask producer to send less or consumer to fetch less.
2. **Buffer:** hold a bounded amount of durable work.
3. **Scale:** add capacity while dependencies permit it.
4. **Degrade:** skip optional work or lower quality.
5. **Shed:** reject/drop according to explicit policy.

A production design commonly uses all five at different thresholds.

## 6. Push Versus Pull

### Push delivery

Broker/service sends work to the consumer. It requires credits, prefetch, concurrency limits, or rejection behavior so a fast producer cannot flood the receiver.

### Pull delivery

Consumer requests work when it has capacity. This naturally exposes demand but still needs bounded fetch size and local queues.

Pull does not guarantee safety: a consumer can poll 10,000 messages into memory and overwhelm itself.

## 7. Bounded Concurrency

Never create one unbounded task per message.

Use a semaphore, worker pool, or fixed number of in-flight handlers:

```mermaid
flowchart LR
    B["Broker"] --> F["Fetcher"]
    F --> Q["Bounded local buffer"]
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> W3["Worker 3"]
    W1 --> D[("Database")]
    W2 --> D
    W3 --> D
```

The limit should derive from downstream capacity, latency, connection pool size, and per-message resource cost.

## 8. Prefetch and In-Flight Limits

Prefetch is how much unacknowledged work a broker delivers ahead of completion.

- Too low: idle time and poor throughput.
- Too high: uneven distribution, large replay after crash, high memory, and excessive dependency concurrency.

RabbitMQ prefetch, SQS receive batch/concurrency, Kafka poll size, and stream fetch buffers all play related roles, though semantics differ.

## 9. Pause and Resume

A stream consumer can stop fetching or pause assigned partitions when its local work limit is reached, then resume after capacity returns.

Important distinction:

- Pause data fetching.
- Continue any required heartbeat/group coordination.

Stopping all polling incorrectly may cause ownership loss and rebalance, making overload worse.

## 10. Rate Limiting

Rate limiting caps work admitted per time interval.

Apply it at useful boundaries:

- Per producer
- Per tenant
- Per API key
- Per event type
- Per downstream dependency
- Globally during an incident

Token-bucket limits allow bounded bursts; leaky-bucket-like shaping smooths output. Fairness prevents one tenant from consuming all shared capacity.

## 11. Producer Throttling

When the producer can react, signal overload through:

- HTTP `429 Too Many Requests` with retry guidance
- Broker quota/throttling
- Reduced credits/window
- Slower acknowledgement
- Explicit capacity API or feedback channel

The producer must honor the signal with bounded, jittered retry. Immediate retry converts throttling into additional load.

## 12. Batching

Batching increases throughput by amortizing network and database overhead.

Trade-offs:

- Larger batches improve efficiency.
- Larger batches increase latency, memory, retry scope, and slow-message impact.
- One invalid record should not force infinite retry of an entire large batch.

Use maximum batch size plus maximum wait time, and define partial failure semantics.

## 13. Autoscaling

Messaging consumers should often scale from work signals rather than CPU alone.

Useful signals:

- Oldest-message age
- Consumer lag
- Lag growth rate
- Arrival and completion rates
- Handler latency
- CPU/memory/network
- Downstream saturation

```text
desired consumers ~= arrival rate * average processing time / target utilization
```

This is a starting estimate, not a guarantee. Partition count, workload skew, and dependency capacity impose limits.

## 14. Queue Depth Versus Message Age

Queue depth says how much work is waiting. Age says how long business work has waited.

Depth can mislead:

- One million messages processed at 100,000/s may be healthy.
- One message blocked for thirty minutes may violate an SLO.
- Large messages and small messages have different cost.

Alert on oldest age, age percentiles where available, drain time estimate, and growth rate.

## 15. Estimated Drain Time

A useful approximation when completion exceeds arrival is:

```text
drain time ~= backlog / (completion rate - arrival rate)
```

If arrival is 4,000/s, completion is 5,000/s, and backlog is 3,600,000:

```text
drain time ~= 3,600,000 / 1,000 = 3,600 seconds = 1 hour
```

If completion is less than or equal to arrival, the backlog will not drain without another change.

## 16. Little's Law

For a stable system, Little's Law relates average items in the system, throughput, and average time:

```text
L = lambda * W
```

Where:

- `L` is average work in the system.
- `lambda` is average completed/arrival rate in steady state.
- `W` is average time in the system.

It helps reason that higher concurrency/backlog usually means higher latency unless throughput also improves. It assumes a stable observation period; it does not rescue an ever-growing queue.

## 17. Protect the Downstream Database

Consumer concurrency should not exceed safe database capacity.

Suppose:

- Database pool has 100 connections.
- API traffic needs 60 at peak.
- Background consumers take all 100 during catch-up.

The queue recovery can make the user-facing API fail.

Use separate pools/quotas, reserved capacity, batch writes, connection limits, and adaptive concurrency. Background work should yield to critical paths where business priorities require it.

## 18. Adaptive Concurrency

A fixed limit works for stable workloads. Adaptive concurrency changes the in-flight limit based on observed latency/errors:

- Increase slowly while latency is healthy.
- Decrease quickly when latency or throttling rises.
- Enforce hard minimum and maximum limits.
- Avoid reacting to a single noisy sample.

This resembles congestion control. It must not oscillate aggressively or hide a persistent capacity shortfall.

## 19. Load Shedding

Load shedding deliberately rejects or drops work that the system cannot serve within its value window.

Possible policies:

- Reject newest requests before acceptance.
- Drop expired telemetry.
- Coalesce repeated updates, retaining latest state.
- Skip optional recommendation/audit enrichment.
- Sample low-priority analytics.
- Serve stale cached data.

Never silently shed financial, inventory, or compliance events unless the business contract explicitly permits it.

## 20. Priority and Fairness

One queue with mixed workloads can let low-value bulk jobs delay urgent work.

Use:

- Separate queues/topics and capacity pools
- Priority queues with starvation prevention
- Per-tenant quotas
- Weighted fair scheduling
- Admission control by business class

Priority is end-to-end. A high-priority queue does little if all classes share an exhausted database pool.

## 21. Retry Backpressure

Retries are additional traffic.

If 100,000 messages fail and all retry every second, the unhealthy dependency receives 100,000 requests per second in addition to new traffic.

Control retry pressure with:

- Exponential backoff
- Jitter
- Maximum attempts and elapsed time
- Retry budgets
- Circuit breakers
- Delayed retry queues/topics
- Dependency-specific concurrency limits

See [Retry and DLQ](./07-retry-and-dlq.md).

## 22. Circuit Breaker

A circuit breaker temporarily stops calls to a dependency when failures cross a threshold.

States conceptually:

- Closed: calls flow.
- Open: calls fail/defer quickly.
- Half-open: a small number probes recovery.

This prevents each message from waiting on a known-failing dependency. The event remains delayed, retried later, or routed according to business policy.

## 23. Multi-Stage Pipeline

A pipeline is limited by its bottleneck:

```mermaid
flowchart LR
    I["Ingest 20k/s"] --> P["Parse 20k/s"]
    P --> E["Enrich 8k/s"]
    E --> W["Write 12k/s"]
```

The enrichment stage limits sustainable flow to 8,000/s. Adding writers does not fix it.

Give each stage bounded buffers and observable rates. Propagate pressure upstream or spill to a durable boundary. Unlimited hidden in-process buffers make the bottleneck hard to see.

## 24. Backpressure Versus Backlog

- **Backlog** is accumulated work.
- **Backpressure** is the control response to limited capacity.

A queue can have a temporary backlog with healthy backpressure. A system can also have no durable backlog because it accepts everything into memory and crashes. Queue depth alone does not prove flow control exists.

## 25. Backpressure Versus Rate Limiting

- Rate limiting applies an admission cap, often configured or quota-based.
- Backpressure is the broader dynamic strategy that responds to downstream capacity.

Rate limiting is one backpressure mechanism. Buffering, consumer pause, bounded concurrency, load shedding, and autoscaling are others.

## 26. Backpressure Versus Load Shedding

- Backpressure attempts to slow or defer work.
- Load shedding refuses or discards selected work.

Backpressure is preferred while work remains valuable and buffer limits are safe. Shedding becomes necessary when waiting would violate deadlines, exhaust capacity, or endanger higher-priority work.

## 27. Example: Image Processing

Users upload images to object storage; a queue triggers thumbnail and moderation work.

Design:

```mermaid
flowchart LR
    U["Upload API"] --> S[("Object storage")]
    U --> Q["Image jobs"]
    Q --> C["Bounded worker fleet"]
    C --> GPU["Moderation/GPU service"]
    C --> R[("Result database")]
```

- Upload admission has per-user quotas.
- Queue absorbs short bursts.
- Workers use bounded in-flight jobs based on GPU capacity.
- Autoscaling watches oldest job age.
- Circuit breaker delays moderation calls during outage.
- Duplicate jobs are idempotent by image/version/operation.
- Jobs older than their product value window are cancelled or marked failed.

## 28. Example: Inventory Updates

Inventory writes must not be silently dropped.

- Partition by SKU or reservation key for required order.
- Keep retries durable and idempotent.
- Bound consumer concurrency to database write capacity.
- Reject or throttle new reservation requests when age exceeds the promised window.
- Separate read-model/cache updates from authoritative reservation processing.
- Alert before retention or reservation-expiry deadlines are approached.

The overload policy is business-visible: fail new reservations rather than accept work that cannot be completed safely.

## 29. Kafka Example

For Kafka consumers:

- Lag is buffered in retained partitions.
- Limit records/bytes fetched and local concurrency.
- Pause partitions when local capacity is full while maintaining group health.
- Scale only up to useful partition/downstream limits.
- Watch lag by partition and event age.
- Avoid committing offsets before effects complete.
- Treat retry topics as additional load, not free storage.

One hot partition needs key/partition strategy changes; adding consumers alone cannot split it.

## 30. RabbitMQ Example

For RabbitMQ:

- Configure prefetch to bound unacknowledged deliveries.
- Acknowledge after durable completion.
- Use publisher confirms for reliable publishing.
- Limit consumer concurrency and database calls.
- Avoid immediate requeue loops for failing messages.
- Use delayed retry/DLX topology and bounded attempts.
- Monitor ready messages, unacknowledged messages, publish/deliver/ack rates, and age.

Very high prefetch can make one consumer hoard deliveries and increase recovery cost.

## 31. SQS Example

For SQS:

- Long-poll and receive bounded batches.
- Bound worker concurrency.
- Size/extend visibility timeout for legitimate work.
- Delete only after successful processing.
- Autoscale using oldest-message age, visible messages, and in-flight count.
- Use DLQ/redrive with idempotency.
- Respect in-flight limits and downstream API quotas.

Lambda event-source mappings also need reserved/max concurrency aligned to downstream capacity; automatic scaling is not automatically safe scaling.

## 32. Kinesis Example

For Kinesis:

- Shards bound write/read throughput and ordered parallelism.
- Monitor iterator age and per-shard throttling.
- Choose partition keys that avoid hot shards.
- Reshard when sustained traffic requires it.
- Bound processing and checkpoint after safe completion.
- Account for replay traffic during recovery.

Resharding capacity without fixing a single dominant key may leave skew unresolved.

## 33. Recovery After an Outage

When a dependency recovers, draining the backlog at maximum speed can cause a second outage.

Use controlled recovery:

1. Verify dependency health with probes.
2. Resume a small amount of work.
3. Increase concurrency gradually.
4. Keep new traffic and retry traffic within a total budget.
5. Watch latency, errors, saturation, and backlog drain rate.
6. Pause or reduce immediately if health degrades.

This is often called brownout recovery or controlled ramp-up.

## 34. Failure Scenarios

### Queue grows forever

Average completion is below arrival. Scale/optimize, throttle producers, reduce work, or shed according to policy.

### Consumers scale and database fails

Autoscaling ignored downstream capacity. Cap concurrency and reserve database resources.

### Timeout causes retry storm

Use retry budgets, jittered backoff, circuit breaker, and deduplicated in-flight work.

### Memory grows although broker is healthy

Fetcher/local task creation is unbounded. Add bounded buffer and pause fetch.

### Backlog drains but old events cause incorrect state

Use versions, expiry/value windows, idempotency, and state-based conditional updates.

### One tenant blocks everyone

Use fair scheduling, per-tenant quota, and workload isolation.

## 35. Metrics and SLOs

Measure at each stage:

- Arrival, fetch, start, completion, failure, retry, and discard rates
- Queue depth and bytes
- Oldest-message/event age
- End-to-end latency percentiles
- In-flight and local-buffer utilization
- Consumer lag per partition/shard
- Handler concurrency and saturation
- Dependency latency/error/throttle rate
- Retry amplification ratio
- Autoscaling desired/actual capacity
- DLQ age/rate
- Expired or shed work by reason
- Estimated drain time

An SLO should express business delay, such as "99.9% of payment events applied within 30 seconds," not only infrastructure depth.

## 36. Advantages

- Prevents resource exhaustion
- Protects dependencies and critical traffic
- Makes overload controlled and observable
- Improves fairness and recovery behavior
- Allows durable buffering of temporary bursts

## 37. Costs and New Problems

- Higher latency under pressure
- Rejected, deferred, degraded, or dropped work
- More policy and tuning complexity
- Risk of oscillating autoscaling/adaptive limits
- Backlog storage and replay cost
- Priority starvation if fairness is weak

Backpressure does not remove overload; it determines how the system behaves during overload.

## 38. Common Misconceptions

### "Kafka/SQS gives backpressure automatically"

They provide durable buffering and controls, but applications must bound fetching, concurrency, retries, and dependencies.

### "Autoscaling solves every backlog"

Not when partitions, a hot key, quotas, or the database are the limit.

### "High queue depth is always bad"

It depends on event age, processing rate, capacity, retention, and SLO.

### "Never reject work"

Accepting work that cannot complete before its deadline can be worse than an explicit rejection.

### "Retries are separate from normal capacity"

Retries consume the same networks, workers, and dependencies unless explicitly isolated.

## 39. Design Checklist

- What are normal, burst, and failure arrival rates?
- What is safe completion capacity at every stage?
- Where is the bottleneck?
- Which buffers are durable and bounded?
- What are retention and maximum useful age?
- How is fetch/in-flight concurrency limited?
- Can pressure propagate to the producer?
- What is throttled per tenant or workload?
- Which work can degrade, coalesce, expire, or shed?
- How are retries budgeted and delayed?
- What protects each downstream dependency?
- Which signal drives autoscaling?
- What partition/shard limit caps scaling?
- How will backlog recovery ramp safely?
- Which business-age SLO and alerts apply?

## 40. Interview Summary

Backpressure is controlled overload behavior. A queue absorbs bursts but cannot fix sustained arrival above completion. Build bounded fetch, buffers, concurrency, and retries; protect downstream dependencies with quotas, rate limits, circuit breakers, and adaptive limits; scale from age/lag while respecting partitions and dependency capacity; and explicitly degrade or shed work when its value window expires. Queue age and end-to-end SLO matter more than depth alone. Recovery must ramp gradually because replay and retry traffic can overwhelm a recently restored dependency.

## 41. Popular Interview Questions

### 1. What is backpressure?

Expected answer points:

- Controlled response when demand exceeds safe processing capacity.
- Slow, buffer, scale, degrade, or shed work.

### 2. Does a message queue solve backpressure?

Expected answer points:

- It buffers temporary bursts and decouples availability.
- Sustained arrival above completion still grows without bound.

### 3. Queue depth or oldest-message age: which is better?

Expected answer points:

- Both help, but age maps more directly to business delay/SLO.
- Include growth rate and drain-time estimate.

### 4. How do you protect a database from consumers?

Expected answer points:

- Bound concurrency/pools, batch safely, reserve capacity, adaptive limits.
- Scale consumers only within database capacity.

### 5. How do retries affect backpressure?

Expected answer points:

- They amplify load during failure.
- Use backoff, jitter, budgets, circuit breaker, and delayed retry.

### 6. What is the difference between rate limiting and backpressure?

Expected answer points:

- Rate limiting is an admission-control mechanism.
- Backpressure is the wider overload-control strategy.

### 7. How should a messaging consumer autoscale?

Expected answer points:

- Age/lag growth, arrival/completion rates, processing latency.
- Respect partition and dependency limits; avoid thrashing.

### 8. What is load shedding?

Expected answer points:

- Explicit rejection/drop/degradation when work cannot be served safely.
- Requires business priority, expiry, and audit policy.

### 9. Why is unbounded concurrency dangerous?

Expected answer points:

- Exhausts memory, threads/connections, and downstream capacity.
- Increases timeout/retry cascade and crash replay.

### 10. How do you safely drain backlog after recovery?

Expected answer points:

- Probe, start small, ramp gradually, enforce total new+retry budget.
- Watch dependency saturation and reduce quickly on regression.

