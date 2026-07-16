# System Design Patterns for High-Level Design

System design patterns are reusable ways to organize data, communication, failure handling, and migration. A pattern is not a product and is not automatically a best practice. It is a named trade-off that becomes useful when a specific problem is important enough to justify new complexity.

This module teaches twelve commonly discussed patterns by following one sequence:

~~~text
simple design
    -> concrete problem appears
    -> pattern changes the design
    -> original problem improves
    -> new cost or failure mode appears
    -> control that cost explicitly
~~~

AWS services appear only as implementation examples. The reasoning is cloud-neutral.

## 1. Learning Path

### Stage 1: Separate Models and Stored Representations

1. [CQRS](./01-cqrs.md)
2. [Event Sourcing](./02-event-sourcing.md)
3. [Materialized View](./11-materialized-view.md)
4. [Read/Write Separation](./12-read-write-separation.md)

Learn the difference between separating interfaces, separating models, separating storage, storing events as authoritative state, precomputing query results, and routing reads to replicas.

### Stage 2: Maintain Consistency Across Boundaries

5. [Saga](./03-saga.md)
6. [Outbox](./04-outbox.md)

Learn how a business operation spans independently committed services and how one service reliably publishes an event after a local database change.

### Stage 3: Change and Protect Systems

7. [Strangler Pattern](./05-strangler-pattern.md)
8. [Circuit Breaker](./06-circuit-breaker.md)
9. [Bulkhead](./07-bulkhead.md)

Learn incremental migration, fail-fast dependency protection, and resource isolation. These patterns reduce different kinds of risk and are often combined.

### Stage 4: Coordinate Distributed Work

10. [Leader-Follower](./08-leader-follower.md)
11. [Fanout](./09-fanout.md)
12. [Scatter-Gather](./10-scatter-gather.md)

Learn ordered authority and replication, independent one-to-many delivery, and parallel request aggregation.

## 2. The Pattern Thinking Method

For every pattern, ask seven questions:

| Question | Why it matters |
|---|---|
| What exact problem exists? | Prevents architecture by fashion |
| What is authoritative? | Defines correctness and recovery |
| What is synchronous? | Defines latency and availability coupling |
| What may be stale or partial? | Defines the client-visible consistency contract |
| What can be duplicated, reordered, or lost? | Defines messaging safeguards |
| What new state does the pattern create? | Reveals operational and storage cost |
| How is failure detected and repaired? | Makes the pattern production-ready |

An interview answer is stronger when it says, "I would keep the simple design until this condition appears," rather than listing every known pattern.

## 3. Problem-to-Pattern Map

| Problem | First pattern to consider | Main new cost |
|---|---|---|
| Complex writes and complex reads need different models | CQRS | More models, synchronization, eventual consistency |
| Complete state history, temporal queries, replay | Event sourcing | Event evolution, projection rebuild, storage growth |
| Business transaction crosses service-owned databases | Saga | Compensation and intermediate states |
| Database commit and event publication must agree | Outbox | Relay, duplicate delivery, retention |
| Replace a legacy system incrementally | Strangler | Temporary routing and dual-system complexity |
| Persistently unhealthy dependency consumes caller resources | Circuit breaker | Threshold tuning and fallback semantics |
| One workload exhausts shared resources | Bulkhead | Reserved capacity and lower utilization efficiency |
| One authority must order writes and replicate state | Leader-follower | Failover, lag, stale reads, leader bottleneck |
| One event must trigger many independent actions | Fanout | Delivery amplification and consumer governance |
| One request needs parallel answers and aggregation | Scatter-gather | Deadline, partial-result, correlation complexity |
| Repeated query is expensive | Materialized view | Refresh, staleness, rebuild, extra storage |
| Reads dominate writes and can tolerate replica semantics | Read/write separation | Lag-aware routing and more connection pools |

## 4. Patterns Are Not Products

The same product can implement several patterns, and a pattern can use many products.

| Pattern | Possible implementation examples |
|---|---|
| Outbox | SQL outbox table plus poller, CDC plus event broker |
| Fanout | Kafka topics, RabbitMQ exchanges, SNS topics plus SQS queues |
| Materialized view | SQL table, database materialized view, OpenSearch index, Redis structure |
| Leader-follower | PostgreSQL replication, Kafka partition leader, Redis primary/replica |
| Circuit breaker | Application library, service-mesh policy, API client wrapper |

Do not say "Kafka is event sourcing" or "a read replica is CQRS." Name the architectural behavior and then choose a mechanism.

## 5. Architecture Evolution

### Level 0: One Service and One Database

~~~text
client -> application -> relational database
~~~

This is often the correct starting point. Local ACID transactions make correctness straightforward, joins are available, deployment is simple, and debugging has few boundaries.

**Problem at scale:** read pressure, mixed models, slow dependencies, long workflows, or organizational boundaries may become dominant.

### Level 1: Read Optimization

Add indexes first. If read load still dominates, add cache, read replicas, or a materialized view according to the actual problem.

