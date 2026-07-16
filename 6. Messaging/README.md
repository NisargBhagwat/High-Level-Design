# Messaging and Queues for Decoupling Microservices

This module explains messaging from first principles through production failure handling and interview-level architecture decisions.

The central idea is simple:

> Messaging moves work or facts across a time boundary. The producer and consumer do not need to run, scale, or fail at the same moment.

That decoupling creates powerful systems, but it also introduces duplicates, delay, ordering limits, backlog, schema contracts, retries, and distributed business state. The chapters below explain both sides.

## Learning Path

### Stage 1: Communication Models

1. [Queue](./01-queue.md)
   Learn competing consumers, acknowledgement, visibility, delivery guarantees, and when a queue is appropriate.

2. [Pub/Sub](./02-pub-sub.md)
   Learn fan-out, subscription durability, filtering, and how one publication reaches independent subscribers.

3. [Event Streaming](./03-event-streaming.md)
   Learn retained append-only logs, partitions, offsets, replay, compaction, and stream processing.

### Stage 2: Platforms and Product Choice

4. [Kafka Basics](./04-kafka-basics.md)
   Learn brokers, topics, partitions, replicas, producer acknowledgements, offsets, retention, compaction, and Kafka failure semantics.

5. [RabbitMQ Basics](./05-rabbitmq-basics.md)
   Learn exchanges, queues, bindings, acknowledgements, confirms, prefetch, quorum queues, and dead-letter exchanges.

6. [AWS Messaging Services](./06-aws-messaging-services.md)
   Compare SQS, SNS, EventBridge, and Kinesis using workload requirements rather than brand names.

### Stage 3: Delivery Correctness and Flow Control

7. [Retry and DLQ](./07-retry-and-dlq.md)
   Learn error classification, exponential backoff, jitter, retry budgets, poison messages, DLQ ownership, and safe redrive.

8. [Ordering](./08-ordering.md)
   Learn why global order is expensive, how partition keys provide per-entity order, and how retries/concurrency still reorder effects.

9. [Consumer Groups](./09-consumer-groups.md)
   Learn partition assignment, rebalances, offset safety, hot partitions, graceful shutdown, and horizontal consumer scaling.

10. [Backpressure](./10-backpressure.md)
    Learn bounded concurrency, prefetch, queue age, autoscaling, retry storms, load shedding, and downstream protection.

### Stage 4: Distributed Reliability Patterns

11. [Transactional Outbox Pattern](./11-outbox-pattern.md)
    Solve the database-plus-broker dual-write problem using one local transaction and a polling or CDC relay.

12. [Saga Pattern](./12-saga-pattern.md)
    Coordinate multi-service business transactions with durable state, idempotent steps, compensation, and forward recovery.

13. [Event-Driven Architecture](./13-event-driven-architecture.md)
    Combine the concepts into a governed architecture without hiding workflows or creating uncontrolled event chains.

## One-Minute Mental Model

```mermaid
flowchart LR
    P["Producer"] -->|"command/event"| M["Messaging system"]
    M --> C["Consumer"]
    C --> D[("Consumer state/effect")]
    C -->|"ack/checkpoint"| M
```

Ask four questions at every arrow:

1. Can the operation be lost?
2. Can it happen more than once?
3. Can it happen out of order or late?
4. What happens when the receiver is slower or unavailable?

Those questions lead directly to durability, idempotency, ordering, retry, DLQ, and backpressure design.

## Why Messaging Appears

### Level 0: Direct in-process call

One module calls another in the same process.

Benefits:

- Simple
- Fast
- One deployment/debugging boundary

Problem at scale:

- Modules cannot deploy or scale independently.
- One process failure affects everything.

### Level 1: Synchronous service call

```mermaid
flowchart LR
    O["Order service"] -->|"HTTP/gRPC"| N["Notification service"]
```

Benefits:

- Clear request/response
- Immediate result
- Easy for commands and queries requiring an answer

New problems:

- Caller availability/latency depends on receiver.
- Traffic bursts pass through immediately.
- Timeout gives an ambiguous outcome for side effects.

### Level 2: Queue for deferred work

```mermaid
flowchart LR
    O["Order service"] --> Q["Email queue"]
    Q --> N1["Worker 1"]
    Q --> N2["Worker 2"]
```

Solved:

- Producer and consumer do not need to be online together.
- Workers scale independently.
- Queue buffers temporary bursts.

New problems:

- Duplicate delivery
- Retry and poison messages
- Backlog age
- Acknowledgement correctness

### Level 3: Pub/Sub for independent reactions

