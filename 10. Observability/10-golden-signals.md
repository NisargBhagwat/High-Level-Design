# Golden Signals

## 1. Definition

The four golden signals are:

1. Latency
2. Traffic
3. Errors
4. Saturation

They provide a compact starting point for monitoring user-facing distributed services.

## 2. Problem They Solve

Systems expose thousands of metrics. Teams can monitor CPU, threads, disks, and caches but still miss user impact.

Golden signals force coverage of demand, user outcome, response time, and capacity pressure before adding detailed diagnostics.

## 3. Relationship

```mermaid
flowchart LR
    T["Traffic increases"] --> S["Saturation grows"]
    S --> L["Latency rises"]
    L --> E["Timeouts / errors rise"]
    E --> R["Retries add more traffic"]
    R --> S
```

The signals often form an overload feedback loop. Interpret them together.

## 4. Latency

Latency is time to serve an operation. Measure:

- End-to-end and dependency latency
- p50/p95/p99/distribution
- SLO threshold success
- Successful and failed-request latency separately
- Queue/pool wait vs processing time

A fast `500` is still an error; mixing it into all-request average can make latency appear improved during outage.

## 5. Traffic

Traffic is demand placed on the system in domain-relevant units:

- Requests/queries/transactions per second
- Messages/events/bytes per second
- Concurrent streams/sessions
- Jobs or records per interval

Measure offered traffic and completed goodput. Retries can increase attempts without increasing useful work.

## 6. Errors

Errors include more than HTTP `5xx`:

- Explicit failures
- Timeouts/cancellations
- Invalid/corrupt results
- Partial/degraded results if not acceptable
- Missed workflow deadlines
- Async DLQ/permanent failures

Break down by stable error category, operation, dependency, Region, and version. Keep denominator visible.

## 7. Saturation

Saturation is how close demand is to a resource limit or how much work waits because capacity is full.

Examples:

- CPU throttling/run queue
- Memory/GC pressure
- Connection/thread pool queue
- Disk I/O queue/capacity
- Queue backlog/oldest age
- Quota/concurrency utilization
- Database locks/replication lag

Utilization alone is not saturation. 90% CPU may be healthy; requests waiting for CPU indicate saturation.

## 8. Online Service Example

| Signal | Checkout measurement |
|---|---|
| Latency | Request histogram and <=2s good-event ratio |
| Traffic | Checkout attempts/s and completed orders/s |
| Errors | Incorrect/failed/timed-out eligible checkouts |
| Saturation | Active requests, pool waits, payment concurrency, DB pressure |

## 9. Queue/Streaming Example

| Signal | Consumer measurement |
|---|---|
| Latency | End-to-end event age and processing duration |
| Traffic | Produce and consume records/s/bytes/s |
| Errors | Processing failures, retries, DLQ, invalid records |
| Saturation | Backlog, oldest age, partition lag, worker/dependency capacity |

## 10. Batch Job Example

- Latency: job duration and completion before deadline
- Traffic: records/bytes processed
- Errors: failed job/rejected records/incomplete output
- Saturation: worker/queue/resource limits and estimated finish time

A batch job succeeding after its business deadline may be a failure.

## 11. Client-Side Golden Signals

Server metrics miss DNS, connection, CDN, browser, mobile, rendering, and last-mile issues. Use RUM/synthetic telemetry for critical client journeys, with privacy/sampling controls.

Compare client and server latency/error to localize the boundary.

## 12. Golden Signals vs RED

RED: Rate, Errors, Duration for request services. It closely matches traffic, errors, latency.

Golden signals add saturation explicitly, helping predict imminent failure and capacity limits.

## 13. Golden Signals vs USE

USE: Utilization, Saturation, Errors for resources. It diagnoses infrastructure.

Use golden/RED at service/user boundary and USE for underlying resources.

## 14. Aggregation

Always inspect global and bounded dimensions:

- Region/AZ
- Operation/route
- Version/canary
- Client type
- Dependency
- Tenant tier

Global health can hide one failing slice. Unbounded per-user metrics create cardinality problems.

## 15. Baselines and Seasonality

Traffic and latency vary by hour/day/event. Compare with historical baseline, but alert primarily on SLO/user impact rather than any deviation.

An expected traffic spike can still saturate capacity; "seasonal" does not mean safe.

## 16. Alerting

- Page on high error/latency SLO burn.
- Page or mitigate imminent saturation with known short time-to-impact.
- Use traffic to validate denominator and detect disappearance/spike.
- Group related signals to avoid one page per cause/instance.