~~~text
writes -> primary database -> replication -> read replica
                     |
                     `-> projection -> materialized view
~~~

**New problems:** lag, stale reads, invalidation, refresh failures, and extra storage.

### Level 2: Separate Command and Query Models

CQRS lets commands protect business invariants while queries return denormalized screen-oriented data.

**New problems:** synchronization, read-model ownership, versioning, and user-visible eventual consistency.

### Level 3: Independent Services

Each service owns its data. Sagas coordinate business progress; outboxes reliably publish committed local changes.

**New problems:** no global transaction, duplicate messages, compensation, ordering, timeout, and reconciliation.

### Level 4: Distributed Coordination and Isolation

Leader-follower provides ordered ownership. Fanout distributes independent consequences. Scatter-gather parallelizes aggregate reads. Circuit breakers and bulkheads contain dependency failures.

**New problems:** failover safety, amplification, partial responses, reserved capacity, and configuration tuning.

### Level 5: Incremental Modernization

The strangler pattern routes bounded capabilities from a legacy system to replacement services while preserving a rollback path.

**New problems:** temporary ownership ambiguity, data synchronization, and a migration that can stall indefinitely.

## 6. End-to-End Commerce Architecture

~~~mermaid
flowchart LR
    C["Client"] --> G["API gateway / routing facade"]
    G --> O["Order command service"]
    G --> Q["Order query service"]
    O --> DB[("Order database")]
    O --> OB[("Transactional outbox")]
    OB --> R["Outbox relay"]
    R --> B["Event broker"]
    B --> I["Inventory service"]
    B --> P["Payment service"]
    B --> V["View projector"]
    V --> RM[("Order materialized view")]
    Q --> RM
    O --> S["Saga state"]
    S --> I
    S --> P
    P --> CB["Circuit breaker + bulkhead"]
    CB --> PSP["Payment provider"]
~~~

Patterns have distinct responsibilities:

- CQRS separates order commands from order queries.
- Outbox closes the order database/event-broker dual-write gap.
- Saga tracks the multi-service order workflow.
- Fanout lets inventory, payment, analytics, and notifications consume independently.
- Materialized view gives the query API a screen-oriented representation.
- Circuit breaker limits calls while the payment provider is persistently unhealthy.
- Bulkhead stops payment slowness from consuming all order-service concurrency.

No pattern removes the need for idempotency, observability, authorization, capacity planning, and recovery.

## 7. CQRS Decision Ladder

CQRS is a spectrum, not a requirement to create two services and two databases immediately.

| Level | Design | Use when |
|---|---|---|
| 0 | CRUD model | Read and write needs are simple |
| 1 | Separate command/query methods | Logic differs but deployment/storage need not |
| 2 | Separate domain and read DTOs | UI/query shape differs from invariant model |
| 3 | Separate read schema in same database | Expensive joins or denormalized views are useful |
| 4 | Separate read store/projector | Independent scale, technology, or availability is justified |
| 5 | Separate services/teams | Ownership and deployment independence justify operations |

Choose the least separation that solves the measured problem.

## 8. CQRS vs Read/Write Separation

They overlap but are not synonyms.

| Dimension | Read/write separation | CQRS |
|---|---|---|
| Primary purpose | Route read and write workloads differently | Model commands and queries differently |
| Business models | May remain identical | Intentionally separate |
| Storage | Often primary plus replicas | Same store or different stores |
| Consistency | Usually replication lag | Depends on projection mechanism |
| Complexity | Lower | Potentially much higher |

Using a read replica for `SELECT` and a primary for writes is read/write separation. It becomes meaningful CQRS when command and query responsibilities/models are deliberately different.

## 9. Event Sourcing Decision

In event sourcing, an ordered stream of domain events is authoritative:

~~~text
OrderPlaced -> ItemAdded -> PaymentAuthorized -> OrderConfirmed
~~~

Current state is folded from that stream. Consider it when the business needs history as a first-class capability, temporal reconstruction, explainability, or new projections from old facts.

Do not select it merely because the system uses Kafka or publishes events. Before adopting it, answer:

- Can event meaning remain interpretable for years?
- How are optimistic concurrency and stream version checked?
- How are snapshots validated and rebuilt?
- How are projection gaps and poison events repaired?
- How are privacy deletion and retention handled?
- Can engineers debug both write streams and derived views?

## 10. Event Sourcing vs Related Concepts

| Concept | Authoritative record | Purpose |
|---|---|---|
| Audit log | Usually current-state database | Record who did what |
| Outbox | Business tables plus outbox transaction | Reliably publish committed changes |
| Event stream integration | Service database | Communicate facts to consumers |
| Event sourcing | Domain event stream | Reconstruct domain state itself |
| CDC | Database log/change stream | Capture storage-level changes |

An event-sourced service may still use an outbox or broker. An outbox does not make the service event-sourced.

## 11. Materialized View Decision

A materialized view precomputes a query result. Use it when the same expensive transformation is read repeatedly and bounded staleness is acceptable.

~~~text
orders + customers + payments + shipment
                -> projection
                -> OrderDetailsView
~~~

Define these before implementation:

| Contract | Example |
|---|---|
| Source of truth | Order, payment, and shipping services |
| View key | `order_id` |
| Freshness target | 99% of updates visible within 2 seconds |
| Update input | Ordered versioned domain events |
| Duplicate behavior | Idempotent upsert by source version |
| Gap behavior | Stop key, fetch missing version, alert |
| Rebuild | Snapshot watermark plus buffered changes |
| Repair | Reconciliation against authoritative records |

Indexes make access to existing rows faster. A materialized view changes what is stored so the query no longer performs all original work.

## 12. Reliable Event Publication Stack

The dangerous implementation is:

~~~text
1. commit database transaction
2. publish event
~~~

The process can crash between steps. Reversing the order creates the opposite inconsistency.

The outbox pattern commits business state and an outbox record in one local transaction:

~~~mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant R as Relay
    participant B as Broker
    participant C as Consumer
    A->>D: Begin transaction
    A->>D: Update business state
    A->>D: Insert outbox event
    A->>D: Commit
    R->>D: Read unpublished rows
    R->>B: Publish event ID E1
    B->>C: Deliver E1
    C->>C: Idempotent processing
    R->>D: Mark/advance publication
~~~

The relay can crash after publishing but before marking success. Therefore the practical guarantee is usually **at-least-once publication**, and consumers still require idempotency or deduplication.

## 13. Outbox Production Contract

An outbox design defines:

- Stable event ID and aggregate ID
- Event type and schema version
- Occurred time and trace/correlation context
- Payload or reference strategy
- Ordering scope, usually per aggregate or partition key
- Relay claim/lease behavior
- Retry and backoff
- Poison-record quarantine
- Retention and archival
- Publication-lag alert
- Reconciliation between state and emitted events

Do not let an outbox become an unbounded table scanned from the beginning. Index pending records, process in bounded batches, and archive or delete safely.

## 14. Saga Workflow Model

A saga coordinates local commits; it does not create a global rollback.

~~~mermaid
stateDiagram-v2
    [*] --> OrderCreated
    OrderCreated --> InventoryReserved
    InventoryReserved --> PaymentAuthorized
    PaymentAuthorized --> Confirmed
    PaymentAuthorized --> InventoryReleased: confirmation fails
    InventoryReserved --> InventoryReleased: payment fails
    InventoryReleased --> Failed
~~~

Each step needs:

- Durable workflow state
- Idempotent command handling
- Explicit timeout and retry policy
- Correlation ID and step version
- Compensation where semantically possible
- Forward recovery where compensation is impossible
- Terminal failure/manual-resolution state
- Reconciliation of unknown outcomes

Refunding a payment is a new business transaction, not a database rollback. It can fail and it may have fees or user-visible consequences.

## 15. Choreography vs Orchestration

| Dimension | Choreography | Orchestration |
|---|---|---|
| Control | Services react to events | Coordinator directs steps |
| Coupling | Event contracts | Workflow commands and replies |
| Visibility | Distributed across handlers | Central workflow state |
| Change difficulty | Emergent dependencies can be hard to see | Orchestrator can become complex |
| Best fit | Short, loosely coupled reactions | Long/conditional/timeout-heavy workflow |

A small workflow may start with choreography. As branching, deadlines, compensation, and operational intervention grow, explicit orchestration usually becomes easier to reason about.

## 16. Strangler Migration Flow

The strangler pattern replaces a legacy system capability by capability behind a routing boundary.

~~~mermaid
flowchart LR
    C["Clients"] --> F["Facade / router"]
    F -->|legacy capability| L["Legacy system"]
    F -->|migrated capability| N["New service"]
    L --> LD[("Legacy data")]
    N --> ND[("New data")]
    LD -. "migration / CDC where needed" .-> ND
~~~

Safe sequence:

1. Inventory capabilities, callers, data, jobs, and side effects.
2. Create a routing boundary and observability.
3. Pick a bounded capability with clear acceptance criteria.
4. Define one write owner and data migration strategy.
5. Run shadow reads or compare outputs without duplicate side effects.
6. Shift a small cohort and observe technical and business results.
7. Increase traffic with a rollback route.
8. Remove old writes, data paths, jobs, and code after verification.

The goal is not permanent coexistence. Every migration slice needs an exit condition and decommission owner.

## 17. Circuit Breaker State and Placement

A circuit breaker protects callers from a persistently failing or slow dependency.

~~~text
closed:    calls pass and outcomes are measured
open:      calls fail fast
half-open: a small number of probes test recovery
~~~

Place it around one meaningful dependency/operation class. A single global breaker can let one failing endpoint block healthy endpoints. Per-instance breakers react locally; shared breaker state coordinates globally but adds a new distributed dependency.

Count only failures that indicate dependency health. A valid `404` or business rejection usually should not open the breaker. Timeouts, transport failures, `5xx`, and severe latency commonly count.

## 18. Circuit Breaker Is Not Retry or Timeout

| Mechanism | Main question |
|---|---|
| Timeout/deadline | How long may this call/request live? |
| Retry | Is a new attempt likely to succeed safely? |
| Circuit breaker | Should calls be attempted while dependency is unhealthy? |
| Rate limiter | Is this caller/workload allowed more requests? |
| Load shedding | Which work should be rejected under overload? |
| Bulkhead | How much caller capacity may this workload consume? |

Typical request path:

~~~text
request deadline
  -> acquire bulkhead capacity
  -> check circuit breaker
  -> attempt with per-call timeout
  -> bounded retry if safe and budget remains
  -> fallback or explicit failure
~~~

Library composition order varies. The invariant is that retry count, breaker measurements, capacity, and total deadline have deliberate semantics.

## 19. Bulkhead Design

A bulkhead partitions a limited resource so one workload cannot exhaust all capacity.

Possible partitions:

- Separate connection pools per dependency
- Separate worker pools per queue or priority
- Per-tenant concurrency limits
- Bounded queues for interactive and batch traffic
- Separate deployment pools for critical and best-effort work

~~~text
checkout requests -> checkout pool (reserved)
report requests   -> report pool (bounded)
notification jobs -> worker pool (independent)
~~~

Isolation trades utilization efficiency for fault containment. If pools are too rigid, one can be idle while another rejects requests. Borrowing capacity may improve use, but reserve enough for critical traffic and revoke borrowed capacity predictably.

## 20. Resilience Failure Sequence

Suppose a payment provider becomes slow:

1. Per-attempt timeout prevents indefinite waits.
2. The payment bulkhead caps occupied concurrency and queue size.
3. Retry occurs only for safe transient failures with budget and jitter.
4. Circuit breaker opens after sufficient failure evidence.
5. New calls fail fast or enter a meaningful pending-payment flow.
6. Half-open probes test recovery without a traffic surge.
7. Reconciliation resolves unknown payment outcomes.

Circuit breaker without bulkhead can react too late after all threads are occupied. Bulkhead without timeout can keep its reserved pool stuck indefinitely. The patterns complement each other.

## 21. Leader-Follower Model

Leader-follower assigns one node authority for writes/order while followers replicate its log or state.

~~~mermaid
flowchart LR
    W["Writes"] --> L["Leader"]
    L --> LOG[("Ordered log")]
    LOG --> F1["Follower 1"]
    LOG --> F2["Follower 2"]
    R["Eligible reads"] --> F1
    R --> F2
~~~

It can provide:

- A single order for writes within its scope
- Replication and failover
- Read scaling from followers
- Simpler conflict handling than multi-leader writes

It creates:

- Leader write bottleneck
- Replication lag
- Stale follower reads
- Failover interruption
- Split-brain risk without consensus, terms/epochs, quorum, and fencing

Election selects a leader. Fencing ensures an old leader cannot continue mutating protected resources after losing authority.

## 22. Read Consistency with Followers

Choose read routing by semantics:

| Read | Typical route |
|---|---|
| Payment/inventory decision | Leader or consistency-capable path |
| Immediately read what user wrote | Leader, session pinning, or token-based wait |
| Product catalog/listing | Follower if lag is acceptable |
| Analytics/report | Follower or separate analytical store |

Read-your-writes techniques include:

- Route that user's reads to leader for a bounded period.
- Carry a commit log position/version and wait until follower reaches it.
- Return the accepted write representation directly when suitable.
- Update client optimistically while background views converge.

Do not route every `GET` to a follower blindly. HTTP method does not determine consistency need.

## 23. Fanout Pattern

Fanout sends one message or item to multiple independent destinations.

~~~mermaid
flowchart LR
    P["OrderConfirmed"] --> T["Topic / stream"]
    T --> E["Email consumer"]
    T --> A["Analytics consumer"]
    T --> S["Shipping consumer"]
    T --> F["Fraud consumer"]
~~~

The producer should not wait for one combined response from all consumers. Each consumer has independent retries, lag, scaling, and failure handling.

Delivery amplification matters:

~~~text
downstream deliveries per second
    = source events per second x average subscribed deliveries
~~~

Ten thousand events per second with eight consumer groups can produce roughly eighty thousand group deliveries per second before retries.

## 24. Fanout-on-Write vs Fanout-on-Read

For a social feed:

| Strategy | Work time | Strength | Weakness |
|---|---|---|---|
| Fanout-on-write | Post creation | Fast feed reads | Huge write amplification for celebrities |
| Fanout-on-read | Feed request | Low post-time amplification | Expensive merge and higher read latency |
| Hybrid | Both | Controls extremes | More logic and consistency states |

A common hybrid precomputes inboxes for ordinary accounts and merges high-follower accounts at read time. State the threshold as an operational policy based on follower count, post rate, and latency budget.

## 25. Scatter-Gather Pattern

Scatter-gather sends parallel requests and then combines responses.

~~~mermaid
flowchart LR
    C["Request"] --> S["Scatter coordinator"]
    S --> A["Search shard A"]
    S --> B["Search shard B"]
    S --> D["Search shard C"]
    A --> G["Gather / merge top K"]
    B --> G
    D --> G
    G --> C
~~~

Unlike fanout, scatter-gather has an aggregation contract. Define:

- Recipient set and discovery snapshot
- Correlation/request ID
- Overall deadline and smaller per-branch budget
- Completion rule: all, quorum, first valid, best score, or deadline
- Duplicate-response handling
- Late-response cancellation/discard behavior
- Partial-result API semantics
- Deterministic merge, tie-breaking, and pagination

Parallelism changes latency from approximately the sum of branches toward the slowest required branch plus coordination overhead. Tail latency can worsen because the chance that at least one branch is slow rises with fanout width.

## 26. Fanout vs Scatter-Gather

| Question | Fanout | Scatter-gather |
|---|---|---|
| Goal | Trigger independent work | Build one logical answer |
| Does sender await combined responses? | No | Yes, synchronously or durably |
| Aggregator required? | No | Yes |
| Typical example | Event to email, analytics, shipment | Search across shards, provider quotes |
| Main concern | Delivery amplification and consumer lag | Deadline, tail latency, partial results |

If a broker publishes an event to three queues, that is fanout. If a request asks three providers for quotes and selects the best result, that is scatter-gather.

## 27. Read/Write Separation

Read/write separation routes mutations to an authoritative write path and eligible queries to read-optimized capacity.

~~~mermaid
flowchart LR
    A["Application"] -->|writes and strict reads| P[("Primary")]
    P -->|replication| R1[("Read replica 1")]
    P -->|replication| R2[("Read replica 2")]
    A -->|stale-tolerant reads| R1
    A -->|stale-tolerant reads| R2
~~~

It improves read capacity and isolates reporting, but it does not increase primary write capacity. Every additional replica adds replication work, cost, lag monitoring, connection pools, and failover behavior.

Start with separate read/write connection pools even if both point to one database. This makes later routing explicit without forcing distributed storage early.

## 28. Data Pattern Comparison

| Pattern | Changes authoritative write model? | Creates derived data? | Main goal |
|---|---:|---:|---|
| Read replica | No | Physical/logical replica | Read scale and availability |
| Cache | No | Temporary entries | Avoid repeated latency/work |
| Materialized view | No | Yes, query-specific | Precompute expensive query |
| CQRS | Maybe | Often | Separate command/query models |
| Event sourcing | Yes | Usually | Events are authoritative state |
| Outbox | No | Publication records | Reliable state/event handoff |

These can be combined, but each additional copy requires a freshness, ownership, and repair contract.

## 29. Pattern Combination Recipes

### Transactional Service Publishing Events

~~~text
local ACID transaction + outbox -> broker -> idempotent consumers
~~~

Use when business state is authoritative in a database and committed changes must be published reliably.

### Multi-Service Order Workflow

~~~text
saga state + local transactions + outbox + idempotent commands + reconciliation
~~~

Use when no one database owns the complete transaction.

### Read-Heavy Domain

~~~text
CQRS command model -> events/CDC -> materialized query views -> cache/CDN as needed
~~~

Use only when distinct read models and scale justify projection operations.

### Fragile Remote Dependency

~~~text
deadline + dependency bulkhead + safe bounded retry + circuit breaker + fallback
~~~

Fallback must be semantically honest. Returning stale product recommendations may be acceptable; inventing a successful payment is not.

### Legacy Modernization

~~~text
strangler facade + capability routing + one write owner + migration/reconciliation
~~~

Use progressive traffic movement and explicit decommission criteria.

### Distributed Search

~~~text
partition leader/followers + scatter-gather query + deterministic top-K merge
~~~

Set a global deadline and define whether incomplete shards produce partial results or failure.

## 30. Dangerous Combinations and Misuses

| Misuse | Why it fails | Better reasoning |
|---|---|---|
| Event sourcing for ordinary CRUD history | Large complexity for weak benefit | Current state plus audit log may be enough |
| CQRS means two databases immediately | Premature synchronization burden | Begin with separate interfaces/models |
| Saga without durable state | Crash loses workflow progress | Persist state and step outcomes |
| Outbox claimed as exactly-once | Relay can republish after crash | At-least-once plus idempotency |
| Retry around non-idempotent payment | Duplicate external effect | Idempotency key and outcome lookup |
| Circuit breaker for every business error | Healthy dependency appears down | Classify only health-relevant failures |
| One bulkhead for all traffic | No isolation exists | Partition by dependency/priority/tenant risk |
| Read all queries from replicas | Stale authorization/inventory decisions | Classify consistency per use case |
| Scatter to every node | Cost and tail latency explode | Partition, prune, cap concurrency, deadline |
| Fanout with one shared competing queue | Only one consumer purpose receives each item | Separate subscription/consumer group per purpose |
| Strangler with dual writes everywhere | Divergence and unclear ownership | One write owner plus controlled replication |
| Materialized view without rebuild | Corruption becomes permanent | Replay/rebuild and reconcile |

## 31. Correctness Contracts

Patterns do not define correctness automatically. State it explicitly.

### Commands

- Who is authorized?
- Which invariants are checked atomically?
- What identifies a duplicate command?
- What version is expected for concurrent update?
- Is response accepted, completed, or pending?

### Events and Messages

- Stable event ID and schema version
- Ordering scope
- Delivery guarantee
- Idempotent consumer behavior
- Retention and replay window
- Poison-message policy

### Reads

- Source of truth
- Maximum staleness
- Read-your-writes behavior
- Partial-result representation
- Fallback behavior
- Version/watermark exposed where useful

### Workflows

- Durable states and terminal states
- Timeout owner
- Retryable versus permanent errors
- Compensation or forward-recovery action
- Manual intervention and reconciliation

## 32. Idempotency, Deduplication, and Ordering

These terms solve different problems:

- **Idempotency:** applying the same operation multiple times has the intended single logical effect.
- **Deduplication:** detects a previously seen identifier and suppresses repeated handling.
- **Ordering:** preserves an agreed sequence within a defined scope.

A deduplication record usually belongs in the same local transaction as the consumer's business effect:

~~~sql
BEGIN;
WITH accepted AS (
  INSERT INTO processed_messages (consumer_name, message_id)
  VALUES ('inventory-reserver', :message_id)
  ON CONFLICT DO NOTHING
  RETURNING 1
)
UPDATE inventory
SET reserved = reserved + :quantity
WHERE product_id = :product_id
  AND available - reserved >= :quantity
  AND EXISTS (SELECT 1 FROM accepted);
COMMIT;
~~~

Retention matters: after a marker expires, an old replay may be processed again. Semantic idempotency at the business key is often stronger than a short-lived transport deduplication window.

## 33. Deadlines and Latency Budgets

A request deadline is end-to-end. Each internal branch must receive a smaller budget that leaves time for aggregation and response transmission.

Example for a 500 ms API objective:

~~~text
gateway and network       50 ms
authorization             40 ms
scatter branches         300 ms
aggregation               50 ms
response reserve          60 ms
total                    500 ms
~~~

Three retries of a 300 ms timeout do not fit this budget. Propagate remaining deadlines, stop work that can no longer affect the result, and avoid retries after the caller has gone away.

## 34. Capacity and Amplification

Pattern choices multiply work.

| Pattern | Amplification to estimate |
|---|---|
| Fanout | Events x subscriber groups x retry factor |
| Scatter-gather | Requests x branches x attempts |
| CQRS/materialized views | Writes x projections/index updates |
| Replication | Write bytes x replica count |
| Saga | Business operations x steps/compensations/retries |
| Event sourcing | Events x projections/replays |

Also estimate hot-key concentration, payload size, batching, retention, and downstream rate limits. Average QPS alone hides burst and tail behavior.

## 35. Observability by Pattern

| Pattern | Essential signals |
|---|---|
| CQRS/materialized view | Projection lag, last applied version, gap count, rebuild progress |
| Event sourcing | Append conflicts, event age, stream size, replay failures |
| Saga | Count/age by state, timeout, retry, compensation, manual cases |
| Outbox | Oldest pending age, unpublished count, relay rate, retry/poison count |
| Strangler | Route share, parity mismatch, legacy/new error and business metrics |
| Circuit breaker | State, open reason, failure window, rejected calls, probe outcome |
| Bulkhead | Active capacity, queue depth/wait, rejection, utilization per pool |
| Leader-follower | Leader term, replica lag, quorum health, failover duration |
| Fanout | Publish rate, delivery rate, lag and DLQ per consumer group |
| Scatter-gather | Branch latency/error, fanout width, deadline, partial response rate |
| Read/write separation | Replica lag, routing class, stale-read incidents, pool saturation |

Metrics should carry bounded dimensions such as service, dependency, operation, region, and result class. Do not use unbounded user or message IDs as metric labels; place those in logs/traces.

## 36. Security and Privacy

- Authorize commands at the authoritative service, not only at a gateway.
- Treat event streams, outboxes, projections, caches, and replicas as additional data copies.
- Minimize sensitive fields in events because immutable history complicates deletion.
- Encrypt transport and storage according to data classification.
- Use service identity and least-privilege topic/table permissions.
- Prevent one tenant from reading another tenant's projection or replay.
- Redact secrets and personal data from logs, traces, and DLQs.
- Audit manual saga repair, replay, leader override, and migration routing changes.
- Define deletion propagation and prove it across derived views.

Encryption does not replace authorization, retention, or deletion.

## 37. Testing Matrix

### Functional and Invariant Tests

- Command accepts valid intent and rejects invariant violations.
- Projection maps every supported event version correctly.
- Compensation has valid business semantics.
- Aggregation is deterministic.

### Duplicate, Order, and Replay Tests

- Deliver same command/event more than once.
- Reorder events outside guaranteed scope.
- Replay from beginning and compare resulting state.
- Restart relay/projector between effect and checkpoint.

### Dependency and Network Tests

- Timeout, refusal, slow response, malformed response, partial result.
- Circuit opens and half-open probes are bounded.
- Bulkhead rejects only the intended workload.
- Retry remains within deadline and rate budget.

### Leadership and Replica Tests

- Kill leader during a write.
- Partition old leader from quorum and verify fencing.
- Introduce replica lag and verify strict reads avoid followers.
- Test planned and unplanned failover.

### Migration Tests

- Compare legacy/new outputs on representative traffic.
- Verify one write owner during every phase.
- Roll route forward and backward.
- Reconcile data and remove old jobs safely.

### Capacity Tests

- Hot key, fanout burst, slow consumer, large scatter width.
- Outbox backlog recovery without overwhelming broker.
- Projection rebuild while live updates continue.
- Saga retry storm after dependency recovery.

## 38. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Command succeeds, API response is lost | Idempotency key returns same logical outcome |
| Service crashes after DB commit | Outbox row remains for relay |
| Relay publishes and crashes before marking | Duplicate delivery is handled idempotently |
| Saga step times out | Outcome becomes unknown; query/reconcile before unsafe retry |
| Projection misses event | Gap detected; pause affected key and repair/replay |
| Follower lags | Strict or read-your-writes traffic uses consistency-capable route |
| Dependency slows | Timeout and bulkhead contain resources; breaker may open |
| Scatter branch misses deadline | Completion policy returns partial result or explicit failure |
| Fanout consumer fails | Other consumers continue; failed group retries/DLQs independently |
| Leader loses quorum | It stops writes; new leader uses higher term and fencing |
| New strangled service regresses | Router shifts bounded traffic back if data contract permits |

## 39. End-to-End Order Walkthrough

1. Client sends `PlaceOrder` with an idempotency key.
2. Command service validates input, authorization, and local invariants.
3. One transaction writes order state, idempotency outcome, and outbox event.
4. Relay publishes `OrderPlaced`; duplicate publication is acceptable.
5. Saga starts and persists current step/deadline.
6. Inventory handles reserve command idempotently and returns a durable outcome.
7. Payment calls the provider through a bounded pool, timeout, safe retry policy, and breaker.
8. Saga confirms order or executes explicit release/refund/recovery actions.
9. Events fan out to shipment, notification, analytics, and query projection consumers.
10. Projector updates `OrderDetailsView` only when source version advances.
11. Query service returns the view with a status that may briefly be `PROCESSING`.
12. Reconciliation detects stuck workflows, missing publications, and projection divergence.

This is not one distributed ACID transaction. Correctness comes from local atomicity, durable workflow state, idempotency, explicit intermediate states, and repair.

## 40. System Design Interview Method

### Step 1: Clarify Requirements

- Operations, scale, read/write ratio, hot keys
- Latency and availability targets
- Consistency and read-your-writes requirements
- Failure, regional, compliance, and retention requirements

### Step 2: Start Simple

Draw client, stateless service, database, and basic load balancing. State why this is sufficient initially.

### Step 3: Identify the First Bottleneck or Correctness Gap

Use evidence from the requirements: read pressure, expensive joins, cross-service transaction, unreliable dual write, dependency failure, migration, or distributed query.

### Step 4: Introduce One Pattern

Name its responsibility, authoritative state, synchronous path, and data flow. Do not introduce several patterns without assigning distinct jobs.

### Step 5: State the New Trade-Off

Discuss staleness, duplication, ordering, compensation, lag, tail latency, cost, or operational state.

### Step 6: Add Safeguards

Define idempotency, deadline, retry, DLQ/manual repair, fencing, fallback, rebuild, reconciliation, and backpressure where applicable.

### Step 7: Walk Failures

Crash before/after commit, duplicate event, delayed event, dependency timeout, process restart, network partition, failover, and overload.

### Step 8: Make the Decision Conditional

Explain the trigger for adopting more complexity and the conditions under which the simple design remains preferable.

## 41. Trade-Off Answer Template

~~~text
The current design fails when <specific condition> because <mechanism>.
I would introduce <pattern> to provide <specific property>.
The authoritative state remains <location>, while <derived/coordinating state>
is maintained by <mechanism>.

This improves <latency/scale/consistency/fault containment/migration risk>,
but creates <staleness/duplication/operational state/cost>.
I control that with <idempotency/deadline/reconciliation/fencing/rebuild>,
and measure <signals> against <target>.

I would not add it before <measurable trigger> because <simpler alternative>
meets the current requirements.
~~~

## 42. Design Review Checklist

### Selection

- Problem and measurable trigger are explicit.
- Simpler alternative was considered.
- Pattern is described independently of a vendor product.
- Each combined pattern has one clear responsibility.

### State and Consistency

- Authoritative state and all derived copies are named.
- Transaction boundary and write owner are clear.
- Staleness/read-your-writes/partial-result contract is defined.
- Ordering scope and concurrency control are explicit.

### Failure and Recovery

- Timeouts and end-to-end deadlines are bounded.
- Retries are safe, budgeted, and jittered.
- Duplicate, delayed, missing, and poison messages are handled.
- Failover uses quorum/term/fencing where leadership matters.
- Rebuild, replay, reconciliation, and manual repair exist.

### Capacity and Operations

- Amplification and hot-key behavior are estimated.
- Queues, pools, and concurrency are bounded.
- Backpressure and load shedding are defined.
- Lag, backlog, state transitions, and business outcomes are observable.
- Retention, privacy, access, and deletion include every data copy.

### Evolution

- Schema/event/API compatibility is versioned.
- Rollout and rollback preserve data correctness.
- Ownership and decommission criteria are assigned.
- Cost and team operational ability justify the design.

## 43. Further Reading

Primary and authoritative references:

- [Azure Architecture Center: CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Azure Architecture Center: Event Sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Azure Architecture Center: Strangler Fig pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig)
- [Azure Architecture Center: Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Azure Architecture Center: Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [AWS Prescriptive Guidance: Saga pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/saga-pattern.html)
- [AWS Prescriptive Guidance: Circuit breaker pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/circuit-breaker.html)
- [AWS Prescriptive Guidance: Scatter-gather pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/scatter-gather.html)
- [AWS documentation: Fanout to Amazon SQS queues](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [PostgreSQL documentation: Warm standby and streaming replication](https://www.postgresql.org/docs/16/warm-standby.html)
- [Enterprise Integration Patterns: Scatter-Gather](https://www.enterpriseintegrationpatterns.com/patterns/messaging/BroadcastAggregate.html)

Product documentation explains mechanisms. In an interview, connect the mechanism to requirements, correctness, failure behavior, operations, and cost.

## 44. Popular Interview Questions

1. **What is CQRS, and does it require separate databases?**  
   Expected answer points: separates command and query responsibilities/models; can begin in one service/database; separate stores only for justified scale, model, or technology needs.
2. **Does CQRS require event sourcing?**  
   Expected answer points: no; CQRS concerns command/query separation, event sourcing concerns authoritative state as events; either can exist independently.
3. **Event sourcing versus audit log?**  
   Expected answer points: events reconstruct authoritative state versus current state remains authoritative and audit records explain actions; event evolution, replay, privacy implications.
4. **How does the outbox pattern solve the dual-write problem?**  
   Expected answer points: business change and outbox row commit atomically; relay publishes later; crash-safe handoff, usually at-least-once, requiring idempotent consumers.
5. **How do you maintain consistency across microservices?**  
   Expected answer points: local transactions, saga, durable state, idempotent steps, timeouts, compensation/forward recovery, outbox, reconciliation; not global rollback.
6. **Choreography versus orchestration for a saga?**  
   Expected answer points: decentralized event reactions versus explicit coordinator/state; coupling/visibility/change trade-offs; orchestration for complex branching/timeouts.
7. **Circuit breaker versus retry versus timeout?**  
   Expected answer points: duration bound, additional transient attempt, and dependency-health fail-fast state respectively; safe composition under total deadline.
8. **Circuit breaker versus bulkhead?**  
   Expected answer points: breaker stops calls to unhealthy dependency; bulkhead limits resource share even before/without health conclusion; combine for cascading-failure control.
9. **How do you prevent split brain in leader-follower systems?**  
   Expected answer points: majority quorum/consensus, monotonically increasing term/epoch, fencing tokens, lease/clock caution, old leader stops without quorum.
10. **How do you provide read-your-writes with replicas?**  
    Expected answer points: leader/session pinning, commit-position token and follower wait, direct response/optimistic UI; bounded lag and fallback.
11. **Fanout versus scatter-gather?**  
    Expected answer points: independent one-to-many work without combined response versus parallel branches whose results are correlated/aggregated; amplification versus tail/deadline concerns.
12. **Fanout-on-write versus fanout-on-read for social feeds?**  
    Expected answer points: precompute write amplification/fast reads versus merge at read/slow reads; hybrid for high-follower accounts and threshold reasoning.
13. **Materialized view versus cache?**  
    Expected answer points: durable managed query representation with refresh/rebuild versus temporary access optimization with eviction; both derived and potentially stale.
14. **Read/write separation versus CQRS?**  
    Expected answer points: workload routing often same model/primary-replicas versus deliberate model/responsibility separation; read replicas alone are not full CQRS.
15. **How would you use the strangler pattern to migrate a monolith?**  
    Expected answer points: facade/routing boundary, capability slices, one write owner, shadow comparison, progressive traffic, reconciliation, rollback and decommission criteria.
16. **What makes an idempotent event consumer?**  
    Expected answer points: stable event/business key, marker or conditional transition in same local transaction, duplicate-safe external calls, retention/replay semantics.
17. **How do you rebuild a materialized view without losing live updates?**  
    Expected answer points: source snapshot at watermark, buffer/retain later changes, build versioned view, catch up, verify, atomic alias/switch, rollback and reconcile.
18. **How do patterns affect capacity planning?**  
    Expected answer points: fanout/scatter/retry/replica/projection amplification, hot keys, tail latency, queue and pool bounds, downstream quotas and recovery bursts.
