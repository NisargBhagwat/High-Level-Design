# Microservices for High-Level System Design

Microservices are independently owned, deployable services aligned to business capabilities. They are useful when organizational scale, change isolation, selective scaling, or reliability boundaries justify the cost of distributed communication, duplicated data, eventual consistency, and stronger operations.

The goal is not to maximize the number of services. The goal is to choose the simplest architecture that lets teams change and operate the system safely.

This module starts with the monolith and modular-monolith alternatives, derives service boundaries, and then covers data ownership, communication, discovery, gateway design, events, tracing, and independent deployment.

AWS services appear only as examples. The design principles are cloud-neutral.

## 1. Learning Path

### Stage 1: Choose the Architecture

1. [Monolith vs Microservices](./01-monolith-vs-microservices.md)
2. [Modular Monolith](./02-modular-monolith.md)
3. [Service Boundaries](./03-service-boundaries.md)

Learn why a monolith is often the correct starting point, how a modular monolith preserves strong boundaries without network cost, and how business capability, consistency, change, scale, reliability, and team ownership reveal a service boundary.

### Stage 2: Establish Ownership

4. [Database per Service](./04-database-per-service.md)

Learn logical versus physical data ownership, cross-service joins, local projections, sagas, outbox/inbox, analytics, backup, privacy, and migration from a shared database.

### Stage 3: Design Communication

5. [Inter-Service Communication](./05-inter-service-communication.md)
6. [Synchronous vs Asynchronous Communication](./06-synchronous-vs-asynchronous.md)
7. [Service Discovery](./07-service-discovery.md)
8. [API Gateway](./08-api-gateway.md)
9. [Event-Driven Communication](./09-event-driven-communication.md)

Learn queries, commands, and events; HTTP/gRPC versus queues/pub-sub/streams; temporal coupling; timeouts and retry safety; runtime endpoint discovery; stable external entry; outbox, idempotency, ordering, schema evolution, saga, replay, and backpressure.

### Stage 4: Operate and Release

10. [Distributed Tracing](./10-distributed-tracing.md)
11. [Deployment Independence](./11-deployment-independence.md)

Learn propagation and async trace modeling, logs/metrics/traces, sampling and telemetry isolation, compatible version skew, database migration, progressive delivery, rollback, platform standards, and distributed-monolith warning signs.

## 2. The Central Mental Model

For every proposed service, ask:

| Question | What it reveals |
|---|---|
| What business capability does it own? | Boundary and vocabulary |
| Which invariants must commit atomically? | Aggregate and transaction boundary |
| Which data can only it write? | Ownership and source of truth |
| Who owns and operates it? | Team boundary and accountability |
| Why must it deploy separately? | Change/coordination benefit |
| Why must it scale separately? | Workload/resource benefit |
| Why must it fail separately? | Reliability/blast-radius benefit |
| How do callers interact? | Query, command, event contracts |
| What consistency do consumers need? | Sync lookup, projection, saga |
| How will it be observed/recovered? | SLO, telemetry, backup, runbook |

If these answers are weak, the proposed service may be a module, library, or table rather than an autonomous service.

## 3. Architecture Evolution

### Level 0: Single-process monolith

~~~text
clients -> monolith -> database
~~~

**Strengths:** simple calls, local ACID transactions, one deployment, straightforward debugging.  
**Problem at growth:** tangled modules, broad test/release impact, unclear ownership, selective scaling difficulty.

### Level 1: Modular monolith

~~~text
clients -> one application
             |-- Orders module
             |-- Inventory module
             `-- Payments module
          -> database with module-owned schemas/tables
~~~

**Solves:** code and data ownership without network/distributed transaction cost.  
**New problem:** one runtime and deployment remain; one module can consume shared resources; team/release scale may still become limiting.

### Level 2: Extract one justified service

~~~text
clients -> gateway -> monolith
                   -> extracted service -> private data
~~~

**Solves:** independent ownership/deployment/scale for one capability.  
**New problem:** network failure, contract evolution, data migration, cross-boundary consistency, observability.

### Level 3: Mixed synchronous and event-driven services

~~~text
gateway -> domain services -> private databases
                    |
                    `-> event broker -> projections/workers
