# AWS Messaging: SQS, SNS, EventBridge, and Kinesis

## 1. Why AWS Has Multiple Messaging Services

The services solve different communication models:

- **Amazon SQS:** durable work queue with consumer polling and visibility timeout.
- **Amazon SNS:** push-oriented pub/sub topic for fan-out to subscriptions.
- **Amazon EventBridge:** rule-based event bus connecting applications and AWS/SaaS sources to targets.
- **Amazon Kinesis Data Streams:** retained partitioned event stream for ordered high-throughput processing/replay.

Choose from the required delivery model, not from familiarity alone.

## 2. Comparison

| Requirement | SQS | SNS | EventBridge | Kinesis Data Streams |
|---|---|---|---|---|
| Core model | Queue | Pub/sub topic | Event bus/rules | Retained stream |
| Consumer model | Pull/long poll | Push to subscriptions | Rules route to targets | Consumers read shards |
| Work sharing | Competing consumers | Through queue subscription | Target-dependent | Consumer app/group/library |
| Fan-out | Separate queues or via SNS | Native subscriptions | Multiple matching rules/targets | Independent consumer applications |
| Replay | Pending/redrive, not general log replay | No general topic replay | Archive/replay when configured | Core within retention |
| Ordering | Standard best effort; FIFO groups | FIFO option in supported flow | No general strict ordering contract | Per shard/partition key |
| Backpressure | Queue depth/visibility | Downstream subscription handles it | Target retry/DLQ/queue target | Consumer lag/retention |
| Best fit | Tasks and buffering | Simple fan-out notifications | Event routing/integration | Streaming analytics/CDC/history |

## 3. Amazon SQS

SQS stores messages in a queue until consumers receive and delete them or retention/policy removes them.

```mermaid
flowchart LR
    P["Producer"] --> Q[("SQS queue")]
    Q --> C1["Worker 1"]
    Q --> C2["Worker 2"]
    Q --> C3["Worker 3"]
```

Consumers poll, often using long polling and batch receive.

## 4. SQS Standard Queue

Characteristics:

- Very high managed throughput
- At-least-once delivery
- Possible duplicates
- Best-effort ordering
- Multiple copies across infrastructure for durability

Use for independent tasks where idempotency and reordering are handled by consumer.

## 5. SQS FIFO Queue

FIFO queues add:

- Message group ID
- Ordered delivery within each group
- Deduplication ID/content-based deduplication options
- No later message in a group is made available while an earlier one remains in flight according to queue semantics

Parallelism comes from many active message groups. One group is serial.

Application side effects should remain idempotent because retries/timeouts/external boundaries still create uncertainty.

## 6. SQS Visibility Timeout

Receiving a message does not remove it. It becomes invisible temporarily.

```mermaid
sequenceDiagram
    participant Q as SQS
    participant C as Consumer

    C->>Q: Receive message
    Q-->>C: Message + receipt handle; invisible
    alt Processing succeeds
        C->>Q: Delete message
    else Consumer crashes/timeout
        Note over Q: Visibility expires
        Q-->>C: Message can be delivered again
    end
```

Set/extend timeout based on processing duration, but keep recovery timely. Delete only after durable effect.

## 7. SQS Long Polling and Batching

Long polling waits for messages rather than returning immediately empty, reducing empty requests and latency/cost.

Batch send/receive/delete improves efficiency but introduces per-item results and retry handling. Retry only failed items with stable identities.

## 8. SQS Delay and Message Timers

Delay queues/message timers postpone visibility before first delivery.

Useful for:

- Short scheduled work
- Retry delay
- Debounce

For long/complex workflows or precise orchestration, use a scheduler/workflow service rather than building many hidden timing assumptions into queue.

## 9. SQS DLQ

Redrive policy moves message to another SQS queue after receive count exceeds threshold.

Design:

- Set maximum receives high enough for transient recovery, low enough to stop poison loops.
- Keep DLQ retention sufficient for investigation.
- Alarm on DLQ age/count.
- Store original message and diagnostics/correlation externally if needed.
- Fix cause before controlled redrive.

## 10. SQS Scaling and Backpressure

Scale consumers from:

- Approximate visible messages
- Age of oldest message
- In-flight messages
- Arrival and completion rate
- Processing latency

Cap consumer concurrency by downstream database/API capacity. More workers can overload the real bottleneck.

## 11. Amazon SNS

SNS is a pub/sub topic. One publication is delivered to matching subscriptions.

