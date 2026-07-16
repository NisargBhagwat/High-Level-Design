# Correlation IDs

## 1. Definition

A correlation ID is an identifier attached to related operations so logs and events can be searched together across components.

Examples:

- Request ID for one HTTP request
- Trace ID for one distributed trace
- Order/operation ID for one business workflow
- Message/event ID for delivery and deduplication

These IDs have overlapping uses but are not always interchangeable.

## 2. Problem It Solves

Without correlation:

```text
API: timeout
payment: connection reset
order: marked pending
```

Operators cannot tell whether events belong to the same user action. A shared identifier links records without relying only on timestamps.

## 3. Request ID vs Trace ID

### Request ID

Often generated at edge for one inbound request and returned to client/support.

### Trace ID

Identifies all spans in a distributed trace across services.

In a simple synchronous system, trace ID can serve as internal correlation ID. A separate public request ID may still be useful to avoid exposing internal tracing identifiers and to survive trace sampling.

## 4. Business Operation ID

One checkout may include:

- Initial HTTP request
- Async payment callback
- Queue retries
- Reconciliation job
- Notification

These can be separate traces over hours. Use a stable `orderId`, `paymentAttemptId`, or `operationId` to correlate the business workflow.

## 5. Message ID and Idempotency Key

- Message ID identifies an event/message delivery lineage.
- Idempotency key identifies a logical mutation for duplicate prevention.
- Correlation ID groups related activity.

Do not overload one field blindly. Their uniqueness, scope, lifetime, and security semantics differ.

## 6. Reference Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Order service
    participant Q as Queue
    participant P as Payment worker
    C->>G: POST /orders
    G->>G: Create public request ID + trusted trace context
    G->>O: trace context + request ID
    O->>Q: event ID + order ID + trace context
    Q->>P: message metadata
    P->>P: New/linked span; log order/event IDs
```

## 7. Generation

IDs should be:

- Unique enough for their scope/retention
- Generated with a standard UUID/ULID/trace library or secure random source
- Bounded in length and character set
- Opaque, not containing sensitive data
- Consistently formatted

Sequential IDs can reveal volume and may collide across Regions unless allocated carefully.

## 8. Trust Boundary

Clients may send `X-Request-ID`, but attackers can:

- Reuse IDs to mix logs
- Send huge/malformed values
- Inject control characters
- Guess another customer's ID

Validate format/length and often generate a trusted internal ID. You may retain the external ID as a separate field for client correlation.

## 9. Propagation

Carry IDs in:

- Standard trace headers for trace context
- Controlled HTTP/RPC headers for public request ID
- Message metadata/headers
- Job/workflow records
- Structured log context

Use framework middleware/interceptors so developers do not manually pass IDs through every function.

## 10. Async Context

Language async/thread context can lose the active ID. Use context-local mechanisms such as async local storage, execution context, or OTel Context.

Always test promise pools, worker threads, scheduled jobs, message handlers, and detached tasks.

## 11. Logs

Include trusted fields:

```json
{
  "requestId": "req-123",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "orderId": "order-72",
  "eventId": "evt-901"
}
```

Do not concatenate unvalidated ID into free-text log lines or use it as proof of authorization.

## 12. Response to Client

Return a safe public request/reference ID in response header/body so support can locate an error:

```http
X-Request-ID: req-123
```

Do not expose internal topology, secret data, or an identifier that lets users query other tenants' records without authorization.

## 13. Correlation Across Retries

One logical client request can have multiple attempts/spans. Preserve:

- Logical operation/idempotency ID across attempts
- New span/attempt identity for each attempt
- Parent/link relationship
- Attempt number

Reusing one span ID across retries destroys trace correctness.

## 14. Fan-Out and Fan-In

One request may produce many messages. Preserve trace/business operation ID, while every message gets its own event ID.

At fan-in, use span links to multiple causes rather than pretending there is only one parent.

## 15. Sampling

If a trace is not sampled/exported, logs can still carry the trace ID, but backend may not find a trace. Public request and business operation IDs remain useful independently.

Do not alert that missing trace always means broken propagation; it may be sampling/retention.

## 16. Security and Privacy

- Never embed email, user name, token, account data, or authorization decision in ID.
- Treat baggage/headers as untrusted input.
- Limit propagation to third parties.
- Restrict searches by tenant/operator permissions.
- Do not use correlation ID as authentication or object authorization.

## 17. Cardinality

Request/trace IDs belong in logs/traces, not metric labels. One series per request causes catastrophic metric cardinality.

Metrics can use exemplars to link a representative trace safely.

## 18. Node.js Conceptual Middleware

```js
const crypto = require("node:crypto");
const { AsyncLocalStorage } = require("node:async_hooks");

