# Inter-Service Communication

## 1. What Inter-Service Communication Is

Inter-service communication is how independently deployed services exchange commands, queries, and events while preserving contracts, security, resilience, and observability.

Two main styles:

- Synchronous request/response
- Asynchronous message/event delivery

A system normally uses both.

## 2. Why It Becomes Difficult

In-process call:

~~~text
function returns value or throws
~~~

Network call:

~~~text
request can be delayed, duplicated, lost, partially processed,
timed out, retried, routed to changing version, or rejected
~~~

The caller cannot infer server outcome solely from whether it received a response.

## 3. Start with Message Semantics

### Query

Ask owner for information:

~~~text
GetInventoryAvailability
~~~

Usually synchronous when caller needs immediate answer.

### Command

Request one owner to act:

~~~text
ReserveInventory
~~~

Can be synchronous or asynchronous.

### Event

Publish a fact:

~~~text
InventoryReserved
~~~

Normally asynchronous with zero or many consumers.

Semantics should drive transport, not the other way around.

## 4. Communication Topologies

### One-to-one request

~~~text
Order -> Inventory
~~~

### Queue command

One logical worker processes each message.

### Publish/subscribe

Many consumers react independently.

### Stream

Ordered partitions and retained event history for processing/replay.

### API composition

Aggregator calls several services and combines.

Each topology has different delivery, ordering, latency, and ownership.

## 5. Synchronous Protocols

### HTTP/REST

- Ubiquitous tooling
- Human/debug friendly
- Good public and internal compatibility
- Text/JSON overhead can be higher

### gRPC

- Strong interface definitions and generated clients
- Efficient binary transport and streaming
- Requires compatible tooling/proxy/browser strategy
- Schema evolution discipline still required

### GraphQL

Commonly client/gateway/BFF query interface; less common as unrestricted service-to-service mesh because cost and ownership can be hidden.

Protocol choice does not solve timeout, retry, authorization, or boundary problems.

## 6. Asynchronous Transports

### Queue

One message handled by one logical consumer group; good for work distribution and buffering.

### Pub/Sub

Each subscription receives a copy; good for independent reactions.

### Event stream

Retains ordered partition logs and supports replay/consumer offsets.

Choose based on:

- Number of consumers
- Retention/replay
- Ordering
- Delivery semantics
- Throughput/latency
- Backpressure
- Operational support

## 7. Contract First

Define:

- Owner and purpose
- Request/message schema
- Meaning and invariants
- Version/compatibility
- Error/failure semantics
- Idempotency/deduplication
- Ordering and consistency
- Authentication/authorization
- Timeouts/retries or retention/DLQ
- SLO and deprecation

Implementation language classes and database entities are not good cross-service contracts.

## 8. Contract Evolution

Prefer additive changes:

- Add optional field
- Add endpoint/event type
- Support old and new readers during migration
- Keep unknown enum/event handling safe

Breaking change:

- New major API/event version
- Adapter/anti-corruption layer
- Measured consumer migration and retirement

Generated clients help type safety but can increase lockstep upgrades if shared as one forced library release.

## 9. Deadlines and Timeouts

Every synchronous call needs a timeout inside the caller's remaining deadline.

~~~text
user deadline 1000 ms
- gateway/network 150
- order work 150
- inventory 250
- payment 300
- margin 150
~~~

Propagate deadlines/cancellation. Independent 1-second timeouts at every hop can create a multi-second chain and continue work after caller gives up.

## 10. Retries

Retry only:

- Known transient failures
- Within a small attempt/time budget
- With exponential backoff and jitter
- When operation is idempotent or keyed

Avoid retry at every layer:

~~~text
client x gateway x service x SDK
~~~

Attempts multiply and can collapse an overloaded dependency.

## 11. Idempotency

Synchronous timeout:

~~~text
server commits -> response lost -> caller retries
~~~

Asynchronous redelivery:

~~~text
consumer commits -> acknowledgement lost -> broker redelivers
~~~