```mermaid
flowchart LR
    O["OrderPlaced"] --> T["Topic"]
    T --> E["Email subscription"]
    T --> A["Analytics subscription"]
    T --> L["Loyalty subscription"]
```

Solved:

- Producer does not call every observer.
- Each subscriber can scale/fail independently.

New problems:

- Subscription durability and filtering
- Contract evolution
- Fan-out cost and data access
- Independent retry/DLQ behavior

### Level 4: Retained event stream

```mermaid
flowchart LR
    P["Producers"] --> S["Partitioned retained log"]
    S --> G1["Search group"]
    S --> G2["Analytics group"]
    S --> G3["Fraud group"]
```

Solved:

- Replay and projection rebuild
- High-throughput ordered lanes
- New consumer can process history

New problems:

- Partition-key and capacity planning
- Offset/rebalance correctness
- Schema compatibility over retention period
- Replay traffic and state restoration

### Level 5: Reliable state change plus publication

Direct database update plus publish can lose one side of the operation.

```mermaid
flowchart LR
    A["Application"] --> T["One local transaction"]
    T --> D[("Business table")]
    T --> O[("Outbox table")]
    O --> R["Relay/CDC"]
    R --> B["Broker"]
```

The outbox creates durable publication intent. It introduces asynchronous publication, relay operations, and possible duplicate events.

### Level 6: Multi-service business workflow

A broker does not make inventory, payment, and shipment one transaction.

```mermaid
flowchart LR
    SG["Durable saga"] --> I["Reserve inventory"]
    I --> P["Authorize payment"]
    P --> S["Create shipment"]
    S --> C["Complete"]
    P -. "failure" .-> R["Release inventory"]
```

A saga makes state, timeout, compensation, forward recovery, and manual resolution explicit. It introduces eventual consistency and weaker isolation than one ACID transaction.

## Queue, Pub/Sub, Stream, or Request/Response?

| Requirement | Best starting model | Why |
|---|---|---|
| Immediate authoritative answer | HTTP/gRPC request-response | Caller needs result now |
| Run one background task once logically | Queue | Competing workers share work |
| Notify multiple independent systems | Pub/sub | Each subscription gets its own copy |
| Replay history or rebuild projections | Event stream | Retention and consumer offsets |
| Complex event routing by attributes | Event bus/pub-sub | Broker-managed rules/filtering |
| Ordered high-throughput records by key | Partitioned stream | Ordered lanes plus parallelism |
| Coordinate several required business steps | Saga plus commands/events | Explicit workflow and recovery |

These models can be combined. For example, SNS or EventBridge can fan out to one SQS queue per consumer, giving independent durable work queues.

## Technology Comparison

| Dimension | Kafka | RabbitMQ | SQS | SNS | EventBridge | Kinesis |
|---|---|---|---|---|---|---|
| Primary model | Retained event stream | Brokered queues/routing | Managed queue | Managed pub/sub fan-out | Managed event bus/rules | Managed data stream |
| Consumer model | Groups read partitions by offset | Consumers ack deliveries from queues | Consumers receive/delete messages | Push to subscriptions | Route to targets | Applications read shards/checkpoint |
| Replay | Yes within retention | Queue redelivery; not general log replay | Until deleted/retention; redrive patterns | No general subscriber replay | Archive/replay when configured | Yes within retention |
| Ordering scope | Partition | Queue/features/config dependent | Standard best effort; FIFO message group | Not general total order | No general total order | Shard |
| Routing strength | Topic/key | Rich exchanges/bindings | Queue target | Topic/filter policies | Rich event rules | Stream/partition key |
| Operational model | Cluster/service, partitions/replicas | Broker/cluster, exchanges/queues | Serverless managed | Serverless managed | Serverless managed | Managed shards/capacity modes |
| Typical fit | Event platforms, CDC, analytics, replay | Work queues, commands, complex routing | Application job queues | Simple fan-out | Cross-service/SaaS event routing | High-throughput AWS data streams |

This table is a starting point. Final choice also depends on throughput, latency, retention, payload size, regional availability, ecosystem, team experience, cost, security, and operations.

## AWS Service Selection

### Choose SQS when

- One logical processing path needs durable queued work.
- Workers should compete.
- Visibility timeout/delete semantics fit.
- Standard or FIFO behavior meets requirements.

### Choose SNS when

- One publisher needs simple push fan-out.
- Destinations include SQS, HTTP, Lambda, or notifications supported by the service.
- Each durable consumer can have its own SQS subscription.

### Choose EventBridge when

