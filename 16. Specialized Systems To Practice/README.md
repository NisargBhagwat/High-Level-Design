# Specialized Systems: FAANG-Style Interview Practice

This module contains nineteen complete system design interviews. Each case begins with the interviewer prompt, demonstrates the clarifying dialogue, calculates scale, defines APIs and authoritative data, draws the architecture, traces critical flows, evolves the design under pressure, walks failures, and finishes with follow-up questions and expected answer points.

The goal is not to memorize nineteen diagrams. The goal is to repeatedly practice this reasoning loop:

~~~text
requirements
  -> scale and skew
  -> simple baseline
  -> authoritative state and invariants
  -> critical read/write flow
  -> first bottleneck/failure
  -> justified pattern
  -> new trade-off
  -> observability and recovery
~~~

AWS services appear only as implementation examples. The architecture reasoning is cloud-neutral.

## 1. How to Use This Module

For each system:

1. Read only the interview prompt.
2. Set a 45-minute timer and speak/draw your answer.
3. Compare your clarification, estimates, APIs, source of truth, flows, and failures with the document.
4. Redo only the weak section without reading.
5. Answer the final fifteen questions aloud in one to two minutes each.
6. Repeat the full interview after two days and one week.

Do not read all nineteen files passively. Retrieval and explanation are the practice.

## 2. Learning Path

### Stage 1: Compact Systems with One Dominant Problem

1. [URL Shortener](./01-url-shortener.md)
2. [Distributed Rate Limiter](./02-rate-limiter.md)
3. [Search Autocomplete](./08-search-autocomplete.md)

Practice key generation, read-heavy cache, hot keys, atomic counters, bounded approximation, prefix indexes, and fast local serving.

### Stage 2: Asynchronous Delivery and Real-Time Connections

4. [Notification System](./03-notification-system.md)
5. [Chat System](./04-chat-system.md)

Practice durable acceptance, queues, provider uncertainty, WebSockets, per-conversation order, reconnect, fanout, and presence.

### Stage 3: Read-Heavy Content and Large Bytes

6. [News Feed](./05-news-feed.md)
7. [File Storage System](./06-file-storage-system.md)
8. [Video Streaming System](./07-video-streaming-system.md)

Practice hybrid fanout, ranking, object/metadata separation, multipart transfer, asynchronous processing, adaptive bitrate, and CDN bandwidth.

### Stage 4: Transactional Commerce and Scarce Resources

9. [E-Commerce Platform](./09-e-commerce.md)
10. [Payment System](./10-payment-system.md)
11. [Ticket Booking](./15-ticket-booking.md)
12. [Inventory Management](./19-inventory-management.md)

Practice exact money, idempotency, sagas, external unknown outcomes, ledger/reconciliation, expiring holds, conditional allocation, and flash-sale admission.

### Stage 5: Location-Based Marketplaces

13. [Food Delivery](./11-food-delivery.md)
14. [Ride Sharing](./12-ride-sharing.md)

Practice geo indexes, high-volume location ingestion, matching, atomic assignment, ETA, city cells, and live tracking.

### Stage 6: Data-Intensive and Distributed State

15. [Logging and Monitoring](./13-logging-monitoring-system.md)
16. [Web Crawler](./14-web-crawler.md)
17. [Collaborative Document Editing](./16-collaborative-document-editing.md)
18. [Analytics Pipeline](./17-analytics-pipeline.md)
19. [Ad Click Tracking](./18-ad-click-tracking.md)

Practice durable logs, tiered indexes, politeness scheduling, OT/CRDT, event time, replay, corrected aggregates, attribution, and billing facts.

## 3. System Coverage Matrix

