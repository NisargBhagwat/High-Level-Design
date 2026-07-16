# p50, p95, and p99 Latency

## 1. Why "The Average Response Time Is Fast" Is Not Enough

Suppose an API serves 100 requests:

- 99 requests finish in 50 ms.
- 1 request finishes in 10 seconds.

The average is about 149.5 ms. That sounds acceptable, but one percent of users wait 10 seconds. At one million requests per day, that is 10,000 slow experiences.

An average compresses an entire distribution into one number. Percentiles show how latency is distributed and make slow users visible.

## 2. What Latency Means

Latency is the elapsed time between a defined start and end event.

For an API, possible definitions include:

- Client-observed time from sending the request to receiving the response.
- Load-balancer time from accepting the request to sending the response.
- Application processing time.
- Database query time.
- Queue waiting plus worker processing time.

Always state the boundary. A server may report 80 ms while the user observes 400 ms because DNS, connection setup, TLS, network travel, gateway processing, and response transfer are outside the server measurement.

~~~mermaid
flowchart LR
    C["Client"] -->|"DNS, connect, TLS, network"| G["Gateway"]
    G -->|"Queue and routing"| A["Application"]
    A -->|"Dependency wait"| D[("Database")]
    D --> A
    A --> G
    G --> C
~~~

## 3. What a Percentile Means

A percentile is a rank in a set of observations.

- **p50:** 50% of observations are at or below this value. It is the median.
- **p95:** 95% are at or below this value; 5% are slower.
- **p99:** 99% are at or below this value; 1% are slower.
- **p99.9:** 99.9% are at or below this value; 0.1% are slower.

If checkout p99 is 1.8 seconds, it does **not** mean the slowest request is 1.8 seconds. It means approximately 99% completed within 1.8 seconds during the stated window and scope.

## 4. A Small Calculation Example

Sort 20 observed latencies:

~~~text
20, 22, 23, 24, 25, 25, 26, 27, 28, 30,
31, 32, 33, 35, 37, 40, 45, 60, 120, 900 ms
~~~

Using the nearest-rank method:

~~~text
rank = ceiling(percentile / 100 x number of observations)
~~~

| Percentile | Rank | Observed latency |
|---|---:|---:|
| p50 | 10 | 30 ms |
| p95 | 19 | 120 ms |
| p99 | 20 | 900 ms |

Different tools may interpolate between observations, so exact values can differ slightly. The interpretation remains the same. State the tool and aggregation method when exact comparison matters.

## 5. Why p50, p95, and p99 Tell Different Stories

| Metric | What it usually reveals | Typical use |
|---|---|---|
| p50 | Normal request experience | Baseline and broad regressions |
| p95 | Frequently slow experience | User-facing SLO and release checks |
| p99 | Tail behavior | Queueing, pauses, rare dependency paths |
| Maximum | One extreme observation | Investigation, not a stable objective |

p50 can improve while p99 becomes worse. For example, a new cache may make common reads faster but send misses through a very slow database path.

The chosen percentile depends on traffic and business risk. A p99 target may be appropriate for high-volume checkout traffic. For a job that runs only 50 times per day, individual threshold counts may be more meaningful than an unstable p99.

## 6. Percentile Scope Must Be Explicit

A useful statement is:

> For successful POST /orders requests from India during the last 30 minutes, p99 client-observed latency was 900 ms.

Specify:

- Operation or route template
- Measurement boundary
- Time window
- Region or user segment
- Success and error policy
- Payload/workload class
- Software version where relevant

A fleet-wide p99 can hide one bad Availability Zone. A single endpoint p99 can hide a slow tenant or payload class. Segment only by dimensions that lead to action, and avoid unbounded metric labels such as user IDs.

## 7. Histograms and Percentile Calculation

Systems rarely retain every raw latency forever. A histogram counts observations in latency buckets:

~~~text
<= 100 ms:  82,000
<= 250 ms:  96,000
<= 500 ms:  99,100
<= 1 s:     99,800
> 1 s:         200
~~~

The monitoring backend estimates percentiles from the cumulative distribution.

### Histogram advantages

- Aggregates across instances and time.
- Supports many percentile queries later.
- Can calculate the exact proportion below an SLO threshold.

### Histogram costs and limitations

- Values are approximate when buckets are coarse.
- More buckets create more telemetry cost.
- Poor boundaries hide important changes.

Place bucket boundaries around meaningful objectives, such as 100 ms, 250 ms, 500 ms, and 1 second, rather than choosing arbitrary buckets.

## 8. Never Average Percentiles

Suppose:

- Instance A p99 is 100 ms for 99,000 requests.
- Instance B p99 is 2 seconds for 1,000 requests.

The average of those p99 values, 1.05 seconds, is not the fleet p99. Percentiles are ranks, not additive measurements.

Likewise, averaging twelve five-minute p99 values does not produce the correct hourly p99.

Correct approaches include:

- Merge raw observations, then calculate the percentile.
- Aggregate compatible histogram buckets, then estimate it.
- Use a telemetry backend designed for mergeable distributions.

## 9. Percentiles at Low Traffic

p99 needs enough observations. With 100 requests, p99 is represented by approximately one observation. With 20 requests, p99 is effectively the maximum under a nearest-rank calculation.

At low traffic:

- Use a longer window if the system is stable enough.
- Show the sample count with the percentile.
- Track counts above a fixed latency threshold.
- Inspect individual traces.
- Avoid paging on a statistically unstable percentile alone.

Low sample size does not make a slow request unimportant; it makes the aggregate estimate less stable.

## 10. Successful and Failed Request Latency

Fast failures can make aggregate latency look better:

~~~text
Database healthy: requests succeed in 300 ms
Database unavailable: requests fail immediately in 10 ms
~~~

Overall p95 may decrease during the outage.

Track:

- Latency of successful requests
- Latency of failed requests
- Error rate
- Timeout rate
- Business completion rate

Never interpret latency without correctness and errors.

## 11. Client-Side vs Server-Side Measurement

### Client-side latency

Includes network and intermediaries and is closest to user experience. It can be affected by client devices and geography.

### Server-side latency

Is easier to instrument precisely and is useful for service ownership. It excludes some user-visible delay.

Use both:

~~~text
Client latency - server latency ~= network, edge, connection, and transfer overhead
~~~

Synthetic probes and real-user monitoring can complement server metrics.

## 12. Coordinated Omission

Coordinated omission occurs when a load generator waits for one slow response before sending the next request. During the wait, it records no samples for requests that real users would still have attempted.

Example:

- Target arrival rate: 100 requests/second
- Server pauses for 5 seconds
- A closed-loop client waits and sends almost nothing during the pause

The test records a few five-second requests instead of the hundreds of delayed or rejected requests that an independent arrival process would produce. Reported percentiles look better than reality.

Mitigations:

- Use an open workload model when production arrivals are independent.
- Configure a constant arrival rate and sufficient load-generator capacity.
- Record intended schedule delay where the tool supports it.
- Monitor achieved arrival rate and dropped iterations.

## 13. Percentile SLOs and Threshold SLOs

Example percentile objective:

~~~text
p99 latency < 500 ms over each 10-minute window
~~~

Example threshold objective:

~~~text
99.9% of valid requests complete within 500 ms over 28 days
~~~

The second directly counts good and bad events and works naturally with an error budget. A percentile objective can be operationally useful but may behave abruptly around the selected rank.

Use the expression that matches the business contract and monitoring system. Do not silently treat them as identical.

## 14. What Problem Percentiles Solve and What They Add

### Before percentiles

Teams optimized averages and missed users in the slow tail.

### What percentiles solve

- Reveal the distribution rather than only its center.
- Make high-volume rare slowness measurable.
- Support user-focused objectives and regression detection.

### New problems introduced

- High percentiles need adequate sample size.
- Histograms approximate values.
- Incorrect aggregation produces meaningless numbers.
- Too many dimensions increase metric cardinality.
- One percentile still does not explain the cause.

Use traces, profiles, logs, saturation metrics, and test context to diagnose why a percentile changed.

## 15. AWS Example

Amazon CloudWatch can publish and query percentile statistics for suitable latency metrics. An AWS-based API might compare:

- CloudFront or API Gateway client-facing latency
- Application Load Balancer target response time
- Application route histograms
- RDS query and connection metrics

The service names are examples. The general design is to measure multiple boundaries, retain mergeable distributions where possible, and correlate tail changes with errors and resource saturation.

## 16. Production Checklist

- Define start and end points for every latency metric.
- Track p50, p95, p99, count, errors, and timeouts.
- Separate successful and failed operations.
- Use histogram boundaries around SLO thresholds.
- Do not average percentiles across hosts or windows.
- Show sample count and measurement window.
- Segment by bounded, actionable dimensions.
- Compare client and server latency.
- Validate the complete business journey, not only one service.
- Check the workload generator for coordinated omission.
- Correlate latency with traffic, saturation, deployments, and dependencies.

## 17. Common Misconceptions

- **"p99 is the slowest request."** It is the 99th-percentile rank; one percent may be slower.
- **"Average and p50 are the same."** The mean is affected by extremes; p50 is a rank.
- **"A lower p99 proves the release is better."** Traffic mix, errors, cache state, and sample count may have changed.
- **"Percentiles can be averaged."** They must be recomputed from an aggregate distribution.
- **"Server latency is user latency."** It excludes client, network, and some intermediary time.
- **"Only successful latency matters."** Slow or fast failures are part of system behavior.

## 18. Popular Interview Questions

1. **What do p50, p95, and p99 latency mean?**  
   Expected answer points: rank-based interpretation; percent below the value; p50 is median; p99 is not maximum.
2. **Why is average latency insufficient?**  
   Expected answer points: skewed distributions; outliers; averages hide affected users; use distribution plus errors.
3. **Can you average p99 values across servers?**  
   Expected answer points: no; ranks are not additive; merge raw observations or compatible histograms.
4. **When is p99 statistically unreliable?**  
   Expected answer points: low sample count; short windows; show count; use thresholds or longer windows.
5. **How would you choose histogram buckets?**  
   Expected answer points: business/SLO thresholds; expected range; precision/cost trade-off; overflow coverage.
6. **Why can latency improve during an outage?**  
   Expected answer points: fast failures; separate success/error latency; inspect error and completion rates.
7. **What is coordinated omission?**  
   Expected answer points: generator stops arrivals while waiting; under-samples pause impact; use open arrival model.
8. **What should accompany a percentile on a dashboard?**  
   Expected answer points: scope, window, count, errors, throughput, saturation, deployment/region context.
9. **Client p99 is high but server p99 is normal. What do you inspect?**  
   Expected answer points: DNS, TLS, network, CDN/gateway, payload transfer, client/device, geography.
10. **How is a percentile SLO different from a threshold-count SLO?**  
    Expected answer points: rank statistic versus proportion of good events; error-budget behavior; define contract explicitly.
11. **Could p50 improve while p99 regresses? Give an example.**  
    Expected answer points: common cache hits become faster while rare misses or large requests become slower.
12. **Why should p99 be segmented by operation?**  
    Expected answer points: different workload costs; aggregate traffic mix hides regressions; bounded actionable labels.