- Event routing uses source/detail attributes.
- Many applications/accounts/SaaS sources integrate through a bus.
- Schema discovery, archive/replay, and routing governance are useful.

### Choose Kinesis when

- Work is a retained high-throughput ordered data stream.
- Multiple applications need independent checkpoints/replay.
- Partition-key/shard planning is acceptable.

### Common combination

```mermaid
flowchart LR
    P["Order events"] --> E["EventBridge or SNS"]
    E --> Q1["Billing SQS queue"]
    E --> Q2["Notification SQS queue"]
    E --> Q3["Search SQS queue"]
```

The bus/topic provides fan-out; each queue provides buffering, retries, DLQ, and independent consumer scaling.

## Delivery Guarantee Reasoning

### At-most-once

```text
ack/commit before effect -> crash -> effect may be lost
```

Use only when loss is acceptable, such as some disposable telemetry.

### At-least-once

```text
effect -> crash before ack/commit -> redelivery -> possible duplicate
```

This is the normal practical design for important work. Make the business effect idempotent.

### Exactly-once

Always ask: exactly once where?

- Broker log write?
- Broker-to-broker transaction?
- Database update?
- Payment provider call?
- Email delivered to a human?

Exactly-once features inside one platform do not automatically cover external side effects. Prefer precise claims such as:

> Messages are delivered at least once; a stable event ID and unique business operation make the database/payment effect idempotent.

## The End-to-End Correctness Chain

```mermaid
flowchart LR
    API["Idempotent API command"] --> DB["Local state + outbox"]
    DB --> PUB["At-least-once publish"]
    PUB --> CONS["At-least-once consumer"]
    CONS --> INBOX["Inbox/conditional business effect"]
    INBOX --> ACK["Ack/checkpoint after commit"]
```

Each boundary has its own protection:

| Boundary | Typical failure | Protection |
|---|---|---|
| Client to API | Client retries after timeout | API idempotency key |
| Database to broker | Crash between two writes | Transactional outbox |
| Publisher to broker | Accepted but acknowledgement lost | Retry stable event ID |
| Broker to consumer | Consumer crash/redelivery | Idempotent consumer/inbox |
| Consumer to database | Effect/offset atomicity gap | Inbox + effect transaction, then ack |
| Consumer to external API | Timeout/duplicate call | Provider idempotency key and status reconciliation |

## Idempotency Design Examples

### Create operation

Use a unique business key:

```text
shipment unique(orderId)
```

### State transition

Use conditional update:

```sql
UPDATE payments
SET status = 'CAPTURED'
WHERE payment_id = $1 AND status = 'AUTHORIZED';
```

### Ordered projection

Apply only a newer version:

```sql
UPDATE order_projection
SET status = $1, version = $2
WHERE order_id = $3 AND version < $2;
```

### Increment-like effect

Record event ID transactionally before increment, or derive the total from uniquely stored operations. Blind increments are not naturally idempotent.

## Ordering Decision

Do not begin with "the whole system must be ordered." Ask what must be ordered.

```text
All events globally?       Usually too expensive.
All events for one order?  Common and practical.
Independent orders?        Process in parallel.
Notifications?             Often latest-state/version is enough.
```

Use the business entity as partition/routing/message-group key and include a monotonic aggregate version. Broker order is only one part; retries and parallel handlers can reorder completion.

## Retry Decision Table

| Failure | Retry? | Typical response |
|---|---|---|
| Network timeout before known result | Carefully | Stable operation ID; reconcile ambiguous side effect |
| `429` or dependency unavailable | Yes | Backoff, jitter, retry budget, circuit breaker |
| Invalid schema/malformed data | No automatic retry | Quarantine/DLQ and fix data/code |
| Business rejection such as insufficient stock | No infrastructure retry | Emit/return explicit rejected outcome |
| Authentication/configuration error | Usually no hot-loop retry | Alert, pause, repair configuration |
| Consumer code bug | Not endlessly | DLQ/quarantine, deploy fix, controlled replay |

## DLQ Operating Model

A DLQ is useful only when the team defines:

- Owner and alert
- Original event and failure metadata
- Retention and access control
- Diagnosis and repair procedure
- Idempotent controlled redrive
- Ordering consequences
- Maximum redrive rate
- Audit of manual actions

Messages do not normally repair themselves merely because they are in a DLQ.

## Backpressure Capacity Model

```text
arrival rate > completion rate => backlog grows
arrival rate < completion rate => backlog can drain
```

Interview answer should mention:

- Queue absorbs temporary bursts, not sustained overload.
- Limit prefetch, local buffer, in-flight handlers, and retries.
- Scale by oldest age/lag growth within partition and downstream limits.
- Protect databases/APIs using concurrency limits and quotas.
- Degrade, expire, coalesce, or shed only according to business policy.
- Ramp backlog recovery gradually after outage.

## End-to-End Order Example

### Requirements

- Accept an order quickly.
- Reserve inventory and authorize payment reliably.
- Send email and update analytics/search asynchronously.
- Preserve state order per order.
- Survive broker, service, and dependency failures.

### Architecture

```mermaid
flowchart TB
    U["Client"] -->|"idempotency key"| O["Order API"]
    O --> ODB[("Orders + outbox")]
    ODB --> RELAY["Outbox relay"]
    RELAY --> EVENTS["Order event stream/bus"]

    O --> SG["Checkout saga"]
    SG --> IQ["Inventory command queue"]
    SG --> PQ["Payment command queue"]
    IQ --> I["Inventory service"]
    PQ --> P["Payment service"]
    I -->|"reserved/rejected"| SG
    P -->|"authorized/rejected"| SG

    EVENTS --> EQ["Email queue"]
    EVENTS --> AQ["Analytics subscription"]
    EVENTS --> SQ["Search projection group"]
```

### Correctness choices

- Client idempotency key creates one order.
- Order row and `OrderPlaced` outbox row commit together.
- Relay may publish twice; stable event ID remains unchanged.
- Order ID is correlation and ordering key; aggregate version detects stale outcomes.
- Checkout saga explicitly coordinates required inventory/payment outcomes.
- Inventory uses one reservation per order and conditional state transitions.
- Payment uses one provider idempotency key per authorization attempt.
- Optional email, analytics, and search do not block order acceptance.
- Consumers commit/ack only after durable idempotent effect.
- Transient failures back off; permanent failures go to owned DLQs.
- Queue age and stuck-saga state are business SLOs.

### Failure walkthrough

**Order service crashes after database commit:** outbox relay publishes later.

**Relay publishes and crashes before marking success:** duplicate event; consumers deduplicate.

**Inventory consumer commits reservation but acknowledgement is lost:** event/command redelivers; unique reservation returns same result.

**Payment request times out:** saga queries/retries with same operation ID because result is unknown.

**Payment rejects:** saga releases inventory and cancels order.

**Email service is down:** email queue grows independently; checkout remains available.

**Search consumer is slow:** search projection is stale; authoritative order API remains correct.

**Database is saturated during replay:** consumer concurrency is capped and replay is throttled.

## Interview Problem-Solving Framework

### 1. Clarify the business contract

- Is work a command, fact, or query?
- Does caller need immediate result?
- Is loss acceptable?
- What is duplicate impact?
- What must be ordered?
- Maximum acceptable delay?

### 2. Estimate load

- Average and peak messages/second
- Message size
- Burst duration
- Consumer processing time
- Retention/replay volume
- Number of independent subscribers

### 3. Choose communication model

- Request/response for immediate answer
- Queue for competing background workers
- Pub/sub for fan-out
- Stream for retained/replayable ordered data
- Saga for multi-step distributed business workflow

### 4. Define partitions and scaling

- Ordering/partition key
- Partition/shard/queue count
- Consumer-group model
- Hot-key and tenant isolation plan
- Downstream capacity limit

### 5. Design correctness

- Producer idempotency
- Outbox for local state plus event
- Stable event/message ID
- At-least-once consumer and inbox/conditional effect
- Ack/offset after durable completion
- Aggregate version for stale/out-of-order work

### 6. Design failure handling

- Transient/permanent/business/unknown classification
- Timeout, backoff, jitter, attempts, retry budget
- DLQ and redrive owner
- Dependency circuit breaker
- Compensation or forward recovery

### 7. Design operations

- Lag and oldest age
- Throughput and saturation
- Retry/DLQ rates
- Correlation/causation tracing
- Business reconciliation
- Security/privacy/retention
- Disaster recovery and replay

### 8. State trade-offs

Explain what the solution does not guarantee. Strong interview answers are precise about eventual consistency, duplicate possibility, ordering boundary, and operational cost.

## Failure-First Interview Questions

After drawing the happy path, walk through these failures:

1. Producer crashes before publish.
2. Producer publishes but does not receive acknowledgement.
3. Broker node or region fails.
4. Consumer crashes before effect.
5. Consumer crashes after effect but before acknowledgement.
6. Same message arrives twice.
7. Old event arrives after new event.
8. One message can never succeed.
9. Dependency is unavailable for hours.
10. Backlog is larger than safe replay capacity.
11. One key/tenant owns most traffic.
12. Schema changes while old messages remain.

