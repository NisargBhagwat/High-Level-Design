# Strangler Fig Pattern

## 1. What the Strangler Pattern Is

The Strangler Fig pattern incrementally replaces a legacy system by routing selected capabilities to new implementations while the legacy system continues serving the rest. Over time, the new system takes ownership and the old implementation is removed.

~~~text
clients -> migration facade/router
             |-> new capability
             `-> legacy for remaining capability
~~~

It converts a risky big-bang rewrite into a series of bounded migrations.

## 2. The Problem Before Strangler

A full rewrite appears attractive when a legacy system is:

- Difficult to change
- Built on obsolete technology
- Poorly understood
- Hard to scale or deploy
- Blocking team autonomy

Big-bang replacement risks:

- Years of hidden behavior must be rediscovered.
- Business changes continue during rewrite.
- Data migration is one enormous cutover.
- Value arrives only near the end.
- Rollback is difficult.
- New system may repeat old design mistakes.

Strangler delivers one vertical slice at a time with measured production feedback.

### Benefits

- Migration risk and investment are divided into independently releasable slices.
- Real traffic can validate each replacement while the remaining legacy system still works.
- Teams can deliver business value before the entire modernization finishes.

### Costs and New Problems

- Routing, adapters, data movement, and observability operate across two systems temporarily.
- Write ownership and transaction boundaries can become ambiguous during transition.
- Without milestones and decommission criteria, temporary coexistence can become permanent.

## 3. Core Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> F["Facade / router"]
    F -->|"/catalog"| N["New Catalog service"]
    F -->|"/orders, /billing"| L["Legacy application"]
    N --> ND[("Catalog-owned data")]
    L --> LD[("Legacy database")]
    N --> ACL["Anti-corruption adapter if legacy integration remains"]
    ACL --> L
~~~

The facade hides migration location so clients do not choose old versus new.

## 4. Main Phases

1. **Observe:** inventory behavior, traffic, dependencies, data, and SLOs.
2. **Introduce facade:** establish controllable routing without changing behavior.
3. **Choose slice:** one cohesive, valuable, bounded capability.
4. **Build new path:** API, data, operations, compatibility, and owner.
5. **Migrate traffic/data:** shadow/canary/route gradually.
6. **Verify:** technical and business parity or intentional differences.
7. **Transfer ownership:** new path becomes authoritative.
8. **Remove old path:** code, data access, jobs, routes, permissions.
9. **Repeat:** until remaining legacy is retained intentionally or retired.

## 5. Choosing the First Slice

Good first candidate:

- Clear boundary and owner
- Limited transactions with legacy core
- High value or operational pain
- Measurable traffic/outcome
- Manageable data migration
- Reversible routing

Avoid first:

- Most entangled financial core
- Capability with unknown consumers
- Cross-cutting "common service"
- Tiny low-value endpoint that proves no hard part

Choose a slice that is safe enough to learn but meaningful enough to validate the approach.

## 6. Vertical Slice vs Technical Layer

Good:

~~~text
Catalog capability:
API + business rules + data + operations
~~~

Bad:

~~~text
extract all validation
extract all database access
extract utility service
~~~

Technical-layer extraction increases remote calls and leaves business changes spanning old/new systems.

## 7. Routing Strategies

### Path/host routing

~~~text
/catalog/* -> new
everything else -> legacy
~~~

### Header/client routing

Route controlled users or API versions.

### Entity/tenant routing

Migrate selected accounts/regions/products deterministically.

### Feature flag

Choose implementation inside a facade/application.

### Event routing

New consumer takes ownership of selected event type/aggregate.

Routing needs version history, observability, owner, conflict checks, and rapid reversal.

## 8. Facade Responsibilities

Appropriate:

- Stable client entry
- Routing old/new
- Protocol/contract adaptation
- Authentication context propagation
- Telemetry and migration percentage
- Temporary response comparison

Avoid:

- New permanent business logic
- Direct writes to both databases
- Becoming a second monolith
- Long chains of translation forever

Keep temporary migration behavior with an expiry/removal plan.

## 9. Anti-Corruption Layer

An anti-corruption layer translates legacy models and semantics into the new domain language.

~~~text
legacy Customer.status = 7
             |
             v
new domain CustomerAccountSuspended(reason)
~~~

It protects the new model from:

- Legacy table/entity shape
- Ambiguous codes
- Old error semantics
- Protocol quirks
- Shared identifiers

The adapter is intentionally transitional unless a permanent external system remains.

## 10. Data Migration Is the Hard Part

Questions:

- Which system is source of truth at each phase?
- Who writes each record?
- How is historical data copied?
- How are changes after copy synchronized?
- What consistency is required?
- How are IDs mapped?
- How is deletion/privacy handled?
- How is cutover reconciled?
- Can traffic roll back after new writes?

Routing an API does not transfer data ownership automatically.

## 11. Data Migration Strategies

### On-demand migration

Read legacy on miss, transform, store in new.

**Pros:** spreads cost.  
**Cons:** first-read latency, cold/rare records, conflict.

### Bulk backfill plus CDC

Copy snapshot, then apply ongoing changes.

**Pros:** controlled completeness and low cutover gap.  
**Cons:** connector/order/schema/reconciliation complexity.

### Dual read/compare

Read both and compare while one remains authoritative.

**Pros:** parity evidence.  
**Cons:** load and semantic comparison.

### Dual write

Write both temporarily.

**Risk:** partial failure and unclear authority. Prefer one authoritative write plus outbox/CDC replication.

## 12. Source-of-Truth States

Document per entity/capability:

| Phase | Write authority | Read authority | Synchronization |
|---|---|---|---|
| Before | Legacy | Legacy | None |
| Backfill | Legacy | Legacy | Snapshot + CDC to new |
| Shadow | Legacy | Legacy | Compare new |
| Cutover | New | New | Optional feed back for rollback |
| Complete | New | New | Legacy removed |

Never leave "both are authoritative" as a stable state.

## 13. Change Data Capture and Outbox

Legacy changes can feed new system through:

- Existing domain events
- Transactional outbox added to legacy
- CDC from database log
- Scheduled export/reconciliation

CDC exposes row-level changes; map them through an anti-corruption layer into business meaning.

New system may publish events so other consumers stop reading legacy tables.

## 14. Shadow and Comparison

Shadow request:

1. Legacy serves authoritative result.
2. Copy safe input to new path.
3. Suppress new external side effects.
4. Normalize expected differences.
5. Compare response/business state.

Useful for:

- Query parity
- Performance
- Data coverage

Risks:

- Double dependency load
- Personal data copied
- Non-deterministic fields/timestamps
- Accidental duplicate writes

## 15. Incremental Traffic Cutover

Example:

~~~text
employees -> 1% accounts -> 10% -> one region -> 50% -> 100%
~~~

Use deterministic routing so one entity does not bounce between authorities.

Gate on:

- Error/latency/saturation
- Business outcomes
- Data differences
- Legacy/new dependency load
- Support incidents
- Replication lag

## 16. Transactions Across the Boundary

If one business invariant requires old and new data atomically, the boundary may be wrong or not ready.

Options:

- Keep transaction in legacy until whole aggregate moves.
- Extract a larger cohesive slice.
- Introduce reservation/saga only if eventual consistency is valid.
- Provide legacy API through anti-corruption layer.

Do not replace a local database transaction with many network calls merely to claim progress.

## 17. Identity and Contract Compatibility

Preserve:

- External IDs or explicit mapping
- Authentication/authorization behavior
- Idempotency keys
- API response/error semantics
- Event schemas
- Pagination/order/timezone/money units

Hidden behavioral compatibility often matters more than endpoint shape.

Intentional behavior changes need product migration, not silent parity assumption.

## 18. Observability

Dimension by:

- Route implementation: legacy/new
- Migration cohort/tenant
- Source-of-truth phase
- Data sync position/lag
- Response comparison result
- Version/release

Measure:

- Route volume and error/latency
- Legacy calls from new path
- Data mismatch categories
- Dual-read/shadow cost
- New owner SLO/business outcome
- Remaining legacy consumers

Use distributed tracing to find hidden calls back into legacy.

## 19. Rollback

Routing rollback is easy only before new becomes sole write authority.

After new writes:

- Legacy may not contain current state.
- IDs/formats may differ.
- Events/external effects already occurred.

Rollback strategies:

- Keep legacy as authority during shadow/canary.
- Replicate new changes back temporarily with one clear authority.
- Stop traffic and forward-fix/reconcile.
- Restore from migration checkpoint when safe.

Define the rollback boundary before cutover.

## 20. Decommissioning

Migration is incomplete until:

- Old routes removed
- Legacy writes/reads blocked
- Jobs/reports/integrations moved
- Database tables/access archived/removed
- Duplicate sync/flags/adapters deleted
- Credentials and infrastructure revoked
- Data retention/legal archive handled
- Ownership/runbooks updated
- Cost actually disappears

Keeping every temporary bridge creates a more complex permanent system.

## 21. Organizational Design

Each slice needs:

- Business owner
- Legacy expert
- New service team
- Data migration owner
- Security/compliance review
- Support/on-call
- Decommission authority

Do not create a "migration team" that hands unsupported services to others without ownership transfer.

## 22. Testing

- Contract and behavior characterization of legacy
- Anti-corruption mappings
- Backfill and CDC order/duplicate/delete
- Shadow comparison
- Source-of-truth cutover
- Idempotency under routing retry
- Cross-boundary failure/latency
- Rollback before/after writes
- Report/job/integration inventory
- Security/permissions/data privacy
- Reconciliation and decommission verification

Characterization tests capture existing behavior even when it is odd; product decides which odd behavior to preserve.

## 23. E-Commerce Example

Extract Catalog:

1. Put `/products/*` behind gateway.
2. Characterize legacy product behavior and consumers.
3. Build Catalog model/API and new store.
4. Backfill products; CDC legacy changes into Catalog.
5. Shadow reads and compare normalized results.
6. Route internal then customer cohorts to new.
7. Move product writes to Catalog; publish Catalog events.
8. Update Search/Pricing consumers.
9. Block legacy product writes and remove old tables/jobs.

Orders keep a product snapshot and do not call legacy/new Catalog for historical correctness.

## 24. AWS Example

Possible mappings:

- CloudFront/API Gateway/ALB for routing
- ECS/EKS/Lambda for new capability
- Database Migration Service/CDC or application outbox for data changes
- SQS/SNS/EventBridge/Kinesis/MSK for integration
- CloudWatch/OpenTelemetry for route comparison

AWS Migration Hub/modernization tooling may assist inventory, but pattern success depends on boundary, data authority, compatibility, and decommission.

## 25. When to Use

- Large legacy system cannot be safely replaced at once.
- Capabilities can be identified and routed.
- Business needs continuous delivery during migration.
- Incremental value/risk reduction matters.
- Organization will fund decommission, not only new construction.

## 26. When Not to Use

- Small system is cheaper to replace directly.
- No stable interception/routing point and adding one costs more than rewrite.
- Data/invariants cannot be separated yet.
- Temporary old/new operation violates regulation/cost.
- Legacy is stable and change has no business value.

Sometimes modularizing in place is the correct first step.

## 27. Common Mistakes

- New technical-layer services, not vertical capabilities
- Facade becomes permanent business monolith
- API route moved but database stays shared/writable
- Dual write with no authority/reconciliation
- No legacy behavior/consumer inventory
- Shadow performs side effects
- Entity bounces between old/new
- Cross-boundary local transaction broken
- Rollback assumed after new writes
- Temporary adapters/flags never removed
- Easy endpoints migrated while core never moves
- No decommission budget/owner

## 28. Strangler Checklist

- Business/operational reason for migration is measurable.
- Facade/router creates one stable client boundary.
- Slice is cohesive, valuable, and independently owned.
- Legacy behavior/traffic/data/consumers are inventoried.
- Anti-corruption layer protects new domain semantics.
- Source of truth is explicit in every phase.
- Backfill/change sync/delete/reconciliation are designed.
- Shadow/canary cannot duplicate side effects or leak data.
- Mixed contracts/IDs/idempotency support incremental traffic.
- Transaction boundary is not split incorrectly.
- Rollback boundary after new writes is understood.
- Old code/data/routes/jobs/credentials/infrastructure have removal criteria.

## 29. Popular Interview Questions

1. **What is the Strangler pattern?**  
   Expected answer points: incrementally route bounded capabilities to new implementation while legacy serves remainder, then decommission.
2. **Why not do a big-bang rewrite?**  
   Expected answer points: hidden behavior, long no-value period, continuing change, huge data cutover and rollback risk.
3. **What does the facade do?**  
   Expected answer points: stable client entry, route/adapt/observe old/new; avoid permanent domain logic or dual writes.
4. **What is an anti-corruption layer?**  
   Expected answer points: translates/protects new domain from legacy model, identifiers, errors and protocol semantics.
5. **How do you choose the first capability?**  
   Expected answer points: clear boundary/owner, meaningful value, limited coupling/data, measurable/reversible but tests real approach.
6. **How do you migrate data?**  
   Expected answer points: explicit authority, snapshot/backfill plus CDC/outbox, delete/order/version, validate/reconcile, controlled cutover.
7. **Why is dual write dangerous?**  
   Expected answer points: partial success and divergent authorities; prefer one writer plus durable replication/reconciliation.
8. **How does shadow traffic work?**  
   Expected answer points: legacy remains authoritative, copy safe input to new, suppress effects, normalize/compare, protect load/privacy.
9. **Can you always route back to legacy?**  
   Expected answer points: only while data/contract compatible and authority synchronized; new writes/effects can make route rollback unsafe.
10. **How do cross-boundary transactions affect extraction?**  
    Expected answer points: keep aggregate transaction together, extract larger slice or valid saga; do not replace local invariant with chatty calls.
11. **When is migration complete?**  
    Expected answer points: old routes, code, tables/access, jobs, integrations, sync/adapters/flags, credentials and cost removed.
12. **When should you avoid Strangler?**  
    Expected answer points: small direct replacement, no separable boundary/interception, parallel run prohibited, or no business value.
