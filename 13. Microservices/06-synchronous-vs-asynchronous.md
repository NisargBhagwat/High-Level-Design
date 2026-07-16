# Synchronous vs Asynchronous Communication

## 1. Core Difference

### Synchronous communication

The caller waits for a response from the receiver before it can continue the current interaction.

~~~text
Order -> Inventory: reserve?
Inventory -> Order: reserved / rejected
~~~

### Asynchronous communication

The sender durably sends a message/event and continues without waiting for receiver completion.

~~~text
Order -> broker: OrderConfirmed
Notification consumes later
~~~

This is an architecture distinction, not just whether a programming language uses `async/await`.

## 2. Async I/O Is Not Async Architecture

Node.js code:

~~~javascript
const response = await inventoryClient.reserve(command);
~~~

may use nonblocking I/O, but the business interaction is synchronous because the order flow waits for Inventory's response.

Architecture question:

~~~text
Must sender and receiver be available and complete together?
~~~

## 3. Synchronous Advantages

- Immediate answer
- Simple mental model
- Natural query semantics
- Easy validation/error propagation
- Stronger freshness
- Easier interactive user flow
- Fewer intermediate states

Use when the caller cannot proceed without the answer.

## 4. Synchronous Costs

- Temporal coupling: receiver must be available now.
- Latency adds across dependencies.
- Long call chains multiply failure probability.
- Traffic bursts immediately reach receiver.
- Caller consumes in-flight resources while waiting.
- Retries can amplify load.
- Provider deployment/outage affects callers.

Timeouts are normal outcomes in distributed systems, not exceptional edge cases.

## 5. Asynchronous Advantages

- Sender and receiver availability are decoupled.
- Queue buffers finite bursts.
- Consumer scales independently.
- One event can have many subscribers.
- Workflows can be checkpointed/retried.
- User-facing response can avoid optional downstream latency.
- Retained streams can support replay/projections.

These depend on durable broker/publication, not in-memory fire-and-forget.

## 6. Asynchronous Costs

- Eventual consistency
- Queue delay/backlog
- Duplicate and out-of-order delivery
- Harder end-to-end debugging
- Operation state and reconciliation
- Retry/DLQ/poison-message operations
- Event schema governance
- More storage and infrastructure
- User experience must represent pending state

Async moves waiting from an open call into durable state and queues; it does not remove work.

## 7. Decision by Business Need

Use synchronous when:

- Caller needs data/decision immediately.
- Work reliably fits deadline.
- Freshness is important.
- Failure must be returned now.
- Interaction is a query.

Use asynchronous when:

- Work is long-running.
- Burst buffering is needed.
- Receiver can be temporarily unavailable.
- Reaction is optional/independent.
- Multiple consumers need the fact.
- Eventual completion is acceptable.

Use hybrid for most real workflows.

## 8. Temporal Coupling

Synchronous:

~~~text
A is available only if required B is available now.
~~~

Async:

~~~text
A can accept/publish while B is unavailable,
provided broker/storage has capacity and later completion is acceptable.
~~~

Async still has coupling:

- Schema/semantic coupling
- Broker availability
- Queue retention/capacity
- Eventual business dependency

It reduces runtime temporal coupling; it does not eliminate all coupling.

## 9. Availability Multiplication

If a synchronous request requires five independent services, each 99.9% available:

~~~text
combined idealized availability = 0.999 ^ 5 ~= 99.5%
~~~

This simplified calculation assumes independence and equal measurement windows; real failures are often correlated.

Optional calls should not all be required for success. Use degradation, cached data, or asynchronous reactions.

## 10. Latency and Critical Path

Serial:

~~~text
Order 50 ms + Inventory 150 + Payment 300 = at least ~500 ms
~~~

Parallel independent calls:

~~~text
Inventory 150 and Fraud 200 in parallel -> critical part ~200 ms
~~~

Async optional work:

~~~text
Notification/analytics do not block user response
~~~

Only parallelize independent work; parallel fan-out increases downstream load and tail probability.

