# Distributed Traces

## 1. What a Trace Is

A distributed trace represents the end-to-end path of one request or workflow across services. A trace contains spans; each span represents one timed operation.

Traces answer: **where did this request go, what depended on what, and where was time or failure introduced?**

## 2. The Problem Before Tracing

In a monolith, one stack trace may explain a request. In microservices:

```text
API -> order -> inventory -> payment -> database -> queue
```

Logs from separate services are difficult to align, and aggregate metrics show latency without causal path. Distributed tracing propagates context and records parent-child operations.

## 3. Trace and Span Model

```mermaid
flowchart LR
    A["API span"] --> O["Order service span"]
    O --> I["Inventory client/server spans"]
    O --> P["Payment client/server spans"]
    O --> D["Database span"]
    O -. "event publish" .-> Q["Queue producer/consumer spans"]
```

A span commonly includes:

- Trace ID and span ID
- Parent span ID or links
- Operation name and kind
- Start/end time and status
- Service/resource identity
- Attributes
- Events and links

## 4. Span Kinds

Common kinds:

- Server: handling inbound request
- Client: outbound dependency call
- Producer: sending message
- Consumer: receiving/processing message
- Internal: in-process operation

Correct kinds help backends calculate service graphs and latency boundaries.

## 5. Context Propagation

Caller injects trace context into transport; receiver extracts it and creates a child span. W3C Trace Context commonly uses `traceparent` and optional `tracestate` headers.

For queues/events, propagate through message metadata. Do not rely on application payload changes where headers are available.

## 6. Trust and Security

External callers can forge trace headers. Edge systems should validate/sanitize or start a trusted internal context while optionally linking to the external one.

Do not put secrets, credentials, or sensitive personal data in trace headers, baggage, attributes, events, or URLs.

## 7. Span Naming

Use low-cardinality stable operation names:

```text
HTTP POST /orders
DB SELECT orders
messaging process payments
```

Bad names include raw URL `/users/12345`, SQL value, user ID, or random request ID. These create high cardinality and poor grouping.

## 8. Attributes

Useful attributes:

- Service, deployment, Region/zone
- HTTP method, route template, status
- RPC/database/message system and operation
- Error type/category
- Retry attempt
- Safe business operation type

Use semantic conventions where possible so tooling understands fields consistently.

## 9. Span Events

A span event marks a meaningful instant, such as retry, cache miss, lock acquired, or exception.

Use events for bounded details within an operation. Do not turn a span into an unbounded log stream.

## 10. Errors and Status

Record status based on operation semantics, not only presence of exception. A handled `404` may be expected; an HTTP `200` with failed business outcome may need an error attribute/event.

Record exception type/message/stack safely. Avoid duplicate error spans at every layer.

## 11. Critical Path

Total trace duration is determined by the longest dependent chain, not sum of all parallel spans.

```text
inventory 200 ms and recommendation 500 ms in parallel -> about 500 ms, not 700 ms
```

Tracing reveals serial work, fan-out, queue wait, retries, and hidden network latency.

## 12. Client and Server Spans

One RPC may create client and server spans. The gap between them can represent network, proxy, scheduling, and clock uncertainty.

Missing server span can indicate lost propagation or uninstrumented dependency, not necessarily that the call never arrived.

## 13. Asynchronous Work

A message may be processed long after production. Use producer/consumer spans and span links when there is not a simple single parent.

Measure separately:

- Publish latency
- Queue wait/age
- Consumer processing
- End-to-end workflow time

One message can fan out to many consumers; links represent causal relationships without false tree ownership.

## 14. Sampling Need

Recording every span at high traffic can be expensive. Sampling controls cost.

### Head sampling

Decision near trace start. Low overhead and predictable rate, but cannot know final error/latency.

### Tail sampling

Decision after collecting trace. Can keep errors/slow/rare traces, but requires buffering, trace-aware routing, memory, and delay.

## 15. Sampling Consistency

Sampling decision should propagate so services agree. Otherwise traces contain random missing pieces.

Even when spans are not exported, metrics/logs still need independent reliability. Do not estimate exact error counts from sampled traces without accounting for sampling.

## 16. Sampling Policy

Example:

- Keep all errors.
- Keep all requests slower than SLO threshold.
- Keep rare routes/tenants using privacy-safe policy.
- Sample a small percentage of common successful requests.
- Apply hard throughput/cardinality limits.

Tail sampling may miss traces if collectors fail before decision.

## 17. Trace Storage and Retention

Trace volume depends on requests, spans/request, attributes/events, and sample rate. Retain enough for incident/deployment comparison while controlling cost.

Index bounded searchable fields; store high-cardinality detail without indexing every attribute.

## 18. Logs and Metrics Correlation

- Put trace/span IDs in structured logs.
- Use metric exemplars to link latency/error buckets to traces.
- Use consistent service/resource/deployment attributes across all signals.

Never use trace ID as a metric label.

