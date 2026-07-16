# Metrics

## 1. What Metrics Are

A metric is a numeric measurement recorded over time, usually aggregated into a time series identified by a metric name and labels/attributes.

Examples:

```text
http_requests_total{service="checkout",status="200"}
http_request_duration_seconds{service="checkout",route="POST /orders"}
db_connections_active{pool="orders"}
```

Metrics answer: **what is changing, how much, and is the system healthy at scale?**

## 2. The Problem Before Metrics

Reading individual logs cannot quickly answer:

- What percentage of requests fail?
- Is p99 latency increasing?
- How quickly is queue backlog growing?
- Is every instance affected?
- Did a deployment change traffic or saturation?

Metrics aggregate many observations into efficient time series for trends, dashboards, SLOs, alerts, and capacity planning.

## 3. Metric Data Model

A time series is commonly:

```text
metric name + label set -> timestamped values
```

Every unique label combination creates another series:

```text
http_requests_total{service="orders",method="GET",status="200"}
http_requests_total{service="orders",method="GET",status="500"}
```

Labels enable aggregation but create cardinality cost.

## 4. Counter

A counter increases and resets only when process restarts:

```text
requests_total
errors_total
bytes_sent_total
```

Use rates/deltas over a window, not raw value:

```text
request_rate = increase in requests_total / time
```

Do not decrement counters.

## 5. Gauge

A gauge goes up and down:

```text
active_requests
queue_depth
memory_bytes
db_connections_in_use
temperature
```

Gauge is a current snapshot. A missed scrape may hide short spikes.

## 6. Histogram

A histogram counts observations in buckets and tracks count/sum:

```text
request duration <= 0.1s
request duration <= 0.3s
request duration <= 1s
request duration > 1s
```

Histograms support server-side aggregation and approximate quantiles. Bucket boundaries must match SLO and latency distribution.

## 7. Summary

A summary may calculate client-side quantiles over a window. It can provide accurate local quantiles but is difficult to aggregate correctly across instances.

For fleet-wide percentile analysis, histograms are commonly preferred. Understand the selected backend's histogram/summary semantics.

## 8. Why Averages Mislead

Example:

```text
99 requests = 50 ms
1 request = 10 seconds
average ~= 149.5 ms
```

The average hides the user suffering 10 seconds. Track percentiles/distributions such as p50, p95, p99 and SLO threshold counts.

Never average per-instance percentiles; aggregate distributions/raw buckets correctly.

## 9. Metric Naming and Units

Use stable names and one base unit:

```text
checkout_http_requests_total
checkout_http_request_duration_seconds
checkout_queue_size
```

Include unit/type convention supported by the ecosystem. Do not mix milliseconds and seconds in one metric.

## 10. Labels

Good bounded labels:

- Service
- Operation/route template
- Method
- Status class/error category
- Region/zone
- Deployment version
- Dependency

Dangerous unbounded labels:

- User/email/order/request/trace ID
- Raw URL path containing IDs
- Exception message
- Timestamp

High-cardinality details belong in logs/traces.

## 11. Cardinality Explosion

If labels have 100 services, 50 routes, 10 statuses, 5 Regions, and 20 versions:

```text
100 * 50 * 10 * 5 * 20 = 5,000,000 series
```

Every series consumes producer/backend memory, network, storage, and query CPU.

Use route templates, bounded error categories, label allowlists, aggregation, and cardinality limits.

## 12. Pull vs Push

### Pull/scrape

Monitoring system periodically requests metric endpoint. It discovers targets and knows scrape health.

### Push

Application/agent sends metrics to collector/backend. Useful for serverless, short-lived, mobile, or firewall constraints.

Do not push per-request network calls synchronously; SDK/agent aggregates and batches.

## 13. Metric Pipeline

```mermaid
flowchart LR
    A["Application / infrastructure"] --> C["SDK / agent / scraper"]
    C --> P["Collector / processing"]
    P --> T["Time-series backend"]
    T --> D["Dashboards"]
    T --> R["Recording rules / SLOs / alerts"]
```

Telemetry processing can aggregate, relabel, filter, enforce cardinality, and route.

## 14. RED and USE Methods

### RED for request-driven services

- Rate
- Errors
- Duration

### USE for resources

- Utilization
- Saturation
- Errors

These complement the four golden signals and provide a systematic starting point.

## 15. Application Metrics

Measure both technical and business outcomes:

- Request rate/error/latency
- Active operations and queues
- Dependency calls/timeouts/retries
- Cache hits/misses
- Orders accepted/completed/failed
- Payment pending/reconciled
- Consumer lag and processing age

A `200` response does not prove the business operation completed correctly.

## 16. Infrastructure Metrics

- CPU utilization and throttling
- Memory working set, GC, OOM/restarts
- Disk capacity, IOPS, latency, queue
- Network bytes/errors/connections
- Thread/event-loop/connection pool
- Container/node scheduling and limits

Infrastructure cause metrics diagnose; user-facing symptoms should drive primary paging.

## 17. Queue and Batch Metrics

For queues:

- Arrival/processing/completion rate
- Backlog count and bytes
- Age of oldest message
- Processing latency/error/retry/DLQ
- Consumer utilization

