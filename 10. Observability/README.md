# Observability for High-Level System Design

Observability is the ability to understand a system's internal behavior from the signals it produces, especially when failures are new, partial, distributed, or difficult to reproduce.

Monitoring asks known questions through predefined checks and alerts. Observability makes telemetry rich and connected enough to investigate both known and unknown questions. A production system needs both.

This module is cloud-neutral. AWS services are used only as concrete examples.

## 1. Learning Path

### Stage 1: Core Telemetry Signals

1. [Logs](./01-logs.md)
2. [Metrics](./02-metrics.md)
3. [Distributed Traces](./03-traces.md)

Learn the strengths, costs, schemas, and failure modes of detailed events, aggregate time series, and causal request paths.

### Stage 2: Standardization and Correlation

4. [OpenTelemetry Basics](./04-opentelemetry-basics.md)
5. [Correlation IDs](./05-correlation-id.md)

Learn instrumentation, context propagation, Collector architecture, trace/request/business identities, and cross-signal navigation.

### Stage 3: Operational Understanding and Response

6. [Dashboards](./06-dashboards.md)
7. [Alerts](./07-alerts.md)

Learn to turn telemetry into decision-focused views and actionable notifications.

### Stage 4: Reliability Measurement

8. [SLI, SLO, and SLA](./08-sli-slo-sla.md)
9. [Error Budget](./09-error-budget.md)
10. [Golden Signals](./10-golden-signals.md)

Learn user-centered reliability objectives, allowed failure, burn rates, and minimum monitoring coverage.

### Stage 5: Health and Traffic Admission

11. [Health Checks](./11-health-checks.md)
12. [Readiness, Liveness, and Startup Probes](./12-readiness-liveness-probes.md)

Learn the difference between user health, traffic readiness, local process recovery, startup, and graceful draining.

## 2. Monitoring vs Observability

| Dimension | Monitoring | Observability |
|---|---|---|
| Primary goal | Detect known bad conditions | Explain system behavior, including unknown failures |
| Typical tools | Alerts, dashboards, health checks | Correlated logs, metrics, traces, profiles/context |
| Question style | "Is error rate too high?" | "Why only Android users in Region A after version N?" |
| Output | Notification/status | Evidence and investigation paths |

They are complementary. Observability without alerts can leave failures unnoticed; alerts without diagnostic telemetry wake humans who cannot explain the problem.

## 3. The Three Core Signals

```mermaid
flowchart LR
    M["Metric: p99 latency is high"] --> T["Trace: payment call is critical path"]
    T --> L["Log: provider timeout after connection-pool wait"]
    L --> C["Change: version/config deployed at incident start"]
```

### Metrics

Efficient aggregate detection, trends, SLOs, alerts, and capacity.

### Traces

One sampled request's causal path, timing, retries, fan-out, and queues.

### Logs

Detailed discrete events, exceptions, state transitions, and high-cardinality context.

Use a metric to establish scope/frequency; one trace or log is not fleet-wide proof.

## 4. Observability Evolution

### Level 0: local print statements

```text
single server -> local file/stdout
```

Simple, but ephemeral, unstructured, uncorrelated, and invisible across instances.

### Level 1: centralized structured logs

Adds search and cross-instance history. New problem: high volume and slow aggregate detection.

### Level 2: metrics, dashboards, and alerts

Adds efficient health trends and unattended detection. New problem: aggregation says what, not why.

### Level 3: distributed tracing and context

Adds request path and critical-path diagnosis. New problem: instrumentation, sampling, cost, and propagation gaps.

### Level 4: SLO/error-budget operations

Connects telemetry to user reliability and release decisions. New problem: poor indicators or policy can optimize wrong behavior.

### Level 5: governed unified telemetry

OpenTelemetry-style standards, semantic conventions, collectors, signal correlation, cost/privacy controls, telemetry quality, and metamonitoring.

Each level solves a real limitation and introduces operational work. Do not collect data without a question, owner, or retention policy.

## 5. End-to-End Telemetry Architecture