| System | Primary challenge | Authoritative state | Main skew/bottleneck |
|---|---|---|---|
| URL shortener | Unique code and fast redirect | Code-to-URL mapping | Viral link hot key |
| Rate limiter | Low-latency shared quota | Bucket/lease state | Giant tenant/global bucket |
| Notifications | Durable multi-provider delivery | Intent/delivery/attempt state | Campaign/provider quota |
| Chat | Ordered durable messaging | Conversation message log | Hot group/socket fanout |
| News feed | Candidate fanout and ranking | Posts and follow graph | Celebrity and viral content |
| File storage | Metadata correctness and huge bytes | Namespace/version metadata + objects | Large transfer/hot share |
| Video streaming | Processing plus global delivery | Video metadata + immutable media | CDN bandwidth/hot release |
| Autocomplete | Sub-50-ms prefix ranking | Published index versions | Empty/one-character prefixes |
| E-commerce | Multi-domain checkout workflow | Domain-owned order/stock/payment | Flash SKU/checkout dependencies |
| Payment | External money uncertainty | Payment state + immutable ledger | Provider outage/hot merchant |
| Food delivery | Prep-aware courier dispatch | Order/assignment/delivery state | Meal peak/hot geo cell |
| Ride sharing | Moving supply-demand matching | Ride/assignment/trip state | Location stream/dense city cell |
| Logging/monitoring | Telemetry flood and query/alert | Durable ingest/raw + signal stores | Cardinality/noisy tenant |
| Web crawler | Priority plus host politeness | URL/origin frontier metadata | Giant/trap origin |
| Ticket booking | Finite seat ownership | Seat allocation/hold/booking | One hot event/seat section |
| Collaborative editing | Concurrent convergence | Ordered operation log/snapshots | Hot document/fanout |
| Analytics | Late, duplicate, replayable events | Immutable raw + versioned facts | Hot partition/backfill/query |
| Ad tracking | Fraud-adjusted billable events | Raw events + curated billing facts | Global campaign/hot counters |
| Inventory | Physical/digital quantity integrity | Balance + immutable movements | Flash SKU-location |

## 4. Pattern Coverage Matrix

| Concept | Best practice systems |
|---|---|
| Cache-aside and hot keys | URL shortener, news feed, autocomplete |
| Token bucket and leases | Rate limiter, ticket waiting room, ad budgets |
| Queue, retry, DLQ | Notifications, media processing, analytics |
| WebSocket and reconnect | Chat, collaborative editing, ride/food tracking |
| Fanout-on-write/read | News feed, chat, notifications |
| Object storage/multipart/CDN | File storage, video streaming |
| Saga and compensation | E-commerce, food delivery, ticket booking |
| Idempotent external effects | Payments, notifications, ad conversion |
| Conditional scarce allocation | Ticket booking, inventory, checkout |
| Leader/ordered partition | Chat, collaborative editing, crawler origin owner |
| Geo indexing | Food delivery, ride sharing |
| Event time/watermark | Analytics, ad tracking, observability |
| Immutable log and replay | Payments, inventory, collaborative editing, analytics |
| Materialized views | E-commerce, news feed, tracking, reporting |
| Reconciliation | Payments, inventory, analytics, ad billing |
| Multi-region home ownership | Chat, tickets, inventory, payments, rides |

## 5. What a Strong Interview Answer Demonstrates

A strong candidate:

- Clarifies product semantics before selecting technology.
- Quantifies scale and identifies skew, not only average QPS.
- Starts with a simple design and evolves it from a concrete limit.
- Names authoritative state and derived copies.
- Defines consistency by operation.
- Traces at least one write and one read end to end.
- Handles retries, duplicates, ordering, timeout, and unknown outcome.
- Explains partition key and hot-key behavior.
- Defines degradation without violating correctness/security.
- Walks a process crash, dependency outage, and regional failure.
- Includes observability, recovery, privacy, and cost.
- States what is deliberately out of scope.

The interviewer is evaluating decisions and communication, not the number of boxes.

## 6. A 45-Minute Interview Timeline

| Time | Candidate activity | Expected output |
|---:|---|---|
| 0-5 min | Clarify scope and priorities | Functional/non-functional requirements, exclusions |
| 5-8 min | Estimate scale | Peak QPS, storage/bandwidth, read/write, skew |
| 8-12 min | Define APIs/entities | Critical commands, idempotency, core records |
| 12-18 min | Draw baseline HLD | Client, edge, services, stores, async paths |
| 18-28 min | Trace critical flows | Step-by-step read/write and state transitions |
| 28-35 min | Scale/deep dive | Partition, cache, queue, hot key, consistency |
| 35-41 min | Failure and multi-region | Timeout, retry, failover, degradation, recovery |
| 41-45 min | Security/observability/trade-off | SLOs, alerts, abuse, final summary |

Adapt when the interviewer chooses a deep dive. Do not rigidly finish every checklist while ignoring their question.

## 7. Opening Script

Use a calm opening:

~~~text
I will first clarify the required user flows, scale, and consistency because they
change the design. Then I will estimate the dominant load, propose a simple
architecture, trace the critical path, and deepen the bottleneck or correctness
area you care about. I will finish with failure handling and trade-offs.
~~~

This sets structure without spending interview time narrating a memorized plan.

