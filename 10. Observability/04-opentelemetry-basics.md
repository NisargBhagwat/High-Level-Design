# OpenTelemetry Basics

## 1. What OpenTelemetry Is

OpenTelemetry (OTel) is a vendor-neutral observability framework and specification for generating, collecting, processing, and exporting telemetry such as traces, metrics, and logs.

It provides APIs, SDKs, automatic instrumentation, semantic conventions, OTLP, and the OpenTelemetry Collector.

OpenTelemetry is not a storage, dashboard, or alerting backend by itself.

## 2. Problem It Solves

Without a common telemetry framework:

- Every vendor has different SDKs and formats.
- Instrumentation is rewritten during backend migration.
- Trace context and field names differ across services.
- Multiple agents/exporters consume resources.
- Correlation between signals becomes difficult.

OTel separates instrumentation and transport from the selected observability backend.

## 3. High-Level Architecture

```mermaid
flowchart LR
    A["Instrumented applications"] -->|"OTLP"| C["OpenTelemetry Collector"]
    I["Infrastructure / other formats"] --> C
    C -->|"traces"| T["Trace backend"]
    C -->|"metrics"| M["Metrics backend"]
    C -->|"logs"| L["Log backend"]
```

Applications may export directly for small setups, but collectors provide batching, retry, enrichment, filtering, sampling, routing, and credential isolation.

## 4. API and SDK

- **API:** instrumentation-facing interfaces used by application/library code.
- **SDK:** concrete implementation that samples, aggregates, processes, and exports.

Libraries should depend mainly on the API so applications control SDK/export policy. Initialize one provider lifecycle per signal/process where appropriate.

## 5. Instrumentation Library

A library can expose telemetry for its operations using OTel APIs. Application instrumentation adds domain-specific operations such as `reserve inventory`.

Avoid every library shipping its own backend credential/exporter; the application owns export configuration.

## 6. Automatic Instrumentation

Auto-instrumentation hooks common HTTP, RPC, database, messaging, and runtime libraries without many code changes.

Benefits:

- Fast broad coverage
- Consistent technical spans/metrics
- Useful baseline for existing systems

Limitations:

- May miss business meaning
- Can create noisy spans/attributes
- Version/runtime compatibility and overhead
- Requires configuration and validation

## 7. Manual Instrumentation

Use manual instrumentation for:

- Business transaction spans
- Domain counters/histograms
- Important span events
- Meaningful error/outcome attributes
- Async workflow boundaries

Do not instrument every function. Instrument externally meaningful operations and bottleneck boundaries.

## 8. Resource

An OTel Resource describes the entity producing telemetry:

```text
service.name
service.version
deployment.environment.name
cloud.region
k8s.namespace.name
k8s.pod.name
```

Consistent resource attributes allow logs, metrics, and traces to be correlated by service/deployment/infrastructure.

## 9. Semantic Conventions

Semantic conventions define common operation names and attributes for HTTP, database, RPC, messaging, cloud, and resources.

They reduce vendor/service-specific naming differences. Track convention/version migrations because attribute names can evolve.

## 10. Context

Context carries execution-scoped values such as active span across async callbacks and process boundaries.

If context is lost across a promise, thread, queue, or framework callback, child spans become disconnected traces.

Use language-supported context management rather than global variables.

## 11. Propagation

Propagators inject/extract context into carriers such as HTTP headers and message metadata. The common default is W3C Trace Context.

At trust boundaries:

- Validate/sanitize incoming headers.
- Do not send internal context/baggage to unintended third parties.
- Limit header size.
- Do not use trace context for authorization.

## 12. Baggage

Baggage is arbitrary key-value context propagated downstream. It is not automatically a span attribute and has no built-in guarantee that the sender is trusted.

Avoid credentials, personal data, authorization roles, or high-cardinality values. Baggage can cross many services and be logged/exported accidentally.

## 13. Tracer and Span Processors

The tracer creates spans. Span processors receive completed/started spans and can batch or perform processing before export.

Batching improves efficiency. Export must use bounded queues, timeouts, retry, and dropped-span metrics so backend outages do not exhaust application memory.

## 14. Meter and Views

