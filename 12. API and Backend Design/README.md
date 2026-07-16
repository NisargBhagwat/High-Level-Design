# API and Backend Design for High-Level System Design

An API is a long-lived contract between independently changing systems. Good backend design makes that contract bounded, compatible, secure, retry-safe, observable, and honest about when work is complete.

This module starts after basic REST/HTTP concepts. It focuses on the design decisions interviewers probe when an API grows beyond one client and one server.

AWS services appear only as examples; the principles are cloud-neutral.

## 1. Learning Path

### Stage 1: Evolve and Traverse the Contract

1. [API Versioning](./01-api-versioning.md)
2. [Pagination](./02-pagination.md)
3. [Cursor Pagination](./03-cursor-pagination.md)

Learn compatibility, deprecation, bounded collections, stable ordering, offset trade-offs, keyset queries, opaque tokens, and mutation behavior.

### Stage 2: Protect the Request and Response Boundary

4. [Idempotency Keys](./04-idempotency-keys.md)
5. [Request Validation](./05-request-validation.md)
6. [Response Compression](./06-response-compression.md)
7. [API Rate Limits](./07-rate-limits.md)

Learn how to prevent duplicate effects, reject unsafe work early, reduce transfer cost, and enforce fairness without confusing quotas, rate, concurrency, and load shedding.

### Stage 3: Compose Backends

8. [API Gateway](./08-api-gateway.md)
9. [Backend for Frontend Pattern](./09-bff-pattern.md)

Learn the difference between a shared perimeter and client-specific orchestration, plus where authentication, authorization, aggregation, transformation, caching, and business logic belong.

### Stage 4: Deliver and Complete Work Asynchronously

10. [Webhooks](./10-webhooks.md)
11. [Asynchronous APIs](./11-async-apis.md)

Learn at-least-once delivery, signatures, retries, ordering, operation resources, polling/callbacks, cancellation, outbox, queues, and reconciliation.

## 2. API Design Mental Model

For every API operation, answer:

| Question | Contract decision |
|---|---|
| Who is calling? | Identity, client type, tenant, trust boundary |
| What are they requesting? | Resource/command, schema, semantics |
| How much work? | Size, page, cost, concurrency, rate |
| Can it be retried? | Safe/idempotent behavior, key, deadline |
| When is it complete? | 2xx final, 202 operation, event/webhook |
| What can change? | Version, compatibility, deprecation |
| How can it fail? | Stable status/code, retryability, partial behavior |
| Who owns the rule? | Gateway, BFF, domain service, database, worker |
| How is it observed? | Request, operation, event, business outcome |

The API shape is only one part. The behavior under retry, mutation, overload, and failure is the real distributed contract.

## 3. Evolution from a Simple Backend

### Level 0: one client calls one server

~~~text
client -> server -> database
~~~

Simple synchronous JSON works.

**Problem:** unbounded lists, malformed input, timeout ambiguity, and direct coupling emerge as traffic and clients grow.

### Level 1: bounded stable HTTP contract

Add validation, pagination, error format, size limits, and idempotency for risky mutations.

**Solves:** protects one API operation.  
**New problem:** clients deploy independently and contract changes become difficult.

### Level 2: version and lifecycle governance

Add compatibility policy, adapters, consumer telemetry, and deprecation.

**Solves:** controlled evolution.  
**New problem:** many services expose inconsistent boundary concerns.

### Level 3: gateway and client-specific backends

Gateway centralizes perimeter policy; BFFs adapt for materially different clients.

**Solves:** stable entry, topology hiding, client optimization.  
**New problem:** extra hops, shared blast radius, fan-out, and ownership.

### Level 4: asynchronous operations and outbound delivery

Add durable operation state, queues, outbox, webhooks, retries, DLQ, and reconciliation.

**Solves:** long work, bursts, and availability decoupling.  
**New problem:** eventual completion, duplicate delivery, ordering, retention, and workflow observability.

### Level 5: governed API platform

Contracts as code, compatibility checks, SDKs, developer portal, usage/ownership, SLOs, security policy, and retirement automation.