## 8. Clarifying Questions Framework

Ask only questions that change design.

### Product

- Who are the actors?
- What are the top two write/read flows?
- What is explicitly out of scope?
- Are updates editable, cancellable, scheduled, or expiring?
- Are there user-visible intermediate states?

### Scale

- Daily/monthly active users?
- Peak versus average requests/events?
- Object size, retention, and growth?
- Concurrent connections/streams/jobs?
- Hot keys, celebrities, flash sales, or city peaks?

### Correctness

- What must never happen?
- Which reads may be stale?
- Read-your-write required?
- Per-key order or global order?
- Can requests return pending?

### Reliability and geography

- Availability/latency targets?
- Multi-zone or multi-region?
- RTO/RPO?
- Legal/residency/security requirements?

Stop after enough answers to design. An interview is not a requirements interrogation contest.

## 9. Functional vs Non-Functional Requirements

Functional requirements describe actions:

~~~text
create short link
send message
hold seat
upload video
query dashboard
~~~

Non-functional requirements describe qualities/contracts:

~~~text
p99 latency
availability
durability
consistency
retention
security/privacy
cost
recovery
~~~

Prioritize three to five of each. A requirement such as "highly scalable" is incomplete until tied to numbers and a workload.

## 10. Scale Estimation Template

Calculate only dimensions that influence architecture:

~~~text
average writes/sec = writes/day / 86,400
peak writes/sec    = average x stated peak factor
read/write ratio   = reads/day / writes/day

storage/day        = objects/day x average object bytes
retained storage   = storage/day x retention x replication/overhead

bandwidth          = concurrent streams x average bits/sec
fanout deliveries  = source events x average recipients
active state       = active keys x state bytes
~~~

Then state the conclusion:

~~~text
The dominant problem is not creation QPS; it is viral redirect hot-key traffic.
The dominant video problem is about 50 Tbps at edge, so CDN design matters.
The dominant ride workload is 5 million locations/sec, not trip creation.
~~~

## 11. Peak, Skew, and Amplification

Average QPS hides the interview's hardest problem.

### Peak

Meal time, sports final, campaign launch, notification blast.

### Skew

Celebrity, one flash SKU, one campaign, one popular document, one prefix.

### Amplification

~~~text
fanout = events x recipients
scatter = requests x branches x attempts
replication = writes x replicas
projection = source writes x views
retry = original work x retry factor
~~~

State the hot-key strategy separately from ordinary partitioning.

## 12. Core API Method

Design only critical endpoints and show correctness controls:

~~~http
POST /v1/resources
Idempotency-Key: business-operation-id
Authorization: Bearer ...
If-Match: "expected-version"  # where relevant
~~~

Discuss:

- Authentication/authorization
- Request validation and exact units
- Stable IDs/idempotency scope
- Optimistic version/concurrency
- `201`, `202`, `409`, `429`, and error semantics
- Cursor pagination rather than offset for mutable large sets
- Async status/poll/webhook where completion is long-running

## 13. Data Modeling Method

For each entity, ask:

- What is its stable ID?
- Who owns its writes?
- Which invariant is atomic?
- Which state transitions are legal?
- Which access paths need indexes?
- What is immutable/snapshotted?
- What expires?
- What can be rebuilt?

Example:

~~~text
Reservation(id, resource, owner, quantity, state, expires_at, version)

invariant: resource available quantity never becomes negative
atomic boundary: one resource/location owner
derived data: public availability display
~~~

## 14. Source of Truth Exercise

Before drawing cache, stream, or index, make a table:

| Concern | Authority | Derived copies |
|---|---|---|
| URL destination | Mapping store | Cache/CDN |
| Feed eligibility | Post/graph/privacy owners | Feed inbox/ranked session |
| Ticket seat | Allocation store | Seat-map bitmap |
| Payment movement | Payment state and ledger | Order/payment read model |
| File version | Metadata + immutable object | CDN/client cache |
| Analytics report | Versioned corrected fact snapshot | Dashboard cache |

For every derived copy, define update, staleness, invalidation, rebuild, and authorization.

## 15. Baseline Before Scale

Start with:

~~~text
client -> load balancer -> stateless service -> transactional database
                                      |
                                      -> background queue where already needed
~~~

Then name the first observed/required problem:

- Reads overload writer -> cache/read replicas/materialized view.
- One key is hot -> replicate/salt/lease/admission/change semantics.
- Remote dependency slows -> timeout/bulkhead/breaker/async.
- Cross-service transaction -> saga/outbox/idempotency/reconcile.
- Bytes are huge -> direct object transfer/CDN.
- Work is long-running -> durable workflow/queue/status.

