# Service Boundaries

## 1. What a Service Boundary Is

A service boundary defines which business capability, rules, data, contracts, and operational responsibility one service owns.

A good service:

- Has high internal cohesion.
- Has low change coupling with other services.
- Owns its domain model and data.
- Can be changed and deployed without coordinated updates.
- Exposes a small stable contract.
- Has one accountable team.

Finding boundaries is the hardest microservices design problem.

## 2. Why Boundaries Matter

Wrong boundaries create:

- Chatty synchronous calls
- Distributed transactions for every request
- Shared database access
- Duplicate/conflicting business rules
- Lockstep deployment
- Team coordination across every change
- Poor reliability due to long dependency chains

Network technology cannot repair a boundary that splits one cohesive business operation into arbitrary fragments.

## 3. Start with Business Capabilities

Good candidates:

~~~text
Order Management
Inventory
Billing
Customer Accounts
Catalog
Fulfillment
~~~

Poor first decomposition:

~~~text
Controller Service
Validation Service
Database Service
Email Utility Service
~~~

Horizontal technical layers create calls for every operation and no team owns a business outcome.

## 4. Bounded Context

A bounded context is a boundary within which one domain model and language are consistent.

Example: "customer" may mean:

- Billing: legal payer and tax information
- Shipping: recipient and addresses
- Support: contact and case history

Forcing one global Customer model couples unrelated domains.

Each context can keep only the representation and rules it owns, integrating through explicit contracts.

## 5. Context Map

Map relationships:

~~~mermaid
flowchart LR
    A["Accounts context"] -->|"Customer identity contract"| O["Orders context"]
    O -->|"OrderPlaced event"| F["Fulfillment context"]
    O -->|"Payment command"| B["Billing context"]
    C["External carrier"] -->|"Translated by adapter"| F
~~~

Record:

- Upstream owner
- Downstream consumer
- API/event contract
- Consistency/freshness
- Failure behavior
- Translation/anti-corruption layer
- Team relationship

Hidden relationships become production surprises.

## 6. Aggregates and Consistency Boundaries

An aggregate groups state that must maintain invariants atomically.

If two entities must change in one transaction for correctness, splitting them across services may be wrong.

Examples:

- Order and its line items commonly belong together.
- Inventory reservation may be a separate context if it has independent lifecycle/ownership, but checkout then needs a saga.

A useful guideline:

~~~text
service is often no smaller than a cohesive aggregate
and no larger than a bounded context
~~~

It is a heuristic, not a formula.

## 7. Cohesion

Functions belong together when they:

- Change for the same business reasons
- Share domain language and invariants
- Need strong consistency
- Are owned by the same team
- Share similar scale/security/availability needs

High cohesion means most changes stay inside the service.

Measure change history: files/tables/operations that repeatedly change together are evidence of cohesion.

## 8. Coupling Dimensions

### Contract coupling

Consumer depends on exact provider schema/semantics.

### Temporal coupling

Both services must be available at the same time.

### Data coupling

Services share tables or need frequent cross-data joins.

### Deployment coupling

Provider and consumer versions must release together.

### Operational coupling

One service's scale/failure immediately controls another.

### Team coupling

One feature requires many teams and approvals.

Service design should reduce the coupling that matters, not merely create separate repositories.

## 9. Change-Coupling Analysis

Use repository and ticket history:

- Which files/modules change in the same pull requests?
- Which database migrations touch the same tables?
- Which teams must coordinate releases?
- Which incidents cross the same components?
- Which requirements always affect both capabilities?

If two candidate services change together most of the time, splitting them may increase coordination.

If one capability changes independently with distinct owner/NFR, extraction may help.

## 10. Data Ownership Test

For every data concept ask:

- Who creates it?
- Who is authoritative?
- Who may mutate it?
- Who publishes changes?
- What may other services cache/copy?
- What consistency is required?
- How is deletion/privacy propagated?

If two services both own/write the same row, the boundary is not clear.

Other services can hold local projections, but they do not become co-owners of source state.

## 11. Transaction Test

List business workflows and mark transaction boundaries.

~~~text
Place order:
  order create
  inventory reserve
  payment authorize
~~~

Questions:

- Which invariants must be immediate?
- Which steps can be pending/eventually consistent?
- What compensation exists?
- What happens after timeout/duplicate?

If almost every use case needs a distributed transaction between two proposed services, merge or redraw them unless independent ownership strongly justifies the saga cost.

## 12. Chatty-Call Test

Bad:

~~~text
Order service calls Product service once per line item
then Pricing service per item
then Tax service per item
~~~

Problems:

- N+1 network calls
- Tail latency
- Availability multiplication
- Version coupling

Options:

- Move cohesive logic together.
- Use batch API.
- Replicate reference data through events.
- Build local read model.
- Change request shape.

Chatty calls are often a boundary smell.

## 13. Nonfunctional Requirements

Different NFRs can justify separation:

- Search needs huge read scale and specialized index.
- Payments need stronger security/audit/isolation.
- Media processing needs GPU/CPU batch capacity.
- Admin reporting can tolerate delay.
- Authentication needs high availability and strict access.

Do not split solely for different programming language preference. The operational and data boundary must still make sense.

## 14. Team Boundary

One service should have one primary owning team.

The team owns:

- Code and contracts
- Data/schema
- Build/deploy
- SLO/on-call
- Security and cost
- Consumer communication

If every service requires multiple teams for ordinary changes, either team structure or service boundaries are wrong.

## 15. Service Size

Lines of code are not a useful primary measure.

Too large:

- Multiple unrelated models/owners
- Different scale/security needs
- Many independent release reasons

Too small (nanoservice):

- One feature spans many services
- Tiny wrappers around one table/entity
- Excessive calls/deployments/on-call
- No independent business ownership

Size the service to the smallest independently valuable and operable capability.

## 16. Avoid Entity Services

Naive decomposition:

~~~text
Customer service
Address service
OrderLine service
Status service
~~~

This mirrors database tables, not business capability.

Entity boundaries can be correct when the entity is a true owned domain (for example, Identity/Accounts), but table-per-service is not a design method.

## 17. Shared Capabilities

Examples:

- Identity
- Notification delivery
- Document generation
- Search

Shared service is justified when it owns a coherent reusable capability and stable policy.

Avoid generic "Common Service" with unrelated endpoints. It has no business cohesion and becomes a dependency for everyone.

## 18. Anti-Corruption Layer

When integrating with legacy/external model:

~~~text
external carrier schema -> adapter -> fulfillment domain model
~~~

The adapter:

- Translates terminology/types
- Isolates version changes
- Normalizes errors
- Protects domain invariants

Without it, external concepts leak through every service.

## 19. Contract Design

Expose business intent:

Good:

~~~text
ReserveInventory(orderId, items)
OrderConfirmed
~~~

Weak:

~~~text
UpdateInventoryRow
OrderTableChanged
~~~

Contracts should not expose internal tables or require consumers to reconstruct domain meaning.

Use additive evolution, idempotency, explicit error/state semantics, and ownership.

## 20. Boundary Evolution

Boundaries are hypotheses that evolve.

Signals to split:

- Different teams/change cadence
- Different NFR/scale/security
- Clear data ownership
- Existing module API
- Shared deployment is measured bottleneck

Signals to merge:

- Constant coordinated change
- Chatty calls
- Distributed transaction for every operation
- One team owns both
- No independent scale/failure requirement

Merging microservices is a valid architecture improvement.

## 21. Boundary Workshop

1. List business events and commands.
2. Group by domain language and invariants.
3. Identify authoritative data owners.
4. Draw critical user workflows.
5. Mark required strong consistency.
6. Map upstream/downstream contracts.
7. Add team and NFR boundaries.
8. Look for chatty calls/cycles.
9. Start coarser where uncertain.
10. Validate with real change/incident history.

## 22. E-Commerce Example

Candidate contexts:

### Catalog

Owns product definition, categories, publish state.

### Inventory

Owns stock and reservations.

### Orders

Owns order lifecycle and line-item snapshot.

### Payments

Owns payment attempts, provider integration, reconciliation.

### Fulfillment

Owns shipment planning/tracking.

Important choices:

- Order stores product/price snapshot; it does not depend on mutable catalog for historical invoice.
- Inventory does not let Orders update stock table.
- Checkout workflow coordinates local transactions through saga.
- Search consumes catalog events into a local index.

New problems:

- Eventual consistency
- Saga and compensation
- Schema/event evolution
- Reconciliation

## 23. AWS Example

Bounded services might run on ECS/EKS/Lambda and own separate RDS schemas/clusters, DynamoDB tables, or OpenSearch indexes. EventBridge/SNS/SQS can carry domain events/commands, while API Gateway/ALB exposes contracts.

Do not choose boundaries based on one AWS service per team. Domain and ownership come first.

## 24. Boundary Checklist

- Service maps to a business capability/bounded context.
- Domain language is internally consistent.
- Strong invariants fit local transactions.
- One owner controls writes to its data.
- Change history shows high internal cohesion.
- Cross-service calls are not chatty/cyclic.
- Contracts express business intent.
- Team can own build-to-production lifecycle.
- NFR differences justify isolation where used.
- Shared/common capabilities remain cohesive.
- Boundary can be tested and deployed independently.
- Split/merge decision is revisited with evidence.

## 25. Popular Interview Questions

1. **How do you identify microservice boundaries?**  
   Expected answer points: business capabilities/bounded contexts, aggregates/invariants, data ownership, change coupling, team/NFR.
2. **What is a bounded context?**  
   Expected answer points: boundary where one domain model/language applies; same term can differ across contexts.
3. **Why not create one service per database table?**  
   Expected answer points: entity/technical decomposition, chatty calls, no business ownership, distributed transactions.
4. **What is high cohesion and low coupling?**  
   Expected answer points: related rules/change inside; minimal contract/temporal/data/deploy/team dependency outside.
5. **How do transactions influence boundaries?**  
   Expected answer points: state requiring immediate invariant belongs together; frequent distributed transactions are boundary smell.
6. **What indicates a service is too small?**  
   Expected answer points: no independent capability/owner, constant calls, lockstep change/deploy, operational overhead.
7. **What indicates a service is too large?**  
   Expected answer points: multiple models/teams/change reasons/NFRs, unclear data ownership.
8. **How does team structure affect boundaries?**  
   Expected answer points: one accountable team per service/capability; architecture and communication paths align intentionally.
9. **What is an anti-corruption layer?**  
   Expected answer points: translation/protection between external/legacy model and local domain.
10. **How do you detect chatty boundaries?**  
    Expected answer points: traces/call graph, N+1, repeated back-and-forth; batch/local projection/merge/redraw.
11. **Can service boundaries change?**  
    Expected answer points: yes; hypotheses; split/merge using change, incident, NFR, ownership evidence.
12. **How would you decompose e-commerce?**  
    Expected answer points: catalog/inventory/orders/payments/fulfillment capability and data ownership; snapshots/events/saga.

