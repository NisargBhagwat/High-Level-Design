# Modular Monolith

## 1. What a Modular Monolith Is

A modular monolith is one deployable application whose internal business capabilities are separated into explicit, enforceable modules.

~~~mermaid
flowchart TB
    C["Clients"] --> A["One application process/deployment"]
    subgraph A["Modular monolith"]
        O["Orders module"]
        I["Inventory module"]
        B["Billing module"]
        U["Users module"]
    end
    A --> D[("One database platform with module ownership")]
~~~

It combines monolithic operational simplicity with microservice-like code and ownership boundaries.

## 2. The Problem It Solves

An unstructured monolith often becomes:

~~~text
controller -> any service -> any table -> shared utilities -> hidden side effects
~~~

Changes spread unpredictably. Teams cannot identify ownership, and extraction becomes difficult.

A modular monolith creates:

- High cohesion inside modules
- Controlled dependencies between modules
- Explicit internal contracts
- Data ownership
- Fast in-process communication
- One deployment and transaction boundary where needed

## 3. Not Just Folders

This is not sufficient:

~~~text
/orders
/inventory
/billing
~~~

if:

- Orders imports inventory internals.
- Every module queries every table.
- Shared utility package contains domain logic.
- Circular dependencies exist.
- Any module can mutate any state.

Boundaries need compiler/build tests, visibility rules, architecture tests, and ownership review.

## 4. Module Boundary

A module should represent a business capability or bounded context:

~~~text
Orders
Inventory
Billing
Customer Accounts
Catalog
~~~

Avoid horizontal modules:

~~~text
Controllers
Services
Repositories
Entities
~~~

Horizontal layers can exist inside each business module. Business modules localize change and ownership.

## 5. Module Anatomy

~~~text
orders/
  api/             public commands, queries, events, DTOs
  application/     use cases and orchestration
  domain/          entities, value objects, rules
  infrastructure/  persistence and adapters
  internal/        hidden implementation
~~~

Other modules import only the published API, not domain internals or repository implementations.

The exact directories depend on language/framework. The principle is explicit public surface and hidden internals.

## 6. Dependency Rules

Good:

~~~text
checkout -> orders.publicApi
orders -> inventory.publicApi
~~~

Bad:

~~~text
orders.repository -> inventory.tables
inventory -> orders.internal.entity
orders <-> inventory circular imports
~~~

Enforce:

- No circular module dependencies
- No cross-module internal imports
- No cross-module table writes
- Dependency direction matches ownership
- Shared kernel is small and stable

## 7. Internal Communication

### Direct in-process API

~~~text
inventory.reserve(command)
~~~

Use when caller needs immediate result/transaction behavior.

### Internal domain event

~~~text
OrderPlaced -> loyalty module reacts
~~~

Use for optional/decoupled reactions.

### Shared transaction

Possible within one process/database, but should cross modules intentionally.

Keep internal contracts explicit so a later network extraction changes transport, not every caller's assumptions.

## 8. Data Ownership

A modular monolith may use one database server while preserving logical ownership:

~~~text
orders module    -> orders schema/tables
inventory module -> inventory schema/tables
billing module   -> billing schema/tables
~~~

Rules:

- Only owning module writes its tables.
- Other modules call its public API or consume published views/events.
- Cross-module read joins are governed, ideally through owned read models.
- Schema migrations are owned by the module.

Logical isolation can precede physical database separation.

## 9. Cross-Module Transactions

One benefit is local ACID:

~~~text
create order + reserve inventory
~~~

can commit together when business semantics require it.

But frequent transactions touching many module tables indicate:

- Boundaries may be wrong.
- Modules are not autonomous.
- Future extraction will be expensive.

Use transaction boundaries deliberately and document which module owns the use case.

## 10. Internal Events

An internal event can reduce direct coupling:

~~~mermaid
flowchart LR
    O["Orders module"] --> E["In-process event dispatcher"]
    E --> N["Notification module"]
    E --> L["Loyalty module"]
    E --> A["Analytics module"]
~~~

Decide delivery semantics:

- Before commit: handlers share transaction but can fail it.
- After commit: needs durable outbox if loss is unacceptable.
- Best effort: acceptable only for explicitly disposable work.

Calling an in-memory event "reliable" does not make it survive a process crash.

## 11. Shared Kernel

Potential shared primitives:

- Money value object
- IDs and time abstraction
- Result/error base types
- Logging/telemetry wrapper

Risks:

- Shared kernel grows into a dumping ground.
- Domain models become globally coupled.
- One change touches all modules.

Prefer duplication of small domain concepts when meanings differ. "Customer" can mean different things in billing and support.

## 12. Module Ownership

Assign:

- Team/owner
- Public contract
- Tables/schema
- SLO/critical journeys
- Change review rules

One deployment does not prevent team ownership. It does require coordination for release, but code/data boundaries can limit coordination for development.

## 13. Testing Strategy

### Unit tests

Test domain behavior inside a module.

### Module integration tests

Start module with real/adapted persistence and test its public API.

### Architecture tests

Fail build on forbidden dependency/import/table access.

### Contract tests

Test published module interface and events.

### Application tests

Test critical cross-module journeys.

The modular test pyramid reduces reliance on slow full-application tests.

## 14. Build and CI

One repository/build can:

- Detect changed modules
- Run affected tests plus dependency tests
- Enforce architecture rules
- Generate module dependency graph
- Assign code owners

A giant all-or-nothing test suite can still slow deployment. Optimize build graph and test selection while retaining full release confidence.

## 15. Runtime and Scaling

All modules normally scale together because they share process replicas.

Mitigations before extraction:

