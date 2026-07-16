# Publish/Subscribe

## 1. What Pub/Sub Is

Publish/subscribe is a messaging model where producers publish to a topic/channel and each independent subscription receives a copy of matching publications.

```mermaid
flowchart LR
    P["Order service publisher"] --> T[("order.events topic")]
    T --> S1["Email subscription"]
    T --> S2["Analytics subscription"]
    T --> S3["Fulfillment subscription"]
```

Within each subscription, multiple workers may compete to scale that subscriber's processing.

## 2. The Problem Before Pub/Sub

Direct fan-out:

```text
Order service calls Email + Analytics + Loyalty + Search + Fraud
```

creates:

- Producer knows every consumer.
- Adding consumer changes producer.
- Optional service failure affects producer.
- Different retry/latency policies are tangled.
- Producer code grows with integrations.

Pub/sub lets producer publish one event while subscribers evolve independently.

## 3. Queue Versus Pub/Sub

```text
Queue:   one message -> one worker from a competing group
Pub/Sub: one message -> one copy per independent subscription
```

Example:

- Three email workers share one email queue: one sends each email.
- Email and analytics subscriptions each receive the order event.

## 4. Topic and Subscription

- **Topic/channel:** named publication destination or logical event category.
- **Subscription:** consumer-specific delivery state/configuration.
- **Binding/rule/filter:** determines which messages reach a subscription.

Durable pub/sub usually materializes one queue/log cursor per subscription.

## 5. Fan-Out Architecture

```mermaid
flowchart TD
    P["Publisher"] --> T[("Topic")]
    T --> Q1[("Notification queue")]
    T --> Q2[("Billing queue")]
    T --> Q3[("Warehouse queue")]
    Q1 --> N1["Notification workers"]
    Q2 --> B1["Billing workers"]
    Q3 --> W1["Warehouse workers"]
```

Combining topic plus per-subscriber queues gives:

- Fan-out among capabilities
- Load leveling within each capability
- Independent retries/DLQs/scaling

## 6. Ephemeral Pub/Sub

Only currently connected subscribers receive messages. If disconnected, messages are lost for them.

Good for:

- Live UI updates where clients can refresh state
- Cache invalidation with TTL fallback
- Best-effort presence signals
- Transient notifications

Example: basic Redis Pub/Sub behavior is ephemeral rather than a retained durable event log.

Do not use ephemeral pub/sub as the only delivery path for required payments/orders.

## 7. Durable Pub/Sub

Each subscription retains pending messages or an offset while subscriber is offline.

Benefits:

- Consumers recover after outages.
- Independent processing pace.
- Retry and DLQ per subscriber.

Costs:

- Storage grows with slow subscribers.
- Retention and backlog must be managed.
- Subscriber lifecycle/cleanup is required.

## 8. Push Subscription

Broker invokes subscriber endpoint.

Benefits:

- Low latency
- Simple serverless/webhook integration

Problems:

- Endpoint availability and authentication
- Retry storms
- Harder consumer-controlled pacing
- Must respond within timeout
- Public network exposure may be needed

Use signed/authenticated requests, idempotency, rate controls, and DLQ.

## 9. Pull Subscription

Subscriber polls/streams messages.

Benefits:

- Controls rate and batching
- Natural backpressure
- Private workers

Problems:

- Polling configuration/empty polls
- Consumer fleet and checkpointing
- Delivery latency if polling is infrequent

Long polling/streaming reduces empty-poll overhead.

## 10. Topic Design

Too broad:

```text
all-events
```

- Every subscriber filters huge volume.
- Permissions and retention are difficult.

Too narrow:

```text
one topic per user/entity
```

- Operational/topic explosion.

Use stable domain categories:

```text
orders.events.v1
payments.events.v1
catalog.events.v1
```

Then use event type and filters for appropriate granularity.

## 11. Filtering

Broker-side filters route only relevant events:

```text
eventType = order.cancelled
region = APAC
priority = high
```

Benefits:

- Lower subscriber traffic/cost
- Simpler consumer

Risks:

- Filter errors silently drop expected events.
- Filter language/limits are provider-specific.
- Schema changes can break rules.

Monitor matched/unmatched counts and test rules as code.

## 12. Event Contract

A pub/sub event should state a fact:

```json
{
  "eventId": "evt-91",
  "eventType": "order.confirmed",
  "schemaVersion": 3,
  "aggregateId": "order-42",
  "aggregateVersion": 8,
  "occurredAt": "2026-07-14T11:00:00Z",
  "payload": {}
}
```

Consumers need stable identity, version, and enough context to process or fetch current state.