The goal is not maximum abstraction. Add each level when the previous limitation appears.

## 4. End-to-End Request Path

~~~mermaid
flowchart LR
    C["Client"] --> E["CDN / WAF / edge"]
    E --> G["API gateway"]
    G --> B["BFF or public API adapter"]
    B --> S["Domain service"]
    S --> D[("Database / cache")]
    S --> Q["Queue / event broker"]
    Q --> W["Worker"]
    W --> R[("Result / object storage")]
    W --> H["Webhook / notification"]
~~~

Responsibilities:

- **Edge:** network/abuse protection and public cache where valid.
- **Gateway:** stable perimeter, routing, auth validation, coarse policy.
- **BFF:** one client experience's composition and representation.
- **Domain service:** business rules, resource authorization, workflow ownership.
- **Database:** atomic constraints and durable state.
- **Queue/worker:** delayed work, retries, backpressure, idempotent effects.
- **Webhook/status:** communicate eventual outcome and support reconciliation.

## 5. API Contract Inventory

A complete contract includes:

~~~text
identity and authorization
method, path, headers, query
request content type, schema, size
normalization and semantic rules
idempotency and retry behavior
response schema, status, error codes
pagination/order/filter semantics
rate/quota/concurrency policy
consistency and freshness
timeout/deadline and completion meaning
version/deprecation
webhook/event schema and delivery guarantees
privacy, retention, and observability
~~~

Changing any of these can break a client even if JSON field names remain unchanged.

## 6. API Versioning Decision Framework

1. Is the change truly incompatible?
2. Can an optional additive field/endpoint bridge migration?
3. Does field meaning, unit, order, status, side effect, or auth change?
4. Which consumers and versions are active?
5. Can version-specific mapping stay at the boundary?
6. How long will old behavior be supported?
7. How will event/webhook history identify old schemas?

Choose one primary strategy:

| Strategy | Best property | Main cost |
|---|---|---|
| Path `/v2` | Visibility/routing/tool simplicity | URI changes and cloned APIs |
| Header/media type | Stable resource URI | Cache/tooling/debug complexity |
| Date/account pin | Stable contract snapshots | Many versions and unclear severity |
| Capability flag | Optional orthogonal feature | Combination/test explosion |

Do not make unversioned clients silently follow a moving latest contract.

## 7. Pagination Decision Framework

~~~mermaid
flowchart TD
    P["Large collection"] --> J{"Need arbitrary page jump?"}
    J -->|"Yes"| O["Page/offset with bounded range and measured deep cost"]
    J -->|"No"| M{"Frequently changing or very large?"}
    M -->|"Yes"| C["Cursor/keyset with stable unique order"]
    M -->|"No"| O
    C --> S{"Need a fixed complete dataset?"}
    S -->|"Yes"| X["Snapshot/high-water mark or async export"]
    S -->|"No"| L["Document live cursor mutation semantics"]
~~~

Universal rules:

- Bound default and maximum page size.
- Define deterministic total order.
- Use a unique immutable tie-breaker.
- Bind filter/order/tenant/version to navigation token.
- Decide exact, approximate, or absent total count.
- Apply authorization before pagination.
- Use asynchronous export for huge complete datasets.

## 8. Offset and Cursor Summary

| Dimension | Offset/page | Cursor/keyset |
|---|---|---|
| Direct jump | Easy | Usually unavailable |
| Deep traversal | Often increasingly expensive | Index-friendly |
| Inserts/deletes | Can shift and duplicate/skip | More stable continuation |
| Implementation | Simple | Token, index, expiry, scope |
| Snapshot | Separate design | Separate design/high-water token |
| Best fit | Small/stable/admin pages | Large/live feeds and APIs |

Cursor does not automatically mean snapshot or exactly-once traversal. Mutable sort keys can still move items.

## 9. Safe Mutation Flow

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    C->>A: POST + idempotency key K
    A->>D: Reserve scoped K with request hash
    D-->>A: Owner / existing outcome
    A->>D: Commit effect + outcome atomically
    D-->>A: Success
    A--xC: Response may be lost
    C->>A: Retry same K and request
    A-->>C: Replay original outcome