~~~

**Solves:** optional reactions, buffering, local read models, availability decoupling.  
**New problem:** duplicates, ordering, lag, eventual consistency, workflow/replay complexity.

### Level 4: Governed microservice platform

Add:

- Service ownership/catalog
- Standard secure runtime and pipelines
- Contract/schema compatibility automation
- Workload identity and secret management
- Logs, metrics, traces, SLOs, runbooks
- Progressive delivery and policy
- Cost/capacity governance

**Solves:** repeated operational work across many services.  
**New problem:** platform complexity and risk of central bottlenecks or excessive standardization.

Move to the next level only when the previous level's limitation is real and valuable enough to pay the added cost.

## 4. When Microservices Are Justified

Strong signals:

- Several autonomous teams need clear business ownership.
- Capabilities change at materially different rates.
- One capability needs independent scale or resource type.
- Reliability or security requires a stronger isolation boundary.
- The domain and team ownership are understood.
- Delivery and operations are mature enough for many services.
- A measured monolith bottleneck cannot be solved more simply.

Weak reasons:

- Microservices are fashionable.
- The codebase is large.
- A table or class looks like a noun.
- Kubernetes is available.
- Every endpoint should be separately scalable.
- The organization hopes architecture will fix unclear ownership.

## 5. Microservice Readiness Check

Before broad decomposition, verify:

- Automated build, test, and deployment are reliable.
- APIs/events have owners and compatibility rules.
- Logs, metrics, traces, and alert ownership exist.
- Teams can operate what they build.
- Timeout, retry, idempotency, and load protection are standardized.
- Service identity, secrets, and authorization are solved.
- Database ownership and migrations are enforceable.
- Queue retry/DLQ/replay procedures are operational.
- SLOs and incident response exist.
- The organization accepts duplicated data and eventual consistency where needed.

Without these foundations, a modular monolith usually provides better learning and lower risk.

## 6. Service Boundary Discovery

Start from business behavior, not technical layers.

### Step 1: Map capabilities

Example:

~~~text
Catalog: describe products
Pricing: decide sell price
Inventory: own available/reserved units
Ordering: own order lifecycle
Payments: own authorization/capture/refund
Fulfillment: own shipment lifecycle
Identity: own customer credentials/profile identity
~~~

### Step 2: Identify language and invariants

- What terms have one meaning inside the capability?
- Which rules must commit atomically?
- Which data changes together?

### Step 3: Measure coupling

- Change-together history
- Call frequency and payload volume
- Cross-boundary transaction need
- Shared data writes
- Latency/availability dependency
- Team coordination

### Step 4: Test independence

Can one team own, deploy, scale, secure, monitor, and recover it?

### Step 5: Split or merge when evidence changes

A boundary is a hypothesis. Split an overloaded capability or merge two services that are permanently chatty, transaction-coupled, and co-deployed.

## 7. Boundary Scoring Worksheet

Score each proposed boundary from 1 (weak) to 5 (strong):

| Dimension | Evidence |
|---|---|
| Business cohesion | Clear capability and vocabulary |
| Atomic independence | Few invariants cross the boundary |
| Data ownership | One source of truth and writer |
| Change independence | Different release/change history |
| Scale independence | Different traffic/resource profile |
| Reliability isolation | Failure can be contained meaningfully |
| Security isolation | Distinct trust/compliance need |
| Team ownership | One team can operate end to end |

Then record costs:

- Calls per user operation
- Cross-service joins
- Event/projection count
- Saga/compensation need
- New operational components
- Migration complexity

Do not turn the score into an automatic formula. It makes assumptions visible for review.

## 8. Data Ownership Rules

Core rule:

~~~text
Only the owning service writes its data.
~~~

Other services use:

