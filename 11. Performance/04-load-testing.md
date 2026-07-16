# Load Testing

## 1. What Load Testing Is

Load testing applies a controlled, representative workload to a system and measures whether it meets performance and correctness requirements under expected traffic.

A good load test answers:

- Can the system handle normal and expected peak demand?
- Are latency, error, and business-completion objectives met?
- Which resource approaches saturation first?
- Does autoscaling react in time?
- Does the system remain stable after reaching steady state?

"Load test" is sometimes used as an umbrella term for all performance tests. In this chapter it means an average or expected-load test, distinct from stress, spike, and soak tests.

## 2. The Problem Before Load Testing

Functional tests prove that requests work one at a time. Architecture calculations estimate capacity. Neither proves how the integrated system behaves under concurrency.

Without load testing, teams discover in production that:

- Connection pools are too small.
- One database query becomes expensive with production data.
- Cache misses overwhelm the database.
- Autoscaling is slower than traffic growth.
- A third-party quota is lower than expected.
- Queue age grows despite low error rate.
- Retries multiply traffic.
- The load balancer distributes unevenly.

Load testing turns assumptions into measured evidence.

## 3. What Load Testing Solves and What It Creates

### What it solves

- Validates requirements before real users create the load.
- Finds performance regressions and bottlenecks.
- Calibrates autoscaling, pools, limits, and capacity.
- Produces repeatable baselines.
- Exercises complete user and business journeys.

### New problems

- An unrealistic workload creates false confidence.
- A small test environment may not scale like production.
- Test data, telemetry, and infrastructure cost money.
- Tests can damage shared environments or third parties.
- The load generator itself may become the bottleneck.
- Results vary with cache state, data, deployment, and background work.

The script is only one part of a load-testing system. Workload modeling, environment control, correctness checks, observability, and analysis matter just as much.

## 4. Start with Explicit Requirements

Bad requirement:

~~~text
The API must be fast at high traffic.
~~~

Testable requirement:

~~~text
During a 30-minute steady state of 4,000 logical requests/second:
- 99% of successful product reads complete within 300 ms.
- 99% of checkout requests complete within 900 ms.
- technical error rate remains below 0.1%.
- 99.99% of accepted orders produce exactly one durable order.
- queue oldest age remains below 10 seconds.
- no critical resource exceeds its safe operating limit.
~~~

Include:

- Traffic rate and concurrency
- Operation and payload mix
- Latency distribution/threshold
- Error and timeout limits
- Business correctness
- Test duration
- Availability/failure assumptions
- Cost or resource constraints

## 5. Model Production Workload

A workload model describes what users and systems actually do.

### User journeys

For e-commerce:

~~~text
Browse -> search -> product detail -> add to cart -> checkout
~~~

### Operation mix

~~~text
60% product reads
20% search
10% cart updates
5% checkout
5% account/history
~~~

### Other dimensions

- Request arrival pattern
- Concurrent users
- Think time and pacing
- Payload and response sizes
- Geographic distribution
- Device/network behavior for browser tests
- Authentication and session reuse
- Read/write ratio
- Hot and cold keys
- New and returning users
- Cache hit ratio
- Background jobs and queue consumers
- Seasonal and daily patterns

Use production telemetry, forecasts, and business events as inputs. Do not invent a convenient mix solely because it is easy to script.

## 6. Open vs Closed Workload

### Closed model

A fixed virtual user sends a request, waits for completion, thinks, then sends another.

Useful when a fixed population genuinely behaves this way.

Problem: if the server slows, the generator also slows. This may hide overload.

### Open model

Arrivals are scheduled independently at a target rate.

Useful for public APIs, webhook traffic, events, and large user populations where new work continues to arrive.

Problem: it requires enough generator concurrency. If the system slows, in-flight work increases and the generator may run out of workers.

Always report target rate, achieved rate, dropped iterations, and generator saturation.

## 7. Test Scope: Component vs End-to-End

### Component test

Targets one API, database path, consumer, or service.

**Advantages:** controlled, cheaper, easier diagnosis, useful for limits.  
**Limitations:** misses integrated contention and cross-service behavior.

### End-to-end test

Executes a realistic business journey through gateways, services, storage, queues, and dependencies.

**Advantages:** validates user experience and interaction effects.  
**Limitations:** expensive, harder to diagnose and reproduce.

Use both. A component test locates limits; an end-to-end test validates the architecture and business outcome.

## 8. Protocol, Browser, and Hybrid Testing

### Protocol-level

Generates HTTP, gRPC, WebSocket, or other protocol traffic without rendering a browser.

- Efficient for high load
- Good control over rate and payload
- Does not measure rendering or browser execution

### Browser-level

Runs a real browser and measures frontend behavior.

- Represents JavaScript, rendering, browser caching, and resource loading
- Consumes much more generator CPU and memory

### Hybrid

Generate most backend load with protocol clients and run a smaller number of browser journeys to measure user experience under that load.

Do not try to produce all backend load with full browsers unless that is necessary and generator capacity is proven.