~~~

Requirements:

- Key is created before first attempt.
- Scope includes identity/tenant and operation.
- Request fingerprint detects changed payload.
- Unique reservation handles concurrent retries.
- Effect and outcome are atomic where possible.
- External effects use downstream idempotency and reconciliation.
- TTL exceeds every retry/redelivery window.

Idempotency handles duplicate attempts; it does not authenticate the caller or create exactly-once network delivery.

## 10. Validation Layers

| Layer | Example | Typical owner |
|---|---|---|
| Transport | method, media, body/header size | Edge/gateway/service |
| Syntax | valid JSON/UTF-8 | Parser/framework |
| Schema | required/type/range/unknown fields | Contract/service |
| Semantic | start before end, valid currency | Domain service |
| Authorization | caller may act on resource | Domain service |
| State invariant | inventory nonnegative | Service + atomic database |
| Persistence | unique/foreign/check constraint | Database |

Reject expensive malformed input early, but do not duplicate changing domain rules into gateway configuration.

Stable errors should include correct HTTP status, machine code, safe field path/details, and trace/reference ID without stack traces, SQL, secrets, or sensitive existence leaks.

## 11. Response Efficiency

Before compression:

- Select only required fields.
- Paginate.
- Avoid repeated nested objects.
- Move large artifacts to object storage.
- Cache/precompute where semantics allow.

Then negotiate compression for eligible payloads:

~~~text
client Accept-Encoding
-> server chooses supported coding
-> Content-Encoding + Vary: Accept-Encoding
~~~

Measure transferred bytes, CPU, p99, and throughput. Maximum compression ratio is not the same as minimum end-to-end latency.

Do not recompress JPEG/video/archive content, delay SSE through buffering, or accept compressed request bodies without decompressed-size limits.

## 12. Rate, Quota, and Overload Controls

| Control | Protects |
|---|---|
| Rate limit | Sustained requests/cost over time |
| Burst bucket | Short surge allowance |
| Long quota | Plan/billing usage |
| Concurrency limit | Simultaneous expensive work |
| Size limit | Per-request resource use |
| Load shedding | Current saturated system |
| Queue/admission | Finite delayed work |

The API gateway can reject broad excess traffic before backend work. The domain service still protects expensive operations, databases, providers, and internal paths.

Clients need 429/503 distinction, Retry-After where useful, backoff with jitter, deadline, and idempotency.

## 13. Rate-Limit Algorithm Summary

| Algorithm | Strength | Weakness |
|---|---|---|
| Fixed window | Simple and cheap | Boundary double burst |
| Sliding log | Precise rolling window | Per-request storage |
| Sliding counter | Efficient rolling approximation | Approximation |
| Token bucket | Sustained rate plus burst/cost | Atomic distributed state |
| Leaky bucket | Smooth downstream rate | Queue latency/full queue |

Distributed choices:

- Strong central decision: consistent but adds dependency/latency.
- Regional/local decision: available/fast but overshoots globally.
- Hybrid token leases: reduces central calls but needs bounded-overshoot design.

## 14. Gateway, BFF, and Domain Ownership

| Concern | Gateway | BFF | Domain service |
|---|---|---|---|
| Public TLS/routing | Primary | No | No |
| Token validation | Primary/coarse | May consume context | Defense/domain needs |
| Resource authorization | No | No | Primary |
| Broad rate/size policy | Primary | Optional local | Domain protection |
| Client screen aggregation | Limited/universal | Primary | Reusable domain APIs |
| Client response shaping | Limited | Primary | Domain representation |
| Business invariant | No | No | Primary |
| Durable workflow | No | No | Primary |
| Database constraint | No | No | Storage boundary |

The same deployment can contain multiple roles in a small system, but the conceptual boundary prevents accidental coupling.

## 15. When to Use a BFF

Use when mobile/web/device requirements materially differ in:

- Payload and round trips
- Failure/degradation
- Caching
- Authentication/session model
- Release ownership
- Screen/journey aggregation

Do not create one BFF per page. Do not use a BFF that only proxies. If clients have the same needs, a shared API/gateway or governed GraphQL layer may be enough.