Use:

- Idempotency key for logical commands
- Message/event ID
- Domain uniqueness constraint
- Inbox/dedup record
- Downstream stable key

Transport "exactly once" claims do not remove business idempotency.

## 12. Circuit Breaker, Bulkhead, and Load Shedding

### Circuit breaker

Stops repeated calls to failing dependency and probes recovery.

### Bulkhead

Separate pools/limits so one dependency or tenant cannot exhaust all resources.

### Load shedding

Reject excess work before queues/resources collapse.

### Fallback

Use cached/stale/partial result only when product semantics permit.

These are not substitutes for enough capacity and correct boundaries.

## 13. Avoid Long Synchronous Chains

~~~text
Gateway -> Order -> Inventory -> Pricing -> Tax -> Account
~~~

Problems:

- Latency accumulates.
- Availability multiplies.
- Retries multiply.
- One release affects many paths.
- Debugging and capacity are harder.

Options:

- Aggregate at appropriate owner.
- Replicate reference data.
- Precompute read model.
- Move optional reactions asynchronous.
- Merge services whose logic is too chatty.

## 14. Batch APIs

Replace N calls:

~~~text
GET /products/1
GET /products/2
...
~~~

with:

~~~http
POST /product-queries/by-ids

{"ids":["1","2","3"]}
~~~

Define:

- Maximum items/payload
- Per-item errors
- Ordering
- Authorization
- Deduplication
- Timeout/cost

Batching reduces network overhead but can create oversized expensive requests.

## 15. Service Discovery and Load Balancing

Call logical identity:

~~~text
inventory-service
~~~

not instance IP.

Discovery returns/routs to ready instances. Load balancing considers health, zone, connection reuse, and draining.

Clients need to handle stale DNS/registry/cache endpoints and retry another instance only within idempotency/deadline rules.

## 16. Service Identity and Security

For every internal call:

- Authenticate workload/service identity.
- Authorize caller capability and tenant context.
- Encrypt in transit where threat model requires.
- Use short-lived credentials/certificates.
- Apply least privilege.
- Strip untrusted external identity headers at boundary.

Network location alone is not identity.

User identity delegation should be explicit: forward, exchange, or map claims according to least privilege.

## 17. Service Mesh

A mesh/sidecar/proxy can standardize:

- mTLS/workload identity
- Discovery/load balancing
- Retries/timeouts
- Telemetry
- Traffic routing

It cannot decide:

- Correct service boundary
- Business idempotency
- Which failures are safe to retry
- Domain authorization
- Event schema/ordering

Platform defaults need application semantics and visibility.

## 18. Anti-Corruption Layer

Downstream service may isolate provider model:

~~~mermaid
flowchart LR
    O["Order domain"] --> A["Payment adapter / ACL"]
    A --> P["Payment service/provider contract"]
~~~

Adapter maps:

- Data types and language
- Error categories
- Version differences
- Retry/idempotency rules

This prevents provider details from spreading through the domain.

## 19. Data Transfer

Avoid:

- Returning entire domain objects
- Repeated huge payloads
- Database entities with internal fields
- Sensitive data not needed by consumer

Use purpose-specific DTO/message, pagination, compression, object references, or streaming.

For large files:

~~~text
service returns authorized object reference
consumer streams from object storage
~~~

rather than relaying gigabytes through many services.

## 20. Error Mapping

Synchronous contract distinguishes:

- Invalid request
- Unauthorized/forbidden
- Not found
- Conflict
- Rate limit/overload
- Dependency timeout
- Internal failure

Do not expose one service's database/stack error through every upstream layer.

Async contract distinguishes:

- Reject before enqueue
- Retryable processing failure
- Final business rejection
- Poison message/DLQ
- Partial workflow/pending reconciliation

## 21. Observability

Propagate:

- Trace context
- Request/operation/business IDs
- Version/route
- Safe tenant class where needed

Measure:

- Client and server latency
- Dependency error/timeout/retry
- Queue age and processing time
- Message duplicate/DLQ
- Contract/version use
- Payload bytes
- Business outcome

Trace async producer/consumer with context or span links; measure queue wait separately.

## 22. Testing

- Provider contract tests
- Consumer-driven contracts for critical consumers
- Compatibility/schema checks
- Timeout/retry/idempotency tests
- Dependency failure/slow/partial tests
- Message duplicate/out-of-order tests
- Auth/service identity tests
- Load/fan-out/backpressure tests
- Integrated journey tests

Mocks should reproduce failure and latency semantics, not only happy response shape.

## 23. Real-World Example

Checkout needs:

- Inventory reservation: immediate business decision
- Payment authorization: immediate/pending decision
- Notification: optional reaction
- Analytics: optional reaction

Design:

1. Checkout orchestrator calls Inventory and Payments with deadline/idempotent commands.
2. Commits order state and outbox.
3. Publishes `OrderConfirmed`.
4. Notification and analytics consume independently.
5. Search/catalog reference data is local projection, avoiding per-item calls.
6. Traces link synchronous critical path and async reactions.

## 24. AWS Example

Internal synchronous calls may use ALB, API Gateway private APIs, service discovery/Cloud Map, or EKS Services with HTTP/gRPC. Asynchronous communication may use SQS, SNS, EventBridge, Kinesis, or MSK.

Select based on semantics and operational requirements; do not force all interactions through one AWS product.

## 25. Communication Checklist

- Interaction is query, command, or event.
- Sync/async topology matches required response.
- Contract is business-focused and versioned.
- Deadline, timeout, cancellation, and retry owner are explicit.
- Mutations and consumers are idempotent.
- Long call chains and N+1 traffic are removed.
- Discovery and load balancing use ready logical endpoints.
- Workload and user identity are authenticated/authorized.
- Payload is minimal, bounded, and classified.
- Async ordering/retention/retry/DLQ are documented.
- Metrics/traces/log correlation covers network and queue wait.
- Tests include partial failure, duplicate, and version coexistence.

## 26. Popular Interview Questions

1. **What communication styles do microservices use?**  
   Expected answer points: synchronous request/response and asynchronous queue/pub-sub/stream; queries, commands, events.
2. **HTTP versus gRPC?**  
   Expected answer points: ubiquity/debug/public compatibility versus IDL/generated/binary/streaming; tooling and semantics remain.
3. **How do you make synchronous calls resilient?**  
   Expected answer points: deadline/timeout, limited retry/backoff/jitter, idempotency, breaker, bulkhead, load shedding.
4. **Why avoid long synchronous call chains?**  
   Expected answer points: latency/availability/retry/coupling amplification; read model, async optional work, merge/batch.
5. **How do you evolve service contracts?**  
   Expected answer points: additive compatibility, version for breaking, tests, consumer telemetry, adapters/deprecation.
6. **Why is idempotency needed for both sync and async?**  
   Expected answer points: lost response or acknowledgement creates retries/redelivery; one logical effect.
7. **What can a service mesh solve?**  
   Expected answer points: identity/mTLS, routing/discovery, telemetry, generic resilience; not domain semantics/boundaries.
8. **How should services authenticate each other?**  
   Expected answer points: workload identity, short-lived credential/certificate, TLS, least privilege; not IP trust.
9. **When should you use batch APIs?**  
   Expected answer points: reduce N+1/chattiness; bound size/cost and define per-item errors/order/auth.
10. **What is an anti-corruption layer?**  
    Expected answer points: adapter protecting local domain from external/provider model, errors, and versions.
11. **How do you trace asynchronous communication?**  
    Expected answer points: propagate message context, producer/consumer spans or links, queue wait plus processing.
12. **What should a communication contract document?**  
    Expected answer points: owner/schema/meaning/version, failure, idempotency, ordering, security, timeout or retry/DLQ, SLO.

