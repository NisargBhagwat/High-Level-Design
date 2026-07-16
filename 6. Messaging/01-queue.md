# Message Queue

## 1. What a Queue Is

A message queue is an intermediary that stores messages until one eligible consumer receives and processes them.

```mermaid
flowchart LR
    P1["Producer 1"] --> Q[("Queue")]
    P2["Producer 2"] --> Q
    Q --> C1["Consumer 1"]
    Q --> C2["Consumer 2"]
    Q --> C3["Consumer 3"]
```

Multiple consumers normally compete for work. One message is assigned to one consumer attempt, not broadcast to every consumer.

## 2. The Problem Before Queues

With synchronous service-to-service calls:

```text
Order API -> Email service -> Inventory service -> Analytics service
```

the caller:

- Waits for every downstream service.
- Fails when an optional dependency is unavailable.
- Must handle downstream latency and retries.
- Creates traffic spikes directly at consumers.
- Couples deployment and capacity.

A queue accepts work now and allows consumers to process it independently.

## 3. Core Benefits

- **Temporal decoupling:** producer and consumer need not be available simultaneously.
- **Load leveling:** queue absorbs bursts and consumers drain at sustainable rate.
- **Independent scaling:** add consumers without changing producers.
- **Failure isolation:** temporary consumer failure does not immediately fail producer request.
- **Retry support:** failed work can be redelivered.
- **Backpressure signal:** queue depth and message age reveal processing debt.

## 4. New Problems Introduced

- Processing becomes asynchronous.
- Messages can be duplicated.
- Completion is not immediate.
- Queue can build an unbounded backlog.
- Ordering may be limited.
- Poison messages can retry forever.
- Producer database commit and message publication can diverge.
- Consumers need idempotency and observability.

A queue moves complexity from synchronous availability to asynchronous state management.

## 5. Message Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Available: producer sends
    Available --> InFlight: consumer receives
    InFlight --> Completed: acknowledge/delete
    InFlight --> Available: failure/timeout/reject with requeue
    InFlight --> DeadLettered: retry limit/policy
    Available --> Expired: retention or message TTL
```

Exact names vary by broker, but every design should explain equivalent states.

## 6. Producer Send

A reliable producer should know whether the broker accepted responsibility for the message.

Possible acknowledgement meanings:

- Written to client socket only
- Received by one broker process
- Stored in broker memory
- Written to durable log
- Replicated to quorum
- Routed to at least one queue

Do not say "message sent" without defining the acknowledgement boundary.

## 7. Consumer Acknowledgement

A consumer should acknowledge only after the required business effect is durably complete.

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer
    participant D as Database

    Q->>C: Deliver message M
    C->>D: Apply idempotent update
    D-->>C: Commit
    C-->>Q: Acknowledge M
```

If acknowledgement happens before commit, a crash can lose work. If it happens after commit and the acknowledgement is lost, the message is delivered again; idempotency handles it.

## 8. At-Most-Once Delivery

Message is delivered zero or one time.

Typical behavior:

- Remove/ack before processing or no redelivery.
- Consumer crash can lose the message.
- No duplicate processing from broker retries.

Good for:

- Best-effort telemetry
- Replaceable notifications
- Work where duplicates are worse than loss and loss is acceptable

## 9. At-Least-Once Delivery

Message is retried until acknowledged or moved/expired according to policy.

Benefits:

- Stronger chance that work eventually happens.

Cost:

- Duplicate delivery is normal.
- Consumer effects must be idempotent/deduplicated.

This is the common practical model for business workflows.

## 10. Exactly-Once Claims

"Exactly once" must identify the boundary:

- Exactly one broker record?
- Exactly one consumer callback?
- Exactly one database update?
- Exactly one external email/payment?

Networks can lose acknowledgements after effects commit. A robust practical design is:

```text
at-least-once delivery + stable message ID + atomic/idempotent effect
= one effective business outcome within a defined scope
```

## 11. Visibility Timeout or Unacked State

Some queues hide a delivered message for a visibility period. Others track it as unacknowledged on a channel/consumer.

If processing exceeds the timeout or connection closes, message can be redelivered.

Visibility/ack timeout should:

- Exceed typical processing time with margin.
- Be extendable for legitimate long work.
- Not be so long that crash recovery is delayed excessively.
- Still rely on idempotency because extensions can fail.

## 12. Competing Consumers

Multiple consumers process one queue in parallel.

```text
queue throughput ~= consumers * per-consumer sustainable throughput
```

until limited by:

- Queue partitions/shards
- Downstream database/API
- Message-key ordering
- Network/CPU
- Broker delivery limits

Adding consumers cannot exceed the narrowest downstream capacity.

## 13. Prefetch / In-Flight Limit

A broker may deliver several messages before acknowledgements.

High prefetch:

- Better throughput
- Fewer delivery round trips
- More unacknowledged work per consumer
- Poor fairness and slower recovery if consumer dies

Low prefetch:

- Better fairness and lower in-flight risk
- Potential lower throughput