## 16. Synchronous vs Asynchronous Decision

~~~mermaid
flowchart TD
    R["Request"] --> F{"Can final work reliably finish within client deadline?"}
    F -->|"Yes"| S["Synchronous final response"]
    F -->|"No"| A{"Can system durably accept work now?"}
    A -->|"No"| E["Reject with actionable error"]
    A -->|"Yes"| O["202 + operation resource"]
    O --> N{"How will client learn completion?"}
    N --> P["Polling with backoff"]
    N --> W["Signed webhook"]
    N --> C["SSE / WebSocket notification"]
    P --> G["Status resource remains recovery source"]
    W --> G
    C --> G
~~~

Async is appropriate for long, bursty, scheduled, or independently scalable work. It is not a cure for an inefficient request that should be fast.

## 17. Asynchronous Operation Contract

Submission:

~~~http
POST /reports
Idempotency-Key: K
~~~

Acceptance:

~~~http
202 Accepted
Location: /operations/op_123
Retry-After: 5
~~~

Operation states:

~~~text
QUEUED -> RUNNING -> SUCCEEDED
                  -> FAILED
QUEUED/RUNNING -> CANCELLATION_REQUESTED -> CANCELLED or SUCCEEDED
terminal -> EXPIRED
~~~

Contract must define:

- Durable acceptance point
- Idempotent resubmission
- Progress and terminal outcome
- Poll/notification behavior
- Cancellation race
- Result delivery/authorization
- Retry/DLQ/reconciliation
- Retention/expiry

## 18. Webhook Provider and Consumer Contract

Provider:

- Durably records event, often with outbox.
- Assigns stable event ID/type/schema.
- Validates subscription endpoint safely.
- Signs timestamp plus exact raw body.
- Retries with bounded backoff/jitter.
- Isolates endpoints and stores delivery history.
- Offers redelivery/reconciliation.

Consumer:

- Verifies raw-body signature and timestamp.
- Persists/enqueues durably before quick 2xx.
- Deduplicates stable event ID.
- Applies resource version/state machine.
- Reconciles missing/out-of-order events.

Delivery is at least once. A valid webhook is not proof it has not been processed before.

## 19. Webhook Security Boundary

Provider calling a registered URL creates SSRF risk:

~~~text
attacker registers internal/metadata/private URL
provider delivery worker becomes network proxy
~~~

Controls:

- HTTPS/port policy
- DNS resolution and private/reserved IP rejection
- Re-check redirects and resolved destination
- Isolated restricted egress
- Time/response-size limits
- No privileged cloud credentials in worker
- Verification challenge

Consumer signatures solve message authenticity; they do not solve provider-side SSRF.

## 20. Commands, Events, and Webhooks

### Command

Directed request:

~~~text
GenerateReport
~~~

One owner decides acceptance/execution.

### Event

Fact:

~~~text
ReportGenerated
~~~

Zero or many consumers may react.

### Webhook

One transport for delivering a notification/event to an HTTP consumer.

Do not use these terms interchangeably. Semantics determine ownership, retry, and response expectations.

## 21. Error Design

RFC 9457-style problem detail:

~~~json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Request validation failed",
  "status": 422,
  "code": "VALIDATION_ERROR",
  "errors": [
    {
      "path": "/amount",
      "code": "OUT_OF_RANGE"
    }
  ],
  "traceId": "trace-123"
}
~~~

Stable decisions:

- HTTP status drives generic behavior.
- Machine code drives client-specific behavior.
- Human message is not parsed.
- Retryable/Retry-After is explicit where applicable.
- Partial batch/component outcomes are visible.
- Internal details and secrets are removed.

## 22. Timeout and Retry Budget

End-to-end deadline:

~~~text
client budget
- network/gateway time
- BFF/service processing
- dependency budgets
- response margin
~~~

Avoid retries at every layer:

~~~text
client 3 attempts
x gateway 3
x BFF 3
x service 3
= up to 81 downstream attempts
~~~

Choose retry owner, small budget, transient errors only, backoff/jitter, and idempotency. Propagate cancellation so timed-out work does not keep consuming capacity.

