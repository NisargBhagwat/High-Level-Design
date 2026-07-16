# Distributed Tracing for Microservices

## 1. What Distributed Tracing Is

Distributed tracing records how one request or workflow travels through multiple services and messaging components.

A **trace** represents the end-to-end operation. A **span** represents one timed unit of work inside that trace.

~~~mermaid
flowchart LR
    C["Client span"] --> G["Gateway span"]
    G --> O["Order span"]
    O --> P["Payment span"]
    O --> D["Database span"]
    O --> Q["Publish span"]
    Q -. "later" .-> N["Notification consume span"]
~~~

Tracing answers where time was spent, which dependency failed, and how retries/fan-out affected one operation.

## 2. The Problem Before Tracing

In a monolith, one log file and one stack trace may show most of a request.

In microservices:

- One request crosses processes, hosts, and teams.
- Logs are stored independently.
- Calls fan out and happen concurrently.
- Retries produce several attempts.
- Queues separate producer time from consumer time.
- Autoscaling removes the instance that handled the request.
- Clocks are imperfect.

Searching by timestamp alone is slow and ambiguous. Distributed tracing links causally related work.

## 3. Trace and Span Model

A span normally contains:

- Trace ID
- Span ID
- Parent span ID or links
- Operation/span name
- Start time and duration
- Span kind
- Service/resource identity
- Attributes
- Status/error
- Events

Example hierarchy:

~~~text
trace: checkout
  server: POST /orders
    client: Inventory.Reserve
      server: Inventory.Reserve
        client: database UPDATE
    producer: publish OrderConfirmed
~~~

The shape should reflect actual causal work, not every internal function call.

## 4. Span Kinds

Common conceptual kinds:

- **Server:** receives a request.
- **Client:** calls a remote dependency.
- **Producer:** sends a message.
- **Consumer:** receives/processes a message.
- **Internal:** meaningful work inside one process.

Matching client/server spans help separate caller wait from server processing and network/proxy overhead. Producer/consumer spans distinguish publish, queue wait, and handling.

## 5. Context Propagation

The active trace context must cross each process boundary:

~~~text
HTTP/gRPC metadata: trace context headers
message: trace context properties
background job: captured parent/link context
~~~

The W3C Trace Context format commonly uses `traceparent` and optional `tracestate`.

Rules:

- Extract trusted/sanitized incoming context.
- Create a server/consumer span.
- Inject current context into each outgoing call/message.
- Do not manually invent IDs in every service.
- Preserve correlation through supported instrumentation.
- Set header/message size limits.

Context propagation links work; it does not authenticate the caller. External context must not be trusted as authorization.

## 6. Parent-Child Relationships and Span Links

Use a parent-child relationship when one operation directly causes and waits for a child.

Use **span links** when:

- A batch consumer processes messages from several traces.
- One message is redelivered/reprocessed.
- A new async trace is causally related but not a simple nested call.
- Fan-in combines several upstream operations.

A long queue delay makes a single deeply nested trace hard to retain and sample. A consumer trace linked to producer context can represent the async boundary more honestly.

## 7. Tracing Synchronous Calls

For an HTTP/gRPC call:

1. Caller creates a client span and injects context.
2. Server extracts context and creates a server span.
3. Server records route, status, and meaningful attributes.
4. Exceptions/status are recorded.
5. Both spans close even on cancellation or timeout.

Record logical route templates such as:

~~~text
GET /orders/{orderId}
~~~

not unique paths such as:

~~~text
GET /orders/ord-8472
~~~

Unique values create high cardinality and cost.

## 8. Tracing Asynchronous Messaging

Separate stages:

~~~text
producer processing -> publish -> broker/queue wait -> receive -> consumer processing
~~~

Important metrics/attributes:

- Messaging system and destination
- Message operation
- Message/event ID where policy permits
- Partition
- Delivery attempt
- Enqueue/publish time
- Consumer group/subscription
- Processing result

Queue wait should be visible separately from handler duration. A fast handler processing a message two hours late is not a healthy business outcome.

Do not create one endlessly open span for a multi-day workflow. Use traces for technical segments and durable operation/order/correlation IDs for lifecycle tracking.

## 9. Correlation ID vs Trace ID

| Identifier | Purpose | Lifetime |
|---|---|---|
| Trace ID | Technical causal execution | One request/processing segment |
| Correlation/workflow ID | Business operation across retries and long delays | Entire workflow |
| Entity ID | Domain object, such as order ID | Entity lifetime |
| Idempotency/event ID | Deduplicate one logical request/message | Retry/redelivery window |

A trace ID may change across replay or long async steps. Support and reconciliation should search using durable business IDs as well.

## 10. Critical Path, Fan-Out, and Tail Latency

In parallel fan-out, the parent usually completes after the slowest required child.