const context = new AsyncLocalStorage();

function requestContext(req, res, next) {
  const externalId = validPublicId(req.get("x-request-id"))
    ? req.get("x-request-id")
    : undefined;
  const requestId = `req-${crypto.randomUUID()}`;

  res.set("x-request-id", requestId);
  context.run({ requestId, externalId }, next);
}
```

In an OTel-instrumented app, use active trace context for trace/span IDs rather than implementing custom tracing headers.

## 19. AWS-Oriented Example

API Gateway/load balancers/services expose their own request IDs, while X-Ray/OTel carries trace IDs. Record provider request ID separately from application public request ID and business operation IDs.

This helps AWS support investigations without conflating identities.

## 20. Observability and Testing

Monitor missing/invalid/replaced IDs, propagation coverage, orphan spans, log-to-trace lookup success, collisions, header size, and search latency.

Test malicious/reused/oversized IDs, synchronous and async calls, queues/retries, fan-out, trace sampling, detached callbacks, third-party boundaries, and client support lookup.

## 21. Advantages

- Fast cross-service log/event search
- Client-support reference
- Connects technical requests and long business workflows
- Helps trace propagation validation

## 22. Limitations and New Problems

- IDs can be spoofed or abused if trusted
- Context can be lost across async boundaries
- Multiple ID types confuse teams
- High-cardinality/cost when used incorrectly
- Correlation does not prove causality or authorization by itself

## 23. Common Mistakes

- Trust arbitrary client ID unchanged
- One ID used as request, event, idempotency, and auth token
- Sensitive information embedded
- Correlation ID as metric label
- Span ID reused across retries
- No propagation through queues
- Assuming trace ID always exists in sampled backend
- Free-text logs without structured ID fields

## 24. Design Checklist

- Which request, trace, business, message, and idempotency identities are needed?
- What scope, uniqueness, lifetime, and format for each?
- Which IDs are public vs trusted internal?
- How are client inputs validated/replaced?
- How are HTTP/RPC/queue/job boundaries propagated?
- Does async execution preserve context?
- How do retries and fan-out create new attempt/event IDs?
- Are IDs safe, nonsecret, and absent from metric labels?
- Can users/operators search them only with proper authorization?

## 25. Interview Summary

Correlation IDs link related telemetry, but distinguish public request ID, trace/span IDs, business operation ID, message ID, and idempotency key. Generate opaque bounded unique values, validate or replace client-provided IDs at trust boundaries, propagate through framework context and message metadata, and record structured fields in logs. Preserve logical IDs across retries while creating new attempt/spans. Never use IDs as credentials or metric labels, and maintain business IDs across workflows that outlive one trace.

## 26. Popular Interview Questions

### 1. What is a correlation ID?

Expected answer points:

- Identifier grouping related telemetry/operations across components.
- Helps search; not necessarily proof of causal parentage.

### 2. Correlation ID vs trace ID?

Expected answer points:

- Trace ID belongs to one distributed trace; generic/public/business correlation may span traces.
- Trace sampling may make separate request/business ID useful.

### 3. Request ID vs idempotency key?

Expected answer points:

- Request instance/support correlation versus logical mutation duplicate identity.
- Different scope/lifetime/storage/security.

### 4. Should client-supplied request ID be trusted?

Expected answer points:

- Validate length/format or generate internal ID; retain external separately.
- Prevent reuse/log injection/header abuse.

### 5. How propagate through queues?

Expected answer points:

- Message metadata with trace context, event ID, business operation ID.
- Producer/consumer spans and links for async/fan-out.

### 6. What happens on retry?

Expected answer points:

- Preserve logical operation/idempotency correlation.
- New attempt span/ID and attempt number; do not reuse span ID.

### 7. Why not metric label?

Expected answer points:

- Every request ID creates unique time series/cardinality explosion.
- Use logs/traces and metric exemplars.

### 8. Can correlation ID authorize access?

Expected answer points:

- No; IDs can be known/spoofed and are not credentials.
- Authenticate and authorize every resource lookup.

### 9. Why is async context difficult?

Expected answer points:

- Threads/promises/detached jobs can lose execution-local context.
- Use framework/OTel context and test boundaries.

### 10. How correlate a workflow lasting days?

Expected answer points:

- Stable business operation/entity ID across multiple traces/events.
- Individual trace/message/attempt IDs plus links and structured logs.
