# Fanout Pattern

## 1. What Fanout Is

Fanout takes one input and distributes copies or derived work to multiple independent destinations.

~~~text
OrderConfirmed
  |-> Notification
  |-> Loyalty
  |-> Analytics
  `-> Fulfillment
~~~

The producer does not gather the destinations' responses into one combined result. That distinction separates fanout from scatter-gather.

## 2. The Problem Before Fanout

Direct producer logic:

~~~text
Order calls Notification
Order calls Loyalty
Order calls Analytics
Order calls Fulfillment
~~~

Problems:

- Producer knows every consumer.
- Optional consumers delay/fail the primary flow.
- Adding a consumer changes producer.
- One slow consumer blocks others.
- Bursts hit all consumers immediately.

Fanout sends one publication into independent delivery paths.

### Benefits

- A producer publishes once while independent consumer purposes evolve and scale separately.
- A slow or failed consumer need not stop healthy consumers when subscriptions are isolated.
- New reactions can be added without extending a synchronous producer call chain.

### Costs and New Problems

- Every subscription amplifies delivery, storage, retry, and observability work.
- Consumers must handle duplicates, lag, ordering scope, replay, and schema evolution.
- Sensitive data is copied to more destinations and needs access, retention, and deletion controls.

## 3. Messaging Fanout Architecture

~~~mermaid
flowchart LR
    P["Publisher"] --> T["Topic / event bus"]
    T --> Q1["Notification queue"]
    T --> Q2["Loyalty queue"]
    T --> Q3["Analytics queue"]
    Q1 --> C1["Notification consumers"]
    Q2 --> C2["Loyalty consumers"]
    Q3 --> C3["Analytics consumers"]
~~~

Topic provides copy/routing. Per-consumer queues provide buffering, retry, DLQ, and independent scaling.

## 4. Fanout vs Competing Consumers

### Fanout

Each consumer domain/subscription gets a copy.

~~~text
one event -> Notification copy + Analytics copy
~~~

### Competing consumers

Several workers in one consumer group/queue share work; one logical worker handles each message.

~~~text
one Notification copy -> one of N notification workers
~~~

Combine them: one queue per domain, multiple workers per queue.

## 5. Fanout Types

### Fixed recipient list

Publisher/router knows destinations.

### Pub/Sub

Subscribers register independently.

### Rule-based event bus

Routes by event attributes/patterns.

### Stream consumer groups

Independent groups read same retained event log.

### Request fanout

One service calls several independent dependencies, sometimes without gathering. For required combined responses, it becomes scatter-gather.

## 6. Delivery Guarantees

Each subscription may have independent:

- At-most-once or at-least-once
- Retention
- Retry
- Ordering
- DLQ
- Filtering

Exactly-once business effects are not implied. Consumers must be idempotent for durable side effects.

## 7. Reliable Publication

If event follows database state:

~~~text
commit OrderConfirmed + outbox record
-> relay publishes to fanout topic
~~~

Without outbox/atomic publication intent, a crash can commit state but omit every fanout reaction.

Fanout solves distribution, not source dual-write.

## 8. Slow Consumer Isolation

One shared synchronous loop:

~~~text
send A -> wait
send B -> wait
send C -> wait
~~~

lets A delay B/C.

Independent queue/subscription:

- Each has its own backlog and age.
- Each scales separately.
- Each has own retry/DLQ.
- One can be paused/replayed.

A shared stream may still have broker/partition throughput limits; isolate consumer groups and capacity.

## 9. Filtering

Examples:

- Notification only for customer-facing events.
- Fraud only for high-risk payments.
- Region-specific consumer only for resident tenant data.

Filter at broker/router reduces unwanted delivery, but:

- Rule changes are production configuration.
- Producer event must contain safe routing metadata.
- Sensitive fields may still reach broker.
- Overlapping rules can duplicate delivery.
- Missing rule can silently omit critical consumer.

Test and audit routing rules.

## 10. Ordering

Fanout can preserve order per partition/key independently for each subscription, but:

- Different consumers progress at different speeds.
- Retry can block/reorder depending on broker.
- Filters remove events from one view.
- Global order is expensive.

Use aggregate version:

~~~text
Order ord-42 versions 8, 9, 10
~~~

Consumers define stale/gap behavior. Do not coordinate consumers by assuming they process simultaneously.

## 11. Idempotent Consumers

Event can duplicate due to:

- Publisher retry/outbox relay crash
- Broker redelivery
- Consumer crash before acknowledgement
- Replay

Use durable event/business ID with effect in one transaction.

For email, use event/message ID as provider idempotency key where supported or record send operation before/reconcile ambiguous provider outcome.

## 12. Fanout Amplification

One input creates N deliveries:

~~~text
100,000 events/second * 20 subscriptions
= 2,000,000 deliveries/second before retry
~~~

Capacity/cost includes:

- Broker writes/reads
- Network bytes
- Consumer storage/compute
- Retry and replay
- Logs/traces
- Duplicated sensitive data

Adding subscribers is not free even if producer code does not change.

## 13. Backpressure

Each consumer backlog can grow.

Measure:

- Queue depth
- Oldest age
- Stream lag
- Arrival and completion rate
- Retry/DLQ
- Storage retention remaining

Responses:

- Scale consumer
- Bound concurrency to dependency
- Batch
- Pause lower priority
- Extend retention intentionally
- Shed/coalesce safe events
- Rebuild projection from source/archive

Do not let one recovering consumer flood a shared database.

## 14. Fanout on Write

Social feed example:

When user posts, push post reference into followers' home timelines.

~~~text
one post -> N follower timeline writes
~~~

**Advantages**

- Fast feed reads
- Work paid at publish time

**Costs**

- Write amplification
- Celebrity with millions of followers creates huge job
- Timeline correction/delete fanout
- Storage duplication

Use queues, batching, partitioning, idempotency, and backpressure.

## 15. Fanout on Read

At feed read time:

1. Fetch recent posts from followed accounts.
2. Merge/rank.

**Advantages**

- Cheap writes
- No precomputed timeline for inactive users

**Costs**

- High read fanout/tail latency
- Expensive merge/rank
- Hard for users following many accounts

This is a scatter-gather-like read because results are collected.

## 16. Hybrid Social Timeline

Common:

- Fanout-on-write for ordinary accounts.
- Fanout-on-read for celebrity accounts.
- Merge both at read.

Decision uses follower count, activity, freshness, storage, and feed SLO.

Thresholds need hysteresis/migration behavior when an account becomes "celebrity."

## 17. Notification Fanout

One notification event may fan to:

- Email
- SMS
- Push
- In-app inbox

But user preferences and channel policy need a notification-domain owner.

Better:

~~~text
OrderConfirmed -> Notification service
Notification decides channels/preferences
-> channel-specific queues
~~~

Do not make Order service know every channel.

## 18. Fanout vs Scatter-Gather

| Fanout | Scatter-gather |
|---|---|
| Independent destinations react | Coordinator expects results |
| No combined response required | Aggregator combines/selects |
| Often events/notifications | Queries, quotes, parallel tasks |
| Consumer lag independent | Overall deadline/completeness required |

Fanout can be the scatter phase, but adding correlation and aggregation creates scatter-gather.

## 19. Fanout vs Load Balancing

Load balancing sends one request to one selected replica.

Fanout sends copies/work to multiple destinations.

Using one queue with competing workers is load distribution, not multi-domain fanout.

## 20. Replay and New Subscribers

Pub/sub without retained history only gives events after subscription.

For new projection:

- Replay retained stream
- Backfill from authoritative database/snapshot
- Read archive/data lake
- Then catch live events from checkpoint

Define bootstrap and schema compatibility. "Just subscribe" does not build historical state.

## 21. Privacy and Deletion

Fanout copies data widely.

- Minimize payload.
- Classify fields.
- Restrict subscription/filter access.
- Encrypt.
- Track consumers/owners.
- Define retention.
- Propagate delete/correction.
- Reconcile downstream copies.
- Avoid production data to test without privacy approval.

One forgotten consumer can retain deleted personal data.

## 22. Observability

Per event and subscription:

- Publish rate/error/latency
- Number of matched destinations
- Delivery rate/bytes
- Oldest age/lag
- Retry/DLQ
- Consumer processing/business outcome
- Hot partition/key
- Filter/rule version
- End-to-end publication-to-effect latency

Trace context can link reactions, but durable event/correlation IDs support long lag/replay.

## 23. Testing

- Publisher/outbox failure
- Duplicate/redelivery
- Slow/down consumer isolation
- Filter overlap/miss
- Ordering/gap/retry
- Broker/retention exhaustion
- New subscriber backfill/live handoff
- Celebrity/hot-key fanout
- Delete/privacy propagation
- Consumer recovery surge
- Schema/version compatibility
- End-to-end business reconciliation

## 24. E-Commerce Example

`OrderConfirmed` fans to:

- Fulfillment queue
- Loyalty queue
- Notification queue
- Analytics stream

Fulfillment is required for business completion monitoring, but it still consumes independently through a durable queue. Analytics lag does not block fulfillment.

Each consumer has its own idempotency, retry/DLQ, SLO, privacy scope, and owner.

## 25. AWS Example

Common:

~~~text
publisher -> SNS topic
              |-> SQS fulfillment
              |-> SQS notification
              `-> SQS analytics
