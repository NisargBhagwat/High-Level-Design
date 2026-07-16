# Saga Pattern

## 1. The Distributed Business Transaction Problem

A business operation often spans independently owned services and databases.

Example: placing an order may require:

1. Create order.
2. Reserve inventory.
3. Authorize payment.
4. Arrange shipment.

```mermaid
flowchart LR
    O["Order service"] --> OD[("Order DB")]
    I["Inventory service"] --> ID[("Inventory DB")]
    P["Payment service"] --> PD[("Payment DB")]
    S["Shipping service"] --> SD[("Shipping DB")]
```

No single local ACID transaction covers all four databases.

## 2. What Goes Wrong Without Coordination

Suppose inventory reservation succeeds but payment authorization fails.

Possible inconsistent state:

- Order says pending.
- Inventory remains reserved forever.
- Payment was not authorized.
- User does not know whether to retry.

Network timeouts make it harder: a caller may not know whether the remote action succeeded.

## 3. Why a Long Synchronous Call Chain Is Not Enough

```text
Order -> Inventory -> Payment -> Shipping
```

A synchronous chain can return an error, but it does not automatically undo previously committed local transactions.

It also creates:

- Availability coupling
- Long request latency
- Timeout ambiguity
- Cascading retries
- Difficult crash recovery

The coordination problem exists whether communication is HTTP, RPC, or messaging.

## 4. Distributed Transaction Alternative

Two-phase commit coordinates participants to prepare and then commit/abort.

It can provide stronger atomicity when every system supports it and the operational trade-off is acceptable. In many microservice architectures it is avoided because:

- Services/datastores may not support a common coordinator.
- Participants remain coupled and may hold resources.
- Coordinator/participant failure recovery is complex.
- Latency and availability are affected.

A saga uses local transactions and explicit business recovery instead.

## 5. What a Saga Is

A saga is a sequence of local transactions. Each successful step has a corresponding compensating action when later required work fails.

```mermaid
flowchart LR
    A["Create order"] --> B["Reserve inventory"]
    B --> C["Authorize payment"]
    C --> D["Create shipment"]
    D --> E["Confirm order"]
```

On payment failure:

```mermaid
flowchart RL
    F["Payment failed"] --> U["Release inventory"]
    U --> X["Cancel order"]
```

A saga targets eventual business consistency, not one instant atomic commit across every service.

## 6. Local Transaction Boundary

Each service:

- Owns its data.
- Validates its local invariant.
- Commits one local transaction.
- Reliably publishes the outcome.
- Exposes an idempotent action/compensation contract.

The [Transactional Outbox Pattern](./11-outbox-pattern.md) commonly connects the local database transaction to messaging safely.

## 7. Compensation Is Not Database Rollback

A compensation is a new business transaction that semantically counteracts a previous action.

Examples:

- Release reserved inventory.
- Refund captured payment.
- Void an authorization.
- Cancel shipment if it has not left.
- Issue return/refund workflow if it already shipped.

The original action may have been visible. A notification may have been sent, a price may have changed, or physical work may have begun. Compensation cannot erase history.

## 8. Compensatable, Pivot, and Retryable Steps

A useful conceptual classification:

- **Compensatable:** can be semantically undone, such as reserve/release inventory.
- **Pivot:** point after which the saga is committed to finishing, such as a non-refundable irreversible action.
- **Retryable:** expected to eventually succeed through idempotent retry after the pivot.

Design often places irreversible work late. Before the pivot, failure can compensate; after it, forward recovery is usually preferred.

## 9. Saga State Machine

Model states explicitly:

```mermaid
stateDiagram-v2
    [*] --> ORDER_CREATED
    ORDER_CREATED --> INVENTORY_RESERVED
    ORDER_CREATED --> CANCELLING: inventory rejected
    INVENTORY_RESERVED --> PAYMENT_AUTHORIZED
    INVENTORY_RESERVED --> CANCELLING: payment rejected
    PAYMENT_AUTHORIZED --> SHIPMENT_CREATED
    PAYMENT_AUTHORIZED --> MANUAL_REVIEW: ambiguous/terminal failure
    SHIPMENT_CREATED --> COMPLETED
    CANCELLING --> CANCELLED: compensations complete
```

Persist the current state, completed steps, attempts, deadlines, and correlation identifiers so a process crash does not forget the workflow.

## 10. Two Coordination Styles

The two common styles are:

- Choreography
- Orchestration