## 19. Instrumentation

### Automatic

Captures common HTTP, database, RPC, messaging libraries quickly.

### Manual

Adds business workflows, custom operations, attributes, events, and meaningful errors.

Use both. Auto-instrumentation alone may show technical calls but not `reserve inventory` or `authorize payment` semantics.

## 20. Tracing Overhead

Costs include context propagation, span allocation, timing, export, collector/backend storage, and network.

Mitigate with asynchronous batching, bounded queues, sampling, attribute limits, exporter timeouts, and performance tests. Telemetry must not block critical request paths indefinitely.

## 21. AWS-Oriented Example

AWS X-Ray and CloudWatch Application Signals can store/analyze traces and service maps. AWS Distro for OpenTelemetry can instrument/export through OpenTelemetry collectors.

Use trace context consistently across AWS managed services, HTTP/RPC, and messaging where integrations support it.

## 22. Common Investigation

Given p99 checkout latency alert:

1. Open representative exemplar/slow trace.
2. Inspect critical path and fan-out.
3. Compare deployment/Region.
4. Find retries, queue wait, connection acquisition, slow database span.
5. Open correlated logs for detailed error/context.
6. Confirm fleet-wide scope in metrics.

One trace is evidence, not proof of fleet-wide frequency.

## 23. Observing the Tracing System

Monitor spans created/exported/dropped, export queue, collector memory/CPU, incomplete traces, propagation errors, sampling rate/reasons, ingest delay, backend query latency, and attribute/cardinality limits.

## 24. Advantages

- Causal request path across services
- Identifies critical path, retries, fan-out, and queue wait
- Service dependency graph
- Connects metrics symptoms to logs/details

## 25. Limitations and New Problems

- Sampling can miss events
- Instrumentation gaps/inconsistent context
- High storage and processing cost
- Sensitive data/cardinality risk
- One trace is not statistically representative
- Collector/exporter can affect application if poorly bounded

## 26. Common Mistakes

- No context propagation across queues/services
- Raw URL/user ID in span name
- Secrets/PII in baggage/attributes
- Trace every request with no cost limit
- Using sampled traces for exact error rate
- Parent-child tree forced onto fan-in/fan-out where links fit
- Auto-instrumentation without business spans
- Export synchronously on request path
- No logs/metrics correlation

## 27. Design Checklist

- Which synchronous and asynchronous boundaries propagate context?
- What stable span names/kinds and semantic attributes?
- Which business operations need manual spans/events?
- What trust/privacy rules apply to incoming/outgoing context?
- Head, tail, or combined sampling and why?
- How are errors/slow/rare traces retained?
- How are queues/fan-out represented with links?
- How are trace IDs connected to logs and metric exemplars?
- Are SDK/exporter/collector overhead and drops monitored?

## 28. Interview Summary

A distributed trace is a set of causally related spans representing one request or workflow. Propagate trusted W3C-style context across HTTP/RPC and messaging, use stable low-cardinality names and semantic attributes, and add business spans beyond automatic instrumentation. Traces reveal critical path, fan-out, retries, network and queue wait. Control cost with head/tail sampling, never derive exact rates from unadjusted samples, protect baggage/attributes from sensitive data, and correlate traces with metric exemplars and structured logs.

## 29. Popular Interview Questions

### 1. What is a span?

Expected answer points:

- Timed operation with trace/span/parent identity, attributes, status, events.
- Spans form causal trace path.

### 2. How is context propagated?

Expected answer points:

- Inject/extract standard headers/message metadata such as W3C `traceparent`.
- Sanitize untrusted context and avoid secrets in baggage.

### 3. Head vs tail sampling?

Expected answer points:

- Head decides early/cheap but lacks outcome; tail keeps error/slow after buffering full trace.
- Tail costs memory/routing/delay and has failure modes.

### 4. Why stable span names?

Expected answer points:

- Group/query operations and control cardinality.
- Route template, not raw URL/ID.

### 5. How trace asynchronous queues?

Expected answer points:

- Producer/consumer spans, message metadata context, span links for fan-out/fan-in.
- Measure queue wait and processing separately.

### 6. What is critical path?

Expected answer points:

- Longest causally dependent chain determining total latency.
- Parallel span durations are not simply summed.

### 7. Can traces calculate exact error rate?

Expected answer points:

- Not reliably when sampled unless weighting/design supports it.
- Metrics are primary aggregate rate/SLO source.

### 8. Auto vs manual instrumentation?

Expected answer points:

- Auto covers libraries quickly; manual adds business meaning/custom boundaries.
- Use both with semantic conventions.

### 9. How correlate telemetry?

Expected answer points:

- Trace/span IDs in logs, exemplars from metric buckets, common resource attributes.
- Never trace ID as metric label.

### 10. What tracing overhead must be controlled?

Expected answer points:

- Span creation/context/export/collector/storage.
- Sampling, batching, bounded queues/attributes, async export and pipeline monitoring.