```mermaid
flowchart LR
    P["Publisher"] --> T[("SNS topic")]
    T --> Q1[("SQS: email")]
    T --> Q2[("SQS: analytics")]
    T --> L["Lambda subscriber"]
    T --> H["HTTP endpoint"]
```

SNS itself is commonly used for immediate fan-out; durable buffering/backpressure for a consumer is often added with an SQS subscription.

## 12. SNS Standard and FIFO Concepts

Standard topics prioritize broad managed fan-out and at-least-once-style subscriber delivery semantics depending on endpoint.

FIFO topics support ordered/deduplicated messaging in compatible FIFO delivery paths using message groups.

Exact target compatibility and quotas evolve; verify current AWS documentation for deployment.

## 13. SNS Subscription Filtering

Filter policies can route messages based on attributes/body so subscribers receive only relevant events.

Benefits:

- Reduces unwanted traffic and consumer filtering.

Risks:

- Misconfigured filter silently omits events.
- Schema changes break matches.

Test filter policies and monitor delivery counts.

## 14. SNS to SQS Fan-Out

This is a common robust pattern:

```mermaid
flowchart TD
    E["Domain event"] --> SNS[("SNS topic")]
    SNS --> QA[("Service A SQS queue")]
    SNS --> QB[("Service B SQS queue")]
    SNS --> QC[("Service C SQS queue")]
```

Each service gets:

- Independent queue/backlog
- Own retry/DLQ
- Own consumer scaling
- Failure isolation

Topic publication and each queue delivery still need monitoring.

## 15. Amazon EventBridge

EventBridge event buses accept events and evaluate rules. Matching rules route to targets.

```mermaid
flowchart LR
    A["Application events"] --> B[("EventBridge bus")]
    S["AWS/SaaS events"] --> B
    B --> R1{"Rule: order confirmed"}
    B --> R2{"Rule: security alert"}
    R1 --> Q[("SQS target")]
    R1 --> L["Lambda target"]
    R2 --> N["Notification/workflow target"]
```

It is designed for event-driven integration and content-based routing across many supported sources/targets.

## 16. EventBridge Event Pattern

Rules match structured event fields such as:

- Source
- Detail type
- Account/region
- Nested detail attributes

Benefits:

- Producers do not implement subscriber routing.
- Richer integration than simple topic fan-out.

Costs:

- Rule sprawl and invisible dependencies.
- Matching/schema errors.
- Target-specific retry/delivery behavior.

Manage buses/rules as code and maintain event catalog.

## 17. EventBridge Targets, Retry, and DLQ

Each rule target has delivery behavior. EventBridge retries retriable target delivery failures with configurable policy and supports SQS DLQ for undelivered events.

Important distinction:

- EventBridge delivering to target successfully does not mean target's downstream business workflow completed.
- Using SQS as target adds durable consumer-controlled buffering.

Configure DLQ and monitor failed invocations for critical events.

## 18. EventBridge Archive and Replay

An event-bus archive can retain matching events for configured duration and replay them to the source event bus.

Use cases:

- Recover from consumer bug
- Test new rule/target
- Rebuild integration

Replay considerations:

- Consumers must be idempotent.
- Replayed events may not preserve original total order.
- Archive must be configured before events are available there.
- External side effects need replay protection.

## 19. EventBridge Versus SNS

SNS:

- Simple topic-based push fan-out
- Direct subscriptions
- Good when publisher knows topic category and fan-out is straightforward

EventBridge:

- Event bus with rich content-based rules
- Broad AWS/SaaS/application integrations
- Archive/replay option
- Better for routing many event types/sources to targets

SNS to SQS is often simpler for a small known fan-out. EventBridge helps when routing/integration flexibility is central.

## 20. Amazon Kinesis Data Streams

Kinesis Data Streams is a retained sharded stream.

```mermaid
flowchart LR
    P["Producers"] --> K[("Kinesis stream")]
    K --> S0["Shard 0"]
    K --> S1["Shard 1"]
    K --> S2["Shard 2"]
    K --> C1["Consumer application A"]
    K --> C2["Consumer application B"]
```

Records remain accessible for retention period, allowing multiple applications and replay within retained history.

## 21. Kinesis Shard

A shard is an ordered sequence and capacity unit.

In provisioned mode, architects select shard count; on-demand mode manages capacity scaling according to service behavior.

Regardless of mode, understand:

- Partition-key distribution
- Hot shards
- Consumer throughput
- Retention
- Resharding behavior

Avoid hard-coding quotas; verify current regional/service limits.

## 22. Kinesis Partition Key

Producer supplies partition key. Hash maps it to a shard.

Same partition key maps records together under current shard mapping and supports per-key order.