Both can be correct. Choose based on workflow complexity, ownership, audit needs, and coupling.

## 11. Choreography

In choreography, services react to events and emit their own outcomes. No central component sends every instruction.

```mermaid
flowchart LR
    O["OrderPlaced"] --> I["Inventory service"]
    I --> R["InventoryReserved"]
    R --> P["Payment service"]
    P --> A["PaymentAuthorized"]
    A --> S["Shipping service"]
    S --> C["ShipmentCreated"]
    C --> OS["Order confirmed"]
```

On failure, outcome events trigger compensation actions.

## 12. Choreography Advantages

- No central workflow runtime
- Services react to domain outcomes
- Loose runtime coupling
- Easy for short, naturally event-driven flows
- New observers can subscribe without changing the producer

## 13. Choreography Problems

- End-to-end flow becomes hard to see
- Cycles and accidental dependencies can emerge
- Ownership of timeout and compensation is unclear
- Event chains become difficult to test/debug
- Changing one event can affect many hidden consumers
- Business state is spread across services

For long workflows, choreography can become "event spaghetti" unless contracts and ownership are disciplined.

## 14. Orchestration

In orchestration, a durable coordinator stores saga state, sends commands, receives outcomes, and decides the next step.

```mermaid
flowchart TB
    G["Order saga orchestrator"] -->|"ReserveInventory"| I["Inventory service"]
    I -->|"InventoryReserved/Rejected"| G
    G -->|"AuthorizePayment"| P["Payment service"]
    P -->|"PaymentAuthorized/Rejected"| G
    G -->|"CreateShipment"| S["Shipping service"]
    S -->|"ShipmentCreated/Failed"| G
```

The orchestrator coordinates; each domain service still owns and validates its local data.

## 15. Orchestration Advantages

- Workflow and state transitions are explicit
- Central place for timeout, retry, and compensation policy
- Easier end-to-end audit and status query
- Better for long-running, branching, human-in-the-loop flows
- Services need less knowledge of the full business sequence

## 16. Orchestration Problems

- Coordinator is important infrastructure and must be durable/available
- Poor design can centralize business logic excessively
- Workflow definitions need versioning
- Command/reply contracts add complexity
- Orchestrator can become coupled to every service detail

Keep local invariants inside services; let the orchestrator own cross-service workflow policy.

## 17. Events Versus Commands in a Saga

- **Command:** request one owner to attempt an action, such as `ReserveInventory`.
- **Event:** fact that occurred, such as `InventoryReserved`.

Commands normally have one logical owner. Events may have many subscribers.

Naming a request as a past-tense event hides responsibility. Naming a fact as a command weakens extensibility and audit meaning.

## 18. Correlation and Causation

Each message should support tracing the workflow:

- `messageId`: identity of this message
- `sagaId`: workflow instance
- `correlationId`: end-to-end business/request correlation
- `causationId`: message that caused this message
- `aggregateId` and version
- `step`/attempt where appropriate

These identifiers make retries, duplicates, and event chains explainable.

## 19. Idempotent Steps

Every command and compensation may be delivered more than once.

Examples:

- `ReserveInventory(order-42)` creates one reservation with unique key `order-42`.
- Repeated `ReleaseInventory(order-42)` leaves it released.
- `AuthorizePayment` uses one provider idempotency key per payment attempt.
- Orchestrator ignores an outcome already applied in its current/versioned state.

At-least-once messaging without idempotent steps can reserve or refund twice.

## 20. Timeout Does Not Mean Failure

If payment call times out, three outcomes are possible:

- Payment service never received it.
- It failed.
- It succeeded but reply was lost.

Do not immediately issue an unrelated second payment. Query status by stable operation ID, retry idempotently, or wait for authoritative outcome.

Model `UNKNOWN`/`PENDING_CONFIRMATION` when the external result is ambiguous.

## 21. Retry Policy

Retry only operations whose semantics make replay safe.

Use:

- Stable operation ID
- Exponential backoff and jitter
- Maximum attempts/elapsed time
- Dependency-specific retry budget
- Explicit transient/permanent classification
- Durable next-attempt time

After exhaustion, choose compensation, forward recovery, manual review, or terminal failure based on the step and business risk.

## 22. Compensation Order

Compensations commonly run in reverse dependency order:

```text
Create order
Reserve inventory
Authorize payment
Create shipment fails

Compensate:
Void payment authorization
Release inventory
Cancel order
```