- Owner API for current decisions
- Events for changes
- Consumer-owned projection for frequent reads
- API composition for small occasional joins
- Analytics pipeline/lake/warehouse for cross-domain analysis

Database per service means logical ownership, not necessarily one expensive database server for every service. Several services can use one cluster if schemas, users, migrations, access, quotas, backup, and ownership are isolated.

Avoid:

- Cross-service foreign keys
- Direct writes to another schema
- Shared tables with several owners
- Reporting queries against production service tables
- Distributed transaction as the default

## 9. Cross-Service Read Decision

~~~mermaid
flowchart TD
    Q["Service needs data owned elsewhere"] --> F{"Must be current for this decision?"}
    F -->|"Yes"| A{"Small bounded lookup and owner can meet SLO?"}
    A -->|"Yes"| API["Synchronous owner API"]
    A -->|"No"| R["Revisit boundary or workflow; reserve/authorize through owner"]
    F -->|"No"| V{"Frequently read or combined?"}
    V -->|"Yes"| P["Consumer-owned projection from events"]
    V -->|"No"| C["API composition"]
    P --> REC["Reconciliation and freshness SLO"]
~~~

Examples:

- Inventory reservation must be decided by Inventory service using current authoritative state.
- Product name shown in an order history can be an order snapshot or local projection.
- Finance analytics should consume exported events/data rather than join live production databases.

## 10. Communication Decision Framework

First classify intent:

| Intent | Preferred semantic |
|---|---|
| Ask for current information | Query |
| Request one owner to act | Command |
| Announce a completed fact | Event |

Then choose timing:

| Need | Good starting choice |
|---|---|
| Caller cannot continue without immediate answer | Synchronous API |
| Work can finish later and caller can track status | Async command + operation state |
| Independent optional reactions | Event pub/sub |
| Burst buffering/work distribution | Queue |
| Ordered retained processing/replay | Partitioned stream |
| Client-specific composition | BFF/query service |

Use both styles in one workflow when appropriate.

## 11. Synchronous Call Budget

For every synchronous dependency define:

~~~text
business need
contract and owner
total deadline and per-hop timeout
safe retry owner and maximum attempts
idempotency behavior
failure/degraded behavior
concurrency/load limit
authentication and authorization
latency/error SLO
trace/log/metric context
~~~

Long chains amplify failure. If each of five required services is 99.9% available and failures are independent, the path is approximately:

~~~text
0.999 ^ 5 = 99.5%
~~~

Real failures are often correlated, so this is an illustration, not a production guarantee. Keep the critical path short and move optional work off it.

## 12. Asynchronous Delivery Budget

For every queue/event define:

- Event/command owner and meaning
- Delivery guarantee
- Acknowledgement point
- Event/message ID and idempotency
- Partition/order key
- Retry/backoff/jitter
- Maximum attempts and DLQ owner
- Retention and replay
- Schema compatibility
- Queue-age/lag SLO
- Privacy and deletion
- Reconciliation/source of truth

Broker acceptance means the message is durable according to the broker contract. It does not mean the business operation completed.

## 13. End-to-End Commerce Architecture

~~~mermaid
flowchart LR
    C["Web / mobile"] --> E["CDN / WAF"]
    E --> G["API gateway"]
    G --> B["Commerce BFF"]
    B --> CAT["Catalog service"]
    B --> QRY["Product view projection"]
    G --> ORD["Order service"]
    ORD --> ODB[("Order DB + outbox")]
    ORD --> INV["Inventory service"]
    INV --> IDB[("Inventory DB")]
    ORD --> PAY["Payment service"]
    PAY --> PDB[("Payment DB")]
    ODB --> REL["Outbox relay"]
    REL --> BUS["Event broker"]
    BUS --> NOT["Notification worker"]
    BUS --> LOY["Loyalty projection"]
    BUS --> ANA["Analytics / data lake"]
~~~

Ownership:

| Component | Owns |
|---|---|
| Catalog | Product descriptions/classification |
| Inventory | Available/reserved stock and reservation rules |
| Payment | Authorization, capture, refund records |
| Order | Order lifecycle and customer order snapshot |
| BFF/product view | Client composition/read projection, not source of truth |
| Notification | Delivery attempts/preferences for messages |
| Analytics | Analytical copies and models |

The exact service count depends on team/domain scale. A smaller company could implement the same boundaries as modules in one deployable application.

## 14. Checkout Workflow

One possible design:

1. Client sends `POST /orders` with an idempotency key.
2. Gateway authenticates and applies coarse policy.
3. Order service validates request and creates a durable pending order.
4. Order workflow requests Inventory to reserve through an idempotent command.
5. Workflow requests Payment to authorize with bounded timeout/idempotency.
6. If required steps succeed, Order commits `CONFIRMED` plus outbox event.
7. If payment fails, workflow releases inventory and rejects the order.
8. Outbox relay publishes `OrderConfirmed`.
9. Notification, Loyalty, Search, and Analytics react independently.
10. Reconciliation finds orders stuck in pending or missing downstream outcomes.

Depending on product requirements, steps 4-6 can be synchronous within a short checkout deadline or an asynchronous saga returning `202/PENDING`.

## 15. Failure Analysis for the Workflow

| Failure | Required behavior |
|---|---|
| Duplicate client request | Same idempotency key returns same logical order/result |
| Inventory timeout | Outcome may be unknown; query/reconcile reservation before blind retry |
| Payment timeout after authorization | Reuse provider idempotency key and reconcile provider status |
| Order commit succeeds, broker unavailable | Outbox relay publishes later |
| Event delivered twice | Consumer deduplicates durably |
| Notification unavailable | Independent retry/DLQ; order remains confirmed |
| Loyalty projection delayed | Show freshness/degraded state; lag alert |
| Service instance terminated | Discovery removes/drains it; retry only when safe |
| Region unavailable | Route only to region with ready services/data/capacity |
| Trace backend unavailable | Business request continues; telemetry drops/buffers within bounds |

Interview strength comes from describing the failure and recovery path, not only boxes and arrows.

## 16. Gateway and Discovery Placement

### External traffic

~~~text
client -> edge/WAF -> API gateway -> BFF/domain service
~~~

Gateway provides a stable public contract, routing, identity validation, coarse policy, and rate protection.

### Internal traffic

~~~text
service -> logical service name -> discovery/load balancer/mesh -> ready instance
~~~

Discovery handles changing runtime endpoints. It is not authorization.

Avoid routing every internal call through one public gateway unless a deliberate trust/network boundary requires it.

## 17. Reliability Toolkit

| Problem | Technique | Important caution |
|---|---|---|
| Slow dependency | Deadline/timeout | Timeout creates unknown outcome for mutations |
| Transient failure | Bounded retry/backoff/jitter | Retry amplification and duplicate effects |
| Repeated failure | Circuit breaker | Not a substitute for capacity/repair |
| Dependency saturation | Bulkhead/concurrency limit | Queues can move overload downstream |
| Optional failure | Graceful degradation | Preserve honest required-operation result |
| Traffic burst | Queue/buffer | Watch queue age and retention |
| Duplicate delivery | Idempotency/inbox | Dedup state must be durable and retained |
| Cross-service workflow | Saga/reconciliation | Compensation is a business action |
| Database + event write | Transactional outbox | Consumers still handle duplicates |
| Instance churn | Discovery/readiness/draining | Cached endpoints can be stale |

Every retry needs a deadline, budget, classification, and owner.

## 18. Consistency Model

Do not label the whole system "eventually consistent." State consistency per operation:

| Operation | Possible requirement |
|---|---|
| Reserve last inventory unit | Strong authoritative decision in Inventory |
| Show updated stock on catalog page | Eventual projection with freshness SLO |
| Read order after creating it | Read-your-writes from Order owner |
| Notification delivery | Eventual at-least-once attempt |
| Analytics dashboard | Bounded staleness |
| Payment refund | Idempotent authoritative workflow and reconciliation |