Backlog count alone is misleading when message sizes/cost differ. Oldest age often reflects user impact better.

For batch jobs: last success timestamp, runtime, records processed/rejected, lateness, and next deadline.

## 18. Missing Data

No samples can mean:

- Service is down
- Scrape/export failed
- Label/metric renamed
- No traffic
- Query bug

Distinguish `zero` from `absent`. Preinitialize known series where useful and alert on telemetry absence/metamonitoring.

## 19. Counters and Restarts

Counter resets are normal after restart. Use backend rate/increase functions that detect resets rather than manually subtracting first and last values.

Track process start time/restart count to explain discontinuities.

## 20. Recording and Aggregation Rules

Precompute expensive/common queries:

- Service-level request/error rates
- SLO good/total event rates
- Regional p99 from histogram buckets
- Error-budget burn rates

Version rules as code, test them, and avoid dropping labels needed for correct aggregation.

## 21. Exemplars

An exemplar links an aggregated metric observation or histogram bucket to a trace ID. It helps move from a p99 spike to representative slow traces without adding trace ID as a metric label.

## 22. AWS-Oriented Example

CloudWatch collects AWS service and custom metrics, supports dimensions, dashboards, alarms, metric math, and anomaly detection. Applications can emit through OpenTelemetry/CloudWatch agents and correlate with traces/logs.

Use dimensions carefully; custom high-cardinality metrics increase cost.

## 23. Metric Quality and Governance

For every metric define:

- Owner and description
- Type and unit
- Label schema/cardinality limit
- Source and aggregation
- Expected update frequency
- Dashboard/alert/SLO consumers
- Deprecation/migration plan

Telemetry is an API. Renaming a metric can silently disable alerts.

## 24. Observing the Metrics System

Monitor scrape/export success, dropped points, queue/buffer, ingestion delay, cardinality/series count, query latency/errors, rule evaluation, storage retention/capacity, and alert evaluation.

## 25. Advantages

- Efficient fleet-wide aggregation and trend analysis
- Fast alert/SLO evaluation
- Low storage per observation compared with detailed logs
- Useful for capacity and regression comparison

## 26. Limitations and New Problems

- Aggregation loses individual request detail
- Cardinality explosion
- Incorrect types/units/buckets produce misleading results
- Missing/stale telemetry ambiguity
- Instrumentation and backend cost

## 27. Common Mistakes

- Average only, no distribution
- User/request ID label
- Raw URL instead of route template
- Averaging percentiles
- Gauge used as counter or vice versa
- Mixed units
- Alerting on CPU alone instead of user impact
- No absence/pipeline monitoring
- Metric renamed without migrating alerts

## 28. Design Checklist

- Which user/business and technical questions must be answered?
- Counter, gauge, histogram, or summary?
- What unit, naming, label schema, and cardinality bound?
- What SLO threshold determines histogram buckets?
- Pull, push, or collector architecture?
- How are restarts, missing data, and delayed points handled?
- Which recording rules/dashboards/alerts consume it?
- Can metrics link to traces/logs?
- Is the metrics pipeline monitored and governed?

## 29. Interview Summary

Metrics are aggregated numeric time series for health, trends, SLOs, alerting, and capacity. Use counters for totals, gauges for current state, and histograms for latency/size distributions. Prefer percentiles and threshold ratios over averages, but aggregate histogram data rather than averaging percentiles. Keep labels bounded, use route templates and error categories, distinguish absent from zero, account for counter resets, and monitor the telemetry pipeline. Use logs/traces for high-cardinality detail.

## 30. Popular Interview Questions

### 1. Counter vs gauge?

Expected answer points:

- Counter only increases/reset and is queried as rate/increase.
- Gauge goes up/down and represents current state.

### 2. Histogram vs summary?

Expected answer points:

- Histogram buckets aggregate across instances and approximate quantiles.
- Summary often client-computes quantiles that are difficult to aggregate.

### 3. Why not average latency?

Expected answer points:

- Hides tail and user groups.
- Use distribution/percentiles and SLO threshold success.

### 4. What is cardinality?

Expected answer points:

- Number of unique label combinations/time series.
- Unbounded IDs/URLs cause memory/storage/query explosion.

### 5. Good vs bad labels?

Expected answer points:

- Bounded route/status/Region/version vs user/request/trace/raw path/message.
- High-cardinality details go to logs/traces.

### 6. RED vs USE?

Expected answer points:

- Request Rate/Errors/Duration; resource Utilization/Saturation/Errors.
- Complement user symptom and infrastructure diagnosis.

### 7. Zero vs absent?

Expected answer points:

- Zero is measured no events; absent may mean telemetry/service/query failure.
- Preinitialize/absence checks/metamonitoring.

### 8. Can p99 values be averaged across instances?

Expected answer points:

- No; percentiles are not generally composable.
- Aggregate histogram buckets/distribution then calculate.

### 9. What is an exemplar?

Expected answer points:

- Link from metric observation/bucket to representative trace.
- Correlation without high-cardinality metric label.

### 10. What metrics for a queue?

Expected answer points:

- Arrival/processing/error, backlog and oldest age, processing latency, retry/DLQ.
- Dependency and consumer saturation.