But business semantics decide. Some compensations can run in parallel; others depend on a previous compensation result.

## 23. Compensation Can Fail

Release inventory, refund payment, or cancel shipment can fail or time out.

A production saga therefore needs:

- Durable compensation state
- Idempotent compensation command
- Retry/backoff policy
- Alert and operational ownership
- Manual resolution path
- Audit trail

Do not mark a saga cancelled merely because compensation was requested.

## 24. Forward Recovery

Sometimes completing the workflow is safer than undoing it.

Examples:

- Payment captured and item shipped: complete order records rather than pretend rollback.
- Downstream projection missed an event: replay/update projection.
- Irreversible external action succeeded: reconcile remaining systems around reality.

The saga should model desired real-world outcome, not blindly run compensations.

## 25. Saga Isolation Problem

Sagas do not provide the isolation of one serializable transaction.

Intermediate state may be visible while the saga is running. Other workflows can act on it.

Possible anomalies:

- Two sagas reserve the last item.
- A cancellation races with shipping.
- A price changes after quote but before payment.
- Another operation reads a temporarily reserved resource.

## 26. Isolation Countermeasures

Use domain-specific controls:

- Reservation with expiry
- Optimistic version/conditional update
- Pessimistic lock within one service only
- Semantic lock/status such as `CANCELLATION_PENDING`
- Commutative/idempotent operations
- Re-read/validate before pivot
- Escrow/capacity allocation
- Partition by aggregate for ordered commands

The service owning the resource enforces its local invariant atomically.

## 27. Reservation Pattern

Inventory should not decrement blindly and hope compensation restores it.

Model a reservation:

```text
reservationId = order-42
sku           = sku-10
quantity      = 2
status        = HELD
expiresAt     = 2026-07-14T10:10:00Z
```

Transitions:

```text
HELD -> CONFIRMED
HELD -> RELEASED
HELD -> EXPIRED
```

Unique reservation identity and conditional transitions make retries and races manageable.

## 28. Expiry and Time

Timeout is a business rule, not proof that a remote operation did not happen.

For reservations:

- Store deadline durably.
- Use database/server time consistently where possible.
- Make expiry transition conditional and idempotent.
- Handle a confirmation racing with expiry.
- Publish the resulting fact reliably.

Clock skew and delayed messages mean consumers should use authoritative state/version rather than local wall-clock assumption alone.

## 29. Saga Log

An orchestrated saga store may contain:

```text
saga_id
saga_type
workflow_version
business_key
current_state
state_version
completed_steps
pending_command_id
next_attempt_at
deadline_at
last_error
created_at / updated_at
```

Use optimistic concurrency so two orchestrator workers cannot advance the same saga from the same state simultaneously.

## 30. Reliable Command Publication

The orchestrator has its own dual-write problem:

```text
update saga state + send next command
```

Use an outbox in the orchestrator's database. A reply consumer can use an inbox and update saga state in one local transaction.

Likewise, each participant uses local transaction + outbox for outcome publication.

```mermaid
flowchart LR
    SG[("Saga state + outbox transaction")] --> R["Relay"]
    R --> C["Command"]
    C --> P["Participant local transaction"]
    P --> PO[("Participant outbox")]
    PO --> E["Outcome event"]
    E --> SI[("Saga inbox + state transaction")]
```

## 31. Duplicate and Late Outcomes

The orchestrator may receive:

- Same success twice
- Failure after success
- Success after timeout/compensation began
- Reply from an earlier attempt

Handle using message ID, command/attempt ID, saga state/version, and allowed transition table.

Never let a late message blindly overwrite a newer terminal state.

## 32. Concurrency and Fencing

Only one logical workflow transition should own a saga version at a time.

Use:

- Optimistic update `WHERE version = expected`
- Unique command IDs
- Idempotent transition records
- Lease plus fencing token if a worker owns long-running activity

A lock timeout alone is not enough if an old worker can resume and write after ownership moves.

## 33. Workflow Versioning

Sagas can run for hours or days while deployments change workflow definitions.

Options:

- Persist `workflow_version` and keep old definitions until completion.
- Migrate active state with an explicit tested procedure.
- Make new code able to interpret old state/messages.

Never assume every in-flight saga follows today's step graph.

## 34. Human Intervention

Some cases require operations or business review:

- Payment provider result remains ambiguous
- Refund rejected repeatedly
- Shipment already left after cancellation
- Regulatory/manual approval required