For each, identify durable state, retry location, idempotency key, order/version rule, alert, and recovery owner.

## Common Interview Traps

### "Use Kafka because it scales"

First explain why retained partitions, replay, and consumer groups match the requirement. A queue may be simpler for one job-processing path.

### "Exactly once"

Define the boundary and external side effects. Use at-least-once plus idempotency unless a specific transaction truly covers the whole effect.

### "Add DLQ"

Explain classification, alert, retention, repair, redrive rate, idempotency, and order impact.

### "Add more consumers"

Mention partition limits, hot keys, rebalances, and downstream database capacity.

### "Use FIFO"

Define the ordering key and throughput trade-off. FIFO does not prevent duplicates or out-of-order completion from application concurrency.

### "Use events to decouple everything"

Explain remaining schema/semantic/volume coupling and keep immediate queries or required workflows explicit.

## Production Readiness Checklist

### Contract

- Message is correctly classified as command/event/query.
- Owner, schema, version, semantics, and deprecation policy are documented.
- Payload minimizes sensitive and unnecessary data.
- Message/event ID, correlation, causation, and aggregate version exist.

### Producer

- Broker acknowledgement/durability requirement is configured.
- Database-to-broker dual write uses outbox or equivalent recovery.
- Retry preserves stable identity.
- Partition/routing key matches ordering and load distribution.

### Consumer

- Business effect is idempotent.
- Acknowledgement/checkpoint follows durable completion.
- Concurrency and local buffering are bounded.
- Graceful shutdown/rebalance behavior is implemented.
- Old, duplicate, late, and unknown schema versions are handled.

### Failure handling

- Errors are classified.
- Backoff, jitter, retry budget, and maximum attempts are explicit.
- DLQ is monitored, retained, secured, and has a redrive runbook.
- Ambiguous external side effects are reconciled by operation ID.
- Compensation/forward recovery and manual review exist where required.

### Scale and operations

- Capacity estimates include burst, replay, and retry traffic.
- Partition/shard count and hot-key strategy are defined.
- Autoscaling uses age/lag and respects downstream limits.
- Metrics include end-to-end age, rates, errors, retries, DLQ, and business state.
- Backlog recovery is throttled.
- Retention, archive, replay, backup, and regional failure behavior are tested.

## Revision Checklist for Interviews

You are ready to discuss this module when you can explain, without memorized product slogans:

- Queue versus pub/sub versus stream
- At-most-once versus at-least-once versus scoped exactly-once
- Ack, visibility timeout, offset, and checkpoint
- Partition key, consumer group, rebalance, and hot partition
- Exponential backoff, jitter, retry budget, DLQ, and redrive
- Per-key ordering and aggregate version
- Backpressure and downstream protection
- Transactional outbox and idempotent inbox
- Saga choreography versus orchestration
- Event contract evolution, replay, security, and observability
- Why a hybrid of synchronous APIs and asynchronous messaging is normal

## Suggested Practice Questions

1. Design an email notification queue for 10 million messages/day.
2. Design order-event fan-out to billing, analytics, search, and notifications.
3. Design a Kafka-based clickstream platform with replay.
4. Handle one hot tenant producing 40% of all events.
5. Guarantee one logical payment charge with at-least-once messages.
6. Preserve status order for each order while processing many orders in parallel.
7. Recover a consumer that wrote its database but crashed before committing offset.
8. Design retry and DLQ for an unreliable third-party API.
9. Prevent consumer autoscaling from crashing a shared database.
10. Publish an event reliably with an order database transaction.
11. Design checkout across order, inventory, payment, and shipping services.
12. Rebuild a search projection from one year of events safely.
13. Evolve an event schema used by fifty unknown consumers.
14. Design regional failover without assuming global event order.
15. Investigate a system with zero broker lag but missing business records.

## Final Summary

Messaging is not merely placing JSON on a broker. A complete design explains:

- Why asynchronous communication is appropriate
- Whether work is a queue, publication, retained stream, or workflow
- How state and publication survive crashes
- How duplicates and order are handled at the business effect
- How retries stop rather than amplify incidents
- How consumers and dependencies remain bounded under load
- How failures are observed, repaired, replayed, and reconciled
- Which consistency delay and operational cost the business accepts

Use the broker to move and retain work. Use application invariants, idempotency, versions, outbox/inbox, and sagas to make that work correct.
