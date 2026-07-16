# RabbitMQ Basics

## 1. What RabbitMQ Is

RabbitMQ is a message broker supporting queueing and flexible routing protocols/patterns. Its common AMQP 0-9-1 model routes producer messages through exchanges into queues, then delivers them to consumers.

```mermaid
flowchart LR
    P["Publisher"] --> E{"Exchange"}
    E -->|"binding/routing"| Q1[("Queue 1")]
    E -->|"binding/routing"| Q2[("Queue 2")]
    Q1 --> C1["Consumer group 1"]
    Q2 --> C2["Consumer group 2"]
```

## 2. The Problem It Solves

RabbitMQ is a strong fit when applications need:

- Work queues
- Low-latency message delivery
- Direct/topic/fan-out routing
- Consumer acknowledgements and redelivery
- Per-queue retry/DLX policies
- Protocol interoperability
- Durable replicated queues when configured appropriately

## 3. Core AMQP Path

```text
publisher -> exchange -> binding -> queue -> consumer
```

Producers generally publish to an exchange, not directly to a queue. Even the default exchange provides routing behavior behind a convenient queue-name key.

## 4. Exchange

An exchange receives a published message and routes it to zero, one, or many bound destinations according to exchange type and routing metadata.

An exchange does not normally hold messages like a queue. If no route matches, the message can be returned, discarded, or sent to alternate exchange depending on configuration/publisher behavior.

## 5. Direct Exchange

Routes when routing key exactly matches binding key.

```mermaid
flowchart LR
    P["Publish routing key=invoice"] --> E{"Direct exchange"}
    E -->|"invoice"| Q1[("Invoice queue")]
    E -->|"email"| Q2[("Email queue")]
```

Good for exact task/category routing.

## 6. Fanout Exchange

Routes a copy to every bound queue, ignoring routing key.

```mermaid
flowchart LR
    P["Publish event"] --> E{"Fanout exchange"}
    E --> Q1[("Analytics queue")]
    E --> Q2[("Notification queue")]
    E --> Q3[("Audit queue")]
```

Good for broadcast/fan-out. Each queue can have competing consumers.

## 7. Topic Exchange

Matches dot-separated routing-key patterns.

```text
published: order.eu.created
binding:   order.*.created
binding:   order.#
```

Common wildcard semantics:

- `*` matches one segment.
- `#` matches zero or more segments.

Good for flexible event category/region/type routing. Poorly designed broad patterns can send huge unexpected volume.

## 8. Headers Exchange

Routes using message headers instead of routing key.

Useful for multi-attribute rules, but header matching and topology can become hard to understand. Topic/direct routing is often simpler.

## 9. Queue

A queue stores messages until consumers acknowledge them or policy removes/dead-letters them.

Queue properties can include:

- Durable or transient
- Exclusive/auto-delete
- Queue type
- TTL and length/byte limit
- Dead-letter exchange
- Priority
- Single active consumer or delivery constraints

Property mismatches on redeclaration can cause errors; manage topology declaratively.

## 10. Bindings

A binding connects exchange to queue with routing rule.

One exchange can route to many queues, and one queue can bind to multiple exchanges.

Topology is application architecture. Version/control/test it rather than creating ad hoc production bindings manually.

## 11. Connection and Channel

- **TCP connection:** expensive long-lived connection to broker.
- **Channel:** lightweight logical AMQP session multiplexed over connection.

Use long-lived connections and separate channels according to client/thread-safety guidance.

Too many connections/channels consume broker memory and file descriptors. One channel shared unsafely across concurrent publishers can corrupt client assumptions.

## 12. Publishing Reliability

Writing bytes to a TCP socket does not prove broker accepted responsibility.

Use publisher confirms:

- Enable confirm mode.
- Track outstanding publishes by sequence/correlation.
- On positive confirm, remove from pending set.
- On negative confirm/timeout/connection loss, retry safely.

Asynchronous/batched confirms provide much better throughput than waiting synchronously after every message.

## 13. Unroutable Messages

A message can reach an exchange but match no queue.