Set according to message processing latency, memory, and downstream concurrency.

## 14. Pull Versus Push Delivery

### Pull/Poll

Consumer requests messages.

- Natural consumer rate control
- Can use long polling/batching
- Empty polls add cost/latency if configured poorly

### Push

Broker invokes/streams to consumer.

- Low delivery latency
- Broker needs flow control and retry handling
- Slow consumer can accumulate in-flight work

Both can implement queues; backpressure behavior differs.

## 15. Queue Durability

Durability depends on:

- Queue declared durable/persistent
- Message marked persistent where relevant
- Broker storage acknowledgement
- Replication and quorum
- Failure domains
- Retention and disk capacity
- Backup/recovery semantics

A durable queue declaration alone may not mean every published message survived if publisher did not wait for confirmation.

## 16. Message Retention and TTL

Queue may remove messages because:

- Successfully acknowledged
- Retention period reached
- Per-message/queue TTL expired
- Queue length/bytes limit
- Dead-letter policy

Retention must exceed expected consumer outage and replay/recovery window.

Expired business work needs an explicit policy: discard, compensate, alert, or route to expiry queue.

## 17. Message Schema

Include an envelope:

```json
{
  "messageId": "msg-7f2",
  "type": "invoice.generate.requested",
  "schemaVersion": 2,
  "occurredAt": "2026-07-14T10:30:00Z",
  "correlationId": "checkout-91",
  "causationId": "order-42-v8",
  "tenantId": "tenant-9",
  "payload": {}
}
```

Keep identity/version/routing metadata explicit and avoid sensitive data unless required.

## 18. Large Messages

Large messages reduce broker throughput and increase:

- Network bandwidth
- Memory/disk pressure
- Retry cost
- Consumer memory
- Replication cost

Use claim-check pattern:

1. Store large payload in object storage.
2. Queue contains object reference, checksum, size, authorization metadata.
3. Consumer fetches and verifies it.

Now object lifetime and access control must outlive message processing/retries.

## 19. Priority Queues

Higher-priority work is delivered first.

Benefits:

- Urgent jobs over bulk work.

Problems:

- Low priority can starve.
- Priority bookkeeping reduces throughput.
- One queue mixes different SLOs.

Separate queues with reserved consumer capacity often provide clearer isolation than many priority levels.

## 20. Delay and Scheduled Delivery

Use cases:

- Retry after backoff
- Send reminder later
- Reservation expiry check

Options:

- Native delay/scheduled messages
- Delay buckets/queues
- Scheduler writes to queue at due time
- Store due jobs in database plus dispatcher

Do not rely on queue delay for precise financial/legal scheduling without understanding timing guarantees.

## 21. Queue Ordering

A single queue may provide:

- Best-effort order
- FIFO order under constraints
- Per-partition/per-message-group order

Parallel consumers and retries can cause completion order to differ from delivery order.

For order entity events, route same `orderId` to one ordered partition/group and use entity version/state machine.

## 22. Poison Message

A message fails deterministically due to bad schema, missing data, or code bug.

Without retry limit, it can loop forever and consume capacity.

Use:

- Error classification
- Bounded retries
- Backoff
- Dead-letter queue
- Alerting and inspection
- Controlled idempotent redrive

## 23. Queue Backlog

Backlog grows when ingress exceeds egress.

```text
backlog growth rate = production rate - successful processing rate
```

Queue absorbs temporary bursts, not infinite sustained imbalance.

Actions:

- Scale consumers within downstream limits.
- Reduce producer rate/load shed.
- Increase partitions/shards.
- Optimize processing/batching.
- Prioritize critical work.
- Apply backpressure before retention expires.

## 24. Queue Versus Synchronous API

Use queue when:

- Caller need not wait for final result.
- Work can be retried.
- Burst buffering matters.
- Consumer availability should be decoupled.

Use synchronous call when:

- Caller requires immediate result to continue.
- Operation is a query.
- Failure must be returned immediately.
- Async status would create unnecessary complexity.

Many workflows combine both: synchronously validate/accept, then queue background work.

## 25. Queue Versus Pub/Sub

Queue:

- Consumers compete.
- One message handled by one worker in a group.
- Best for tasks/work distribution.

Pub/sub:

- Each subscription receives its own copy.
- Best for notifying independent capabilities.

To both fan out and scale each capability, create one queue/subscription per consumer domain.

## 26. Queue Versus Event Stream

Queue typically removes message after acknowledgement and focuses on work completion.

Stream retains records for time/size and tracks consumer offsets independently, enabling replay and multiple historical consumers.

Use stream when history/replay/multiple independent projections matter.

## 27. Example: Image Processing

1. Upload API stores image in object storage.
2. Writes job with object reference to queue.
3. Consumer claims one job.
4. Generates variants idempotently by image version.
5. Commits metadata.
6. Acknowledges message.
7. Poison jobs go to DLQ.

Queue depth controls worker autoscaling; downstream image/storage limits cap concurrency.