Do not begin with twenty services unless requirements already force them.

## 16. Universal HLD Skeleton

~~~mermaid
flowchart LR
    C["Clients/producers"] --> E["DNS/edge/gateway"]
    E --> S["Stateless application services"]
    S --> A[("Authoritative transactional state")]
    S --> CACHE[("Cache/read model")]
    S --> OBJ[("Object storage where large bytes exist")]
    A --> OB["Outbox/change capture"]
    OB --> BUS["Queue/stream"]
    BUS --> W["Workers/projectors/workflows"]
    W --> D[("Derived indexes/analytics")]
    S --> OBS["Logs/metrics/traces"]
    W --> OBS
~~~

This is a prompt, not a mandatory architecture. Remove every box whose responsibility is not justified.

## 17. Draw Data Flow, Not Product Logos

Label arrows with behavior:

~~~text
conditional reserve
append ordered event
async at-least-once delivery
replicate with bounded lag
fetch immutable segment
publish signed capability
~~~

Label stores with authority:

~~~text
authoritative order state
derived search index
ephemeral connection directory
immutable raw archive
~~~

The interviewer should understand correctness from the diagram even if every vendor name is removed.

## 18. Critical Write Flow Template

For one command, speak in order:

1. Authenticate and authorize.
2. Validate input and exact units.
3. Resolve stable idempotency key/request hash.
4. Load authoritative state/version.
5. Enforce invariant conditionally.
6. Commit state + dedupe + outbox atomically.
7. Acknowledge with precise state (`accepted`, `confirmed`, `pending`).
8. Asynchronous workers process idempotently.
9. Reconcile missing/stuck/unknown outcomes.

Modify for the domain, but never skip acknowledgment semantics.

## 19. Critical Read Flow Template

1. Authenticate and determine tenant/viewer.
2. Classify consistency need.
3. Read cache/read model/replica.
4. Validate version/expiry/privacy where required.
5. On miss, batch authoritative reads rather than N+1.
6. Populate cache under TTL/version.
7. Return data with freshness/partial/pending semantics.
8. Protect source during cache/read-model failure.

Examples: product browse can be stale; checkout stock cannot. Presence can be stale; document permission cannot.

## 20. Consistency Contract Table

Do not label the whole system strongly/eventually consistent. Use operation-level table:

| Operation | Required contract |
|---|---|
| Create short alias | Atomic uniqueness |
| Redirect immutable link | Eventual replica/cache after read-your-create path |
| Chat message order | Total order per conversation |
| Feed ranking | Eventual/derived |
| Feed block/delete | Fast current authorization/filter |
| Ticket hold | Atomic conditional ownership and logical expiry |
| Payment timeout | Explicit unknown/pending |
| Analytics dashboard | Provisional with watermark |
| Daily billing | Deduplicated/reconciled/versioned finalization |

## 21. Choosing a Database

Answer with access patterns and invariants:

~~~text
I need exact lookup and conditional create by short code, so either a relational
unique key or distributed key-value conditional put works. I will start with SQL
at this write rate and move to hash partitioning when data/read load requires.
~~~

Consider:

- Primary key and range queries
- Unique/transaction constraints
- Read/write ratio and item size
- Secondary indexes and joins
- Partition key and hot key
- Replication/consistency
- Backup/restore and operations

"Use NoSQL because scale" is not a design.

## 22. Partitioning Method

1. List access paths.
2. Choose ownership/invariant boundary.
3. Choose high-cardinality stable partition key.
4. Preserve only required ordering/local transactions.
5. Add secondary read model for incompatible query.
6. Analyze one-key skew.
7. Explain rebalancing and failure.

Examples:

- `conversation_id` for message order.
- `document_id` for edit owner.
- `sku_id + location_id` for stock invariant.
- `origin_id` for crawler politeness.
- `user_id` for feed inbox.

## 23. Hot-Key Decision Tree

Ask whether the hot key is read or write.

### Hot read

- CDN/edge and local/distributed replicas
- Replicated/salted cache entries
- Request coalescing/prewarm
- Immutable version keys

### Hot write but associative/approximate

- Salted/time-bucket partial counters
- Stream aggregation
- Sketches

### Hot write with finite invariant

- Admission/waiting room
- One authority at safe rate
- Bounded token/inventory leases to shards
- Change product semantics/batching