With AMQP `mandatory` publishing, broker returns unroutable message to publisher. Otherwise it may be discarded or use alternate exchange if configured.

Publisher confirms alone do not necessarily mean a message reached the intended queue; handle unroutable returns and topology monitoring.

## 14. Persistent Messages and Durable Queues

For restart survival, commonly need:

- Durable queue/exchange topology
- Persistent message delivery mode
- Appropriate queue type/storage
- Publisher confirms
- Replication/failure-domain design

No single flag provides complete end-to-end durability.

## 15. Consumer Acknowledgement

Manual acknowledgement transfers responsibility after processing.

```mermaid
sequenceDiagram
    participant R as RabbitMQ
    participant C as Consumer
    participant D as Database

    R->>C: Deliver M
    C->>D: Apply idempotent effect
    D-->>C: Commit
    C-->>R: ACK
```

Automatic acknowledgement before processing increases throughput but can lose messages on consumer crash.

## 16. Reject, Nack, and Requeue

On failure, consumer can:

- Requeue for another attempt
- Reject/dead-letter without requeue
- Batch/nack several deliveries where protocol/client supports it

Immediate requeue of deterministic failure creates a tight loop. Route through bounded retry/backoff topology or DLX.

## 17. Prefetch

Prefetch limits unacknowledged messages delivered to consumer.

Low prefetch:

- Fair distribution
- Faster failed-consumer recovery
- Possibly lower throughput

High prefetch:

- Better throughput/batching
- One consumer hoards work
- More memory/in-flight risk

Tune per consumer based on processing time and concurrency.

## 18. Competing Consumers

Multiple consumers on one queue share messages.

RabbitMQ dispatch behavior plus prefetch affects fairness. A fast consumer can process more because it acknowledges sooner.

If every service must receive an event, give each service its own queue bound to a fanout/topic exchange.

## 19. Queue Types

RabbitMQ versions provide multiple data structures/queue types. At interview level:

### Classic Queue

Traditional queue implementation, supporting common transient or durable use cases depending on declaration.

### Quorum Queue

Durable replicated queue based on Raft, designed for data safety and predictable leader failover. Requires majority availability for progress and has feature/performance differences from classic queues.

### Stream

Append-oriented replicated structure for large retained/replayable message logs and repeatable reads, closer to streaming semantics.

Choose queue type from durability, replay, throughput, and feature requirements.

## 20. Quorum Queues

Quorum queue members replicate through Raft and elect a leader.

Benefits:

- Replicated durable queue
- Safer leader failure behavior
- Stronger data-safety focus

Costs:

- Replication/storage overhead
- Majority required
- Not intended for temporary/exclusive queue use
- Some classic-queue features differ

Modern RabbitMQ documentation recommends quorum queues as a default consideration for replicated highly available queues; verify version-specific support.

## 21. Dead-Letter Exchange (DLX)

A queue can dead-letter messages to an exchange due to:

- Consumer rejects/nacks without requeue
- Message expiry
- Queue length overflow policy
- Delivery limit for supported queue types

DLX is a normal exchange, so bindings decide destination queue(s).

Do not create a cycle that endlessly dead-letters messages.

## 22. Retry Topology

Common delayed retry pattern:

```mermaid
flowchart LR
    M[("Main queue")] --> C["Consumer"]
    C -->|"transient failure"| R[("Retry delay queue")]
    R -->|"TTL/DLX after delay"| M
    C -->|"attempts exhausted/permanent"| D[("DLQ")]
```

Track attempt count in headers/envelope carefully. Use increasing delay tiers and avoid unbounded loops.

## 23. Message TTL and Queue TTL

- Message TTL expires individual messages.
- Queue expiry can delete unused queue under conditions.

Expired messages can dead-letter according to queue policy.

TTL timing/ordering behavior is broker-specific; do not use a queue as a precision scheduler without validating guarantees.

## 24. Queue Length Limits

Bound messages or bytes to prevent disk exhaustion.

Overflow behavior may:

- Drop oldest
- Reject publish
- Dead-letter according to supported policy

For important work, rejecting producers/backpressure is often safer than silently dropping oldest messages.

## 25. Priority Queues

RabbitMQ can support priority behavior for eligible queue types/configuration.

Costs:

- Additional internal sub-queues/work
- Low priority starvation
- More memory/CPU

Use few levels or separate queues with reserved workers for clear SLO isolation.

## 26. Ordering

Queue delivery order can be affected by:

- Multiple consumers
- Requeue/redelivery
- Priority
- Dead-letter/retry paths
- Concurrent publishers

For strict per-key order:

- Partition into queues by key or use single active consumer/grouping mechanism.
- Validate entity version.
- Avoid retrying one message behind later events without a strategy.

Global FIFO sacrifices parallelism.

## 27. Clustering and Availability

RabbitMQ cluster coordinates nodes/topology, but queue data safety depends on queue type and replication.

One non-replicated queue on one node is not made highly available simply because the broker belongs to a cluster.

Clients should:

- Connect through resilient endpoints/list
- Recover connection/channels/topology safely
- Republish unconfirmed messages
- Handle duplicate delivery

## 28. Resource Alarms and Flow Control

RabbitMQ protects itself when memory/disk is low by applying alarms/backpressure/blocking publishers according to system behavior.

Applications need:

- Publish timeouts/confirm monitoring
- Bounded local buffers
- Retry with jitter
- Load shedding
- Disk/memory capacity alerts

Never allow producer client memory to buffer indefinitely while broker is blocked.

## 29. Large Messages

Large messages consume broker memory/disk/network and slow redelivery.

Use object storage reference/claim-check for large payloads. Ensure object authorization and retention exceed queue retry/DLQ lifecycle.

## 30. Example: Order Task Routing

Publisher sends to topic exchange:

```text
routing key: order.eu.confirmed
```

Bindings:

```text
fulfillment.eu: order.eu.#
analytics:      order.#
notifications: order.*.confirmed
```

Each queue has independent consumers, prefetch, retries, DLX, and SLO.

## 31. Example: Image Processing

- Direct exchange routes `image.resize` to durable quorum queue.
- Publisher uses persistent messages and confirms.
- Workers use manual ack and bounded prefetch.
- Output file uses deterministic image/version key.
- Transient failures use delayed retry queue.
- Invalid payload goes DLQ.

## 32. RabbitMQ Versus Kafka

Use RabbitMQ when:

- Work queues and flexible routing dominate.
- Per-message acknowledgement/retry/topology features matter.
- Replayable long history is not primary.

Use Kafka when:

- Retained event history and replay matter.
- Many independent consumer groups need same log.
- Partitioned streaming and high-throughput pipelines dominate.

RabbitMQ streams and Kafka queue-like usage create overlap; evaluate actual requirements.

## 33. Failure Scenarios

### Publish Connection Fails Before Confirm

Outcome uncertain. Republish with stable message ID; consumer idempotent.

### Exchange Has No Matching Binding

Use mandatory return/alternate exchange and monitoring.

### Consumer Commits DB Then Crashes Before Ack

Message redelivers; inbox/idempotent effect.

### Quorum Queue Loses Majority

Stops progress until majority restored/safe recovery.

### DLX Target Missing/Misconfigured

Dead-letter transfer can fail or lose messages depending queue/configuration; monitor and test topology.

## 34. Observability

- Publish rate, confirm latency/nacks/unconfirmed count
- Returned/unroutable messages
- Queue ready and unacknowledged count
- Oldest message age
- Consumer ack/nack/redelivery rate
- Prefetch/in-flight utilization
- Connection/channel count and churn
- Memory/disk alarms
- Queue leader/member/quorum health
- DLX/DLQ rate and age
- End-to-end publish-to-effect latency

## 35. Common Misconceptions

### "Publisher confirm means consumer processed"

It means broker accepted responsibility according to confirm semantics; consumer effect is later.

### "Persistent flag guarantees no loss"

Queue durability, confirms, replication, disk, and failure domains also matter.