Provide:

- Search by saga/business/correlation ID
- Current state and full action history
- Safe, authorized retry/compensate/complete commands
- Audit of operator identity and reason
- Guarded state transitions, not direct database edits

## 35. End-to-End Order Saga

### Happy path

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant I as Inventory
    participant P as Payment
    participant S as Shipping
    O->>I: ReserveInventory(command-1)
    I-->>O: InventoryReserved
    O->>P: AuthorizePayment(command-2)
    P-->>O: PaymentAuthorized
    O->>S: CreateShipment(command-3)
    S-->>O: ShipmentCreated
    O->>O: Mark saga completed
```

### Payment rejection

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant I as Inventory
    participant P as Payment
    O->>I: ReserveInventory
    I-->>O: InventoryReserved
    O->>P: AuthorizePayment
    P-->>O: PaymentRejected
    O->>I: ReleaseInventory
    I-->>O: InventoryReleased
    O->>O: Cancel order and saga
```

## 36. Saga State Table Example

| Current state | Outcome received | Action | Next state |
|---|---|---|---|
| `ORDER_CREATED` | `InventoryReserved` | Send `AuthorizePayment` | `INVENTORY_RESERVED` |
| `ORDER_CREATED` | `InventoryRejected` | Cancel order | `CANCELLED` |
| `INVENTORY_RESERVED` | `PaymentAuthorized` | Send `CreateShipment` | `PAYMENT_AUTHORIZED` |
| `INVENTORY_RESERVED` | `PaymentRejected` | Send `ReleaseInventory` | `COMPENSATING_INVENTORY` |
| `PAYMENT_AUTHORIZED` | `ShipmentCreated` | Confirm order | `COMPLETED` |
| `PAYMENT_AUTHORIZED` | `ShipmentFailed` | Void payment, then release | `COMPENSATING_PAYMENT` |

Explicit transition tables reduce ambiguous handler logic.

## 37. AWS Example Without Making the Pattern AWS-Specific

One implementation may use:

- AWS Step Functions as durable orchestrator
- SQS for commands and worker buffering
- EventBridge or SNS for domain-event fan-out
- DynamoDB/RDS local state plus transactional outbox approach
- EventBridge/SQS DLQ for exhausted delivery
- CloudWatch metrics/logs and tracing

Step Functions can manage retries, waits, branching, and execution history, but business idempotency, compensation semantics, downstream invariants, and ambiguous external outcomes still require application design.

## 38. When to Use a Saga

Use it when:

- One business workflow spans multiple service-owned transactions.
- Temporary intermediate states are acceptable.
- Business compensations or forward recovery can be defined.
- Workflow progress must survive crashes/outages.
- Strong cross-service ACID atomicity is unavailable or undesirable.

## 39. When Not to Use a Saga

Avoid adding a saga when:

- Work belongs inside one service/database transaction.
- The operation is a simple independent event fan-out.
- A synchronous call plus one local transaction is sufficient.
- The business requires true immediate atomicity that cannot tolerate intermediate state.
- No meaningful compensation/forward recovery exists and the boundary must be redesigned.

Microservices are not a reason to split one invariant across databases unnecessarily.

## 40. Failure Scenarios

### Orchestrator crashes after sending command

Outbox and durable saga state permit retry; participant deduplicates command ID.

### Participant commits but reply is lost

Command retry returns/publishes same outcome without repeating effect.

### Compensation fails

Keep saga in compensation state, retry durably, alert, and expose manual resolution.

### Late success arrives after compensation begins

Transition table and attempt ID decide whether to reconcile, compensate that success, or enter review.

### Two orchestrator workers process same reply

Inbox and optimistic saga-version update allow one transition.

### Workflow deployment changes active saga

Persist workflow version and retain/migrate old definition explicitly.

### Event order changes

Use saga state/version and legal transitions; do not trust arrival order alone.

## 41. Observability

Monitor:

- Sagas started/completed/failed/compensating
- Duration and age by saga type/state
- Number stuck past step deadline
- Step success/error/retry latency
- Compensation attempts/failures
- Unknown/ambiguous external outcomes
- Duplicate/late messages
- Outbox/inbox lag
- Manual-review queue age
- Business outcomes such as reserved-but-unpaid count

Use correlation/saga IDs in logs and traces. Infrastructure health alone cannot reveal business inconsistency.

## 42. Advantages