```mermaid
flowchart TB
    U["Users / synthetic clients"] --> A["Instrumented applications"]
    A --> AG["Local OTel/telemetry agents"]
    H["Hosts / containers / managed services"] --> AG
    AG --> G["Regional collector gateways"]
    G --> M["Metrics backend"]
    G --> T["Trace backend"]
    G --> L["Log search"]
    G --> O["Object archive"]
    M --> D["Dashboards / SLOs / alerts"]
    T --> D
    L --> D
```

Architecture responsibilities:

- SDK/agent: instrument, aggregate/batch, propagate context, local metadata.
- Gateway: memory limit, retry, filtering, sampling, enrichment, routing.
- Backends: store, index, query, visualize, evaluate rules.
- Archive: long-term low-cost retention where needed.

Every queue/buffer must be bounded, every exporter timed out, and every telemetry layer observed.

## 6. Signal Selection Matrix

| Question | Best starting signal | Drill-down |
|---|---|---|
| Are users failing now? | SLI metric/alert | Region/operation/version dashboard |
| Where is request slow? | Trace | Span-correlated logs |
| What exact error/context? | Structured log | Related trace/deployment |
| Is resource near limit? | Saturation metric | Resource logs/profiles/traces |
| Is async work delayed? | Oldest-age/freshness metric | Message trace/log/event ID |
| Did a business action complete? | Business SLI + durable outcome/audit | Correlated operation records |
| Is telemetry missing? | Metamonitoring/black-box check | Collector/backend diagnostics |

## 7. Instrumentation Principles

1. Start at critical user/business journeys.
2. Define stable service, environment, Region, operation, version identity.
3. Instrument boundaries: inbound, dependency, database, queue, background job.
4. Add business outcomes and correctness, not only technical status.
5. Propagate trace context and stable business operation IDs.
6. Keep metric labels/span names bounded.
7. Prevent secrets and unnecessary personal data.
8. Use automatic instrumentation for breadth and manual instrumentation for meaning.
9. Benchmark overhead and bound export queues.
10. Treat telemetry schemas as versioned APIs.

## 8. Correlation Model

```text
trace ID   -> one causal distributed request/workflow segment
span ID    -> one operation/attempt inside trace
request ID -> one public/inbound request/support reference
event ID   -> one emitted message/event
operation ID/idempotency key -> one logical business mutation
entity ID  -> order/payment/customer resource (access-controlled)
```

A workflow lasting days may have many traces but one order/payment operation ID. Do not place any of these high-cardinality IDs in metric labels.

## 9. Golden Signals, RED, and USE

| Method | Signals | Best level |
|---|---|---|
| Golden | Latency, Traffic, Errors, Saturation | User-facing service baseline |
| RED | Rate, Errors, Duration | Request-driven services |
| USE | Utilization, Saturation, Errors | Infrastructure/resources |

Add domain signals:

- Queue oldest age/freshness
- Business correctness/completion
- Durability/reconciliation
- Security/abuse
- Cost
- Telemetry data quality

## 10. SLO to Alert Flow

```mermaid
flowchart LR
    J["Critical user journey"] --> I["SLI: good / valid events"]
    I --> O["SLO over a window"]
    O --> B["Error budget"]
    B --> R["Fast / slow burn-rate alerts"]
    R --> P["Incident and release policy"]
```

This prevents arbitrary alert thresholds. The alert reflects how quickly user reliability is being consumed, while cause metrics remain diagnostic.

## 11. Dashboard and Alert Separation

### Dashboard

Answers a decision/investigation question and supports drill-down.

### Alert

Actively notifies an owner when urgent action is required.

Use pages for immediate user impact, tickets for nonurgent capacity/reliability work, and annotations/events for context. Humans should not be required to continuously watch a dashboard.

## 12. Health Signal Hierarchy

```text
liveness: can this local process make progress, and will restart help?
startup: has valid initialization completed?
readiness: should this instance receive new traffic?
target health: should this endpoint remain in load-balancer/discovery?
service SLI: can the fleet serve users correctly?
synthetic journey: can an external client complete critical flow?
```

One always-200 endpoint cannot represent all levels. Deep shared-dependency checks can create restart/removal cascades.

## 13. End-to-End Example: Checkout

### Telemetry