## 9. Environment Fidelity

The test environment should match the performance-relevant properties of production:

- Instance/container sizes and limits
- Instance count and autoscaling policy
- Database engine, version, indexes, storage, and data volume
- Cache topology and memory policy
- Network path and Region/AZ layout
- Gateways, load balancers, queues, and quotas
- Deployment build and configuration
- Background traffic and maintenance

A half-size environment may expose some regressions but cannot always be multiplied to predict full-scale behavior. Distributed databases, caches, queues, and networks often have nonlinear limits.

Controlled production tests can reveal the most realistic behavior, but require approvals, safety limits, low-risk timing, isolation, rollback, and active monitoring.

## 10. Test Data and State

Repeatedly reading one product produces an unrealistic hot cache. Reusing one account may create locks or hot partitions.

Test data should include:

- Representative cardinality and distribution
- Hot, warm, and cold keys
- Small, typical, and large entities
- Valid authentication/session behavior
- Unique idempotency keys for writes
- Data cleanup or a disposable namespace
- Privacy-safe synthetic or sanitized records

Decide the cache state:

- **Cold-cache test:** measures startup/miss path.
- **Warm-cache test:** measures steady production behavior.
- **Mixed test:** uses a realistic hit ratio.

Record the chosen state in the report.

## 11. A Safe Execution Lifecycle

~~~mermaid
flowchart LR
    G["Define goals"] --> S["Smoke-test script"]
    S --> W["Warm up system"]
    W --> R["Ramp gradually"]
    R --> H["Hold steady load"]
    H --> C["Cool down / recover"]
    C --> A["Analyze and compare"]
~~~

### Smoke

Run one or a few users first. Validate script logic, credentials, data correlation, checks, and telemetry.

### Warm-up

Allow just-in-time compilation, connection establishment, cache filling, and autoscaling to reach the intended starting state.

### Ramp

Increase load in controlled steps. A sudden jump would be a spike test and answers a different question.

### Steady state

Hold long enough to observe stable latency, throughput, resource usage, queues, and scaling.

### Cool-down and recovery

Confirm queues drain, autoscaling behaves, resources return to normal, and no correctness issue remains.

## 12. Correctness Checks and Performance Thresholds

A response with status 200 can still be wrong.

Check:

- Status and response schema
- Required business fields
- State transition in durable storage
- Exactly one logical outcome for retried writes
- Event and queue side effects
- Inventory/payment/order reconciliation

Performance thresholds turn the test into a pass/fail decision:

~~~text
p95 product-read latency < 200 ms
p99 checkout latency < 900 ms
error rate < 0.1%
goodput >= 3,950 operations/second
oldest-message age < 10 seconds
~~~

Use a warm-up exclusion only when production also has an equivalent warm state. Do not remove inconvenient data without explaining why.

## 13. Example k6 Script

This protocol-level example models a fixed arrival rate. It is intentionally small; production tests need realistic journeys, data, authentication, and cleanup.

~~~javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  scenarios: {
    product_reads: {
      executor: "constant-arrival-rate",
      rate: 500,
      timeUnit: "1s",
      duration: "10m",
      preAllocatedVUs: 100,
      maxVUs: 500,
    },
  },
  thresholds: {
    http_req_failed: ["rate<0.001"],
    http_req_duration: ["p(95)<200", "p(99)<500"],
  },
};

const productIds = ["101", "102", "103", "104", "105"];

export default function () {
  const id = productIds[Math.floor(Math.random() * productIds.length)];
  const response = http.get(
    `https://test.example.com/products/${id}`,
    { tags: { operation: "product-read" } }
  );

  check(response, {
    "status is 200": (r) => r.status === 200,
    "has product id": (r) => r.json("id") !== undefined,
  });

  sleep(Math.random() * 0.5);
}
~~~

Important:

- k6 JavaScript is executed by k6, not Node.js.
- A constant arrival executor needs enough virtual users to sustain the rate.
- Checks record correctness; thresholds define pass/fail criteria.
- Do not point example load at a system without authorization.

## 14. Observe the Whole System

During the test, collect:

### User/service outcomes

- Offered load, goodput, errors, timeouts
- p50/p95/p99 latency by operation
- Business success and duplicate rate

### Queues and concurrency

- In-flight requests
- Queue depth and oldest age
- Pool wait time
- Rejections and throttles

### Resources

- CPU utilization and throttling
- Memory, allocation, garbage collection, OOM
- Disk IOPS, bandwidth, latency, and queue
- Network packets/bytes/errors

### Dependencies

- Database queries, locks, connections, I/O, replica lag
- Cache hit rate, evictions, hot keys
- External latency, errors, and quotas
- Queue partition/consumer lag

### Load generator

- CPU, memory, sockets, and network
- Target versus achieved arrival rate
- Dropped iterations and generator errors

## 15. Third Parties and Safety

Do not load-test services you do not own without explicit permission.

Third-party calls may:

- Trigger abuse protection
- Create charges or real transactions
- Consume quotas
- Violate contracts
- Harm another customer's service

