# Logs

## 1. What Logs Are

A log is a timestamped record of a discrete event produced by an application, operating system, database, network device, or cloud service.

Examples:

- Request completed
- Payment provider timed out
- Database connection failed
- Configuration was reloaded
- Background job retried
- User authentication was rejected

Logs answer: **what happened, where, and with what context?**

## 2. The Problem Before Centralized Logs

A single server can write to `/var/log/app.log`. At scale:

- Requests cross many services and instances.
- Containers and autoscaled instances disappear.
- Operators cannot SSH into hundreds of hosts.
- Local disks fill or lose data on termination.
- Formats, retention, and clocks differ.
- One event cannot be connected to the rest of a request.

Centralized structured logging separates event emission from collection, search, and retention.

## 3. Logs vs Metrics vs Traces

| Signal | Best question | Typical shape |
|---|---|---|
| Logs | What exactly happened? | Detailed event record |
| Metrics | Is the system broadly healthy? | Aggregated numeric time series |
| Traces | Where did one request spend time/fail? | Causal span tree |

Typical workflow:

```text
metric alert -> trace isolates slow service -> logs explain exact error
```

Do not force one signal to solve every problem.

## 4. Log Types

### Application logs

Business and code events, dependency failures, state transitions.

### Infrastructure logs

Host, container, load balancer, database, network, runtime.

### Access logs

Request method, route, status, latency, client metadata.

### Audit/security logs

Accountable security and business actions. These require stronger integrity, access, and retention than debug logs.

### Debug logs

Detailed development/diagnostic events, usually high volume and short retention.

## 5. Structured Logging

Prefer JSON or another stable machine-readable schema:

```json
{
  "timestamp": "2026-07-16T09:20:41.123Z",
  "level": "ERROR",
  "service": "checkout",
  "environment": "production",
  "region": "ap-south-1",
  "version": "2026.07.16.2",
  "event": "payment_authorization_failed",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "requestId": "req-901",
  "orderId": "order-72",
  "provider": "bank-a",
  "errorCode": "UPSTREAM_TIMEOUT",
  "durationMs": 3002
}
```

Structured fields support filtering and aggregation without brittle text parsing.

## 6. Log Schema

Useful common fields:

- Event and ingestion timestamps
- Severity
- Event name and schema version
- Service, environment, Region, zone, instance/container
- Deployment version
- Trace, span, request, correlation, operation IDs
- Safe business identifiers
- Result, error category, duration
- Dependency and retry attempt

Keep field names and types stable. A duration changing from number to string breaks queries and alerts.

## 7. Severity Levels

Common levels:

- `TRACE`: extremely detailed execution
- `DEBUG`: diagnostic details
- `INFO`: expected significant lifecycle/business event
- `WARN`: degraded/unusual but request may succeed
- `ERROR`: operation failed or requires investigation
- `FATAL`: process cannot continue

Do not log every normal request as `ERROR`. Severity should describe operational impact, not developer frustration.

## 8. Event Naming

Use stable event names such as:

```text
order_created
payment_authorization_failed
cache_refresh_completed
```

Human message can change; dashboards and searches should rely on stable fields and error codes.

## 9. Centralized Log Architecture

```mermaid
flowchart LR
    A["Applications and hosts"] --> C["Agent / collector"]
    C --> B["Buffer / stream"]
    B --> H["Hot searchable store"]
    B --> O["Object-storage archive"]
    H --> D["Dashboards / alerts / investigation"]
    O --> Q["Long-term query / compliance"]
```

- Collector adds metadata, batches, and buffers.
- Stream absorbs bursts and decouples producers.
- Hot store provides interactive recent search.
- Object storage provides cheaper long retention.

## 10. Collection Patterns

- Application sends to stdout/stderr; platform agent collects.
- Host/DaemonSet agent tails runtime files.
- Sidecar collects one workload's logs.
- Application sends through logging SDK/API.

Containerized apps commonly use stdout/stderr. Avoid every application independently managing rotation and remote transport.

## 11. Buffering and Backpressure

When the destination slows:

1. Batch and compress.
2. Buffer to bounded memory/disk.
3. Retry with exponential backoff and jitter.
4. Sample/drop low-value debug events.
5. Preserve higher-priority error/audit events.
6. Alert on lag, drops, and disk pressure.

An unbounded log buffer can crash the application host. Blocking all requests to save debug logs can turn a telemetry outage into a production outage.

## 12. Delivery and Duplicates

Log pipelines are often at-least-once. If storage succeeds but acknowledgment is lost, a retried batch creates duplicates.

Use event IDs/source sequence where exact deduplication matters. Most operational investigation tolerates duplicates; audit/accounting may require stronger semantics.

## 13. Time and Ordering

Distributed clocks and network delivery are imperfect. Store:

- Event time
- Ingestion time
- Locally measured monotonic duration
- Source/sequence where available

Do not infer strict global ordering from timestamps. Use trace parentage, business versions, or stream offsets for causality.

## 14. Correlation

Include trace/span IDs and safe request/operation IDs in every relevant log. This enables navigation from a trace span to its logs and across asynchronous stages.

Do not create metric labels from request IDs; their high cardinality is unsuitable for metrics.

## 15. Error Logging

Log actionable error context:

- Stable error category/code
- Dependency and operation
- Retry attempt and final result
- Timeout/deadline remaining
- Exception type and useful stack trace
- Safe identifiers and deployment version

Avoid logging the same exception at every layer. The responsible boundary should record it with outcome, reducing noise and duplicate alerts.