## 13. Event Notification Versus Event-Carried State Transfer

### Notification

```text
order 42 changed
```

Consumer fetches source.

Benefits: small messages, source remains current.

Costs: extra calls, source coupling, stampede.

### Event-Carried State

```text
order 42 status changed to CONFIRMED, version 8, selected fields...
```

Benefits: consumer can update local view without source call.

Costs: schema/data duplication, privacy, stale/out-of-order handling.

Choose per domain and data sensitivity.

## 14. Delivery Semantics Per Subscription

One publication can have different outcomes:

- Email subscription retries and DLQs.
- Analytics may tolerate loss/duplicates.
- Fraud subscription requires durable at-least-once.

Do not claim one global guarantee without considering topic-to-subscription delivery and consumer effect.

## 15. Slow Subscriber

A slow durable subscription accumulates backlog independently.

Consequences:

- Retention/storage cost
- Event becomes too old to be useful
- Catch-up overwhelms downstream

Mitigate:

- Scale subscriber workers
- Backpressure upstream only if business requires
- Separate critical/non-critical subscriptions
- Define maximum age
- DLQ/quarantine poison records
- Delete abandoned subscriptions

## 16. Subscriber Isolation

One subscriber should not block others.

Use separate:

- Queue/subscription
- Retry policy
- DLQ
- Concurrency limit
- Credentials
- Metrics/SLO

If all subscribers share one competing queue, each event reaches only one capability, which breaks fan-out.

## 17. Ordering

Global order is expensive and usually unnecessary.

Use ordering key/message group:

```text
aggregateId = order-42
```

All events for the same aggregate route to one partition/group. Different orders process in parallel.

Retries can block later events or cause apparent reordering; consumers should validate aggregate versions/state transitions.

## 18. Duplicate Delivery

Publisher retry can duplicate publication. Subscription delivery can also duplicate after lost acknowledgement.

Use event ID and per-consumer inbox/idempotent update.

Each subscriber maintains its own dedupe scope because every subscriber should process event once for its effect.

## 19. Replay

Some durable pub/sub systems allow redelivery from retained history; others retain only pending messages for a subscription.

Questions:

- Can a new subscriber receive old events?
- Can an existing subscriber reset cursor?
- How long is history retained?
- Is replay isolated from live traffic?
- Is consumer effect rebuild-safe?

If replay is central, a retained event stream may be more appropriate.

## 20. Schema Evolution

- Add optional fields compatibly.
- Do not reuse fields with different meaning.
- Version event contract.
- Consumers ignore unknown fields.
- Producers retain old fields during migration.
- Use schema registry/validation where scale justifies it.
- Quarantine malformed events.

Pub/sub decouples deployment but does not eliminate contract ownership.

## 21. Security

- Producer permission to specific topics
- Subscriber permission to specific subscriptions
- Encryption in transit/at rest
- Do not put secrets/PII unnecessarily in broadcast event
- Tenant isolation and filtering must be enforceable, not trust-based
- Audit topic policy changes
- Authenticate push endpoints

Fan-out multiplies the number of systems holding event data.

## 22. Example: Order Confirmed

Subscribers:

- Fulfillment creates pick task.
- Notification sends confirmation.
- Loyalty awards points.
- Analytics updates metrics.
- Search updates customer order view.

Each uses:

- Own subscription/queue
- Own retry/DLQ
- `eventId` inbox
- Aggregate version
- Independent SLO

Order service does not wait for all of them before responding unless business workflow requires a synchronous step.

## 23. Example: Cache Invalidation

Product service publishes `product.updated`.

- Regional cache subscribers delete/version keys.
- CDN invalidator purges tags.
- Search projection updates document.

Ephemeral delivery may be acceptable only with TTL/version repair. Search update usually needs durable subscription/replay.

## 24. Example: Live Notifications

Backend publishes notification event. Durable service stores notification; WebSocket gateway uses ephemeral pub/sub to push to currently connected client.

If client is offline, it later queries durable notification store.

This separates durable business state from best-effort real-time delivery.

## 25. Failure Scenarios

### Publisher Commits DB but Publish Fails

Use transactional outbox/CDC.

### Topic Accepts but One Subscription Misconfigured

Other subscribers succeed; monitor per-subscription deliveries and unmatched routing.

### Push Endpoint Returns Timeout After Commit

Broker retries; endpoint must be idempotent.

### Subscriber Is Offline Beyond Retention

Events are lost for it; rebuild from source/stream or alert before expiration.

### New Consumer Breaks on Old Schema

Backward compatibility and replay testing are required.

## 26. Observability