- Move CPU-heavy work to internal worker process
- Use queue for background jobs
- Cache hot reads
- Isolate thread/connection pools
- Apply bulkheads inside process

If one module's scale/availability profile remains materially different, it becomes an extraction candidate.

## 16. Failure Isolation

Modules share process resources:

- Memory leak can crash all modules.
- CPU-heavy loop affects all requests.
- Shared connection pool can starve unrelated work.

Use:

- Bounded pools and queues
- Resource budgets
- Timeouts for external calls
- Feature-level degradation
- Separate worker/process for risky workloads

Microservice extraction provides a stronger process failure boundary but adds network failure.

## 17. Deployment Advantages and Limitations

Advantages:

- One artifact and rollout
- Atomic application release
- Easy rollback
- No service-version matrix
- Simple environment

Limitations:

- Every change shares deployment window/blast radius.
- One bad module can roll back all changes.
- Teams share release pipeline.

Frequent safe monolith deployment may be sufficient. Independent deployability is useful only when shared release is a real constraint.

## 18. Extraction Readiness

A module is easier to extract when it has:

- Clear business purpose and owner
- Small public API/events
- No internal import leakage
- Owned tables
- Few cross-module transactions
- Known callers
- Independent tests
- Different scale/reliability need

Then:

~~~text
in-process adapter -> network/message adapter
logical schema -> separate database
module metrics -> service SLO
~~~

## 19. Extraction Process

1. Record current module dependencies and data access.
2. Introduce public interface around capability.
3. Stop direct table/internal access.
4. Add compatibility/contract tests.
5. Separate schema ownership.
6. Add outbox/events/read models for required data.
7. Run extracted implementation behind adapter/feature route.
8. Migrate traffic incrementally.
9. Remove old module and unused data path.

Do not copy code/database and leave two active writers.

## 20. Modular Monolith vs Microservices

| Dimension | Modular monolith | Microservices |
|---|---|---|
| Deployment | One | Independent |
| Calls | In-process | Network/message |
| Transactions | Local across modules possible | Usually local per service |
| Data | Logical ownership, one platform possible | Private service storage |
| Scale | Mostly together | Per service |
| Failure | Shared process | Process/service isolation |
| Operations | Simpler | Higher |
| Boundary enforcement | Build/code/schema rules | Network plus ownership |

## 21. Common Failure Modes

- Modules are only folder names.
- Shared database tables remain globally writable.
- Shared domain model couples all modules.
- Circular dependencies appear.
- Internal events hide required synchronous workflow.
- One "common" module owns everything.
- Controllers bypass module API.
- Every module is prepared for extraction even when none will be.
- Teams extract too early to prove architecture sophistication.

## 22. Real-World Example

E-commerce modular monolith:

~~~text
Catalog owns product definitions.
Inventory owns stock/reservation.
Orders owns order lifecycle.
Billing owns invoices/payment records.
Notifications owns templates/delivery requests.
~~~

Checkout application use case calls module APIs in-process and commits order/reservation atomically.

Later:

- Notifications need large asynchronous scale and independent provider recovery.
- It already consumes `OrderConfirmed` and owns its state.

Extract notifications first through durable outbox. Orders and inventory remain together until their consistency/workflow boundary is mature.

## 23. AWS Example

A modular monolith may run as one ECS/EKS service, Lambda application, or EC2 deployment with one RDS cluster and separate schemas/table ownership. SQS can run isolated background workers, and CloudWatch/OpenTelemetry can expose per-module metrics before extraction.

Using containers does not make an application microservices; deployment and ownership boundaries do.

## 24. Modular-Monolith Checklist

- Modules map to business capabilities.
- Public API and hidden internals are explicit.
- Dependency graph is acyclic and enforced.
- Only owner writes module tables.
- Shared kernel is small and stable.
- Cross-module transactions are intentional and measured.
- Internal events have clear durability semantics.
- Tests run at module and architecture boundaries.
- Teams/owners are assigned.
- Resource-heavy work is isolated where needed.
- Extraction candidates are driven by measured need.
- Migration removes duplicate writers and old access.

## 25. Popular Interview Questions

1. **What is a modular monolith?**  
   Expected answer points: one deployable process with enforceable business modules, explicit APIs, hidden internals, data ownership.
2. **How is it different from a normal monolith?**  
   Expected answer points: intentional capability boundaries, dependency/data rules, tests/ownership versus accidental coupling.
3. **Is creating folders enough?**  
   Expected answer points: no; compiler/build architecture rules, public surface, no cross-table/internal access, no cycles.
4. **How should modules communicate?**  
   Expected answer points: public in-process API for immediate response; events for reactions; explicit transaction/durability.
5. **Can modules share one database?**  
   Expected answer points: yes physically; logical schemas/tables owned; no direct cross writes; governed reads.
6. **What is the shared-kernel risk?**  
   Expected answer points: dumping ground/global model/change coupling; keep small; duplicate context-specific concepts.
7. **How do internal events differ from broker events?**  
   Expected answer points: in-memory speed/transaction but process-loss; durable after-commit needs outbox.
8. **How do you test module boundaries?**  
   Expected answer points: architecture/import tests, module integration, public contracts/events, selective cross-module E2E.
9. **When should a module become a microservice?**  
   Expected answer points: independent owner/change, scale/NFR, clear API/data, few transactions, measured deployment pain.
10. **What makes extraction easier?**  
    Expected answer points: no internal leakage, owned schema, contract tests, known callers, outbox/read models.
11. **What are modular-monolith limitations?**  
    Expected answer points: shared deploy/process/resource/failure/scaling boundary and release coordination.
12. **Why can it be better than starting with microservices?**  
    Expected answer points: domain discovery, simple transactions/debug/ops, low cost, preserves future boundaries.

