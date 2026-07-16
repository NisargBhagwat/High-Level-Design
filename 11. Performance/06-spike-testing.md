# Spike Testing

## 1. What Spike Testing Is

Spike testing applies a sudden, steep increase or decrease in traffic to evaluate transient behavior.

Examples:

- A flash sale opens at exactly 10:00.
- A celebrity post sends millions of users to one item.
- A push notification causes simultaneous login.
- One Region fails and traffic moves to another.
- A webhook provider releases a delayed batch.
- Clients reconnect together after a network outage.

The key variable is the **rate of change**, not only the maximum traffic.

## 2. The Problem Before Spike Testing

A system may handle 10,000 RPS after autoscaling and caches are warm, yet fail when traffic jumps from 1,000 to 10,000 RPS in 10 seconds.

Steady tests hide:

- Autoscaling reaction delay
- Cold instance and cache behavior
- Connection establishment storms
- Cache stampedes
- Queue bursts
- Synchronized retries
- Login/session-store hot spots
- Rate-limit and load-shedding behavior

Spike testing validates the transition into and out of high load.

## 3. Spike vs Load vs Stress Testing

| Test | Main variable | Primary question |
|---|---|---|
| Load | Expected sustained level | Can requirements be met normally? |
| Stress | Increasing overload | Where is the limit and how does failure occur? |
| Spike | Rapid change | Can the system absorb/react to a sudden surge? |
| Soak | Long duration | Does performance degrade over time? |

A spike can remain below the known stress limit and still cause failure because capacity cannot activate quickly enough.

## 4. Define the Spike Shape

A precise profile states:

- Baseline rate
- Time to rise
- Peak rate
- Peak duration
- Time to fall
- Number and spacing of repeated spikes
- Operation/key/geographic distribution

Example:

~~~text
1,000 RPS for 10 minutes
increase to 12,000 RPS in 10 seconds
hold for 3 minutes
drop to 1,000 RPS in 10 seconds
observe recovery for 20 minutes
repeat twice
~~~

~~~mermaid
xychart-beta
    title "Spike Workload"
    x-axis ["Baseline", "Jump", "Peak", "Drop", "Recovery"]
    y-axis "Requests per second" 0 --> 12000
    line [1000, 12000, 12000, 1000, 1000]
~~~

If the Markdown renderer does not support xychart, the same profile can be represented in a table. The numeric definition is the source of truth.

## 5. Capacity Reaction Timeline

Map the timing:

~~~text
T+0s:   traffic jumps
T+15s:  scaling metric crosses threshold
T+60s:  scaling decision occurs
T+120s: new instances provisioned
T+150s: instances pass readiness
T+180s: caches and connection pools warm
~~~

For three minutes, existing capacity must either serve, queue, reject, or degrade traffic.

This gives a burst-capacity requirement:

~~~text
burst backlog ~= (arrival rate - completion rate) x reaction time
~~~

Example:

~~~text
arrival = 12,000 RPS
existing completion = 4,000 RPS
reaction = 120 seconds
backlog generated = 8,000 x 120 = 960,000 requests
~~~

Queueing nearly one million interactive requests may violate every deadline. Pre-scaling or admission control may be more appropriate.

## 6. Autoscaling and Pre-Scaling

Reactive autoscaling is useful when:

- Traffic growth is slower than capacity activation.
- Requests can tolerate temporary queueing.
- Startup and readiness are fast.
- Downstream systems can scale too.

Pre-scaling is useful when:

- The event time is known.
- Instance/database/cache warm-up is slow.
- Queueing would violate user latency.
- Failure would be expensive.

Keep baseline reserved capacity for unpredictable spikes based on risk and cost. Scaling only stateless compute is insufficient if databases, caches, quotas, or partitions remain fixed.

## 7. Cache Stampede During a Spike

Many simultaneous requests may miss the same key:

~~~text
hot key expires -> 20,000 requests miss -> 20,000 database queries
~~~

Mitigations:

- Request coalescing or single-flight lock
- Refresh-ahead
- Stale-while-revalidate
- Jittered expiration times
- Prewarming known hot data
- Per-key concurrency limits
- Database protection and fallback

Test both warm and expiry-boundary scenarios. A permanently warm cache misses the dangerous transition.

## 8. Connection Storms and Cold Paths

A spike can cause:

- New TLS handshakes
- Database connection creation
- DNS lookups
- Container/image startup
- Lazy module initialization
- Just-in-time compilation
- Credential refresh
- Cache population

Mitigations:

- Connection reuse and pooling
- Staggered startup and jitter
- Minimum warm capacity
- Readiness only after critical initialization
- Pool connection-rate limits
- Proxying database connections
- Prewarming before scheduled events

Avoid allowing thousands of new application instances to open database connections simultaneously.

## 9. Queues and Burst Absorption

A durable queue can absorb a finite asynchronous burst when:

- Work need not complete interactively.
- Producers can enqueue fast enough.
- Storage capacity is sufficient.
- Consumers can later process faster than normal arrival rate.
- The recovery time meets the business objective.

Use oldest-message age, not queue depth alone.

Example:

~~~text
Spike adds 6 million jobs.
After spike, spare consumer capacity = 20,000 jobs/second.
Minimum drain time = 6,000,000 / 20,000 = 300 seconds.
~~~

Real drain time may be longer due to retries and variable job cost.

## 10. Retry and Reconnect Storms