## 11. Timeout Does Not Mean Failure

~~~mermaid
sequenceDiagram
    participant O as Order
    participant P as Payment
    O->>P: Authorize, key K
    P->>P: Commit authorization
    P--xO: Response lost
    Note over O: Outcome unknown
    O->>P: Query/retry with K
~~~

Use idempotency, status query, provider operation ID, and reconciliation. Blind retry with a new identity can duplicate effect.

## 12. Queue Does Not Mean Completion

Successfully publishing a command means:

~~~text
message accepted by broker
~~~

not:

~~~text
business action succeeded
~~~

Expose operation state or completion event/webhook when caller needs final outcome.

## 13. Hybrid Order Workflow

~~~mermaid
flowchart LR
    C["Client"] --> O["Order/checkout orchestrator"]
    O -->|"Sync: reserve"| I["Inventory"]
    O -->|"Sync: authorize"| P["Payment"]
    O --> D[("Order state + outbox")]
    D --> B["Event broker"]
    B --> N["Notification"]
    B --> A["Analytics"]
    B --> F["Fulfillment"]
~~~

Why:

- Inventory/payment decisions affect immediate acceptance.
- Notification/analytics need not block.
- Fulfillment can start after durable confirmation.

If payment can remain pending, it too may become asynchronous with explicit pending order state.

## 14. Asynchronous Command

~~~text
Report API -> queue: GenerateReport
~~~

Contract:

- 202 accepted operation
- Idempotency key
- Operation ID/status
- Queue retry and DLQ
- Worker idempotency
- Completion event/webhook
- Cancellation/retention

Do not return 200 success before the business result exists.

## 15. Events vs Commands

Command:

~~~text
ReserveInventory
~~~

- Imperative
- One logical owner
- May be accepted/rejected

Event:

~~~text
InventoryReserved
~~~

- Past-tense fact
- Zero or many subscribers
- Producer should not direct each reaction

Using an event bus as remote procedure calls with reply topics can recreate synchronous coupling with more complexity.

## 16. Choreography vs Orchestration

### Choreography

Services react to events:

~~~text
OrderCreated -> InventoryReserved -> PaymentAuthorized -> OrderConfirmed
~~~

**Pros:** local autonomy, no central coordinator.  
**Cons:** workflow hidden across consumers, loops/coupling, hard status.

### Orchestration

Workflow coordinator sends commands and records state.

**Pros:** visible state/control, timeout/compensation.  
**Cons:** coordinator can become coupled/central; must not own all domain rules.

Use orchestration for important multi-step workflows needing explicit progress/recovery.

## 17. Backpressure

Synchronous:

- Limit concurrency/queues.
- Return 429/503 quickly.
- Propagate deadline.

Asynchronous:

- Broker stores finite backlog.
- Monitor oldest age.
- Scale consumers within downstream capacity.
- Throttle/reject producers when recovery objective is threatened.

An unbounded queue turns overload into delayed failure and storage exhaustion.

## 18. Ordering

Synchronous call sequence does not guarantee commit order under retries/concurrency.

Async options:

- No ordering for independent jobs.
- Per-entity/partition ordering.
- Sequence/version and conditional transitions.
- Global order only when truly required.

Ordering lowers parallelism and can create hot partitions.

## 19. Error Handling

Synchronous:

- Return status/error now.
- Caller decides retry/fallback.
- Unknown timeout needs idempotency/status.

Asynchronous:

- Retry transient processing.
- Send poison/final failures to DLQ/failed state.
- Publish terminal business outcome.
- Reconcile stuck/pending workflows.

DLQ is not automatic recovery. It requires ownership and replay policy.

## 20. Testing

Synchronous:

- Slow/unavailable dependency
- Timeout/cancellation
- Retry/idempotency
- Partial fan-out
- Version compatibility

Asynchronous:

- Duplicate/out-of-order/missing messages
- Queue backlog
- Worker crash before acknowledgement
- Retry/DLQ/replay
- Event schema compatibility
- Final state/reconciliation