Ordinary hash sharding cannot split one logical hot key by itself.

## 24. Caching Interview Checklist

- What is the cache key and tenant/viewer scope?
- What is authoritative on miss?
- Cache-aside/write-through/refresh-ahead?
- TTL and business expiration?
- Invalidation/version strategy?
- Negative cache duration?
- Stampede control?
- Hot-key replication?
- Cache failure source protection?
- Is stale data safe for this operation?

Never make authorization or payment correctness depend only on a cache entry.

## 25. Queue and Stream Checklist

- Queue or pub/sub/stream, and why?
- Partition key and ordering scope?
- At-most/at-least-once transport?
- Stable event/message ID?
- Idempotent consumer transaction?
- Retryable versus permanent error?
- Backoff/jitter/attempt/deadline?
- DLQ/quarantine/manual repair?
- Backpressure and consumer concurrency?
- Retention/replay/schema evolution?
- Lag/oldest-age SLO?

A queue absorbs a finite mismatch. It does not create downstream capacity.

## 26. Idempotency Method

Idempotency is a stored contract:

~~~text
scope + idempotency key
canonical request hash
operation/resource ID
execution/current/final state
response reference
retention
~~~

Same key/same request returns same logical result. Same key/different request conflicts. The record commits with the business effect where possible.

For external calls, derive provider idempotency/reference from stable internal attempt. A timeout can remain unknown despite idempotency and needs query/reconciliation.

## 27. Timeouts, Retries, and Unknown Outcomes

Use an end-to-end deadline and smaller per-call budget.

Retry only when:

- Failure is transient.
- Operation is idempotent/safe.
- Remaining deadline exists.
- Retry budget and downstream health permit.
- Backoff/jitter prevents synchronized load.

After a timeout, ask whether the remote effect might have committed. Payments, notification providers, ticket booking, and webhooks need explicit `UNKNOWN/PENDING`, stable reference lookup, callbacks, and reconciliation.

## 28. Sagas and Compensation

Use a saga when one business workflow spans independently committed owners.

State:

~~~text
current step
completed outcomes
next deadline
attempts
compensation/forward recovery
terminal/manual state
~~~

Compensation is a new business action:

- Release inventory reservation.
- Void/refund payment.
- Revoke assignment/ticket.

It can fail. Persist and retry/reconcile it.

## 29. Real-Time Connection Checklist

- WebSocket/SSE/long polling and why?
- Authentication and token refresh/revocation?
- Connection/session directory and lease?
- One user to many devices?
- Heartbeat/half-open detection?
- Per-connection bounded outbound buffer?
- Slow-client policy?
- Reconnect cursor/snapshot/gap repair?
- Durable state independent from socket?
- Presence/typing/location drop/coalesce policy?

WebSocket is transport, not storage, ordering, or collaboration correctness.

## 30. Large Byte and Media Checklist

- Metadata versus immutable bytes separated?
- Direct scoped multipart upload?
- Per-part/full checksum?
- Upload state and abandoned cleanup?
- Scan/validate before publish?
- Versioned immutable output and atomic publish?
- Range requests/resume?
- CDN signed access/cache key/origin shield?
- Lifecycle/archive/delete/DR?
- Bandwidth/egress estimate?

## 31. Event-Time Data Checklist

- Stable event ID and schema owner/version?
- Event time and trusted observed time?
- Partition/order key?
- Watermark and allowed lateness?
- Streaming dedupe retention?
- Provisional versus corrected result?
- Immutable raw replay?
- Versioned deterministic backfill?
- Point-in-time dimension joins?
- Quality/reconciliation/lineage?
- Privacy deletion across derived data?

## 32. Multi-Region Decision Ladder

### Level 1: One region, multiple zones

Simple authority and failover; global latency remains.

### Level 2: Global edge/read replicas

Writes stay in home region; reads/cache/media global. Add read-after-write routing and lag metrics.

### Level 3: Shard/home-region writes

Each user, conversation, document, event, SKU, city, or tenant has one active home. Route commands; replicate/fanout globally.

### Level 4: Regional leases/allocations

For quotas, budget, stock, or rate limits, central authority grants bounded regional tokens. Improves latency/availability with bounded overshoot/stranded capacity.

### Level 5: True multi-writer conflict model

Use only when domain has meaningful merge/consensus/CRDT semantics. Last-write-wins is unsafe for money, seats, and inventory decrement.

## 33. Failure Walkthrough Method

For the critical write, ask what happens if process crashes:

1. Before validation.
2. After local state commit but before event publish.
3. After remote effect but before response.
4. After response but before client receives it.
5. During consumer side effect/checkpoint.
6. During cache/store/broker outage.
7. During leader/region failover.

Then cover duplicate, reordering, late data, poison event, hot key, slow consumer, and capacity exhausted.

## 34. Graceful Degradation Hierarchy

Degrade optional/derived capabilities before correctness:

~~~text
recommendations/ranking -> chronological/default
detailed analytics       -> sampled/queued/dropped by policy
typing/presence          -> stale/hidden
video quality            -> lower bitrate
tracking frequency       -> latest less often
search suggestions       -> none while search works
~~~

Do not degrade by:

- Inventing successful payment.
- Serving unauthorized data.
- Double-booking a seat.
- Assigning two drivers.
- Making stale inventory authoritative.
- Silently dropping acknowledged document/message content.

## 35. Security Checklist

- User, device, service, tenant identity?
- Authorization at authoritative service?
- IDOR prevention?
- Input/size/type/schema validation?
- Rate limit and abuse/bot/fraud controls?
- Encryption in transit/at rest and key ownership?
- Token/capability scope, entropy, expiry, replay, revocation?
- Secrets/payment/location/document redaction from logs?
- Signed webhooks/callbacks?
- Audit admin/manual repair/config changes?
- Retention, residency, deletion, legal hold?
- Third-party/provider credential isolation?

## 36. Observability Checklist

### Technical

- Golden signals: latency, traffic, errors, saturation
- Queue oldest age/lag, not only depth
- Cache hit/miss/source fallback/hot keys
- Replica/projection/freshness lag
- State distribution and stuck age
- Circuit/bulkhead/retry/fallback activation
- Partition skew and capacity headroom

### Correctness/business

- Duplicate charge/order/message
- Oversell/double booking/negative stock
- Reconciliation discrepancy amount/count
- Funnel conversion and step failure
- Feed/ETA/model quality
- Data provisional-corrected delta
- Privacy/security propagation time

## 37. Capacity and Cost Checklist

- Peak QPS/bytes/connections/jobs
- Fanout/retry/replication/projection amplification
- Hot-key per-owner capacity
- Storage retention and replication/index overhead
- Network egress/CDN hit ratio
- Queue backlog recovery rate
- Expensive compute: transcode/render/routing/model/query
- Provider quotas and cost
- Tenant fairness and cost attribution
- Lifecycle, sampling, downsampling, compaction

Autoscaling a caller beyond a dependency's quota is not capacity planning.

## 38. Trade-Off Answer Template

~~~text
The current design fails when <specific condition> because <mechanism>.
I would introduce <component/pattern> to provide <property>.

The authoritative state remains <owner>. The new derived/coordinating state is
<state> and may be <stale/duplicated/partial> under <contract>.

This improves <latency/throughput/availability/correctness>, but creates
<cost/new failure>. I control it with <idempotency/version/deadline/reconcile>,
and monitor <signal> against <target>.
~~~

## 39. How to Explain Technology Choices

Weak:

~~~text
I will use Kafka, Redis, DynamoDB, and Kubernetes because they scale.
~~~

Strong:

~~~text
I need an ordered replayable stream per conversation, so I partition the durable
log by conversation ID. Consumers may retry, so message creation has a stable
device ID and fanout is idempotent. Kafka is one possible implementation.
~~~

Name requirement and behavior first, product second.

## 40. Common Cross-System Mistakes

- No clarification or out-of-scope statement
- Average QPS only, no peak/skew/amplification
- Huge architecture before simple baseline
- Cache/read model treated as source of truth
- Queue said to guarantee exactly once
- Retry with no idempotency/deadline/jitter
- Timeout said to mean failure for external effects
- Global order when per-key order suffices
- Hash sharding claimed to solve one hot key
- WebSocket said to provide durability
- Multi-region active-active added without conflict ownership
- Security/observability added as one final sentence
- No failure walkthrough or recovery/reconciliation
- Vendor logos instead of data/authority arrows

## 41. Interview Scoring Rubric

Score each category from 0 to 4.