Bad constant/low-cardinality key creates hot shard. If ordering is not needed globally, use high-cardinality evenly distributed key.

## 23. Kinesis Sequence Number and Ordering

Service assigns sequence within shard/partition-key context. Consumers read shard order.

Ordering can still be affected by:

- Parallel processing
- Producer concurrency
- Resharding handling
- Sink updates

Use entity version in payload for state correctness.

## 24. Kinesis Consumers

Options include:

- Shared-throughput polling consumers
- Enhanced fan-out consumers with dedicated read throughput
- Kinesis Client Library (KCL)
- Lambda and other integrations

KCL manages shard leases, worker balancing, checkpointing, and adaptation to resharding, with at-least-once processing semantics. Consumer effects remain idempotent.

## 25. Kinesis Checkpoint and Lag

Consumer checkpoints position after processing. Crash before checkpoint can replay records.

Monitor iterator age/consumer lag and retention headroom. If consumer falls behind retention, records are unavailable and a source/snapshot rebuild is required.

## 26. Kinesis Versus SQS

Kinesis:

- Retained ordered shards
- Multiple independent consumer apps
- Replay and streaming analytics
- Partition-key/shard capacity planning

SQS:

- Work queue with messages deleted after processing
- Simpler competing-consumer task model
- Visibility timeout and DLQ
- No general retained stream replay

## 27. Common Composition Patterns

### SNS -> SQS

Simple durable fan-out to known service queues.

### EventBridge -> SQS

Rich rule-based event routing plus durable buffering/backpressure.

### EventBridge -> Lambda

Low-operations reactive handler; configure retry/DLQ and protect downstream.

### Kinesis -> Stream Processor -> S3/DB

High-volume retained real-time pipeline with replay.

### Database Outbox -> EventBridge/SNS/Kinesis

Reliable publication after business commit; target depends on routing/history requirement.

## 28. Service Selection Method

1. Is it a task for one worker group? Choose queue model/SQS.
2. Does each known subscriber need a copy? SNS plus SQS queues.
3. Do events need rich content routing/integrations? EventBridge, often targeting SQS.
4. Is retained ordered history/replay/high-rate stream processing required? Kinesis.
5. Is strict per-entity order required? FIFO message group or stream partition key, accepting serialization.
6. Can consumer be offline? Ensure durable queue/subscription/retention.

## 29. Delivery Guarantees and Idempotency

Across all services:

- Publisher can time out after acceptance.
- Target/consumer can commit effect before acknowledgement/checkpoint.
- Retries/replay create duplicates.
- External side effects are outside broker guarantee.

Use stable event/message ID and idempotent consumer.

## 30. Ordering Guidance

- SQS Standard: do not rely on strict order.
- SQS FIFO/SNS FIFO: order within message group and compatible path.
- EventBridge: do not design on a general global-order assumption.
- Kinesis: order within shard/partition key path.

Never claim global order without sacrificing most parallelism and proving the exact service contract.

## 31. Backpressure Guidance

- SQS: queue depth/age and consumer concurrency.
- SNS direct push: subscriber endpoint must throttle/retry; prefer SQS buffer for durable control.
- EventBridge: target retries/DLQ; use SQS target to absorb sustained bursts.
- Kinesis: consumer lag/retention; scale shards/consumers and downstream.

The event bus/stream does not remove downstream capacity limits.

## 32. Security

- IAM least privilege by queue/topic/bus/stream and action
- Resource policies for cross-account delivery
- Encryption in transit/at rest and managed/customer keys as required
- VPC/private connectivity options where appropriate
- Avoid PII in names/partition keys/attributes
- Validate event source and schema
- Protect push/API targets
- Audit policy/rule changes

## 33. Cost Considerations

Costs depend on:

- Requests/events and payload size
- Fan-out copies
- Empty polls versus long polling
- Archive/retention/storage
- Shards/capacity mode/consumer throughput
- Data transfer and cross-region/account
- Lambda/target invocations
- Retries and DLQ redrive

One publication fan-out to ten queues is roughly ten delivery paths to operate/pay for.

## 34. Observability

### SQS

- Visible/in-flight messages, oldest age, receives/deletes, DLQ

### SNS

- Published, delivered, failed, filtered per subscription

### EventBridge

- Matched events, target invocations, failures, retries, DLQ, archive/replay

### Kinesis

- Incoming/outgoing records/bytes, throttling, hot shards, iterator age, consumer errors/checkpoints

Correlate service metrics with business event ID and end-to-end effect latency.

## 35. Common Misconceptions