## 16. Sensitive Data

Never log:

- Passwords, OTPs, recovery codes
- Access/refresh/session/API tokens
- Private keys or secrets
- Full payment data
- Raw request/response bodies by default

Use allowlists, redaction, tokenization, field-level access, encryption, and retention policies. Logs are a sensitive database.

## 17. Cardinality and Cost

Logs support high-cardinality search better than metrics, but unlimited fields still increase indexing and storage cost.

Control:

- Verbosity by environment
- Sampling of repetitive success events
- Index only useful fields
- Retention by log class
- Maximum event/stack size
- Dynamic debug windows with expiry

## 18. Sampling

Possible policies:

- Keep all errors and rare events.
- Sample common successful requests.
- Rate-limit repeated identical errors.
- Increase detail temporarily for selected tenant/trace safely.

Sampling must preserve enough count information to avoid misleading analysis. Audit logs generally should not be sampled.

## 19. Retention and Lifecycle

Example:

```text
debug: 3 days hot
application: 14 days hot + 90 days archive
security/audit: policy-defined protected archive
```

Retention follows investigation, compliance, privacy, and cost needs. "Keep everything forever" increases breach and cost exposure.

## 20. Log-Based Alerts

Logs can alert on rare semantic events such as `schema_migration_failed`, but high-volume health alerts should normally use metrics. Counting logs can be delayed, expensive, and affected by pipeline loss.

Use log alerts when event semantics matter and include a runbook.

## 21. AWS-Oriented Example

Applications may emit to stdout, CloudWatch Logs agents/service integrations collect events, CloudWatch Logs Insights searches recent data, subscription filters/Kinesis/Firehose route streams, and S3 stores long-term archives.

CloudTrail provides AWS API audit events; application logs still explain domain behavior.

## 22. Observing the Logging System

Monitor:

- Events/bytes by service and level
- Collection/export errors
- Buffer usage and oldest event age
- Dropped/sampled event counts
- Ingestion and indexing delay
- Query latency and cost
- Schema parsing failures
- Collector/backend availability

If telemetry can fail silently, incident responders may trust incomplete evidence.

## 23. Advantages

- Rich event-specific context
- Flexible high-cardinality investigation
- Useful for debugging and incident reconstruction
- Can preserve stack traces and state transitions

## 24. Limitations and New Problems

- High volume, storage, indexing, and query cost
- Sensitive-data leakage
- Delivery delay/loss/duplicates
- Unstructured noise and schema drift
- Searching logs alone is slower than metric-first detection

## 25. Common Mistakes

- Unstructured prose only
- Different schema in every service
- Secrets/tokens/raw bodies logged
- Request IDs as metric labels
- All normal events logged at error level
- Logs only on ephemeral local disk
- Unbounded buffering
- No collector/backend monitoring
- Sampling audit events
- No trace/deployment correlation

## 26. Design Checklist

- Which event classes and users exist?
- What structured schema and stable event/error names?
- Which safe correlation/resource/version fields are required?
- How are events collected, buffered, retried, and prioritized?
- What can be dropped or sampled?
- How are sensitive fields prevented/redacted?
- What hot/archive retention and access apply?
- How are duplicates, ordering, and timestamps interpreted?
- Is the logging pipeline itself monitored?

## 27. Interview Summary

Logs are detailed event records used to explain what happened. At scale, emit structured events to a centralized pipeline with agents, bounded buffering, searchable hot storage, and cheaper archive. Standardize schema, severity, stable event/error codes, timestamps, deployment and trace context. Protect sensitive data, control sampling/retention/cost, tolerate duplicates and out-of-order delivery, and monitor dropped events and ingestion lag. Use metrics for broad detection, traces for request paths, and logs for detailed explanation.

## 28. Popular Interview Questions

### 1. Structured vs unstructured logs?

Expected answer points:

- Structured fields are machine-queryable and schema-controlled.
- Human message can remain, but alerts/search use stable fields.

### 2. Why centralize logs?

Expected answer points:

- Ephemeral/distributed instances and cross-service requests.
- Unified search, retention, correlation, access, and alerting.

### 3. Logs vs metrics vs traces?

Expected answer points:

- Detailed events, aggregate health, causal request path.
- Use together from alert to trace to logs.

### 4. What fields should every application log contain?

Expected answer points:

- Time, severity/event, service/env/Region/version, result/error/duration.
- Trace/span/request and safe operation identifiers.

### 5. How handle logging destination outage?

Expected answer points:

- Bounded memory/disk, batch/retry/jitter, priority/sample/drop policy.
- Never allow unbounded buffer to crash workload.

### 6. What must not be logged?

Expected answer points:

- Passwords, OTPs, tokens, secrets, payment details, unnecessary bodies/PII.
- Allowlist/redact and restrict access/retention.

### 7. Why can logs arrive out of order or duplicate?

Expected answer points:

- Multiple sources, clock skew, batching and retries after lost ack.
- Use trace/business sequence and event/ingestion timestamps.

### 8. How control log cost?

Expected answer points:

- Severity/volume policy, sample common events, index useful fields.
- Tiered hot/archive retention and event size limits.

### 9. Should alerts be based on logs?

Expected answer points:

- Useful for rare semantic events; metrics better for high-volume symptoms/SLOs.
- Consider ingestion delay/loss and add runbook.

### 10. How know logging is working?

Expected answer points:

- Monitor collector/export, buffer, drops, oldest age, ingestion lag, parse/query failures.
- Synthetic/metamonitoring of the pipeline.