## 21. Observability

Synchronous:

- Client/server spans
- Dependency latency/errors/retries
- Deadline and critical path

Asynchronous:

- Producer and consumer spans/links
- Publish time
- Queue wait/oldest age
- Processing duration
- Attempts/DLQ
- End-to-end operation time

HTTP acceptance rate or queue publish rate is not business completion rate.

## 22. Decision Matrix

| Requirement | Sync | Async |
|---|---|---|
| Immediate fresh query | Strong fit | Poor fit |
| Long work | Timeout risk | Strong fit |
| Burst buffering | Direct pressure | Queue can buffer |
| Receiver downtime | Caller fails/degrades | Message waits |
| Immediate final error | Natural | Later status/event |
| Multiple subscribers | Repeated calls | Pub/sub |
| Strong immediate consistency | Easier within owner | Eventual/workflow |
| Operational simplicity | Simpler | More infrastructure/state |

## 23. Common Mistakes

- Equating `async/await` with asynchronous architecture
- Making every service call synchronous
- Making every interaction event-driven
- Fire-and-forget without durable publication
- Treating enqueue as business success
- Returning no operation status
- Request-reply over broker for simple immediate query
- Retrying non-idempotent commands
- Ignoring queue age and DLQ
- Assuming event order

## 24. AWS Example

Synchronous internal communication may use HTTP/gRPC through ALB, API Gateway, or EKS Services. Async commands/events may use SQS, SNS, EventBridge, Kinesis, or MSK; Step Functions can coordinate explicit workflows.

The key decision is whether the sender waits for receiver completion and what business state represents pending/failure.

## 25. Communication Decision Checklist

- Caller needs immediate answer or can represent pending.
- Work fits end-to-end deadline.
- Receiver downtime behavior is defined.
- Burst/backpressure requirement is known.
- Consistency/freshness requirement is explicit.
- Required vs optional reactions are separated.
- Sync calls have deadline, retry budget, idempotency, fallback.
- Async publication is durable and consumers idempotent.
- Completion/error/cancellation is observable to caller.
- Ordering and partitioning are minimal.
- Queue recovery/DLQ/reconciliation has owner.
- End-to-end business outcome is measured.

## 26. Popular Interview Questions

1. **Synchronous versus asynchronous communication?**  
   Expected answer points: caller waits for receiver response versus durable send and later processing; temporal coupling.
2. **Is `async/await` asynchronous architecture?**  
   Expected answer points: no; nonblocking I/O implementation; caller may still wait for business response.
3. **When should microservices communicate synchronously?**  
   Expected answer points: immediate query/decision, fresh answer, bounded deadline, direct failure needed.
4. **When should they communicate asynchronously?**  
   Expected answer points: long/bursty, receiver downtime, multiple reactions, optional work, eventual completion.
5. **What does async solve and create?**  
   Expected answer points: temporal decoupling/buffering/scaling; eventual consistency, duplicates, ordering, queues, debugging.
6. **Why does synchronous fan-out reduce reliability?**  
   Expected answer points: all required dependencies available; latency/tail and failure probabilities compound.
7. **Does successful queue publish mean operation succeeded?**  
   Expected answer points: no; only accepted for delivery; operation status/completion event needed.
8. **How do you handle timeout after payment commits?**  
   Expected answer points: unknown outcome; stable idempotency key, status query, provider ID, reconciliation.
9. **Choreography versus orchestration?**  
   Expected answer points: distributed event reactions versus explicit coordinator/state; visibility/coupling trade-offs.
10. **How is backpressure handled in sync and async?**  
    Expected answer points: concurrency/quick reject/deadline versus finite queue/age/scaling/admission.
11. **Why not make every interaction asynchronous?**  
    Expected answer points: immediate queries/errors, pending UX, eventual state and operational complexity.
12. **What should be measured for async workflows?**  
    Expected answer points: publish, queue wait/age, processing, retries/DLQ, terminal business outcome/end-to-end time.