Use local ACID transactions inside a service. Across services, use explicit workflow state, saga, idempotency, events, and reconciliation rather than pretending a global transaction exists.

## 19. Observability and SLOs

### Per service

- Rate, errors, duration, saturation
- Dependency calls and timeouts
- Database/cache/queue health
- Deployment version and region/zone
- Business success/rejection/state backlog

### End-to-end

- Trace synchronous critical path
- Link async producer/consumer work
- Propagate correlation/workflow IDs
- Measure queue wait separately
- Alert on user/business outcomes, not only host health

### Ownership

Every service needs:

- SLO and error budget
- Dashboard and actionable alerts
- Structured logs and trace coverage
- Runbook, escalation, and on-call owner
- Capacity and dependency map

## 20. Security Model

- Authenticate user at the external boundary.
- Authenticate workloads for internal calls.
- Authorize coarse scope at gateway and resource/action at owning service.
- Use least-privilege database, broker, and service permissions.
- Encrypt in transit and at rest.
- Keep secrets in managed secret storage and rotate them.
- Validate request/event schemas and size.
- Minimize personal data in events, traces, and logs.
- Audit security-sensitive actions and policy changes.
- Treat internal network location as insufficient trust.

A service boundary can improve isolation only when identity, authorization, data ownership, and network policy enforce it.

## 21. Independent Deployment Contract

A service is ready for independent release when:

- One team owns code, data, contracts, runtime, and incidents.
- API/event versions tolerate old and new peers.
- Schema changes use expand-migrate-contract.
- Provider and active consumer contracts are tested.
- Runtime handles dependency timeout/failure.
- Artifact and configuration are independently versioned.
- Progressive rollout checks technical and business signals.
- Rollback/forward behavior includes data and side effects.
- No direct cross-service database writes exist.

Separate repositories and pipelines are implementation choices; the behavioral properties above are what matter.

## 22. Strangler Migration Plan

~~~mermaid
flowchart TD
    M["Modularize capability inside monolith"] --> O["Assign owner and enforce data/API boundary"]
    O --> C["Introduce compatible contract and observability"]
    C --> D["Move/copy data with reconciliation"]
    D --> R["Route small traffic to new service"]
    R --> V["Verify behavior, load, failure, and rollback"]
    V --> X["Transfer source of truth and remove old code/data path"]
~~~

Detailed sequence:

1. Measure current calls, data, transactions, and users.
2. Create module boundary before network extraction when possible.
3. Stop new direct access to the candidate's data.
4. Introduce an internal API/event contract.
5. Decide source-of-truth migration and dual-run window.
6. Backfill and reconcile data.
7. Route/shadow/canary compatible traffic.
8. Exercise failure, latency, scale, and recovery.
9. Transfer ownership and operations.
10. Remove old write/read paths and temporary synchronization.

Avoid permanent dual write without one authoritative owner and reconciliation.

## 23. Distributed Monolith Diagnostic

Answer yes/no:

- Does one feature routinely modify several services?
- Must services deploy in a fixed sequence or same window?
- Do services write shared tables?
- Does one shared domain library define their entities?
- Is most traffic a long synchronous call chain?
- Do contracts break frequently?
- Is one full environment required for testing?
- Does one central team own every release?
- Does rollback require several services?
- Are service boundaries technical layers such as "validation service"?

Several "yes" answers indicate coordination was moved onto the network. Improve boundaries, ownership, and compatibility, or merge services into a modular monolith.

## 24. Capacity and Cost

Each service adds fixed and variable cost:

- Minimum runtime replicas and headroom
- Load balancers/proxies/service-mesh resources
- Databases, backups, replicas, and connections
- Broker partitions/queues and retention
- CI/CD, artifacts, security scanning
- Telemetry ingestion/storage
- On-call cognitive load

Capacity plan the full request path:

~~~text
external QPS
x fan-out per request
x retry factor
x payload/CPU/IO cost
+ background/replay traffic
+ failure headroom
~~~