~~~text
Gateway
  |-- Product 80 ms
  |-- Price 110 ms
  `-- Inventory 900 ms  <- critical path
~~~

Trace visualization can show:

- Sequential dependency chains
- Parallel calls
- N+1 request patterns
- Retry attempts
- Queue delay
- Lock/database wait
- Slow serialization or payload transfer

Do not optimize the largest-looking span blindly. Confirm it is on the critical path and correlate with representative metrics/profiles.

## 11. Instrumentation Strategy

Start at boundaries:

- Incoming HTTP/gRPC
- Outgoing HTTP/gRPC
- Database/cache clients
- Message publish and consume
- Scheduled/background work
- Major business workflow stages

Then add a small number of custom spans for operations whose internal latency cannot otherwise be explained.

Avoid:

- A span for every function
- Instrumenting tight loops
- Huge payloads as attributes
- Changing application behavior when tracing fails

Automatic instrumentation gives broad coverage. Manual instrumentation adds domain context and correct async relationships. Most systems use both.

## 12. OpenTelemetry Architecture

OpenTelemetry provides vendor-neutral APIs, SDKs, semantic conventions, context propagation, and collectors for telemetry.

Typical design:

~~~mermaid
flowchart LR
    A["Instrumented services"] --> C["OpenTelemetry Collector"]
    C --> T["Trace backend"]
    C --> M["Metrics backend"]
    C --> L["Log backend"]
~~~

Collectors can:

- Receive multiple telemetry protocols
- Batch and retry export
- Enrich or remove attributes
- Sample/filter
- Route to one or more backends

Run collectors redundantly. Export must be bounded and asynchronous so telemetry failure does not block business requests.

## 13. Span Naming and Attributes

Good low-cardinality names:

~~~text
POST /orders
Inventory.Reserve
process OrderConfirmed
SELECT orders
~~~

Useful bounded attributes:

- Service/version/environment/region/zone
- HTTP route/method/status
- RPC service/method/status
- Database system/operation (without sensitive literal values)
- Messaging destination/operation
- Tenant tier, not raw tenant ID unless governance permits
- Business operation type/result

Bad attributes:

- Password, token, cookie, card data
- Full request/response body
- Unbounded user-generated text
- Raw SQL with personal literals
- A unique span name per entity

Attribute governance controls privacy, cardinality, and cost.

## 14. Errors, Status, and Retries

Record:

- Exception type/message with sanitization
- Protocol status
- Whether the failure was expected business rejection or system error
- Retry attempt
- Timeout/cancellation
- Final operation outcome

A `404` may be normal for a lookup; a payment decline is a business result, not necessarily a system error.

Retries should appear as separate attempt spans under one logical operation. Otherwise one long span hides amplification and repeated dependency load.

## 15. Sampling

Recording every trace can be expensive.

### Head sampling

Decision made near trace start.

**Pros:** simple, low overhead, consistent propagation.  
**Cons:** cannot know future latency/error; rare failures may be missed.

### Tail sampling

Decision made after enough spans/outcome arrive.

**Pros:** retain errors, high latency, or selected important traces.  
**Cons:** collector state/memory, decision delay, incomplete distributed traces, more infrastructure.

Common strategy:

- Low baseline sample for normal traffic
- Higher sample for errors/slow operations
- Always collect metrics independently
- Rate limits per service/tenant to control cost
- Keep sampling decision consistent across a trace

Sampling means traces are examples, not the source for exact request counts.

## 16. Incomplete Traces

Missing spans can result from:

- Context not injected/extracted
- Unsupported library
- Sampling disagreement
- Service crash before export
- Collector/export failure
- Attribute or payload limit
- Async relationship modeled incorrectly
- Clock issues

Track telemetry health:

- Export queue utilization
- Dropped spans
- Collector receive/export errors
- Sampling rate
- Instrumentation/version coverage

An incomplete trace should not be mistaken for proof that a dependency was never called.

## 17. Clock Skew

Services use different clocks. Skew can make a child appear to start before its parent or distort queue wait.

Mitigations:

- Synchronize hosts with reliable time service.
- Use monotonic clocks for local duration.
- Let tracing backends correct minor causal skew carefully.
- Compare duration and causal relationships, not wall-clock timestamps alone.
- Use broker enqueue timestamps according to documented clock source.

Tracing does not solve distributed ordering. Business ordering uses versions, sequence numbers, or consensus where required.

## 18. Logs, Metrics, and Traces Together

### Metrics

Tell whether a widespread problem exists: error rate, latency distribution, saturation.

### Traces

Show where representative requests spent time and how dependencies interacted.

### Logs

Provide detailed discrete events and diagnostic context.

Workflow:

~~~text
alert from metric
  -> inspect exemplar/trace
  -> identify service/span
  -> open correlated logs
  -> verify business impact
~~~

Include trace/span IDs in structured logs. Link dashboards to traces and traces to logs.

## 19. Service Maps

Trace data can infer service dependency graphs and latency/error edges.

Useful for:

- Unknown runtime dependencies
- Migration planning
- Change impact
- Hot paths and fan-out
- SLO ownership

Limitations:

- Sampled traffic may omit rare dependencies.
- Async/replay relationships can be misrepresented.
- Shared infrastructure may appear as one node.
- Observed traffic is not the intended architecture.

Use service maps with code/configuration ownership data, not as the only source of truth.

## 20. Performance and Failure Isolation

Tracing adds CPU, allocations, network, and storage cost.

Protect the application:

- Batch exports.
- Bound queues and memory.
- Drop telemetry rather than block critical requests under extreme pressure.
- Use local collector/agent where appropriate.
- Limit attribute and event sizes.
- Apply sampling.
- Measure instrumentation overhead with load tests.
- Avoid synchronous exporter calls in request paths.

Telemetry is critical operational data, but it must fail independently from business traffic.

## 21. Security and Privacy

- Do not record credentials, tokens, cookies, secrets, or unnecessary payloads.
- Classify and redact attributes at instrumentation and collector.
- Restrict access to traces and audit searches.
- Encrypt transport and storage.
- Define retention and deletion policy.
- Treat baggage as user-propagated data with strict size/content limits.
- Prevent external callers from forcing unbounded trace state.

Trace stores often reveal internal topology and customer activity and deserve production-data controls.

## 22. Testing Tracing

- Verify context survives HTTP/gRPC and messaging.
- Verify async links/parents model the intended causality.
- Verify route names and attributes have bounded cardinality.
- Verify errors, retries, timeout, and cancellation close spans.
- Verify sensitive fields are absent.
- Verify logs contain trace/span IDs.
- Verify exporter/collector outage does not fail requests.
- Verify sampling retains intended error/slow categories.
- Verify old and new service versions interoperate.
- Run load tests with production-like instrumentation enabled.

Treat telemetry schemas as shared operational contracts.

## 23. Real-World Checkout Example

A customer reports checkout took six seconds.

Trace:

~~~text
POST /checkout                    6,020 ms
  Order.Create                    5,780 ms
    Inventory.Reserve               120 ms
    Payment.Authorize attempt 1    2,000 ms timeout
    Payment.Authorize attempt 2    3,400 ms success
    DB commit                         40 ms
  publish OrderConfirmed             15 ms
~~~

The trace shows the payment retry on the critical path. Metrics reveal whether this is widespread; payment logs explain the timeout. A later notification consumer trace is linked to the publish and records queue wait separately.

The fix might be payment capacity, timeout budget, retry ownership, or pending async workflow, not "make tracing faster."

## 24. AWS Example

Services on ECS, EKS, EC2, or Lambda can use OpenTelemetry SDKs/automatic instrumentation and a collector distribution such as AWS Distro for OpenTelemetry. Trace data may be exported to AWS X-Ray or another compatible backend, with CloudWatch or other systems for metrics/logs.

Keep application instrumentation based on open standards where practical. Backend choice does not remove the need for context propagation, semantic naming, sampling, redaction, and operational ownership.

## 25. Design Checklist

- Trace context crosses every important synchronous and async boundary.
- Trace ID, workflow ID, entity ID, and idempotency ID have distinct purposes.
- Client/server and producer/consumer spans model causal work.
- Queue wait and processing duration are separate.
- Names and attributes are low-cardinality and privacy-reviewed.
- Retries, timeout, cancellation, and final outcome are visible.
- Sampling and retention match cost and diagnostic goals.
- Metrics remain the source for aggregate rates and SLOs.
- Logs include trace/span IDs without secrets.
- Collector/export failure cannot block business traffic.
- Dropped spans, instrumentation coverage, and collector health are monitored.
- Load, privacy, propagation, and failure tests include tracing enabled.

## 26. Popular Interview Questions

1. **What is distributed tracing?**  
   Expected answer points: traces connect end-to-end execution; spans time causal operations across services and messaging.
2. **Why are logs alone insufficient in microservices?**  
   Expected answer points: distributed stores, concurrency, fan-out, retries, ephemeral instances; causal context is missing.
3. **How is trace context propagated?**  
   Expected answer points: extract/inject standard headers or message properties, commonly W3C Trace Context; not authorization.
4. **Parent span versus span link?**  
   Expected answer points: direct nested causality versus async/fan-in/batch/redelivery relationship that is not one simple parent.
5. **How do you trace a queue?**  
   Expected answer points: producer/publish and consumer/process spans, propagate/link context, measure queue wait and delivery attempt.
6. **Trace ID versus correlation ID?**  
   Expected answer points: technical execution segment versus durable business workflow across retries, delays, and replays.
7. **Head sampling versus tail sampling?**  
   Expected answer points: early cheap decision may miss errors versus outcome-based retention with buffering/state/cost.
8. **Why should span names have low cardinality?**  
   Expected answer points: stable route/operation supports aggregation and controls indexing/storage; IDs belong in bounded attributes if allowed.
9. **How do traces help diagnose tail latency?**  
   Expected answer points: reveal critical path, slow fan-out child, retries, queue wait, dependency/database timing; correlate with metrics.
10. **What causes incomplete traces?**  
    Expected answer points: broken propagation, sampling, unsupported instrumentation, crash/export/drop, async modeling, limits.
11. **How do you keep tracing from hurting production?**  
    Expected answer points: async batch export, bounded queues, sampling, size limits, collector isolation, drop before blocking, load test.
12. **What does OpenTelemetry provide?**  
    Expected answer points: vendor-neutral APIs/SDKs, context propagation, semantic conventions, collectors/export pipeline; backend still needed.