~~~

EventBridge supports rule-based routing; Kinesis/MSK supports retained stream consumer groups. Lambda can consume supported sources.

Use one SQS queue per independent consumer domain so backpressure/retry are isolated. Product limits and FIFO semantics must be checked for the exact service.

## 26. Common Mistakes

- One competing queue expected to reach every domain
- Producer calls every optional consumer synchronously
- Fanout expected to aggregate results
- No outbox before publish
- No consumer idempotency
- Slow consumer blocks shared delivery
- Subscriber count/cost amplification ignored
- Global ordering assumed
- New subscriber has no historical backfill
- One user creates unbounded social write fanout
- Sensitive payload copied to all subscribers
- Delete/replay/reconciliation not designed

## 27. Fanout Checklist

- One input truly needs independent multiple destinations.
- Producer owns fact, not every consumer action.
- Topic/rules and per-domain queue/group topology is explicit.
- Source publication is durable through outbox/CDC where required.
- Delivery, retry, ordering key, retention, and DLQ are per subscription.
- Consumers are idempotent and independently scalable.
- Amplification in deliveries/bytes/storage/cost is capacity planned.
- Slow consumer/recovery backpressure cannot harm others.
- New subscriber backfill and live handoff are defined.
- Hot/celebrity fanout has hybrid/coalescing/rate strategy.
- Payload/privacy/delete ownership is minimal and auditable.
- Metrics cover publish through each business effect.