Microservices can reduce cost through selective scaling, but excessive fragmentation often increases baseline infrastructure and organizational cost.

## 25. Testing Strategy

Use layers:

| Test | Main purpose |
|---|---|
| Unit/domain | Rules inside service/module |
| Component | Service with owned store through public interface |
| Contract/schema | Provider-consumer compatibility |
| Integration | Real database/broker/dependency behavior |
| Resilience | Timeout, retry, duplicate, out-of-order, dependency failure |
| Load/performance | Latency, throughput, saturation, queue age |
| Security | Identity, authorization, injection, secret/data exposure |
| Journey | Small number of critical end-to-end business flows |
| Recovery | Backup/restore, replay, region/zone failover, reconciliation |

Avoid relying on a huge fragile end-to-end suite to discover every contract break. Keep most behavior testable within the owning boundary.

## 26. Common Design Mistakes

- Starting with many services before understanding the domain
- Service per entity/table
- Technical-layer services
- Shared writable database
- Synchronous calls for optional reactions
- Async messages with no idempotency or workflow status
- Assuming exactly-once or global ordering
- Retry at every layer
- Gateway containing domain logic
- Service discovery treated as authorization
- Trace ID used as durable business identity
- Deployment independence assumed from separate containers
- No owner for DLQ, replay, schema, data, or incidents
- Ignoring migration and operational cost in the interview

## 27. System Design Interview Method

### Step 1: Clarify scope

Ask:

- Core use cases
- Users/regions
- Read/write QPS and data volume
- Latency and availability targets
- Consistency and durability needs
- Compliance/security constraints

### Step 2: Define APIs and data

Identify external operations, main entities, access patterns, and source-of-truth owner.

### Step 3: Draw the simplest architecture

Start with client, load balancer/gateway, application, database, cache/object store/broker only when required.

### Step 4: Find boundaries

Use capability, invariants, ownership, scale, and failure needs. State whether components are modules or services and why.

### Step 5: Walk one write and one read

Show:

- Authentication/authorization
- Data ownership and transaction
- Sync calls and deadlines
- Async publication/outbox
- Response meaning and consistency

### Step 6: Walk failure cases

Timeout, duplicate request, dependency down, broker down, stale projection, instance/zone failure, retry storm.

### Step 7: Scale and operate

Partitioning/cache/read models, autoscaling, backpressure, SLOs, logs/metrics/traces, deployment, backup/recovery.

### Step 8: State trade-offs

Explain why this design is appropriate at the stated scale and what signal would trigger the next change.

## 28. How to Explain a Trade-Off

Use this sentence structure:

~~~text
Previously we used <simple design>.
At <specific scale/requirement>, it causes <measured problem>.
We introduce <new technique> because it improves <goal>.
It adds <new failure/cost>.
We control that with <mechanism and metric>.
We would not add it before <trigger>.
~~~

Example:

~~~text
Orders and notifications initially run in one modular monolith.
When notification provider latency begins delaying checkout and the notification team
needs an independent release cadence, we publish OrderConfirmed through an outbox.
This removes notification from the critical path but introduces duplicate delivery,
lag, and replay operations. The consumer is idempotent, queue age has an SLO, and
a DLQ/reconciliation process has an owner.
~~~

This demonstrates cause, benefit, cost, control, and timing.

## 29. Design Review Checklist

### Boundaries and ownership

- Each service owns a cohesive capability and vocabulary.
- Team, data, API/event, SLO, and on-call owner are clear.
- Modules are used where a network boundary is not justified.

### Data and consistency

- One service is authoritative writer for each fact.
- Cross-service reads use API, composition, or projection deliberately.
- Per-operation consistency and freshness are stated.
- Saga, outbox, idempotency, and reconciliation cover workflows.

### Communication

- Every interaction is a query, command, or event.
- Sync calls have deadlines, retry owner, and failure behavior.
- Async delivery has order key, dedupe, retry/DLQ, replay, and retention.
- Contracts support version skew.

### Runtime and security

