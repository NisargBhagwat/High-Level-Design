# System Performance

This document explains system performance for high level design interviews and practical engineering discussions.

The goal is to understand:

- What system performance means.
- Which metrics matter.
- How large engineering organizations measure performance.
- How to test performance.
- How to diagnose bottlenecks.
- How to improve latency, throughput, scalability, and resource efficiency.
- How to explain performance clearly in interviews.

Performance is not only about making code faster. It is about making the whole system deliver expected user experience under expected and unexpected load.

---

## Table of Contents

1. [What System Performance Means](#1-what-system-performance-means)
2. [Core Performance Metrics](#2-core-performance-metrics)
3. [Golden Signals](#3-golden-signals)
4. [SLI, SLO, SLA, and Error Budget](#4-sli-slo-sla-and-error-budget)
5. [Latency Deep Dive](#5-latency-deep-dive)
6. [Throughput and QPS](#6-throughput-and-qps)
7. [Saturation and Resource Utilization](#7-saturation-and-resource-utilization)
8. [Performance Metrics by Layer](#8-performance-metrics-by-layer)
9. [Observability for Performance](#9-observability-for-performance)
10. [Performance Testing Types](#10-performance-testing-types)
11. [Load Testing](#11-load-testing)
12. [Stress, Spike, Soak, and Scalability Testing](#12-stress-spike-soak-and-scalability-testing)
13. [Benchmarking](#13-benchmarking)
14. [Capacity Planning](#14-capacity-planning)
15. [Performance Bottleneck Diagnosis](#15-performance-bottleneck-diagnosis)
16. [Common Optimization Techniques](#16-common-optimization-techniques)
17. [Database Performance](#17-database-performance)
18. [Cache Performance](#18-cache-performance)
19. [Queue and Async Performance](#19-queue-and-async-performance)
20. [Frontend and API Performance](#20-frontend-and-api-performance)
21. [Cloud and AWS Performance Examples](#21-cloud-and-aws-performance-examples)
22. [Performance Practices Used by Large Tech Companies](#22-performance-practices-used-by-large-tech-companies)
23. [Performance Test Plan and Report Template](#23-performance-test-plan-and-report-template)
24. [Interview Answer Framework](#24-interview-answer-framework)
25. [Common Interview Questions](#25-common-interview-questions)
26. [Final Mental Model](#26-final-mental-model)

---

## 1. What System Performance Means

System performance means how efficiently and reliably a system serves work.

For a web service, performance usually means:

```text
How fast does it respond?
How many requests can it handle?
How many errors happen under load?
How much resource does it consume?
How does it behave when traffic increases?
How predictable is latency?
```

For a data pipeline, performance may mean:

```text
How many events per second can it process?
How much lag exists?
How long does end-to-end processing take?
Can it recover from backlog?
```

For a storage system, performance may mean:

```text
Read throughput
Write throughput
IOPS
Durability latency
Replication lag
Query latency
```

Performance is not one metric. It is a combination of:

- Latency.
- Throughput.
- Error rate.
- Saturation.
- Availability.
- Scalability.
- Resource efficiency.
- Cost efficiency.

---

## 2. Core Performance Metrics

### Latency

Latency is the time taken to complete one operation.

Examples:

```text
API response latency = time from request received to response sent
DB query latency = time taken by database query
Queue latency = time message waits before processing
End-to-end latency = total time from user action to final result
```

Latency is usually measured in:

- milliseconds.
- seconds.

### Throughput

Throughput is the amount of work completed per unit time.

Examples:

```text
Requests per second
Transactions per second
Messages per second
MB/s processed
Orders per minute
```

### QPS and RPS

QPS:

```text
Queries per second
```

RPS:

```text
Requests per second
```

They are often used similarly in interviews.

### Error Rate

Error rate is the percentage of failed requests.

```text
Error rate = failed requests / total requests
```

Example:

```text
10,000 requests
50 failed
Error rate = 50 / 10,000 = 0.5%
```

### Availability

Availability means the percentage of time or requests where the system is usable.

Example:

```text
99.9% availability means about 43.8 minutes downtime per month.
```

### Saturation

Saturation means how full or overloaded a resource is.

Examples:

```text
CPU 90%
Memory 95%
Disk I/O queue high
Database connection pool exhausted
Queue backlog growing
Thread pool full
```

### Utilization

Utilization means how much of a resource is being used.

Saturation is stronger than utilization. A resource can have high utilization but still be healthy. Saturation means demand is exceeding or close to exceeding capacity.

### Apdex

Apdex is a user satisfaction score based on response time.

Example:

```text
Satisfied: request <= 300 ms
Tolerating: request > 300 ms and <= 1200 ms
Frustrated: request > 1200 ms
```

Formula:

```text
Apdex = (Satisfied + Tolerating / 2) / Total
```

Interview point:

> Apdex is useful when you want a simple user-experience score, but percentiles are usually better for deep performance analysis.

---

## 3. Golden Signals

Google SRE popularized four golden signals for monitoring user-facing systems:

```text
Latency
Traffic
Errors
Saturation
```

If you remember only one performance monitoring model, remember this.

### 1. Latency

How long requests take.

Track:

- p50 latency.
- p90 latency.
- p95 latency.
- p99 latency.
- Latency by endpoint.
- Latency by dependency.
- Successful request latency separately from failed request latency.

### 2. Traffic

How much demand the system is receiving.

Track:

- RPS/QPS.
- Requests by endpoint.
- Requests by region.
- Active users.
- Messages per second.
- Data volume per second.

### 3. Errors

How many requests fail.

Track:

- HTTP 5xx.
- HTTP 4xx where relevant.
- Timeout errors.
- Dependency failures.
- Retry exhaustion.
- Failed jobs.

### 4. Saturation

How full the system is.

Track:

- CPU.
- Memory.
- Disk I/O.
- Network bandwidth.
- DB connections.
- Thread pools.
- Queue depth.
- Cache memory.

### Golden Signals Example

For an order service:

```text
Latency:
p95 POST /orders latency < 500 ms

Traffic:
Order creation RPS

Errors:
Payment authorization failure rate
5xx rate

Saturation:
DB connection pool usage
CPU
Queue backlog
```

---

## 4. SLI, SLO, SLA, and Error Budget

Large engineering organizations do not only say "make it fast." They define measurable targets.

### SLI

SLI means Service Level Indicator.

It is the metric.

Examples:

```text
Percentage of successful requests
p95 checkout latency
Percentage of requests under 300 ms
Queue processing delay
```

### SLO

SLO means Service Level Objective.

It is the internal target.

Examples:

```text
99.9% of checkout requests should succeed over 30 days.
95% of search requests should complete under 300 ms.
99% of messages should be delivered within 2 seconds.
```

### SLA

SLA means Service Level Agreement.

It is the external customer promise, often with business/legal consequences.

Example:

```text
We guarantee 99.9% monthly availability.
```

### Error Budget

Error budget is the amount of failure allowed by the SLO.

Example:

```text
SLO = 99.9% success
Allowed failure = 0.1%
```

If a service has 10 million requests in a month:

```text
Allowed failed requests = 10,000,000 * 0.001 = 10,000
```

### Why Error Budgets Matter

They balance reliability and speed of development.

If error budget is healthy:

```text
Team can ship features faster.
```

If error budget is burned:

```text
Team slows feature releases and focuses on reliability/performance.
```

Interview point:

> Big companies usually convert performance and reliability goals into SLIs, SLOs, dashboards, alerts, and error budgets.

---

## 5. Latency Deep Dive

Latency is the most commonly discussed performance metric.

### Average Latency Is Dangerous

Average hides bad user experience.

Example:

```text
99 users get 100 ms
1 user gets 10,000 ms
Average looks acceptable, but one user had terrible experience.
```

Use percentiles.

### Percentiles

```text
p50 = 50% of requests are faster than this
p90 = 90% of requests are faster than this
p95 = 95% of requests are faster than this
p99 = 99% of requests are faster than this
```

Example:

```text
p50 = 80 ms
p95 = 300 ms
p99 = 2,000 ms
```

Meaning:

- Most users are fast.
- Some users see slow responses.
- Tail latency is a problem.

### Tail Latency

Tail latency means high percentile latency, usually p95/p99.

Causes:

- Garbage collection pauses.
- Slow database queries.
- Lock contention.
- Network retries.
- Queueing.
- Cold cache.
- Noisy neighbors.
- Large payloads.
- Dependency slowness.

### End-to-End Latency

Example request:

```text
Client -> Load Balancer -> API -> Auth Service -> DB -> Cache -> API -> Client
```

Total latency:

```text
Network + load balancer + app processing + dependencies + response serialization
```

### Latency Budget

Large systems often create latency budgets.

Example:

```text
Total p95 target: 300 ms

API gateway: 20 ms
Auth service: 30 ms
Application logic: 80 ms
Database: 100 ms
Cache: 10 ms
Network overhead: 60 ms
```

If database takes 250 ms, the whole request cannot meet the target.

### Queueing Latency

Latency increases sharply when a system approaches saturation.

Important idea:

```text
At 50% utilization, latency may be stable.
At 80% utilization, latency starts rising.
At 95% utilization, latency can explode.
```

Reason:

- Requests wait in queues.
- Thread pools fill.
- Connection pools fill.
- Retries add more load.

---

## 6. Throughput and QPS

Throughput measures how much work the system can complete.

### Example

```text
System handles 2,000 requests per second with p95 latency under 300 ms.
```

This is better than saying:

```text
System handles 2,000 requests per second.
```

Because throughput alone is incomplete. You must mention latency and error rate.

### Throughput vs Latency

Increasing throughput can increase latency.

Example:

```text
At 500 RPS: p95 = 80 ms
At 1,000 RPS: p95 = 150 ms
At 2,000 RPS: p95 = 600 ms
At 3,000 RPS: errors increase
```

The usable capacity is not the maximum RPS before crash. It is the maximum RPS while meeting latency and error targets.

### Peak QPS

Average QPS:

```text
requests per day / 86,400
```

Peak QPS:

```text
average QPS * peak multiplier
```

Common interview assumption:

```text
Peak = 3x to 10x average
```

### Headroom

Do not run systems at 100% capacity.

Example:

```text
Expected peak traffic = 10,000 RPS
Provision capacity = 15,000 to 20,000 RPS
```

Headroom protects against:

- Traffic spikes.
- Node failures.
- Deployments.
- Uneven load.
- Retry storms.

---

## 7. Saturation and Resource Utilization

Saturation tells you when a resource is close to overload.

### CPU Saturation

Symptoms:

- High CPU.
- Increased latency.
- Thread scheduling delays.
- Timeouts.

Solutions:

- Optimize code.
- Add instances.
- Use better instance type.
- Offload work to async workers.
- Cache expensive computations.

### Memory Saturation

Symptoms:

- High memory usage.
- Garbage collection pauses.
- OOM kills.
- Swapping.

Solutions:

- Fix memory leaks.
- Reduce object allocations.
- Tune heap.
- Add memory.
- Use streaming instead of loading full data.

### Disk Saturation

Symptoms:

- High disk latency.
- High IOPS.
- Slow database queries.
- Slow logs/checkpoints.

Solutions:

- Use faster disks.
- Add indexes carefully.
- Reduce write amplification.
- Partition data.
- Move logs/backups away from hot disks.

### Network Saturation

Symptoms:

- Slow responses.
- Packet drops.
- Retransmissions.
- Cross-AZ or cross-region latency.

Solutions:

- Compress payloads.
- Use CDN.
- Reduce response size.
- Keep services closer.
- Avoid unnecessary cross-region calls.

### Connection Pool Saturation

Symptoms:

- Requests waiting for DB connections.
- Timeouts.
- DB looks underutilized but app is slow.

Solutions:

- Tune pool size.
- Shorten transactions.
- Fix slow queries.
- Add read replicas.
- Use backpressure.

---

## 8. Performance Metrics by Layer

### Client / Frontend

Metrics:

- Page load time.
- Time to First Byte.
- First Contentful Paint.
- Largest Contentful Paint.
- Interaction to Next Paint.
- JavaScript bundle size.
- API latency from client perspective.
- Error rate.

### Load Balancer / API Gateway

Metrics:

- Request count.
- Target response time.
- 4xx and 5xx errors.
- TLS handshake time.
- Active connections.
- Rejected connections.

AWS examples:

- Application Load Balancer metrics in CloudWatch.
- API Gateway latency and integration latency.

### Application Service

Metrics:

- Request latency by endpoint.
- RPS.
- Error rate.
- CPU/memory.
- Thread pool usage.
- Garbage collection.
- Dependency latency.
- Request queueing.

### Database

Metrics:

- Query latency.
- Slow queries.
- Connection count.
- Lock waits.
- CPU.
- Disk I/O.
- Buffer cache hit ratio.
- Replication lag.
- Rows scanned vs rows returned.

### Cache

Metrics:

- Hit ratio.
- Miss ratio.
- Evictions.
- Memory usage.
- Hot keys.
- Latency.
- Connection count.

### Queue / Stream

Metrics:

- Queue depth.
- Consumer lag.
- Message processing rate.
- Message age.
- Retry count.
- Dead letter queue count.

### Infrastructure

Metrics:

- CPU.
- Memory.
- Disk.
- Network.
- Container restarts.
- Autoscaling events.
- Node health.

---

## 9. Observability for Performance

Observability means understanding system behavior from emitted data.

The three common telemetry signals are:

```text
Metrics
Logs
Traces
```

### Metrics

Metrics answer:

```text
What is happening over time?
```

Examples:

- RPS.
- p95 latency.
- Error rate.
- CPU usage.
- Queue depth.

Metrics are best for:

- Dashboards.
- Alerts.
- Trend analysis.
- Capacity planning.

### Logs

Logs answer:

```text
What happened in this specific event?
```

Examples:

```json
{"level":"ERROR","request_id":"abc123","message":"payment provider timeout","duration_ms":900}
```

Logs are best for:

- Debugging.
- Audit.
- Understanding failed requests.
- Explaining edge cases.

### Traces

Traces answer:

```text
Where did the request spend time?
```

Example:

```text
API Gateway: 10 ms
Order Service: 40 ms
Inventory Service: 80 ms
Payment Service: 300 ms
Database: 50 ms
```

Traces are best for:

- Distributed systems.
- Dependency bottlenecks.
- Root cause analysis.
- Tail latency debugging.

### OpenTelemetry

OpenTelemetry is a vendor-neutral framework for generating, collecting, and exporting telemetry data such as traces, metrics, and logs.

Interview point:

> In a large system, I would instrument services using OpenTelemetry-style telemetry: metrics for dashboards/alerts, traces for request latency breakdown, and structured logs for debugging.

### Correlation IDs

Every request should have a request ID or trace ID.

```text
Client request -> API -> Service A -> Service B -> DB
All logs include same request_id/trace_id
```

This makes debugging possible across services.

---

## 10. Performance Testing Types

Performance testing is not one test. Different tests answer different questions.

| Test Type | Question Answered |
|---|---|
| Load test | Can system handle expected traffic? |
| Stress test | Where does system break? |
| Spike test | Can system handle sudden traffic jumps? |
| Soak test | Does system stay healthy for long duration? |
| Scalability test | Does adding resources improve capacity? |
| Benchmark | Is component A faster than component B? |
| Capacity test | What is maximum safe capacity? |
| Regression test | Did new code make performance worse? |
| Chaos/performance test | How does performance behave during failures? |

---

## 11. Load Testing

### What Load Testing Means

Load testing measures performance under expected realistic traffic.

Example:

```text
Expected peak traffic:
5,000 RPS

Goal:
p95 latency < 300 ms
error rate < 0.1%
CPU < 70%
```

### Load Test Architecture

```mermaid
flowchart LR
    LT["Load Generators"] --> LB["Load Balancer"]
    LB --> App["Application Fleet"]
    App --> Cache["Cache"]
    App --> DB["Database"]
    App --> Queue["Queue"]
    Metrics["Metrics/Tracing"] --> Dashboard["Dashboard"]
    App --> Metrics
    DB --> Metrics
    Cache --> Metrics
    Queue --> Metrics
```

### What to Define Before Load Test

Define:

- Test objective.
- Traffic model.
- User journeys.
- Request mix.
- Dataset size.
- Success criteria.
- Environment.
- Ramp-up rate.
- Test duration.
- Metrics to collect.
- Rollback/stop conditions.

### Realistic Traffic Mix

Do not test only one endpoint.

Example e-commerce mix:

```text
60% browse products
20% search
10% view cart
5% add to cart
3% checkout
2% payment
```

### Ramp-Up

Bad:

```text
Immediately jump from 0 to 10,000 RPS
```

Better:

```text
0 -> 1,000 RPS -> 2,000 RPS -> 5,000 RPS -> 10,000 RPS
```

Ramp-up shows when latency starts degrading.

### Load Test Success Criteria

Example:

```text
At 5,000 RPS for 30 minutes:
p95 latency <= 300 ms
p99 latency <= 800 ms
error rate <= 0.1%
CPU <= 70%
DB connections <= 80% pool
queue age <= 30 seconds
```

### Common Load Testing Tools

Common tools:

- k6.
- JMeter.
- Gatling.
- Locust.
- Vegeta.
- wrk.

AWS examples:

- CloudWatch for metrics.
- X-Ray or OpenTelemetry for tracing.
- Distributed Load Testing on AWS.

### Load Testing Mistakes

- Testing from one machine that becomes bottleneck.
- Testing unrealistic traffic.
- Testing with empty database.
- Ignoring cache warmup.
- Ignoring p95/p99 latency.
- Ignoring downstream dependencies.
- Running tests only in staging with tiny infrastructure.
- Not defining pass/fail criteria.
- Not measuring server-side metrics.

---

## 12. Stress, Spike, Soak, and Scalability Testing

### Stress Testing

Question:

```text
Where does the system break?
```

Method:

```text
Increase load until latency/errors become unacceptable.
```

Goal:

- Find maximum capacity.
- Find bottleneck.
- Understand failure behavior.

Good system behavior under stress:

- Rejects excess requests gracefully.
- Uses rate limiting.
- Avoids cascading failures.
- Recovers after load decreases.

### Spike Testing

Question:

```text
Can the system handle sudden traffic increases?
```

Example:

```text
1,000 RPS -> 20,000 RPS within 1 minute
```

Useful for:

- Sale events.
- Viral content.
- Breaking news.
- Push notification campaigns.

Watch:

- Autoscaling speed.
- Cold starts.
- Cache stampede.
- Queue backlog.
- DB overload.

### Soak Testing

Question:

```text
Can the system stay healthy over many hours?
```

Example:

```text
Run 3,000 RPS for 12 hours.
```

Finds:

- Memory leaks.
- Connection leaks.
- Log disk growth.
- Slow queue buildup.
- Cache degradation.
- Thread leaks.

### Scalability Testing

Question:

```text
Does adding resources actually increase capacity?
```

Example:

```text
5 app instances -> 5,000 RPS
10 app instances -> 10,000 RPS?
```

If capacity does not increase, bottleneck is somewhere else:

- Database.
- Cache.
- queue.
- Lock.
- External dependency.
- Network.

### Performance Regression Testing

Question:

```text
Did this code change make performance worse?
```

Use:

- CI benchmark checks.
- Load test before major release.
- Compare p95 latency and CPU before/after.
- Track endpoint-level latency over time.

---

## 13. Benchmarking

Benchmarking compares performance of a component or approach.

Examples:

```text
PostgreSQL index A vs index B
JSON serialization library A vs B
Redis vs database for hot read
Instance type m7g.large vs m7i.large
Compression gzip vs zstd
```

### Benchmark vs Load Test

Benchmark:

```text
Tests a component or operation in controlled conditions.
```

Load test:

```text
Tests system behavior under realistic traffic.
```

Both are useful.

### Benchmark Rules

- Warm up before measuring.
- Run multiple iterations.
- Measure p50/p95/p99, not just average.
- Use realistic data size.
- Avoid testing only happy path.
- Isolate the component being tested.
- Document environment.

---

## 14. Capacity Planning

Capacity planning estimates required resources before production load arrives.

### Basic Formula

```text
Average QPS = requests per day / 86,400
Peak QPS = average QPS * peak multiplier
```

Example:

```text
100 million requests/day
Average QPS = 100,000,000 / 86,400 = about 1,157 QPS
Peak multiplier = 5
Peak QPS = about 5,785 QPS
```

### Little's Law

Little's Law:

```text
Concurrency = Throughput * Latency
```

Example:

```text
Throughput = 1,000 requests/sec
Average latency = 200 ms = 0.2 sec
Concurrency = 1,000 * 0.2 = 200 in-flight requests
```

Useful for estimating:

- Required worker threads.
- Connection pool size.
- In-flight requests.

### Capacity Planning Inputs

Estimate:

- Users.
- Requests per user.
- Peak multiplier.
- Read/write ratio.
- Payload size.
- Database QPS.
- Cache hit ratio.
- Queue volume.
- Storage growth.
- Retention period.

### Capacity Planning Output

You should be able to say:

```text
We expect 10,000 peak RPS.
Each app instance handles 1,000 RPS at p95 < 300 ms.
We need at least 10 instances, but provision 15 for headroom.
DB can handle 2,000 write QPS.
Read replicas/cache handle read traffic.
Queue workers process 5,000 messages/sec with backlog target under 1 minute.
```

---

## 15. Performance Bottleneck Diagnosis

Performance diagnosis should be systematic.

### Step 1: Identify Which Metric Is Bad

Examples:

```text
p99 latency increased
error rate increased
CPU saturated
DB connections exhausted
queue backlog growing
```

### Step 2: Find Scope

Ask:

- Is it one endpoint or all endpoints?
- One region or all regions?
- One service or all services?
- One customer or everyone?
- Read path or write path?
- New deploy or traffic spike?

### Step 3: Follow the Request Path

Use traces:

```text
API Gateway -> App -> Cache -> DB -> External API
```

Find where time is spent.

### Step 4: Check Saturation

Check:

- CPU.
- Memory.
- Disk.
- Network.
- DB connections.
- Thread pools.
- Queue depth.

### Step 5: Check Recent Changes

Common causes:

- New deployment.
- New query.
- Missing index.
- Increased traffic.
- Cache disabled.
- Dependency issue.
- Config change.
- Data growth.

### Symptom to Cause Table

| Symptom | Likely Cause |
|---|---|
| p95 latency high, CPU high | App CPU bottleneck |
| p95 latency high, DB CPU high | Slow queries or missing indexes |
| p99 latency high, average okay | Tail latency, retries, lock contention |
| Error rate high with timeouts | Dependency or saturation |
| Queue depth growing | Consumers too slow or producers too fast |
| Cache hit ratio drops | Cache eviction, key change, cold cache |
| DB connections exhausted | Slow queries, long transactions, pool misconfig |
| Latency high only after deploy | Performance regression |
| Latency high only in one region | Regional network/dependency issue |

---

## 16. Common Optimization Techniques

### Reduce Work

- Avoid unnecessary computation.
- Avoid duplicate calls.
- Remove unused fields from response.
- Use pagination.
- Avoid N+1 queries.
- Batch operations.

### Move Work

- Use async processing.
- Precompute expensive results.
- Use materialized views.
- Move static content to CDN.
- Move heavy analytics out of OLTP database.

### Cache Work

- Cache hot reads.
- Cache computed results.
- Use CDN for static assets.
- Use local cache for small config.

### Parallelize Work

- Run independent calls in parallel.
- Use worker pools.
- Use partitioned processing.

### Scale Resources

- Add app instances.
- Add read replicas.
- Add queue consumers.
- Increase instance size.
- Use autoscaling.

### Protect the System

- Rate limiting.
- Timeouts.
- Circuit breakers.
- Bulkheads.
- Backpressure.
- Load shedding.

---

## 17. Database Performance

Database is often the main bottleneck.

### Metrics

Track:

- Slow query count.
- Query latency.
- Rows scanned.
- Rows returned.
- Index usage.
- Lock wait time.
- Connection count.
- Transaction duration.
- Replication lag.
- Buffer cache hit ratio.
- Disk I/O latency.

### Common Problems

- Missing indexes.
- Bad composite index order.
- Full table scans.
- N+1 queries.
- Large offset pagination.
- Long transactions.
- Lock contention.
- Too many indexes slowing writes.
- Hot rows.
- Table/index bloat.

### Optimization

- Use `EXPLAIN ANALYZE`.
- Add indexes based on real query patterns.
- Use cursor pagination.
- Keep transactions short.
- Add read replicas for read-heavy workloads.
- Partition large tables.
- Archive cold data.
- Cache repeated reads.

### Interview Example

Problem:

```text
Order history endpoint is slow.
```

Diagnosis:

```text
Check query plan.
If scanning all orders, add index on (user_id, created_at DESC).
If response still slow due to deep pages, use cursor pagination.
If DB read CPU is high, add cache or read replica.
```

---

## 18. Cache Performance

### Metrics

Track:

- Hit ratio.
- Miss ratio.
- Latency.
- Evictions.
- Memory usage.
- Hot keys.
- Connection count.

### Cache Hit Ratio

```text
Hit ratio = cache hits / total cache lookups
```

Example:

```text
90 hits out of 100 lookups = 90% hit ratio
```

### Cache Problems

| Problem | Meaning | Fix |
|---|---|---|
| Low hit ratio | Cache not useful | Better keys, longer TTL, warmup |
| Cache stampede | Many requests rebuild same key | Locking, request coalescing, TTL jitter |
| Hot key | One key overloaded | Replicate key, local cache, split value |
| Evictions | Cache memory too small | Increase memory, better TTL |
| Stale data | Cache has old value | Invalidation, shorter TTL, versioned key |

### Interview Point

Cache improves read latency and reduces database load, but it introduces stale data and invalidation complexity.

---

## 19. Queue and Async Performance

Queues are used to decouple slow work.

### Metrics

Track:

- Queue depth.
- Message age.
- Consumer lag.
- Processing rate.
- Retry count.
- Dead letter queue count.
- Worker CPU/memory.

### Queue Backlog

Backlog grows when:

```text
producer rate > consumer rate
```

Example:

```text
Producers add 10,000 messages/sec
Consumers process 7,000 messages/sec
Backlog grows by 3,000 messages/sec
```

### Solutions

- Add consumers.
- Optimize processing.
- Batch messages.
- Partition stream.
- Drop low-priority messages if acceptable.
- Apply backpressure.
- Use priority queues.

### Async Trade-off

Async processing improves request latency, but result becomes eventually consistent.

Example:

```text
Order API returns quickly.
Email notification is sent later by worker.
```

---

## 20. Frontend and API Performance

### API Performance

Improve API performance by:

- Returning only needed fields.
- Compressing responses.
- Using pagination.
- Avoiding chatty APIs.
- Combining necessary calls carefully.
- Caching safe responses.
- Setting timeouts.
- Using async for slow work.

### Frontend Performance

Improve frontend performance by:

- CDN for static assets.
- Smaller JS bundles.
- Image compression.
- Lazy loading.
- Browser caching.
- Server-side rendering where useful.
- Avoiding unnecessary API calls.

### Payload Size

Large payloads hurt:

- Network time.
- Serialization.
- Deserialization.
- Memory.
- Browser rendering.

Bad:

```json
{
  "orders": "10,000 full order objects with all fields"
}
```

Better:

```text
Paginated response with only required fields.
```

---

## 21. Cloud and AWS Performance Examples

### Compute

AWS examples:

- EC2 Auto Scaling.
- ECS/EKS horizontal scaling.
- Lambda concurrency.

Performance concern:

- Cold starts.
- CPU/memory sizing.
- Network bandwidth.
- Autoscaling speed.

### Load Balancing

AWS examples:

- Application Load Balancer.
- Network Load Balancer.
- API Gateway.

Metrics:

- Target response time.
- 4xx/5xx count.
- Active connections.
- Healthy host count.

### Database

AWS examples:

- Amazon RDS.
- Amazon Aurora.
- DynamoDB.
- ElastiCache.

Performance examples:

- RDS read replicas for read scaling.
- Aurora replicas for read-heavy workloads.
- DynamoDB partition key design for hot partition avoidance.
- ElastiCache Redis for hot reads.

### Storage

AWS examples:

- S3 for object storage.
- CloudFront for CDN.
- EBS for block storage.
- EFS/FSx for file storage.

Performance examples:

- Use CloudFront for global static/media delivery.
- Use multipart upload for large S3 uploads.
- Use EBS provisioned IOPS for database workloads where needed.

### Observability

AWS examples:

- CloudWatch metrics/logs.
- X-Ray tracing.
- Managed Prometheus/Grafana.

Interview point:

> On AWS, I would monitor CloudWatch infrastructure metrics, application metrics, distributed traces, and logs together so I can connect user-facing latency to resource saturation and dependency behavior.

---

## 22. Performance Practices Used by Large Tech Companies

Large companies usually treat performance as an engineering system, not a one-time task.

Common practices:

### 1. Define SLOs

They define clear targets:

```text
p95 search latency < 300 ms
99.9% successful checkout requests
message delivery p99 < 2 seconds
```

### 2. Monitor Golden Signals

Dashboards focus on:

- Latency.
- Traffic.
- Errors.
- Saturation.

### 3. Use Percentiles

They care about:

- p50 for typical users.
- p95 for most users.
- p99 for worst-case users.

Average latency is not enough.

### 4. Performance Testing Before Major Launches

Before product launches, campaigns, migrations, or architecture changes:

- Run load tests.
- Run stress tests.
- Check capacity.
- Validate autoscaling.
- Prepare rollback.

### 5. Continuous Performance Regression Detection

They compare performance over time:

- Before vs after release.
- Endpoint latency trends.
- CPU per request.
- Memory per request.
- Query latency changes.

### 6. Capacity Planning

They estimate expected peak load and keep headroom.

```text
Expected peak = 50,000 RPS
Designed capacity = 75,000+ RPS
```

### 7. Production-Like Testing

Performance tests use:

- Realistic traffic mix.
- Realistic data size.
- Similar infrastructure.
- Sanitized production-like data.

### 8. Graceful Degradation

When overloaded, system should degrade non-critical features first.

Examples:

- Disable recommendations.
- Use cached results.
- Drop analytics events.
- Queue low-priority jobs.
- Return simplified response.

### 9. Protect Dependencies

They use:

- Timeouts.
- Retries with backoff.
- Circuit breakers.
- Rate limits.
- Bulkheads.
- Backpressure.

### 10. Blameless Postmortems

After performance incidents:

- Identify root cause.
- Document timeline.
- Add monitors/alerts.
- Fix system weakness.
- Improve tests.

Interview point:

> Big companies do not rely on hope. They define SLOs, measure golden signals, load test realistic traffic, watch p95/p99 latency, maintain capacity headroom, and use postmortems to continuously improve.

---

## 23. Performance Test Plan and Report Template

In interviews, it is useful to describe performance testing like a professional engineering activity.

### Test Plan Template

```text
System:
Order service

Objective:
Validate that the service handles expected peak traffic with acceptable latency and error rate.

Target:
5,000 RPS for 30 minutes
p95 latency <= 500 ms
p99 latency <= 1,000 ms
error rate <= 0.1%
CPU <= 70%
DB connection usage <= 80%
queue delay <= 30 seconds

Environment:
Production-like staging environment
Same instance family as production
Realistic database size
Sanitized production-like data

Traffic mix:
60% browse orders
20% order details
10% create order
5% cancel order
5% payment status check

Ramp-up:
0 -> 1,000 -> 2,500 -> 5,000 RPS

Metrics:
Latency percentiles, RPS, errors, CPU, memory, DB latency, cache hit ratio, queue depth, dependency latency

Stop conditions:
Error rate > 2%
p99 latency > 5 seconds for 5 minutes
DB CPU > 90%
```

### Test Report Template

```text
Summary:
Passed or failed.

Traffic achieved:
Peak RPS and duration.

Latency:
p50, p95, p99.

Errors:
Error rate and top error types.

Saturation:
CPU, memory, DB connections, queue depth.

Bottleneck:
Where the system started degrading.

Recommendation:
Index query X, increase workers, tune pool size, add cache, add read replica, etc.

Next test:
Re-run after optimization and compare results.
```

### Example Result

```text
At 5,000 RPS:
p50 = 90 ms
p95 = 420 ms
p99 = 900 ms
error rate = 0.05%
CPU = 68%
DB connections = 75%

Result:
Pass.

Observation:
At 6,500 RPS, p99 crossed 2 seconds because DB connection pool saturated.

Recommendation:
Optimize slow order-history query and evaluate read replica for read-heavy endpoints.
```

Interview point:

> A good performance test has a target, realistic traffic, production-like data, clear pass/fail criteria, and bottleneck analysis. Just generating traffic is not enough.

---

## 24. Interview Answer Framework

When asked about performance, answer in this structure:

```text
1. Define performance goal.
2. Define metrics.
3. Identify expected load.
4. Design for baseline.
5. Add observability.
6. Test under realistic load.
7. Identify bottlenecks.
8. Optimize the bottleneck.
9. Add protection mechanisms.
10. Re-test and monitor continuously.
```

### Example Answer

Question:

```text
How would you ensure an order service performs well?
```

Answer:

```text
I would first define SLOs, for example p95 order creation under 500 ms and error rate below 0.1%.

Then I would monitor golden signals: latency, traffic, errors, and saturation.

For testing, I would create a realistic load test with browse, cart, checkout, and payment traffic mix. I would measure p50/p95/p99 latency, error rate, DB query latency, cache hit ratio, and queue depth.

If latency increases, I would use traces to find whether time is spent in app code, DB, cache, or external payment provider.

Then I would optimize based on bottleneck: indexing for DB, cache for hot reads, async queue for email/notification, read replicas for read-heavy load, and autoscaling for app servers.

Finally, I would keep dashboards, alerts, and performance regression checks so performance remains stable after releases.
```

---

## 25. Common Interview Questions

### Q1. What metrics would you monitor for a web service?

Latency, traffic, errors, and saturation. More specifically: p50/p95/p99 latency, RPS, 4xx/5xx rate, CPU, memory, DB latency, cache hit ratio, queue depth, and dependency errors.

### Q2. Why is p95/p99 latency important?

Because average latency hides bad user experience. p95 and p99 show tail latency, which affects users during slow queries, retries, GC pauses, lock contention, or dependency slowness.

### Q3. What is the difference between load testing and stress testing?

Load testing checks whether the system handles expected traffic. Stress testing increases load until the system breaks to find maximum capacity and failure behavior.

### Q4. How do you find a performance bottleneck?

Start from the bad metric, identify scope, follow distributed traces, check resource saturation, inspect recent changes, then optimize the specific bottleneck.

### Q5. What is saturation?

Saturation means a resource is close to or beyond capacity. Examples include full DB connection pool, high CPU, high disk I/O, full queue, or exhausted thread pool.

### Q6. How do queues improve performance?

Queues move slow work out of the request path. The API can respond quickly while workers process tasks asynchronously. The trade-off is eventual consistency.

### Q7. How do caches improve performance?

Caches reduce repeated database or computation work. They improve latency and reduce load, but create stale data and invalidation complexity.

### Q8. How do you test if autoscaling works?

Run a controlled load or spike test, observe scaling events, instance startup time, p95 latency, error rate, and whether the system maintains SLO during scale-out.

### Q9. What is performance regression?

A performance regression happens when a new change makes latency, throughput, CPU, memory, or cost worse. Detect it using benchmarks, load tests, and production metrics.

### Q10. What is a good performance answer in HLD?

A good answer connects requirements to metrics, metrics to testing, testing to bottleneck diagnosis, and bottleneck diagnosis to architecture changes.

---

## 26. Final Mental Model

Performance should be explained like this:

```text
First define the target.
Then measure the right metrics.
Then test with realistic traffic.
Then find the bottleneck.
Then optimize the bottleneck.
Then protect the system.
Then keep monitoring continuously.
```

Remember this chain:

```text
Latency tells how fast.
Throughput tells how much.
Errors tell how often it fails.
Saturation tells how close it is to overload.
SLO tells what good enough means.
Load testing tells whether expected traffic works.
Stress testing tells where it breaks.
Tracing tells where time is spent.
Metrics tell what changed.
Logs tell what happened.
```

If you can explain golden signals, p95/p99 latency, load testing, stress testing, bottleneck diagnosis, and SLO-based performance targets, you are ready for most MNC-level system design interviews on system performance.