- Metric: checkout good/valid ratio, <=2s ratio, traffic, payment saturation.
- Trace: API -> order -> inventory -> payment -> database -> event.
- Logs: stable error code, attempt, dependency, order/payment IDs, trace/span IDs.
- Business reconciliation: exactly one correct order/payment outcome.

### SLO

```text
99.9% of eligible checkout attempts return one correct result within 2 seconds
over a rolling 28-day window.
```

### Alert

Fast error-budget burn pages checkout on-call. Alert includes Region, operation, version, traffic, dashboard, exemplar traces, and runbook.

### Investigation

1. Dashboard shows Region A and new version affected.
2. Metric exemplar opens slow trace.
3. Critical path shows payment pool acquisition.
4. Correlated logs show provider timeout/retries.
5. Saturation metric confirms pool full and retry amplification.
6. Rollback/degradation is applied and SLI recovery verified.

### Health

Recommendation outage does not fail checkout readiness because checkout can omit it. A locally deadlocked instance fails liveness. During shutdown, readiness is removed before draining.

## 14. Cost and Cardinality

Telemetry cost roughly grows with:

- Logs: events * event bytes * indexed fields * retention
- Metrics: number of unique time series * scrape frequency * retention
- Traces: requests * spans/request * sample rate * span bytes * retention

Controls:

- Bounded label/attribute/event schemas
- Route templates and stable error categories
- Sampling common traces/logs while preserving errors/rare paths
- Recording rules and tiered retention
- Cardinality limits and per-tenant budgets
- Query limits and dashboard refresh discipline

Never reduce telemetry blindly during an incident; define priority and dynamic controls before one.

## 15. Security and Privacy

- Never collect passwords, tokens, secrets, OTPs, or private keys.
- Minimize personal/business-sensitive attributes.
- Redact at source/collector before broad storage.
- Encrypt telemetry in transit/at rest.
- Apply tenant and role-based access.
- Audit searches/exports of sensitive logs.
- Do not trust incoming trace/baggage/correlation fields.
- Define retention and deletion by signal class.

Observability systems are high-value datasets and production dependencies.

## 16. Metamonitoring

Observe the observability system:

- SDK/agent/collector accepted/exported/dropped telemetry
- Queue/buffer age and utilization
- Backend ingestion/query/rule delay/errors
- Time-series cardinality/storage capacity
- Trace completeness/sampling
- Log parsing/schema failures
- Alert delivery and on-call acknowledgment
- Synthetic signal through complete alert path

Use external black-box checks because the internal monitoring stack can fail with the service.

## 17. Incident Workflow

1. Alert identifies user symptom and severity.
2. Acknowledge and assign incident roles.
3. Verify impact through independent signal/black-box check.
4. Segment by Region, operation, client, version, tenant tier.
5. Check recent deployment/config/dependency change.
6. Use trace critical path and correlated logs for cause.
7. Mitigate first: rollback, failover, degrade, shed load, disable feature.
8. Verify SLI, saturation, and backlog recovery.
9. Communicate and preserve evidence/timeline.
10. Review detection gaps, noisy alerts, dashboards, runbooks, and instrumentation.

## 18. Interview Approach

For a system design:

1. Define critical user journeys and correctness.
2. Define SLIs, objectives, windows, and error budgets.
3. Add golden/RED signals at each service and USE for resources.
4. Add queue/freshness/business signals for async workflows.
5. Design structured logs, metrics, traces, and context propagation.
6. Select OTel SDK/Collector topology, sampling, buffering, and backends.
7. Define dashboards, symptom alerts, runbooks, and escalation.
8. Separate liveness, startup, readiness, and external synthetics.
9. Bound cost/cardinality and protect sensitive telemetry.
10. Monitor the telemetry/alerting pipeline and test failures.

For every signal answer:

> What question does it answer, what action follows, and how do we know the signal itself is trustworthy?

## 19. AWS Service Mapping

| Need | AWS example |
|---|---|
| Logs/queries | CloudWatch Logs and Logs Insights |
| Metrics/alarms/dashboards | CloudWatch |
| Tracing/service map | X-Ray / CloudWatch Application Signals |
| OpenTelemetry distribution | AWS Distro for OpenTelemetry |
| External checks | CloudWatch Synthetics / Route 53 health checks |
| Browser experience | CloudWatch RUM |
| Long-term telemetry archive | S3 |

