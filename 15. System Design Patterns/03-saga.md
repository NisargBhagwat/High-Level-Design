# Saga Pattern

## 1. What a Saga Is

A saga is a durable distributed business workflow composed of local transactions. Each step commits in its owning service; if a later required step fails, the saga executes compensating actions or another explicitly modeled recovery path.

~~~text
Create order -> Reserve inventory -> Authorize payment -> Confirm order
                    |
                    ` failure later -> Release inventory
~~~

A saga provides eventual business consistency, not one cross-service ACID transaction.

## 2. The Problem Before Saga

An order may span:

- Order database
- Inventory database
- Payment provider/database
- Shipping database

No single local transaction owns all state.

A synchronous call chain can report an error but cannot automatically undo already committed remote actions. Timeouts also make outcomes unknown.

The saga pattern records workflow state and coordinates completion, compensation, retry, timeout, and manual resolution.

### Benefits

- Services retain local transaction and data ownership.
- Long-running business workflows avoid global locks and one distributed database transaction.
- Progress, retries, compensation, and manual recovery can be modeled explicitly.

### Costs and New Problems

- Users and services observe intermediate states before the workflow completes.
- Compensation is business logic, can fail, and may not perfectly reverse an action.
- Duplicate messages, unknown timeout outcomes, and isolation anomalies require safeguards.

## 3. Local Transaction Model

Each step:

1. Receives an idempotent command/event.
2. Checks local authoritative state.
3. Commits one local transaction.
4. Records/publishes the result durably.
5. Advances the saga.

Services do not expose their database transaction to a global coordinator.

## 4. Orchestration

A saga orchestrator owns workflow state and sends commands.

~~~mermaid
sequenceDiagram
    participant O as Order saga
    participant I as Inventory
    participant P as Payment
    O->>I: ReserveInventory
    I-->>O: InventoryReserved
    O->>P: AuthorizePayment
    P-->>O: PaymentRejected
    O->>I: ReleaseInventory
    I-->>O: InventoryReleased
    O->>O: Mark order rejected
~~~

**Advantages**

- Explicit status and next action
- Central timeout/compensation logic
- Easier support and debugging
- Good for complex required workflow

**Costs**

- Orchestrator can accumulate too much domain logic.
- More durable state and commands.
- Coordinator availability/scale must be designed.

The orchestrator owns process logic; participants still own their domain rules.

## 5. Choreography

Services react to events:

~~~text
OrderCreated
 -> InventoryReserved
 -> PaymentAuthorized
 -> OrderConfirmed
~~~

**Advantages**

- Decentralized and easy for simple independent reactions
- No central workflow service

**Costs**

- Workflow is hidden across consumers.
- Cycles/event storms are easier.
- Timeout and compensation ownership is unclear.
- Support cannot easily answer "where is order 42?"

Use choreography for small, well-understood flows. Prefer orchestration when required steps, deadlines, compensations, and support visibility grow.

## 6. Compensation Is Not Rollback

Database rollback erases an uncommitted local change.

Compensation is a new committed business action:

~~~text
Reserve 3 units -> Release reservation
Authorize payment -> Void authorization or issue refund
Book shipment -> Cancel shipment if still possible
~~~

Compensation may:

- Fail and need retry
- Be only partially reversible
- Cost money
- Require approval
- Become impossible after time/state changes

Model its business semantics explicitly.

## 7. Step Categories

### Compensatable transaction

Can be semantically undone, such as reserving inventory.

### Pivot transaction

Point after which the saga is committed to completion and earlier work may not be reversible, such as handing a parcel to a carrier.

### Retryable transaction

After pivot, remaining steps should eventually succeed through retry/manual repair, such as recording shipment notification.

Identifying the pivot clarifies whether failure triggers compensation or forward completion.

## 8. Saga State Machine

~~~mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> INVENTORY_RESERVED
    INVENTORY_RESERVED --> PAYMENT_AUTHORIZED
    PAYMENT_AUTHORIZED --> CONFIRMED
    INVENTORY_RESERVED --> COMPENSATING: payment rejected/timeout resolved as failure
    COMPENSATING --> REJECTED: inventory released
    COMPENSATING --> MANUAL_REVIEW: compensation exhausted
    CONFIRMED --> [*]
    REJECTED --> [*]
~~~

Persist:

- Saga/workflow ID
- Business entity/tenant
- Current state/version
- Completed steps and operation IDs
- Deadlines
- Attempt counts/errors
- Compensation progress
- Correlation/causation IDs
- Manual-review reason

## 9. Timeouts and Unknown Outcomes

Payment timeout can mean:

- Request never arrived.
- Provider rejected it.
- Provider authorized, response was lost.
- Provider is still processing.

Do not immediately compensate/retry with a new identity.

Use:

- Stable idempotency key/provider operation ID
- Status query
- Delayed reconciliation
- Bounded retry
- Manual review for unresolved cases

Timeout is uncertainty, not proof of failure.

## 10. Idempotency

Every saga command and compensation may be redelivered.

Examples:

~~~text
ReserveInventory(sagaId, stepId)
ReleaseInventory(sagaId, reservationId)
AuthorizePayment(sagaId, paymentAttemptId)
~~~

Participant stores operation key and outcome with its domain update in one local transaction.

Same key/different payload is rejected. Duplicate compensation returns the already completed result.

## 11. Durable Messaging and Outbox

Unsafe:

~~~text
commit reservation -> crash before publishing InventoryReserved
~~~

Use a transactional outbox so local state and result/publication intent commit together.

The orchestrator also persists:

- State transition
- Outgoing command/outbox record

atomically where possible. Otherwise a crash can lose the next step.

## 12. Isolation Anomalies

Sagas lack global isolation. Other workflows can observe intermediate state.

Examples:

- Inventory is reserved while payment pending.
- Customer changes address while order confirmation uses old address.
- Two sagas compete for a limited resource.
- A read sees order pending and takes another action.

Mitigations:

- Semantic lock/status such as `PENDING_PAYMENT`
- Reservation with expiry
- Version/optimistic concurrency
- Commutative operations
- Re-read authoritative state before pivot
- Business constraint and reconciliation

Do not hide intermediate states; model which actions are permitted.

## 13. Retries

Classify:

- Transient infrastructure error: backoff/jitter retry.
- Business rejection: do not retry unchanged command.
- Unknown outcome: query/reconcile with same operation ID.
- Permanent invalid data: quarantine/manual resolution.
- Compensation failure: durable retry/escalation.

Cap automatic attempts and retry rate. Infinite retries can hold resources forever.

## 14. Workflow Deadlines

Define:

- Step timeout
- Overall business deadline
- Reservation expiry
- Maximum pending age
- Compensation deadline
- Manual escalation SLO

A workflow can live longer than a trace or process. Timers must be durable and recover after restart.

## 15. Choreography vs Orchestration Decision

| Dimension | Choreography | Orchestration |
|---|---|---|
| Flow visibility | Distributed | Explicit state machine |
| Coupling | Event semantic coupling | Commands to participants |
| Adding optional reaction | Easy | Usually unnecessary in orchestrator |
| Complex timeout/compensation | Hard | Centralized |
| Failure debugging | Harder | Easier status |
| Central logic risk | Lower | Orchestrator can become large |

Use events for optional reactions even when a saga orchestrates required steps.

## 16. Saga vs Two-Phase Commit

### Two-phase commit

Coordinates prepared participants for atomic commit/abort. Stronger atomicity when all systems support it, but can hold resources and reduce availability.

### Saga

Commits local transactions independently and compensates later. Better autonomy/long workflows, but intermediate states and compensation complexity.

Do not reject 2PC as universally impossible. Choose based on participants, latency, availability, correctness, and operational support.

## 17. Saga vs Workflow Engine

Saga is a consistency/workflow pattern. A workflow engine is an implementation tool that may provide:

- Durable state
- Timers/retries
- Activity execution
- History
- Human tasks

Using Step Functions, Temporal, or another engine does not make steps idempotent or compensations correct automatically.

## 18. Observability and Support

Expose:

- Saga state and age
- Current/failed step
- Attempts and next retry
- Compensation state
- Participant operation IDs
- Business/entity ID
- Manual action

Metrics:

- Started/completed/rejected/compensated
- Duration percentiles
- Stuck by state
- Retry/compensation/manual-review rate
- Reservation expiry
- Reconciliation mismatch

Never require operators to infer state solely from scattered logs.

## 19. Reconciliation

Periodic process compares:

~~~text
order state
inventory reservation
payment provider state
shipment state
~~~

It identifies:

- Missing transition
- Stuck pending
- Payment authorized but order rejected
- Reservation not released
- Duplicate effect

Reconciliation issues idempotent repairs or creates manual cases. It is the final defense against rare failure combinations.

## 20. Testing

- Happy workflow
- Every step business rejection
- Timeout before/after participant commit
- Duplicate/out-of-order result
- Orchestrator crash at every transition
- Outbox/broker outage
- Compensation duplicate/failure
- Reservation expiry
- Concurrent sagas/isolation anomaly
- Pivot and forward recovery
- Manual resolution and reconciliation
- Old/new message/workflow versions

State-machine/model-based testing is valuable because combinations grow rapidly.

## 21. E-Commerce Example

Checkout saga:

1. Create `PENDING` order.
2. Reserve inventory for 10 minutes.
3. Authorize payment using checkout idempotency key.
4. Confirm order (pivot).
5. Capture/fulfill according to business model.
6. Publish confirmed event for optional notification/analytics.

If payment is rejected:

1. Release inventory.
2. Mark order `REJECTED`.

If payment outcome is unknown, reconcile before release so an authorized payment is not orphaned.

## 22. AWS Example

Possible implementation:

- AWS Step Functions as orchestrator
- Lambda/ECS/EKS services as participants
- DynamoDB/Aurora for saga and participant state
- SQS for commands, EventBridge/SNS for results/events
- Transactional outbox/CDC for local publication
- EventBridge Scheduler or workflow timers for deadlines

Each service still needs idempotency, local transactions, authorization, and reconciliation.

## 23. Common Mistakes

- Calling compensation a rollback
- No durable saga state
- Timeout treated as definitive failure
- Non-idempotent commands/compensations
- Orchestrator writes participant databases
- Choreography with no workflow visibility
- Optional notifications placed in required saga
- Infinite retry and no manual state
- No pivot concept
- Intermediate states allow invalid user actions
- Outbox omitted
- No reconciliation

## 24. Saga Checklist

- Workflow truly spans independent local transaction owners.
- Required and optional reactions are separated.
- Orchestration/choreography choice is explicit.
- Saga state, version, deadlines, and steps are durable.
- Every command/result/compensation is idempotent.
- Unknown outcomes use status/reconciliation, not blind duplicate action.
- Compensations reflect real business reversibility.
- Pivot and post-pivot forward recovery are defined.
- Intermediate-state isolation rules/reservations are modeled.
- State transition and outgoing message use outbox/atomic intent.
- Stuck/manual/reconciliation operations have SLO and owner.
- Crash, duplicate, timeout, compensation, and version skew are tested.

## 25. Popular Interview Questions

1. **What is the Saga pattern?**  
   Expected answer points: durable sequence of local transactions with compensation/forward recovery for cross-service business consistency.
2. **Does a saga provide ACID atomicity?**  
   Expected answer points: no global atomicity/isolation; local commits and eventual consistency with visible intermediate state.
3. **Choreography versus orchestration?**  
   Expected answer points: event reactions/distributed flow versus explicit coordinator/state/timers/commands; autonomy versus visibility/control.
4. **Why is compensation not rollback?**  
   Expected answer points: new committed business action that may fail or be incomplete/costly; original history/effects existed.
5. **How do you handle a timeout?**  
   Expected answer points: outcome unknown, same idempotency/operation ID, query/reconcile, bounded retry before compensate.
6. **What is a pivot transaction?**  
   Expected answer points: point after which saga commits to completion; earlier compensatable, later retry/forward completion.
7. **How do you make saga steps reliable?**  
   Expected answer points: local transaction, idempotency, outbox, durable state/timer, retry classification, reconciliation.
8. **What isolation problems can sagas have?**  
   Expected answer points: intermediate state observed/concurrent workflows; semantic lock/status, reservation, version, recheck.
9. **Saga versus two-phase commit?**  
   Expected answer points: local commits/compensation/autonomy versus coordinated atomic prepare/commit with resource/availability coupling.
10. **What should the orchestrator own?**  
    Expected answer points: process state/sequence/deadlines, not participant domain data/rules.
11. **How do you debug a saga?**  
    Expected answer points: queryable durable status/step/age/attempt/operation IDs, traces/logs and reconciliation.
12. **When should you avoid a saga?**  
    Expected answer points: one local transaction can own invariant, simple optional fanout, or workflow cannot define valid compensation/forward semantics.