The meter creates metric instruments. SDK aggregation converts measurements into counters, gauges, histograms, and temporality understood by the exporter.

Views can change aggregation, drop attributes, rename/limit streams, and control cardinality. Incorrect views can silently alter dashboards/SLOs.

## 15. Logger Integration

OTel logging can bridge existing logging libraries and enrich records with trace/span context and resource identity.

Applications still need structured event schemas, severity, redaction, retention, and delivery policy. OTel does not decide what is safe to log.

## 16. OTLP

OpenTelemetry Protocol (OTLP) transports telemetry, commonly over gRPC or HTTP. It standardizes data transfer between SDKs, collectors, and compatible backends.

Use TLS/authentication, bounded message sizes, compression/batching, and regional endpoints. Telemetry traffic contains sensitive operational metadata.

## 17. Collector Components

### Receiver

Accepts OTLP, Prometheus, logs, host data, or other formats.

### Processor

Batches, limits memory, enriches, filters, samples, transforms.

### Exporter

Sends to one or more backends.

### Connector/extension

Connects pipelines or provides operational capabilities depending on component.

Check component maturity and compatibility; not every Collector component has the same stability.

## 18. Collector Deployment Patterns

### Agent

Runs near workload/host. Collects local telemetry, adds host metadata, buffers short outages.

### Gateway

Central/regional scalable tier. Applies shared processing, tail sampling, routing, and backend credentials.

### Agent + gateway

Common at scale: lightweight local collection plus centralized processing/export.

Collector is production infrastructure and needs HA, scaling, security, and monitoring.

## 19. Collector Pipeline Example

```yaml
receivers:
  otlp:
    protocols:
      grpc: {}
      http: {}

processors:
  memory_limiter: {}
  batch: {}

exporters:
  otlp:
    endpoint: observability-backend.example.com:4317

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
```

Production configuration needs TLS/auth, retry/queue, sizing, component-specific settings, and secret management.

## 20. Sampling

- SDK head sampling decides at trace start.
- Collector tail sampling decides after receiving trace spans.
- Parent-based sampling propagates upstream decision.

Tail sampling needs trace-aware routing: all spans of one trace must reach the same decision point or be coordinated.

## 21. Telemetry Transformation

Collectors can:

- Remove sensitive attributes
- Normalize service metadata
- Drop noisy spans
- Aggregate metrics
- Route by tenant/Region/signal
- Add infrastructure metadata

Central transformation is powerful but can create a global blast radius. Version, test, canary, and monitor configuration.

## 22. Vendor Neutrality Limits

OTel reduces instrumentation coupling, but complete portability is not automatic:

- Backends support different query languages/features.
- Sampling and retention differ.
- Dashboards/alerts remain backend-specific.
- Semantic convention/backend mappings vary.

Use OTel as a stable telemetry layer while accepting backend operational work.

## 23. Multi-Tenant and Security

- Authenticate workloads/collectors.
- Separate tenant/environment pipelines or authorize metadata.
- Do not trust client-supplied service/resource attributes.
- Redact before export where possible.
- Restrict Collector admin/debug endpoints.
- Protect backend credentials in collectors.
- Prevent one tenant's volume/cardinality from exhausting all capacity.

## 24. Failure Behavior

If Collector/backend is unavailable:

- SDK exports asynchronously to bounded queue.
- Drop/sampling counters expose loss.
- Agent/gateway retries with backoff and bounded storage.
- Application continues unless a deliberately critical audit requirement says otherwise.

Telemetry must not fail open/closed for business authorization; it is operational evidence, not a security decision source.

## 25. AWS-Oriented Example

AWS Distro for OpenTelemetry provides supported components/instrumentation for exporting to services such as CloudWatch and X-Ray or other OTLP backends. Collector can run as sidecar, DaemonSet/agent, or gateway.

The HLD decisions remain signal schema, propagation, sampling, topology, cost, privacy, and failure policy.

## 26. Observing OpenTelemetry

Monitor SDK/Collector:

- Received, accepted, exported, refused, and dropped telemetry
- Queue/buffer usage and oldest age
- Export errors/retries/latency
- Collector CPU/memory/restarts
- Cardinality and batch size
- Tail-sampling decisions/incomplete traces
- Configuration/version rollout