- Discovery, readiness, draining, load balancing, and locality are defined.
- Gateway scope and domain authorization are separated.
- Workload/user identity and least privilege are enforced.
- Capacity, backpressure, and load shedding are planned.

### Operations and release

- SLOs, logs, metrics, traces, dashboards, alerts, and runbooks exist.
- Telemetry failure is isolated from business traffic.
- Deployments are progressive and independently compatible.
- Schema migration and rollback/forward include data and side effects.
- Backup, restore, replay, failover, and reconciliation are tested.

## 30. Further Reading

Primary references useful for deeper study:

- [Microsoft Azure Architecture Center: Domain analysis for microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)
- [Microsoft Azure Architecture Center: Identify microservice boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)
- [Microsoft Azure Architecture Center: Data considerations](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/data-considerations)
- [Microsoft Azure Architecture Center: Interservice communication](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication)
- [Kubernetes documentation: Services, Load Balancing, and Networking](https://kubernetes.io/docs/concepts/services-networking/)
- [OpenTelemetry: Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry semantic conventions: Messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)
- [AWS Prescriptive Guidance: Decomposing monolithic databases](https://docs.aws.amazon.com/prescriptive-guidance/latest/database-decomposition/introduction.html)

Use documentation to understand mechanisms. In an interview, connect each mechanism to a requirement, failure mode, owner, and trade-off.

## 31. Popular Interview Questions

1. **When would you choose a monolith over microservices?**  
   Expected answer points: small team/domain, early uncertainty, local transactions, simple operations; use modular boundaries and extract on evidence.
2. **What makes a good microservice boundary?**  
   Expected answer points: cohesive capability/bounded context, owned data/invariants, low coupling, independent change/scale/failure, one team.
3. **What is a modular monolith and why use it?**  
   Expected answer points: one deployable with enforceable business modules and data/API boundaries; avoids network cost while preserving extraction path.
4. **Does database per service require one database server per service?**  
   Expected answer points: no, logical ownership and access/migration isolation; infrastructure may share a cluster with controlled failure/capacity.
5. **How do microservices perform joins?**  
   Expected answer points: owner API, API composition, consumer-owned projection/CQRS, snapshots, analytics pipeline; choose freshness and cost.
6. **How do you choose synchronous versus asynchronous communication?**  
   Expected answer points: immediate required answer versus delayed/buffered/independent reaction; temporal coupling, completion semantics, consistency.
7. **How do you handle a transaction across services?**  
   Expected answer points: local ACID per owner, durable saga state, idempotent steps, compensation, outbox, timeout, reconciliation.
8. **What is the transactional outbox pattern?**  
   Expected answer points: atomically commit domain change and publication record; relay publishes; at-least-once duplicates require idempotent consumers.
9. **How do you prevent cascading failures?**  
   Expected answer points: short critical path, deadlines, bounded safe retry, breaker, bulkhead, concurrency limits, load shedding, async optional work.
10. **What does service discovery solve?**  
    Expected answer points: map stable logical identity to changing ready endpoints; registration, health, caching, balancing, draining; not authorization.
11. **What belongs in an API gateway?**  
    Expected answer points: stable external routing, auth validation, coarse policy, rate/size, telemetry; domain logic/resource authorization stays service.
12. **How do you make event consumers reliable?**  
    Expected answer points: idempotency/inbox, scoped ordering/version, retry/backoff, DLQ owner, schema compatibility, lag SLO, replay/reconciliation.
13. **How do you debug a request across many services?**  
    Expected answer points: metrics detect, distributed traces show causal critical path, structured logs add detail, durable workflow/entity correlation.
14. **What is a distributed monolith?**  
    Expected answer points: network-separated components still require coordinated changes/releases due to shared data, contracts, chains, libraries, ownership.
15. **How do you achieve deployment independence?**  
    Expected answer points: cohesive ownership/data, compatible APIs/events/version skew, expand-contract migrations, automated contracts/pipelines, progressive release and rollback.