## 28. Example: Order Email

Order transaction writes outbox event. Dispatcher sends email task.

Consumer:

- Uses `(notificationType, orderId, orderVersion)` as idempotency key.
- Calls provider with stable reference.
- Records provider message ID.
- Acknowledges after durable result.

Email should not block checkout, but duplicates should still be controlled.

## 29. Failure Scenarios

### Producer Times Out After Broker Accepts

Retry may duplicate. Use stable message/business ID and producer confirmation semantics.

### Consumer Crashes Before Effect

Message redelivers; no effect yet.

### Consumer Crashes After Effect Before Ack

Message redelivers; idempotency prevents duplicate effect.

### Queue Unavailable

Producer must retry/buffer/fail according to durability; outbox prevents losing committed business events.

### Consumer Outage Longer Than Retention

Messages expire and work is lost. Alert on age/headroom before this point.

## 30. Observability

- Publish rate, error, confirmation latency
- Queue depth and bytes
- Age of oldest available message
- Receive/delivery rate
- In-flight/unacknowledged count
- Processing success/error latency
- Retry count and redelivery rate
- DLQ depth/age
- Consumer concurrency/utilization
- Retention headroom
- End-to-end time from publish to effect

Oldest message age is often more useful than queue count alone.

## 31. Common Misconceptions

### "Queue guarantees message is processed exactly once"

Acknowledgement loss and crashes create duplicate delivery; effects need idempotency.

### "Once producer calls send, message is safe"

Producer should wait for the required broker confirmation/durability boundary.

### "More consumers always drain faster"

Partition count and downstream limits cap throughput.

### "FIFO means completion order"

Parallel processing and retries can complete out of order unless concurrency is constrained.

### "Queue solves overload"

It buffers bounded bursts; sustained overload still requires backpressure/capacity.

### "DLQ automatically processes failures"

DLQ quarantines messages; operators/workflows must inspect, fix, and redrive.

## 32. Design Checklist

- Why is asynchronous processing appropriate?
- What does broker publish acknowledgement mean?
- At-most-once or at-least-once?
- When does consumer acknowledge?
- What is message identity/schema/version?
- Is processing idempotent?
- What is visibility/prefetch/in-flight limit?
- What ordering scope is required?
- What retention and maximum outage window exist?
- What retry/backoff/DLQ policy exists?
- How is backlog/backpressure handled?
- Can large payload use object reference?
- What happens if publish fails after source commit?

## 33. AWS Example Without Product Dependence

Amazon SQS is a managed queue implementation with pull/long-poll consumption, visibility timeout, retention, and DLQ integration. Standard queues are designed for high throughput and at-least-once behavior; FIFO variants provide stronger grouping/order/deduplication features. Consumers still need idempotent effects and source/backlog protection.

## 34. Interview Summary

- Queue stores work until one competing consumer processes it.
- It decouples producer availability and levels bursts.
- Producer confirmation and consumer acknowledgement are separate reliability boundaries.
- At-least-once delivery requires idempotent consumers.
- Visibility/prefetch controls in-flight work and recovery/fairness.
- Ordering is usually scoped and completion can differ from delivery.
- Queue is bounded storage, so backlog age, retention, and backpressure matter.
- DLQ quarantines poison messages but needs an operational redrive process.
- Outbox closes the source-commit/publish gap.

## 35. Popular Interview Questions

### 1. What problem does a message queue solve?

Expected answer points:

- Temporal decoupling, load leveling, independent scaling, retry/failure isolation.
- Adds asynchronous completion, duplicates, backlog.

### 2. What is at-least-once delivery?

Expected answer points:

- Broker redelivers until acknowledgement/policy.
- Message may appear multiple times.
- Consumer effect must be idempotent.

### 3. When should a consumer acknowledge?

Expected answer points:

- After durable required business effect.
- Ack before effect risks loss; after commit can duplicate on lost ack.

### 4. What is visibility timeout?

Expected answer points:

- Temporarily hides claimed message.
- Expiry makes it available again.
- Size/extend for processing but keep idempotency.

### 5. What is prefetch?

Expected answer points:

- Number of unacknowledged deliveries per consumer/channel.
- Higher throughput versus fairness, memory, and failure recovery.

### 6. Queue versus pub/sub?

Expected answer points:

- Queue distributes each message to one competing consumer.
- Pub/sub copies publication to independent subscriptions.

### 7. Queue versus stream?

Expected answer points:

- Queue focuses on work completion/removal.
- Stream retains ordered records and independent offsets for replay.

### 8. How do you handle poison messages?

Expected answer points:

- Classify error, bounded backoff retries, DLQ, alert, repair, controlled redrive.

### 9. How do you scale queue consumers?

Expected answer points:

- Based on backlog age/rate, within partition and downstream capacity.
- Tune concurrency/prefetch and use backpressure.

### 10. How do you prevent lost publication after DB commit?

Expected answer points:

- Transactional outbox/CDC.
- Idempotent publisher and consumer.