- Coordinates long-running multi-service workflows
- Preserves service/database autonomy
- Survives process and dependency failure
- Makes compensation and recovery explicit
- Fits asynchronous event-driven systems
- Can provide auditable business progress

## 43. Limitations and New Problems

- Eventual consistency and visible intermediate states
- Complex compensation semantics
- No automatic isolation across services
- Duplicate, late, and out-of-order messages
- Workflow versioning and operational tooling
- Difficult end-to-end testing
- Manual intervention for irreconcilable outcomes

A saga replaces hidden inconsistency with an explicit distributed state machine. That is powerful, but not simple.

## 44. Common Misconceptions

### "Compensation rolls back the database"

No. It is a new semantic transaction and may itself fail.

### "A saga gives ACID across microservices"

No. Local steps may be ACID; the overall workflow is eventually consistent and has weaker isolation.

### "Choreography has no coordinator"

It has no central orchestrator, but coordination is distributed through event rules and service behavior.

### "Timeout means run compensation immediately"

Timeout can mean unknown result. First reconcile using stable operation identity.

### "The broker prevents duplicate business actions"

Delivery may repeat. Each command, transition, and compensation must be idempotent.

## 45. Design Checklist

- Which cross-service business invariant is being coordinated?
- Can the boundary be kept in one local transaction instead?
- What are all states and legal transitions?
- Choreography or orchestration, and who owns the workflow?
- Which steps are compensatable, pivot, retryable, or irreversible?
- What is each semantic compensation?
- What happens if compensation fails?
- How are commands/outcomes made idempotent?
- How are unknown timeout outcomes reconciled?
- Which local invariants prevent saga isolation anomalies?
- What reservation/expiry/version rules exist?
- How are outbox and inbox used at every dual-write boundary?
- How are duplicate, late, and out-of-order replies handled?
- How are workflow definitions versioned?
- Which deadlines and retry budgets apply?
- What is the manual recovery path and audit trail?
- Which business metrics detect stuck/inconsistent state?

## 46. Interview Summary

A saga coordinates a distributed business transaction as durable local transactions plus messages. Successful steps are followed by semantic compensations when later work fails, or by forward recovery after an irreversible pivot. Choreography distributes coordination through events; orchestration uses an explicit durable state machine. Every command, outcome, and compensation must be idempotent; timeouts may be unknown outcomes; outbox/inbox close local dual-write gaps; and service-owned reservations, versions, and conditional transitions address isolation anomalies. Compensation is not rollback and can fail, so retries, audit, workflow versioning, and manual recovery are first-class requirements.

## 47. Popular Interview Questions

### 1. What problem does the saga pattern solve?

Expected answer points:

- Coordinates one business operation across service-owned local transactions.
- Uses eventual consistency and recovery instead of one distributed ACID transaction.

### 2. What is a compensating transaction?

Expected answer points:

- New business action that semantically counteracts a completed step.
- Not a technical rollback and it can fail.

### 3. Choreography versus orchestration?

Expected answer points:

- Choreography reacts through distributed events; simple/decentralized but flow can become hidden.
- Orchestration has explicit coordinator/state; observable but adds central workflow dependency/coupling.

### 4. How do you handle a timeout in a saga?

Expected answer points:

- Timeout is an unknown result, not proof of failure.
- Query/retry using stable idempotency key, then compensate/continue based on authoritative state.

### 5. What if a compensation fails?

Expected answer points:

- Persist compensation state, retry with backoff/idempotency.
- Alert and provide audited manual resolution or forward recovery.

### 6. Does a saga provide isolation?

Expected answer points:

- Not global ACID isolation; intermediate states are visible.
- Use reservations, versions, semantic locks, and conditional writes locally.

### 7. Why use outbox with a saga?

Expected answer points:

- Atomically stores local state change and next message intent.
- Inbox/idempotency handles redelivery at receiver.

### 8. What are pivot and retryable steps?

Expected answer points:

- Pivot is point of commitment/irreversibility.
- After it, prefer idempotent forward retry; before it, compensate on failure.

### 9. How do you handle duplicate or late replies?

Expected answer points:

- Message/attempt ID, inbox, saga state/version, legal transition table.
- Never overwrite newer state based only on arrival order.

### 10. When should you not use a saga?

Expected answer points:

- When invariant fits one service/local transaction or simple request/event.
- When true atomicity is required and no acceptable intermediate/compensating model exists.