When many clients fail at once, identical retry intervals synchronize them:

~~~text
all fail at T
all retry at T+1s
all fail again
all retry at T+3s
~~~

Use:

- Exponential backoff
- Jitter
- Server-provided retry hints
- Retry budgets
- Circuit breakers
- Idempotency
- Randomized reconnect and polling schedules

The spike test should include realistic client retry behavior, or a second test should specifically validate it.

## 11. Load Shedding and Fairness

When immediate capacity is insufficient:

- Reject low-priority work early.
- Rate-limit per tenant/user/API key.
- Reserve capacity for critical operations.
- Serve stale or reduced responses.
- Use waiting-room/admission tokens.
- Cap per-key or per-partition concurrency.

A global first-come-first-served queue can let one tenant or hot key consume all capacity. Test fairness as well as aggregate success.

## 12. Correctness During Spikes

Validate:

- No lost accepted writes
- No duplicate business actions after retry
- Correct inventory and payment state
- Idempotency under concurrent duplicates
- Ordering where required
- No stale cache overwrite
- Queue redelivery and DLQ behavior
- Reconciliation after recovery

Performance protection must not weaken data integrity.

## 13. Sudden Drop and Scale-In

The falling edge matters:

- Does an enormous queue continue to drive load?
- Does autoscaling remove capacity too quickly?
- Are in-flight requests drained?
- Do connections close safely?
- Does cache churn repeat?
- Do costs remain elevated due to stuck scale-out?
- Does scaling oscillate?

Use scale-in stabilization and graceful draining. Recovery ends when latency, queues, errors, and resource state return to acceptable levels, not merely when incoming traffic falls.

## 14. Real-World Example: Notification Campaign

A social platform sends a notification to 10 million users. Traffic rises from 5,000 to 80,000 RPS in one minute, concentrated on one post.

Observed:

- Compute scales, but the same cache key becomes network-bound.
- At key expiry, database reads jump.
- Mobile clients retry with the same schedule.
- Comment writes queue behind read traffic.

Improvements:

1. Prewarm and replicate the known hot object.
2. Add request coalescing and stale-while-revalidate.
3. Separate read and write capacity.
4. Apply per-key limits and CDN caching where valid.
5. Jitter client retries and cache TTL.
6. Pre-scale before scheduled campaigns.
7. Protect comment-write admission and idempotency.

New problems:

- Replicated cache content needs invalidation.
- Stale reads need a product freshness contract.
- Pre-scaling costs money.
- Per-key controls need fair defaults.

## 15. AWS Example

An AWS design could pre-scale ECS/EKS/EC2 capacity, configure Lambda concurrency, use CloudFront/ElastiCache for cacheable reads, SQS for asynchronous bursts, and monitor RDS/DynamoDB limits and throttling.

Do not assume every managed service scales instantly. Quotas, partitions, warm-up, connection limits, and downstream dependencies still determine transient behavior.

## 16. Spike-Test Checklist

- Derive baseline, rise time, peak, duration, fall, and repetition from risk.
- Include realistic operation, key, and geographic concentration.
- Measure scaling detection, provisioning, readiness, and warm-up time.
- Test cache expiration and cold-path behavior.
- Observe connections, pools, queues, partitions, and quotas.
- Model retries/reconnects with backoff and jitter.
- Validate load shedding, priority, and tenant fairness.
- Check idempotency and business correctness.
- Calculate backlog and drain time.
- Test sudden drop, scale-in, and recovery.
- Pre-scale known events where reaction time is too slow.
- Keep automatic stop and environment safety controls.

## 17. Popular Interview Questions

1. **What is spike testing?**  
   Expected answer points: sudden steep load change; transient capacity, scaling, cache, connection, queue, and recovery behavior.
2. **How is a spike test different from a stress test?**  
   Expected answer points: rate of change versus progressive overload/limit; spike may be below steady-state capacity.
3. **Why can a system fail a spike but pass a load test at the same peak RPS?**  
   Expected answer points: autoscaling lag, cold caches/instances, connection storms, synchronized clients.
4. **How do you define a spike profile?**  
   Expected answer points: baseline, rise, peak, duration, fall, repetitions, operation/key/geography distribution.
5. **How do you estimate burst backlog?**  
   Expected answer points: arrival minus completion times reaction duration; compare deadlines, queue storage, and drain capacity.
6. **When should you pre-scale?**  
   Expected answer points: known event; slow activation/warm-up; interactive deadlines; high business risk; downstream readiness.
7. **How does a cache stampede occur during a spike?**  
   Expected answer points: concurrent miss/expiry; duplicate origin work; coalescing, refresh-ahead, stale, jitter, prewarm.
8. **Why use jitter for retries?**  
   Expected answer points: desynchronize clients; reduce recurring waves and correlated load; combine with backoff/budgets.
9. **Can a queue always absorb a spike?**  
   Expected answer points: only finite async burst; storage, producer limit, drain rate, age objective; no sustained-capacity creation.
10. **What should be validated after the spike drops?**  
    Expected answer points: queue drain, scale-in, no oscillation, connection/drain safety, latency/errors, correctness.
11. **How do you protect critical traffic during a spike?**  
    Expected answer points: admission, priority, per-tenant/key limits, reserved capacity, degradation, waiting room.
12. **What correctness issues appear during spikes?**  
    Expected answer points: duplicate retries, lost writes, race/ordering, stale cache writes, inventory/payment inconsistency.