### "SNS is a queue"

SNS is pub/sub; use SQS subscription for durable work buffering.

### "EventBridge stores every event for replay automatically"

Archive must be configured; delivery retry is not general history retention.

### "SQS visibility timeout prevents all duplicate processing"

At-least-once semantics and distributed failures still permit duplicates.

### "FIFO means exactly-once external effects"

Queue dedup/order cannot atomically include consumer database/payment/email.

### "Kinesis and SQS are interchangeable"

Kinesis retains shard history/offsets; SQS is task queue with deletion after processing.

### "Serverless means no backpressure"

Auto-scaling consumers can overload databases/APIs; concurrency limits and buffering remain necessary.

## 36. Design Checklist

- Queue, pub/sub, event bus, or retained stream?
- Which service and why, based on semantics?
- Standard or FIFO/message group?
- What event ID/schema/partition key?
- What acknowledgement/delete/checkpoint point?
- What retry and DLQ per delivery path?
- Is archive/replay required and configured?
- How is consumer idempotency enforced?
- What ordering scope?
- How is backpressure/downstream concurrency controlled?
- What retention/outage window?
- What IAM/cross-account/encryption model?
- What cost/fan-out/metrics assumptions?

## 37. Official References

- [AWS decision guide: SQS, SNS, or EventBridge](https://docs.aws.amazon.com/decision-guides/latest/sns-or-sqs-or-eventbridge/sns-or-sqs-or-eventbridge.html)
- [Amazon SQS queue types](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-queue-types.html)
- [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [EventBridge retry policy](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html)
- [EventBridge archive and replay](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html)
- [Kinesis Data Streams concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
- [Kinesis Client Library](https://docs.aws.amazon.com/streams/latest/dev/kcl.html)

Exact quotas, defaults, target support, and pricing change; verify current regional documentation during implementation.

## 38. Interview Summary

- SQS is a pull-based queue for competing consumers and buffering.
- SQS Standard is at-least-once/best-effort order; FIFO uses message groups and deduplication/order features.
- SNS is push pub/sub; SNS-to-SQS gives durable independent subscriber queues.
- EventBridge is a rule-based event bus with broad integrations, target retry/DLQ, and optional archive/replay.
- Kinesis is a retained sharded stream with partition keys, checkpoints, consumer lag, and replay.
- SQS visibility timeout/checkpoint/acknowledgement must follow durable idempotent effect.
- Ordering is scoped by FIFO message group or stream shard/key.
- Use SQS target to add buffering/backpressure behind SNS/EventBridge.
- Every external side effect still requires idempotency.

## 39. Popular Interview Questions

### 1. Compare SQS, SNS, EventBridge, and Kinesis.

Expected answer points:

- Queue, pub/sub, rule-based event bus, retained stream.
- Explain consumer model, replay, ordering, and use case.

### 2. SQS Standard versus FIFO?

Expected answer points:

- Standard high throughput, at-least-once, best-effort order.
- FIFO message groups, order/dedup features, serial per group.
- Consumer idempotency still needed.

### 3. What is SQS visibility timeout?

Expected answer points:

- Received message hidden but not deleted.
- Delete after success; expiry redelivers.
- Extend for long work, tune recovery.

### 4. Why SNS to SQS?

Expected answer points:

- SNS fans out; each SQS buffers independently.
- Per-subscriber retries, DLQ, scaling, backpressure, isolation.

### 5. SNS versus EventBridge?

Expected answer points:

- SNS simple topic/subscription fan-out.
- EventBridge rich event patterns/integrations/rules and archive option.
- Choose simplest routing requirement.

### 6. EventBridge versus Kinesis?

Expected answer points:

- EventBridge routes discrete events to targets.
- Kinesis retains ordered shards for streaming consumers/replay.
- EventBridge archive is optional and replay order differs from stream log.

### 7. Kinesis versus SQS?

Expected answer points:

- Kinesis retained shard history and multiple independent consumers.
- SQS task queue, visibility, delete after processing.

### 8. How do you preserve ordering?

Expected answer points:

- FIFO message group or Kinesis partition key/shard.
- One key serializes and limits parallelism.
- Validate entity version.

### 9. How do AWS messaging services handle failure?

Expected answer points:

- Retries, visibility/checkpoints, DLQ, archive/replay where configured.
- Idempotent consumer and outbox remain application responsibilities.

### 10. How do you handle backpressure?

Expected answer points:

- SQS queue age/depth and capped consumers.
- SQS behind SNS/EventBridge push.
- Kinesis lag/shard/consumer scaling and retention headroom.