## 27. Migration Strategy

1. Define service/resource naming and sensitive-data rules.
2. Deploy Collector and backend pipeline.
3. Auto-instrument one canary service.
4. Add business telemetry manually.
5. Validate sampling/cardinality/overhead/cost.
6. Correlate logs, metrics, and traces.
7. Migrate dashboards/alerts gradually.
8. Remove legacy agents only after equivalence.

## 28. Advantages

- Vendor-neutral APIs/protocol/data model
- Unified context and signal correlation
- Broad automatic instrumentation ecosystem
- Collector centralizes batching, retry, filtering, routing
- Easier backend migration/dual export

## 29. Limitations and New Problems

- SDK/agent/collector operational complexity
- Component maturity differs
- Instrumentation overhead and cardinality
- Semantic-convention evolution
- Collector can become bottleneck/shared failure
- Backend dashboards/query lock-in remains

## 30. Common Mistakes

- Calling OTel an observability database/UI
- Direct synchronous export in request path
- No business/manual instrumentation
- Secrets/PII in attributes or baggage
- Trusting external baggage for authorization
- One unscaled collector gateway
- Tail sampling without trace-aware routing
- No memory limiter/bounded queue
- Inconsistent `service.name`
- Collector itself unmonitored

## 31. Design Checklist

- Which signals and semantic conventions are required?
- What automatic and manual instrumentation?
- What resource/service naming standard?
- How is context propagated across HTTP/RPC/queues?
- What attribute/baggage privacy and cardinality limits?
- Direct, agent, gateway, or combined Collector topology?
- Which receivers/processors/exporters and maturity?
- What head/tail sampling policy?
- How do outage, retry, queue, drop, and backpressure work?
- How is Collector configuration secured, canaried, and monitored?

## 32. Interview Summary

OpenTelemetry is a vendor-neutral telemetry framework, not a backend. Applications use APIs/SDKs and automatic/manual instrumentation; Resources and semantic conventions standardize identity and fields; Context/propagators connect distributed work; OTLP transports signals; Collectors receive, process, and export. At scale, use agent plus gateway patterns with bounded queues, memory limits, retry, privacy filtering, cardinality control, and deliberate head/tail sampling. Monitor collectors and expect some backend-specific dashboards/query coupling to remain.

## 33. Popular Interview Questions

### 1. What is OpenTelemetry?

Expected answer points:

- Vendor-neutral APIs/SDKs, data models, semantic conventions, OTLP, Collector.
- Generates/transports telemetry; not storage/dashboard backend.

### 2. API vs SDK?

Expected answer points:

- Instrumentation API used by libraries/apps; SDK implements sampling/aggregation/export.
- Application owns SDK/export policy.

### 3. Auto vs manual instrumentation?

Expected answer points:

- Auto covers standard libraries quickly; manual adds business semantics.
- Validate noise, overhead, compatibility.

### 4. What is an OTel Resource?

Expected answer points:

- Describes telemetry-producing entity such as service/version/env/pod/Region.
- Common identity correlates signals.

### 5. What is the Collector?

Expected answer points:

- Vendor-neutral receive/process/export service.
- Components include receivers, processors, exporters; must be scaled/secured/observed.

### 6. Agent vs gateway?

Expected answer points:

- Agent local host collection; gateway centralized processing/tail sampling/credentials.
- Combined pattern common at scale.

### 7. What is baggage?

Expected answer points:

- Arbitrary propagated context separate from attributes.
- Untrusted and can leak; no secrets/PII/auth decisions.

### 8. What is OTLP?

Expected answer points:

- Standard telemetry transport over gRPC/HTTP.
- Protect with TLS/auth/batching/limits.

### 9. Why use a memory limiter and batch processor?

Expected answer points:

- Bound Collector memory/backpressure and improve export efficiency.
- Pair with queue/retry/drop monitoring.

### 10. Does OTel remove vendor lock-in?

Expected answer points:

- Reduces instrumentation/transport coupling.
- Query, dashboards, alerts, retention, backend features remain specific.