### "Exchange stores messages"

Exchange routes; queues/streams store.

### "RabbitMQ cluster automatically replicates every classic queue"

Queue type/configuration determines data placement and replication.

### "Nack with requeue is a retry strategy"

Immediate deterministic requeue can create hot loop; use backoff and attempt limits.

### "FIFO queue guarantees business completion order"

Multiple consumers, retries and side effects can reorder completion.

## 36. Design Checklist

- Which exchange type/routing key/bindings?
- One queue per independent consumer domain?
- Classic, quorum queue, or stream and why?
- Durable topology/persistent messages/publisher confirms?
- How are unroutable messages handled?
- Manual acknowledgement after what effect?
- Prefetch/concurrency?
- Retry delay and DLX/DLQ?
- Ordering requirement and parallelism?
- Queue length/TTL/overflow policy?
- Connection/channel recovery?
- Idempotent message ID/effect?
- Broker memory/disk/quorum monitoring?

## 37. Official References

- [RabbitMQ exchanges](https://www.rabbitmq.com/docs/4.1/exchanges)
- [RabbitMQ publishers and confirms](https://www.rabbitmq.com/docs/publishers)
- [RabbitMQ reliability guide](https://www.rabbitmq.com/docs/reliability)
- [RabbitMQ quorum queues](https://www.rabbitmq.com/docs/4.1/quorum-queues)
- [RabbitMQ dead-letter exchanges](https://www.rabbitmq.com/docs/4.1/dlx)

Verify queue-type features/defaults against the deployed RabbitMQ version.

## 38. Interview Summary

- RabbitMQ routes publisher messages through exchanges and bindings into queues.
- Direct uses exact keys, fanout broadcasts, topic uses wildcard patterns, headers uses attributes.
- Publisher confirms protect producer-to-broker handoff; consumer ack protects broker-to-consumer effect.
- Durable queue, persistent message, confirms, and replication collectively determine safety.
- Prefetch balances throughput, fairness, and in-flight recovery.
- Quorum queues are Raft-replicated durable queues requiring majority.
- DLX routes rejected/expired/overflowed messages; retry topology must include delay and limits.
- Messages normally leave queue after ack, unlike retained Kafka logs.

## 39. Popular Interview Questions

### 1. Explain RabbitMQ message flow.

Expected answer points:

- Publisher -> exchange -> binding/routing key -> queue -> consumer.
- Exchange routes; queue stores.

### 2. Compare exchange types.

Expected answer points:

- Direct exact key, fanout every bound queue, topic wildcard routing, headers attribute matching.

### 3. What are publisher confirms?

Expected answer points:

- Broker acknowledgement to publisher that it accepted responsibility.
- Track outstanding messages; retry unconfirmed safely.
- Not consumer completion.

### 4. What are consumer acknowledgements?

Expected answer points:

- Consumer confirms durable processing.
- Ack after effect; lost ack causes redelivery.

### 5. What is prefetch?

Expected answer points:

- Limits unacknowledged deliveries.
- Higher throughput versus fairness/memory/recovery.

### 6. What is a quorum queue?

Expected answer points:

- Durable replicated Raft-based queue.
- Majority needed for progress.
- Data safety/HA focus with feature/performance trade-offs.

### 7. How do DLX and DLQ work?

Expected answer points:

- Queue dead-letters to an exchange on reject/expiry/limit/delivery-limit conditions.
- Exchange routes to DLQ; inspect/fix/redrive.

### 8. How do you handle unroutable messages?

Expected answer points:

- Mandatory publish returns, alternate exchange, topology tests/monitoring.
- Confirm alone does not prove intended queue route.

### 9. RabbitMQ versus Kafka?

Expected answer points:

- Rabbit exchange/queue work routing and per-message ack.
- Kafka retained partitioned replayable log and offsets/groups.

### 10. How do you make RabbitMQ processing reliable?

Expected answer points:

- Durable/replicated queue, persistent messages, confirms, manual ack, idempotent consumer, bounded retries/DLQ, monitoring.