| Category | 0 | 2 | 4 |
|---|---|---|---|
| Clarification | Assumes everything | Basic scope | Prioritized semantics that drive design |
| Estimation | None | Average QPS | Peak, storage/bandwidth, skew, conclusion |
| Architecture | Random boxes | Plausible HLD | Clear ownership, flows, justified evolution |
| Data/API | Missing | Basic entities/endpoints | Invariants, idempotency, versions, access paths |
| Scale | "Add servers" | Cache/shard | Partition key, hot key, amplification, backpressure |
| Correctness | Vague eventual | Some transactions | Per-operation consistency, unknowns, reconcile |
| Reliability | Replicas only | Basic retry/failover | Deadlines, degradation, state recovery, DR |
| Security | Mentioned | Auth/encryption | Abuse/privacy/capability/audit/retention tied to flow |
| Observability | Logs/metrics | Golden signals | Correctness/business SLO and actionable failure signals |
| Communication | Disorganized | Understandable | Time-managed, explicit assumptions/trade-offs |

Thirty or more out of forty is a strong practice target. A low score identifies the next focused drill.

## 42. Practice Round Types

### Round A: Full 45 Minutes

Do one unseen case end to end.

### Round B: 15-Minute Architecture

Requirements, estimates, HLD, one flow, one bottleneck.

### Round C: Deep Dive

Spend 20 minutes only on one topic:

- Ticket hold/payment race
- Chat ordering/reconnect
- Feed celebrity fanout
- Rate-limit global leases
- Payment unknown outcome/ledger
- OT versus CRDT
- Analytics late correction

### Round D: Failure Drill

Interviewer interrupts every step with "process crashes here; now what?"

### Round E: Comparison

Explain why two similar systems differ, such as notification versus chat or analytics versus ad billing.

## 43. Suggested Four-Week Plan

### Week 1: Foundations

- URL shortener
- Rate limiter
- Notifications
- Chat
- One replay interview

### Week 2: Read and Media

- News feed
- File storage
- Video streaming
- Autocomplete
- One random 45-minute mock

### Week 3: Transactions and Marketplaces

- E-commerce
- Payment
- Ticket booking
- Inventory
- Food delivery
- Ride sharing

### Week 4: Data and Hard Distributed State

- Logging/monitoring
- Web crawler
- Collaborative editing
- Analytics
- Ad tracking
- Three random timed mocks and weakness review

Review old systems from blank paper; do not merely reread.

## 44. Interviewer Follow-Up Categories

After the first HLD, expect:

- "What happens when this database/cache/broker fails?"
- "How do you prevent duplicates?"
- "Why this partition key?"
- "What is the hot key?"
- "How do users read their write?"
- "Can events arrive out of order?"
- "How does multi-region work?"
- "What if a region partitions rather than cleanly fails?"
- "How do you backfill/rebuild?"
- "What is the exact API/state machine?"
- "How do you secure private data?"
- "What do you monitor?"
- "What would you remove at one-tenth scale?"
- "What changes at ten times scale?"

Answer by returning to authority, contract, and failure, not by adding random components.

## 45. Important System Comparisons

### Notification vs Chat

Notification is provider/channel delivery with preferences and callbacks. Chat is durable conversational history with per-conversation ordering and reconnect.

### News Feed vs Chat Group

Feed can rank, omit, reorder, and tolerate eventual candidates. Chat history usually preserves accepted conversation sequence.

### File Storage vs Collaborative Editing

File storage versions whole immutable bytes and exposes conflicts. Collaborative editing merges fine-grained concurrent operations using OT/CRDT.

### Ticket vs Inventory

Ticket seats have identity and short customer holds. Inventory generalizes quantity buckets, locations, physical movements, transfers, and cycle counts.

### Analytics vs Logging

Analytics builds governed business facts and corrected tables. Logging/monitoring optimizes operational search, time-series alerting, and incident diagnosis.

### Analytics vs Ad Tracking

Ad tracking adds signed redirect identity, hostile fraud/replay, attribution, campaign budget hot keys, and invoice-grade billable facts.

## 46. Ten-Minute Last-Review Sheet

Before an interview, remember:

~~~text
1. Clarify actors, top flows, scale, consistency, geography.
2. Estimate peak, bytes, connections, fanout, hot key.
3. Start simple.
4. Name authoritative state and derived copies.
5. Give APIs with idempotency/version/cursor.
6. Trace critical write and read.
7. Partition by ownership; analyze one hot key.
8. Define timeout/retry/duplicate/order/late behavior.
9. Walk cache, process, dependency, leader, region failures.
10. End with security, SLOs, recovery, and one trade-off summary.
~~~

## 47. Further Reading

Primary references used to ground mechanisms in these cases:

- [AWS Well-Architected: Throttle requests](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_mitigate_interaction_failure_throttle_requests.html)
- [AWS API Gateway: WebSocket chat tutorial](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-chat-app.html)
- [AWS: Video on Demand guidance](https://docs.aws.amazon.com/solutions/video-on-demand-on-aws/)
- [Amazon S3: Multipart upload overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Amazon S3: Upload checksum integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-upload.html)
- [Amazon DynamoDB: Partition-key workload distribution](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html)
- [Stripe: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe: Payment Intents](https://docs.stripe.com/payments/payment-intents)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
- [OpenTelemetry: Signals](https://opentelemetry.io/docs/concepts/signals/)
- [OpenTelemetry: Logs](https://opentelemetry.io/docs/concepts/signals/logs/)

Product documentation explains mechanisms. Interview answers must still connect each mechanism to the requirements, correctness contract, failure behavior, scale, and cost.

## 48. Popular Interview Questions

1. **How should you start a system design interview?**  
   Expected answer points: clarify actors/top flows/scope, scale, latency/availability/consistency/geography, prioritize, state assumptions and plan.
2. **Which estimates are worth doing?**  
   Expected answer points: peak read/write/event, storage/retention, bandwidth, concurrent connections, fanout/amplification, active keys and hot-key conclusion.
3. **How do you identify the source of truth?**  
   Expected answer points: owner that validates commands/invariants and restores derived copies; list cache/index/replica/view separately with freshness/rebuild.
4. **How do you choose a database in an interview?**  
   Expected answer points: key/range access, transaction/unique/conditional invariant, data size/QPS, partition/hot key, consistency/operations; start simple.
5. **How do you choose a partition key?**  
   Expected answer points: ownership/transaction/order boundary, high cardinality/distribution, access paths, secondary views, skew/hot key and rebalance.
6. **Does sharding solve a hot key?**  
   Expected answer points: no for one logical key; replicate/cache hot reads, salt associative writes, admission/leases/semantic change for finite invariant.
7. **What does exactly once mean?**  
   Expected answer points: always scope; network/broker retries duplicate, engine may transactionally bind offsets/state/sink; business idempotency/dedupe/reconcile.
8. **How do you handle a lost response after a write?**  
   Expected answer points: stable idempotency key, retry returns committed outcome; external effect may be unknown and needs stable lookup/webhook/reconcile.
9. **When do you use a saga?**  
   Expected answer points: workflow spans service-owned local transactions; durable steps, idempotency, timeout, compensation/forward recovery, intermediate/manual state.
10. **How do you provide read-your-write with replicas/views?**  
    Expected answer points: writer/session pin, commit version/watermark and wait/current replica, authoritative fallback, direct command response/optimistic UI.
11. **How do you protect a database when cache fails?**  
    Expected answer points: local/stale cache, request coalescing, bounded DB pools/admission, breaker/load shed, gradual warmup; no unrestricted fallback.
12. **Queue versus stream?**  
    Expected answer points: competing work consumption/ack versus retained ordered partition log/multiple consumer groups/replay; products overlap, use required behavior.
13. **How do you design multi-region writes?**  
    Expected answer points: start global reads/home writes, choose shard/home authority, leases for bounded autonomy, consensus or real merge model; term/fencing/failure.
14. **How do you handle slow consumers or clients?**  
    Expected answer points: bounded queues/buffers, backpressure, priority/coalesce/drop ephemeral, retry/deadline/DLQ, disconnect/resync durable state.
15. **What should be in a failure walkthrough?**  
    Expected answer points: crash around commit/publish/remote call/ack/checkpoint, duplicate/order/late, dependency/store/cache, hot overload, leader/region partition and recovery.
16. **How do you explain consistency?**  
    Expected answer points: per operation: invariant, stale tolerance, read-your-write/order, failure/partition behavior; avoid one label for whole system.
17. **What is graceful degradation?**  
    Expected answer points: remove optional/derived quality under failure while preserving truth/security; explicit user state and SLO, capacity-tested fallback.
18. **What observability should every design include?**  
    Expected answer points: golden signals, lag/age/freshness, partition/cache/dependency saturation, state/stuck/retry, business correctness invariants, trace correlation/runbooks.
19. **How do you include security without running out of time?**  
    Expected answer points: tie to flow: trusted identity/authz, input/abuse, token scope/replay, encryption/secrets, privacy/retention, webhook/admin audit.
20. **How do you finish the interview?**  
    Expected answer points: summarize requirements and authoritative flow, key scale decision, main trade-off/new failure, safeguards/metrics, what changes at next scale.