The architecture should remain understandable without product names: instrument, collect, process, store, query, alert, correlate, retain, and secure.

## 20. Production Checklist

- Critical journeys, SLI/SLO/window/error-budget policy
- Good/valid outcomes include correctness and deadlines
- Golden/RED/USE plus business/queue/freshness signals
- Structured logs with safe trace/request/operation IDs
- Histograms and bounded metric labels/cardinality
- Trace context across HTTP/RPC/queues and deliberate sampling
- Stable resource/service/version semantic conventions
- HA bounded Collector pipeline with drop/backpressure monitoring
- User-first dashboards with changes and drill-down
- Actionable symptom/burn-rate alerts with runbooks/escalation
- Separate liveness/startup/readiness and external health
- Telemetry security, privacy, access, retention, cost budgets
- Metamonitoring, synthetic alert tests, game days, post-incident improvements

## 21. Official References

- [OpenTelemetry Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE: The Art of SLOs](https://sre.google/resources/practices-and-processes/art-of-slos/)
- [Prometheus Instrumentation Practices](https://prometheus.io/docs/practices/instrumentation/)
- [Prometheus Alerting Practices](https://prometheus.io/docs/practices/alerting/)
- [Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

## 22. Popular Interview Questions

### 1. Monitoring vs observability?

Expected answer points:

- Monitoring evaluates known conditions; observability supports explaining unknown internal behavior from outputs.
- Both need correlated telemetry and action paths.

### 2. Logs vs metrics vs traces?

Expected answer points:

- Detailed events, aggregate numeric health, causal request path.
- Metric alert -> representative trace -> detailed logs.

### 3. What is OpenTelemetry?

Expected answer points:

- Vendor-neutral APIs/SDKs, semantic conventions, context, OTLP, Collector.
- It is not the storage/dashboard backend.

### 4. How control telemetry cost?

Expected answer points:

- Bounded cardinality/schema, sampling, aggregation/recording rules, tiered retention.
- Per-tenant/query budgets and observe drops/coverage.

### 5. What are golden signals?

Expected answer points:

- Latency, traffic, errors, saturation.
- Supplement with correctness/business/freshness/security and telemetry health.

### 6. SLI vs SLO vs SLA?

Expected answer points:

- Measurement, internal target, external agreement with consequences/terms.
- Explicit good/valid events, threshold, scope, window.

### 7. What is an error budget?

Expected answer points:

- Allowed bad events from `1-SLO`; burn rate measures consumption speed.
- Drives alerts and release/reliability policy.

### 8. How design useful alerts?

Expected answer points:

- Page urgent actionable user symptom/SLO burn; ticket nonurgent work.
- Window/minimum traffic/grouping/runbook/owner/escalation/metamonitoring.

### 9. What belongs on a service dashboard?

Expected answer points:

- SLO and golden signals, traffic/error denominator, Regions/operations/versions.
- Changes, dependencies, saturation, links to traces/logs/runbook.

### 10. Correlation ID vs trace ID?

Expected answer points:

- Trace ID one distributed trace; public/business correlation may span traces.
- Distinguish request/event/idempotency/entity IDs and never use as auth/metric label.

### 11. Head vs tail trace sampling?

Expected answer points:

- Early cheap decision vs outcome-aware error/slow selection after buffering.
- Tail needs trace-aware routing/memory and both require drop/coverage monitoring.

### 12. Liveness vs readiness vs startup?

Expected answer points:

- Restart local stuck process, traffic admission, initialization guard.
- Keep liveness shallow and avoid shared dependency restart cascades.

### 13. Health check vs SLI?

Expected answer points:

- Check drives component/routing action; SLI measures fleet user outcome.
- Local ready does not prove DNS/LB/auth/business journey.

### 14. How observe asynchronous systems?

Expected answer points:

- Arrival/completion/error, backlog/oldest age/freshness, processing duration, retry/DLQ.
- Message/event/business IDs and producer/consumer traces/links.

### 15. How know observability is working?

Expected answer points:

- Metamonitor SDK/collector/backend/rule/delivery/drop/lag/cardinality.
- Independent synthetics and test alerts/game days through full path.