- Publish rate/error/confirmation latency
- Fan-out delivery count
- Filter match/unmatched count
- Per-subscription backlog and oldest age
- Push endpoint response codes/latency
- Redelivery/retry/DLQ rate
- Consumer processing lag
- Schema rejection
- Duplicate event rate
- End-to-end time per subscriber effect
- Retention/storage by subscription

Topic-level success can hide one failed subscriber.

## 27. Benefits

- Producer does not know every consumer
- Easy addition of new subscribers
- Independent subscriber scaling and retries
- Natural fan-out
- Supports event-driven architecture
- Optional consumers do not block producer

## 28. Costs and New Problems

- Eventual consistency
- Duplicate delivery
- Schema governance
- Slow subscriber backlogs
- Harder end-to-end tracing
- Event ownership/privacy concerns
- Ordering is scoped
- Debugging invisible coupling
- Subscriber side effects can diverge

## 29. Common Misconceptions

### "Pub/sub means each consumer instance gets a copy"

Each subscription gets a copy; workers inside that subscription usually compete.

### "Publishing an event means every subscriber processed it"

It only means the broker accepted/routed according to contract. Subscriber completion is later.

### "Redis Pub/Sub is like Kafka"

Basic Redis Pub/Sub is ephemeral and not a retained replayable log; Kafka retains partitioned records and consumer offsets.

### "One topic per event type is always best"

Topic granularity depends on retention, permission, throughput, and operational limits.

### "Filters are harmless"

Incorrect filter can silently prevent required delivery.

## 30. Design Checklist

- Does every capability need its own copy?
- Ephemeral or durable subscription?
- Push or pull?
- What topic granularity and naming?
- Which filters and who owns them?
- What publish acknowledgement is required?
- What per-subscriber delivery/retry/DLQ policy?
- What event ID, aggregate ID/version, and schema version?
- What ordering scope?
- Can new consumers replay history?
- How are slow/abandoned subscriptions handled?
- Does event carry state or trigger source fetch?
- How is PII/tenant access controlled?

## 31. AWS Example Without Product Dependence

Amazon SNS provides managed pub/sub fan-out, commonly delivering one publication to multiple SQS queues, Lambda functions, HTTP endpoints, or other supported subscribers. Each SQS queue gives one consumer domain independent buffering, retries, and DLQ. EventBridge provides richer event-pattern routing/integration and is compared separately in the AWS messaging chapter.

## 32. Interview Summary

- Pub/sub fans one publication to each independent subscription.
- Workers within one subscription can compete for scale.
- Ephemeral pub/sub loses messages for disconnected subscribers; durable subscriptions retain delivery state.
- Topic plus per-subscriber queue combines fan-out with load leveling.
- Publisher acceptance does not mean subscriber effect is complete.
- Events need stable identity, schema version, aggregate version, and idempotent consumers.
- Ordering is normally per key/partition, not global.
- Slow subscribers need independent backlog, retry, DLQ, and SLO monitoring.

## 33. Popular Interview Questions

### 1. What is pub/sub?

Expected answer points:

- Publisher sends to topic, each independent subscription gets matching copy.
- Decouples publisher from subscribers.

### 2. Queue versus pub/sub?

Expected answer points:

- Queue has competing consumers for one work item.
- Pub/sub delivers to every subscription.
- One queue per subscriber domain combines both.

### 3. Ephemeral versus durable pub/sub?

Expected answer points:

- Ephemeral only connected subscribers, no offline recovery.
- Durable retains pending/cursor and supports outages/retries.

### 4. Push versus pull subscriptions?

Expected answer points:

- Push low latency but endpoint/backpressure/retry complexity.
- Pull controls rate/batching but needs pollers.

### 5. Does every consumer instance receive the message?

Expected answer points:

- Usually every subscription receives one logical copy.
- Instances within subscription compete.

### 6. How do you handle duplicate events?

Expected answer points:

- Stable event ID, per-subscriber inbox/idempotent transition.
- Publisher and delivery retries both duplicate.

### 7. How do you preserve order?

Expected answer points:

- Partition/message group by aggregate key.
- One ordered consumer path per key and version validation.

### 8. What is event notification versus event-carried state?

Expected answer points:

- Notification contains identity and consumer fetches.
- State transfer includes enough data to update locally.
- Trade source coupling against schema/data duplication.

### 9. How do you handle slow subscribers?

Expected answer points:

- Independent backlog/scale, limits, retry/DLQ, retention alerts, deletion of abandoned subscription.

### 10. Why is Redis Pub/Sub not a durable event bus?

Expected answer points:

- Disconnected subscribers miss messages.
- No retained replay/consumer offsets in basic Pub/Sub.