## 23. Observability Model

Identifiers:

| Identifier | Meaning |
|---|---|
| Request ID | One HTTP attempt |
| Idempotency key | One logical mutation submission |
| Operation ID | One durable async workflow |
| Event ID | One event fact |
| Delivery/attempt ID | One transport attempt |
| Trace ID | One causal telemetry path/segment |
| Business ID | Order, payment, report, import |

Track:

- API rate, errors, latency, bytes
- Validation and rate-limit outcomes
- Gateway vs upstream latency
- Idempotency replay/conflict/stuck state
- BFF partial and fan-out behavior
- Queue age and operation terminal success
- Webhook lag/retry/DLQ/deduplication
- Business correctness and reconciliation

## 24. End-to-End Example: Large Financial Report

### Requirements

~~~text
Report spans up to 50 million transactions.
Submission must return within 500 ms.
Duplicate submissions after timeout must not create duplicate jobs.
99% of accepted standard jobs complete within 15 minutes.
Mobile and web need different progress views.
Client can poll and optionally receive webhook.
Result is retained for 24 hours.
~~~

### Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> G["API gateway"]
    G --> B["Web/mobile BFF"]
    B --> A["Report API"]
    A --> DB[("Operation + idempotency + outbox")]
    DB --> P["Outbox publisher"]
    P --> Q["Work queue"]
    Q --> W["Report workers"]
    W --> O[("Object storage")]
    W --> DB
    DB --> H["Webhook delivery queue"]
    H --> E["Consumer endpoint"]
~~~

### Flow

1. Gateway validates token, media/size, and broad rate.
2. BFF validates client-specific request representation.
3. Report service enforces authorization, domain range, tenant quota, and idempotency.
4. Transaction creates operation plus outbox; API returns 202 and Location.
5. Publisher sends command; idempotent workers process snapshot chunks.
6. Status exposes queue/running/terminal state without fake progress.
7. Result streams to object storage with authorized expiring download.
8. Webhook is signed and retried at least once; client deduplicates.
9. Polling remains reconciliation path.
10. Cleanup expires result, status, outbox, and idempotency according to separate safe windows.

### New Problems

- Snapshot data retention
- Queue fairness across tenants
- Worker lease and duplicate chunks
- Webhook SSRF/signature/ordering
- Client-version support
- Result/idempotency cleanup

## 25. AWS Example Mapping

Possible AWS examples:

| Role | Example service |
|---|---|
| Gateway | Amazon API Gateway |
| Edge/abuse | CloudFront and AWS WAF |
| BFF/API/worker | Lambda, ECS, or EKS |
| Idempotency/operation state | DynamoDB or RDS |
| Queue/event | SQS, SNS, or EventBridge |
| Workflow | Step Functions |
| Large result | S3 |
| Distributed cache/limit state | ElastiCache |
| Observability | CloudWatch and OpenTelemetry/X-Ray integrations |

Service selection follows latency, throughput, data, consistency, security, and ownership requirements. It should not replace the architecture explanation.

## 26. Common Design Mistakes

- Creating v2 for every internal refactor
- Treating additive fields as universally compatible
- Paginating without deterministic tie-breaker
- Exposing raw database cursor/token
- Using a new idempotency key on each retry
- Validating schema but not authorization or atomic invariants
- Compressing tiny/already-compressed/SSE responses blindly
- Rate-limiting only by IP
- Using gateway as business-logic monolith
- Using BFF as durable workflow owner
- Returning 202 before durable operation acceptance
- Treating queue acceptance as business success
- Assuming webhook order or exactly-once delivery
- Verifying webhook after JSON reserialization instead of raw bytes
- Retrying at every layer
- Omitting status/reconciliation for asynchronous workflows

## 27. API Design Interview Method

When given an API/backend design question:

1. **Identify clients and trust boundaries.**
2. **Define resources/commands and final business outcome.**
3. **Quantify request size, collection size, rate, concurrency, and deadline.**
4. **Choose synchronous versus asynchronous completion.**
5. **Define validation, auth, authorization, and atomic invariants.**
6. **Define pagination/order/filter for collections.**
7. **Define retry/idempotency and unknown-outcome behavior.**
8. **Place gateway, BFF, and domain responsibilities.**
9. **Define rate, quota, concurrency, and overload behavior.**
10. **Define version/deprecation and webhook/event compatibility.**
11. **Define errors, observability, reconciliation, and retention.**
12. **State trade-offs and new problems created by each solution.**

This sequence turns a list of technologies into a defensible contract.

## 28. API Review Checklist

- Clients, owners, and trust boundaries are known.
- Contract includes semantics, not only schema.
- Version strategy and deprecation policy exist.
- Collections are bounded with deterministic order.
- Cursor tokens are opaque, scoped, signed/stateful, and expiring.
- Transport, schema, domain, authorization, and storage validation exist.
- Mutations have retry/idempotency semantics.
- Payload and compression behavior are measured/bounded.
- Rate, quota, concurrency, and load shedding are distinct.
- Gateway is boundary-focused and highly available.
- BFF exists only for real client-specific needs.
- Async 202 follows durable acceptance and operation state.
- Queues/workers are idempotent with retry/DLQ/reconciliation.
- Webhooks are SSRF-safe, signed, deduplicated, and replayable.
- Errors, identifiers, SLOs, privacy, and retention are explicit.

## 29. Further Reading

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [OpenAPI Specification](https://spec.openapis.org/oas/)
- [AsyncAPI Specification 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)
- [Microsoft: Backends for Frontends pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends)
- [GitHub: Webhook best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)
- [GitHub: Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [AWS API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)
- [AWS API Gateway response compression](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-gzip-compression-decompression.html)

## 30. Popular Interview Questions

1. **How do you evolve an API without breaking clients?**  
   Expected answer points: additive change first, explicit major version for incompatibility, boundary adapters, contract tests, usage/deprecation.
2. **Offset versus cursor pagination?**  
   Expected answer points: simple random access versus scalable stable continuation; deep skip, mutation, token/index trade-offs.
3. **How do you design a secure cursor?**  
   Expected answer points: total order/tie-breaker, scoped filter/version/principal, HMAC/encryption or state handle, expiry.
4. **How do idempotency keys prevent duplicate payments?**  
   Expected answer points: stable client key, scoped unique reservation, request hash, atomic effect/outcome, provider reconciliation.
5. **What validation belongs at each layer?**  
   Expected answer points: edge transport/size, schema, domain semantics, resource auth, atomic database constraints.
6. **When can response compression hurt?**  
   Expected answer points: CPU/buffering/tiny/already-compressed/streaming, cache variants, side channel, decompression bombs.
7. **How would you implement distributed rate limiting?**  
   Expected answer points: identity/cost, token/sliding algorithm, atomic store, local/global/multi-Region consistency, failure mode.
8. **API gateway versus BFF?**  
   Expected answer points: shared perimeter/cross-cutting policy versus client-specific aggregation/representation/ownership.
9. **Where should resource authorization be enforced?**  
   Expected answer points: owning domain service with current state; gateway can do coarse route/scope; defense in depth.
10. **When should an API return 202?**  
    Expected answer points: durable acceptance before long async work; Location/status, operation state, idempotency, final notification.
11. **How do you avoid losing work between database commit and queue publish?**  
    Expected answer points: transactional outbox, retry publisher, idempotent consumer, reconciliation.
12. **How do you secure webhook delivery?**  
    Expected answer points: provider SSRF controls; consumer HTTPS/raw-body HMAC/timestamp/constant-time; secret rotation.
13. **How do you handle duplicate and out-of-order webhooks?**  
    Expected answer points: stable event ID/dedup transaction, resource sequence/version/state machine, current-state fetch/reconciliation.
14. **How do you prevent retry storms across layers?**  
    Expected answer points: one retry owner, end-to-end deadline, small budget, backoff/jitter, idempotency, Retry-After/load shedding.
15. **What makes a strong API HLD answer?**  
    Expected answer points: clients/trust, contract/scale, ownership, retry/completion, failure/overload, lifecycle, trade-offs, verification.