## 28. Popular Interview Questions

1. **What is fanout?**  
   Expected answer points: distribute one input/event into multiple independent destinations/copies without gathering combined response.
2. **Fanout versus competing consumers?**  
   Expected answer points: every domain/subscription receives copy versus workers in one group share one logical copy.
3. **Why use one queue per subscriber domain?**  
   Expected answer points: independent buffering, retry/DLQ, scaling, retention and slow-consumer isolation.
4. **How do you publish fanout reliably after a database write?**  
   Expected answer points: transactional outbox/CDC, then topic; at-least-once and idempotent consumers.
5. **Fanout versus scatter-gather?**  
   Expected answer points: independent reactions/no aggregate versus coordinator expects/correlates/combines responses by deadline.
6. **What is fanout amplification?**  
   Expected answer points: one event becomes N deliveries plus retries/storage/compute/privacy copies; capacity and cost multiply.
7. **How is ordering handled?**  
   Expected answer points: scope by aggregate/partition, version/gap policy; subscriptions progress independently, no global simultaneity.
8. **Fanout on write versus read?**  
   Expected answer points: precompute follower timelines with write amplification versus query/merge at read with latency fanout.
9. **How do you handle celebrity users?**  
   Expected answer points: hybrid write for normal/read for high-follower, queue/batch/hot-key/backpressure and merge.
10. **How does a new subscriber get old data?**  
    Expected answer points: retained stream replay or snapshot/backfill then atomic checkpoint/live catch-up.
11. **What are privacy risks?**  
    Expected answer points: data copied to broker/queues/consumers/archives; minimize, authorize, retain/delete/reconcile.
12. **What should be monitored?**  
    Expected answer points: publish/match/delivery, per-subscription age/lag/retry/DLQ, hot key, bytes and business completion.