Golden signals are categories, not universal thresholds.

## 17. Dashboards

Top section should show:

```text
SLO/budget | latency | traffic | errors | saturation
```

Then split by Region/operation/version/dependency and link to traces/logs.

## 18. Capacity Planning

Traffic and saturation establish capacity curve; latency/errors identify the knee where goodput stops increasing.

Load-test to find:

- Maximum sustainable traffic
- Saturation indicator that predicts failure
- Required failure/headroom capacity
- Autoscaling delay
- Dependency/quota limits

## 19. AWS-Oriented Example

CloudWatch ALB/API metrics provide request count, target response time, status errors, and capacity-related signals. Application custom metrics add business correctness and pool/queue saturation. X-Ray/OTel traces diagnose latency path.

Managed service metrics still need mapping to user journey.

## 20. Observability Gaps

Golden signals can all look healthy while:

- One rare critical operation fails
- Data is semantically wrong
- Security/privacy incident occurs
- Users abandon before request
- Telemetry is missing

Add business/correctness/security and telemetry-quality indicators according to risk.

## 21. Testing

Inject load, latency, dependency failure, timeouts, queue backlog, resource exhaustion, one-Region/version failure, and telemetry loss. Verify all relevant golden signals respond before and during user impact.

## 22. Advantages

- Small universal starting framework
- Connects demand, outcome, response time, capacity
- Useful across online, queue, and batch systems
- Supports dashboards, alerts, capacity analysis

## 23. Limitations and New Problems

- Needs domain-specific definitions
- Does not cover correctness/security/business alone
- Aggregation can hide slices
- Saturation is resource-specific
- Too many labels/signals still create cost

## 24. Common Mistakes

- CPU called saturation without wait/limit context
- Average latency only
- HTTP 5xx as only errors
- Request attempts called useful traffic
- Queue depth without oldest age/processing rate
- No segmentation by Region/operation/version
- Every golden signal pages separately
- Golden signals considered complete observability

## 25. Design Checklist

- What user-relevant latency and threshold/distribution?
- What offered demand and useful completed traffic?
- Which technical and business outcomes count as errors?
- Which resource/queue/quota reveals saturation?
- Are success/error latency separate?
- Are Regions/operations/versions/dependencies segmented?
- Are client-side and async/batch deadlines covered?
- How do signals map to SLO, alerts, dashboards, capacity tests?
- What correctness/security/telemetry-quality signals are additionally needed?

## 26. Interview Summary

The golden signals are latency, traffic, errors, and saturation. Measure latency distributions and SLO thresholds for success/error separately; traffic in domain units including useful goodput; errors including timeout, incorrect/degraded, and missed deadlines; saturation as waiting/near-limit pressure rather than utilization alone. Apply them at user boundary, segment by bounded dimensions, use RED for services and USE for resources, and supplement with business correctness, security, and telemetry-quality indicators.

## 27. Popular Interview Questions

### 1. What are the golden signals?

Expected answer points:

- Latency, traffic, errors, saturation.
- Minimum user-service monitoring framework.

### 2. Why separate success and error latency?

Expected answer points:

- Fast failures can lower overall latency misleadingly; slow errors are also harmful.
- Analyze both outcomes and SLO threshold.

### 3. Traffic vs throughput/goodput?

Expected answer points:

- Offered attempts/demand versus completed work and useful correct completions.
- Retries can raise traffic without goodput.

### 4. What counts as an error?

Expected answer points:

- Explicit failures, timeout, incorrect/degraded, missed deadline per user contract.
- HTTP code alone is insufficient.

### 5. Utilization vs saturation?

Expected answer points:

- Utilization is resource use; saturation is queued/waiting/near hard limit demand.
- High utilization can be healthy without waiting.

### 6. Golden signals for a queue?

Expected answer points:

- End-to-end age/processing latency, produce/consume traffic, errors/retry/DLQ.
- Backlog/oldest age/worker-dependency saturation.

### 7. RED vs golden signals?

Expected answer points:

- RED is Rate/Errors/Duration; maps to first three.
- Golden adds saturation.

### 8. USE vs golden signals?

Expected answer points:

- USE diagnoses resource utilization/saturation/errors.
- Golden/RED starts at user service symptoms.

### 9. How do golden signals support capacity planning?

Expected answer points:

- Relate traffic to saturation, latency, errors, and goodput knee.
- Load-test headroom, scaling delay, dependency limits.

### 10. Are golden signals sufficient?

Expected answer points:

- No; add correctness/business/security/freshness and telemetry health.
- Segment to avoid hidden localized failures.