Stub or sandbox them while preserving realistic latency, error, rate-limit, and payload behavior. Separately validate the integration within approved limits.

Other safeguards:

- Use test accounts and payment modes.
- Apply maximum test rate and automatic abort thresholds.
- Notify operations and service owners.
- Stop if production/SLO impact exceeds the agreed boundary.
- Estimate infrastructure, telemetry, and network cost.
- Keep rollback and cleanup procedures ready.

## 16. Analyzing Results

Compare phases and baselines:

1. Did the generator deliver the intended workload?
2. Did correctness remain valid?
3. Were latency and error thresholds met?
4. Did throughput track offered load?
5. Which resource became saturated first?
6. Did queues reach steady state or keep growing?
7. Did autoscaling improve capacity before objectives failed?
8. Did retry traffic rise?
9. Did performance recover after load?
10. Is the result repeatable?

Correlation is not automatically causation. High database CPU and high latency may share another cause, such as an expensive query mix. Use traces, query plans, and profiles to confirm.

## 17. Test Report Template

~~~text
Goal and acceptance criteria:
System build/configuration:
Environment topology and data scale:
Workload model and source:
Test type, phases, and duration:
Target and achieved load:
Cache/data starting state:
Results: latency, errors, throughput, goodput:
Business correctness:
Resource/dependency saturation:
Scaling and recovery behavior:
Bottleneck evidence:
Deviations and limitations:
Comparison with baseline:
Decision, owner, and next action:
~~~

Without environment and workload metadata, a chart cannot be reliably compared later.

## 18. Common Failure Modes

- Testing only one endpoint while claiming end-to-end capacity
- Using uniform requests and one hot key
- Ignoring think time, cookies, authentication, or write side effects
- Measuring only average latency
- Omitting errors and business correctness
- Running a test too briefly to reach steady state
- Using a scaled-down environment and multiplying results blindly
- Starting at full load before smoke-testing the script
- Allowing the generator to saturate
- Including third parties without permission
- Changing multiple system parameters between comparison runs
- Declaring capacity from one nonrepeatable run

## 19. AWS Example

An AWS test environment might use temporary production-like infrastructure, CloudWatch/OpenTelemetry telemetry, and a distributed load generator. Observe load balancers, compute, RDS/DynamoDB, ElastiCache, queues, quotas, and network together.

AWS service quotas, test cost, telemetry volume, third-party calls, and generator network bandwidth are part of the test plan. The principle applies to every cloud: the test harness must not be the limit, and the target environment must be authorized.

## 20. Load-Test Checklist

- Define measurable user and business objectives.
- Build the workload from production/forecast evidence.
- Choose open or closed arrival semantics deliberately.
- Include operation, payload, key, geography, and cache distributions.
- Smoke-test scripts before load.
- Match performance-relevant production topology.
- Prepare representative, privacy-safe test data.
- Set correctness checks and performance thresholds.
- Observe every shared dependency and the generator.
- Stub unapproved third parties.
- Use gradual ramp, steady state, and recovery phases.
- Apply cost, safety, and automatic-abort controls.
- Repeat and compare with a versioned baseline.
- Record limitations and do not overgeneralize.

## 21. Popular Interview Questions

1. **What is load testing?**  
   Expected answer points: controlled representative expected traffic; validate latency, goodput, errors, correctness, and saturation.
2. **How is load testing different from stress testing?**  
   Expected answer points: expected load and objectives versus beyond-normal load/breaking behavior; workload shapes.
3. **How do you create a workload model?**  
   Expected answer points: production telemetry/forecast; journeys; mix; arrivals; payloads; keys; think time; geography; state.
4. **Open versus closed workload model?**  
   Expected answer points: independent arrival rate versus fixed users waiting; coordinated omission risk; match production.
5. **Why is environment fidelity important?**  
   Expected answer points: nonlinear scaling; data volume/topology/quotas/configuration affect bottlenecks; document differences.
6. **What should a load-test pass condition include?**  
   Expected answer points: percentile/threshold latency; errors; goodput; business correctness; queue/resource limits; recovery.
7. **How can the load generator invalidate a test?**  
   Expected answer points: CPU/network/socket/VU saturation; fails to achieve rate; inspect dropped iterations and generator metrics.
8. **Should you load-test production?**  
   Expected answer points: most realistic but risky; authorization, isolation, low-risk window, aborts, monitoring, rollback; not default.
9. **Why should third-party services usually be stubbed?**  
   Expected answer points: permission, cost, quotas, real side effects, contract and harm; model realistic behavior.
10. **How do cold and warm caches change results?**  
    Expected answer points: miss path versus steady state; database load; define and test both where relevant.
11. **Why is status 200 insufficient as a correctness check?**  
    Expected answer points: wrong body/state; duplicate writes; async side effects; durable business outcome and reconciliation.
12. **What belongs in a load-test report?**  
    Expected answer points: goal, environment, build, workload, achieved load, results, bottleneck evidence, limitations, decision.

