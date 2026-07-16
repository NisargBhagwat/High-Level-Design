# Scatter-Gather Pattern

## 1. What Scatter-Gather Is

Scatter-gather splits or broadcasts one logical request to multiple recipients in parallel, then correlates and combines, compares, or selects their responses.

~~~mermaid
flowchart LR
    C["Client request"] --> S["Scatter coordinator"]
    S --> A["Provider A"]
    S --> B["Provider B"]
    S --> D["Provider C"]
    A --> G["Gather / aggregate"]
    B --> G
    D --> G
    G --> C
~~~

Examples:

- Query all search shards and merge top results.
- Request quotes from several providers and choose best.
- Split a large file into parallel tasks and combine outputs.

## 2. The Problem Before Scatter-Gather

Sequential requests:

~~~text
call A 300 ms
then B 400 ms
then C 250 ms
total about 950 ms
~~~

If independent calls run in parallel:

~~~text
total near slowest required call + aggregation
~~~

The pattern reduces serial latency or distributes computation, but adds fanout load, tail latency, partial failure, and aggregation state.

### Benefits

- Independent branches run in parallel instead of adding all branch latencies sequentially.
- One logical answer can combine partitions, providers, or specialized models.
- Completion policy can support best result, quorum, first valid result, or partial response.

### Costs and New Problems

- Tail latency worsens as the result depends on more branches.
- Correlation, aggregation state, deadlines, partial results, late replies, and cancellation need design.
- Fanout width, retries, and hedging can multiply downstream load rapidly.

## 3. Two Phases

### Scatter

- Determine recipients/partitions/tasks.
- Create correlation/request ID.
- Send in parallel with deadline.
- Propagate authentication and trace context safely.

### Gather

- Correlate responses.
- Deduplicate attempts.
- Track expected/completed/failed.
- Apply completion rule.
- Aggregate/select/rank.
- Return/persist final result.

## 4. Distribution vs Auction

### Distribution/recipient list

Coordinator knows recipients:

~~~text
search shards 0..31
three named payment providers
~~~

### Auction/broadcast

Request is published; interested recipients respond.

~~~text
loan request -> subscribed lenders -> offers
~~~

Auction needs a clear response deadline and may not know expected response count.

## 5. Synchronous Scatter-Gather

Coordinator holds client request open while calling dependencies concurrently.

Good when:

- Fanout is bounded.
- Responses fit a short deadline.
- Caller needs immediate aggregate.
- Partial response semantics are clear.

Risks:

- One request creates many downstream requests.
- Slowest required branch determines latency.
- Connection/concurrency use multiplies.
- Retry storms amplify.

## 6. Asynchronous Scatter-Gather

For long work:

1. Accept request and return operation ID.
2. Persist aggregation state.
3. Publish tasks.
4. Workers write correlated results.
5. Aggregator completes at rule/deadline.
6. Client polls/receives webhook/event.

~~~mermaid
flowchart LR
    API["API"] --> OP[("Operation state")]
    API --> T["Task topic/queues"]
    T --> W1["Worker A"]
    T --> W2["Worker B"]
    W1 --> R["Result queue/store"]
    W2 --> R
    R --> AG["Aggregator"]
    AG --> OP
~~~

Aggregation state survives process restart and late/duplicate responses.

## 7. Completion Rules

### Wait for all

Complete after every required response.

### Quorum

Complete after K of N valid responses.

### First successful

Return first acceptable result; cancel/ignore remaining.

### Best until deadline

Collect offers until time expires, then choose best.

### Required plus optional

Wait for critical branches; include optional results if ready.

The API must state completeness and missing sources.

## 8. Deadline Budget

If client deadline is 2 seconds:

~~~text
gateway/coordinator: 100 ms
recipient calls:     <= 1,500 ms
aggregation:         100 ms
response margin:     300 ms
~~~

Use one absolute deadline propagated downstream. A branch should not start retry when remaining time is insufficient.

Cancel work when result is no longer useful, but still make operations idempotent because cancellation may arrive after commit.

## 9. Tail Latency

If each branch has a small probability of being slow, the chance at least one branch is slow grows with fanout.

For independent branch slow probability `p` and `N` required branches:

~~~text
P(at least one slow) = 1 - (1 - p)^N
~~~

At `p = 1%`, `N = 100`:

~~~text
about 63% chance at least one is slow
~~~

Independence is an illustration; real shared failures are correlated.

## 10. Partial Responses

Example response:

~~~json
{
  "results": [
    {"provider": "providerA", "price": 12500},
    {"provider": "providerC", "price": 12800}
  ],
  "complete": false,
  "sources": {
    "providerA": "OK",
    "providerB": "TIMEOUT",
    "providerC": "OK"
  }
}
~~~

Partial is valid for:

- Search
- Recommendations
- Quote comparison

Partial is invalid when:

- All authorization checks are required.
- Financial total needs every partition.
- Missing shard could violate correctness.

Do not silently return partial data as complete.

## 11. Correlation and Aggregation State

Track:

- Root request/operation ID
- Recipient/task ID
- Attempt ID
- Expected recipients/count if known
- Response status/version
- Deadline
- Completion rule
- Aggregate status
- Final result version

Use uniqueness on `(operation_id, recipient_id)` or explicit attempt semantics to deduplicate.

## 12. Idempotency

Scatter task may duplicate due to retry/redelivery. Worker:

- Uses task ID/idempotency key.
- Stores result durably.
- Avoids repeated external side effects.

Aggregator:

- Accepts each logical recipient once.
- Ignores late duplicates.
- Makes completion/finalization atomic.
- Returns same final outcome on retry.

## 13. Aggregation Algorithms

### Merge sorted results

Each search shard returns top K sorted results; aggregator performs K-way merge and returns global top K.

### Reduce

Partial sums/counts merge into total.

### Select

Choose lowest valid price with policy/tie-breaker.

### Concatenate/deduplicate

Combine independent lists with stable key.

Aggregation must define deterministic order, precision, conflict, duplicates, and missing data.

## 14. Search Across Shards

Flow:

1. Query relevant/all shards concurrently.
2. Each returns local top K and score metadata.
3. Aggregator normalizes/merges global top K.

Challenges:

- Scores may not be comparable if shard-local statistics differ.
- Deep pagination needs per-shard cursors.
- More shards increase fanout and tail latency.
- One missing shard makes result incomplete.

Build a global/alternate index or improve partition key for frequent critical cross-shard queries.

## 15. Request Hedging

For replicated identical targets, send a second copy after a delay and use first result.

This is not broad scatter-gather across distinct data sources; it is tail-latency hedging.

Risks:

- Extra load can worsen overload.
- Mutations may duplicate.
- Correlated slowness.

Use only for idempotent reads with capacity and percentile-based trigger.

## 16. Retry Strategy

Avoid retrying every branch independently without budget.

Define:

- Which errors are transient
- Maximum total attempts across fanout
- Per-branch and total deadline
- Idempotency
- Backoff/jitter
- Whether an alternate replica/provider is safe

If 50 branches each retry twice, one client request can create 150 calls.

## 17. Concurrency and Backpressure

Bound:

- Recipients per request
- Concurrent branches per coordinator
- Global downstream concurrency
- Async operation/task count
- Result bytes
- Aggregation memory

Use semaphore/bulkhead and queue.

Do not launch 10,000 promises/tasks at once merely because work is independent.

## 18. Failure Isolation

Per recipient:

- Timeout
- Circuit breaker
- Bulkhead
- Rate limit
- Fallback/partial policy

One slow provider should not consume all coordinator threads. Shared database/network limits still create correlated failure.

## 19. Late Responses

After deadline/finalization:

- Ignore with metric.
- Store for audit only.
- Update an eventually improving async result if API permits.
- Never mutate a final financial decision silently.

Workers need operation expiry to stop expensive work.

Aggregation state needs retention long enough for retries and audit, then cleanup.

## 20. Scatter-Gather vs Fanout

| Fanout | Scatter-gather |
|---|---|
| Destinations react independently | Responses correlate to root |
| No combined result required | Aggregator combines/selects |
| Per-consumer completion | Root completion rule/deadline |
| Events/notifications | Queries, quotes, parallel computation |

Scatter phase may use a fanout topic, but gather adds correlation and completion.

## 21. Scatter-Gather vs MapReduce

MapReduce is a specialized batch/data-processing model:

- Map partitions computation.
- Shuffle groups keys.
- Reduce aggregates.

Scatter-gather is broader and can be synchronous, request-based, quote selection, or small parallel workflow without a shuffle phase.

## 22. Caching

Cache:

- Entire aggregate response by request key
- Per-recipient results
- Static recipient list

Challenges:

- Mixed freshness across sources
- Authorization/tenant cache key
- Partial result caching
- Invalidating one branch

Expose freshness and never reuse user-specific results across identities.

## 23. Observability

Root:

- Fanout count
- Completion rule
- Total latency/result completeness
- Aggregate bytes/memory

Branches:

- Recipient latency/error/timeout/retry
- Deadline remaining
- Circuit/bulkhead state

Async:

- Operation age
- Expected/completed/failed
- Late/duplicate responses
- Stuck/cleanup

Trace root and branch spans; use operation/correlation ID for durable async aggregation.

## 24. Testing

- All success
- One/Many slow/fail
- Required versus optional missing
- Deadline and cancellation
- Duplicate/late/out-of-order response
- Aggregator crash before/after finalization
- Unknown/dynamic recipients
- Retry amplification
- Large fanout/result
- Deterministic merge/tie/precision
- Partial response contract
- Async state cleanup/recovery

## 25. E-Commerce Example

Shipping quote endpoint:

1. Validate address/package.
2. Call Carrier A/B/C in parallel with one deadline.
3. Each request uses stable quote operation ID.
4. Collect valid offers until 1.5 seconds.
5. Normalize currency/service levels.
6. Return sorted offers with timed-out carriers marked unavailable.

Checkout later verifies the selected quote with carrier; search-time quote is not a reservation.

## 26. AWS Example

Synchronous:

- ECS/EKS/Lambda coordinator calls providers with bounded concurrency.

Asynchronous:

- Step Functions Parallel/Map state
- SNS/SQS/EventBridge for task distribution
- Lambda/ECS/EKS workers
- DynamoDB/Aurora/S3 for operation/results
- API Gateway async operation endpoint

AWS Step Functions can persist workflow state, but completion semantics, idempotency, data size, cost, and provider limits remain design decisions.

## 27. Common Mistakes

- Calling sequentially
- Fanout unbounded
- Wait-for-all when partial/quorum is valid
- Partial returned as complete
- No absolute deadline
- Retry per branch multiplies traffic
- No correlation/dedup
- Aggregator state only in memory for long work
- Late response changes final outcome
- One slow branch consumes all resources
- Global search fanout grows with every shard forever
- No deterministic merge/tie/precision

## 28. Scatter-Gather Checklist

- Tasks/recipients are independent enough to parallelize.
- Recipient list/auction and fanout bound are explicit.
- Sync versus durable async matches duration/client need.
- Root deadline and per-branch budget/cancellation are defined.
- Completion is all/quorum/first/best/required-plus-optional.
- Partial-result schema is honest.
- Correlation, task IDs, attempts, and dedup are durable where needed.
- Workers and finalization are idempotent.
- Aggregation is deterministic for order/conflict/precision/missing.
- Concurrency/retry/result size protect dependencies and coordinator.
- Late/stuck operation cleanup and recovery are defined.
- Metrics/traces expose root critical path and every branch.

## 29. Popular Interview Questions

1. **What is scatter-gather?**  
   Expected answer points: send/split one logical request to multiple recipients in parallel, correlate and aggregate/select responses.
2. **Scatter-gather versus fanout?**  
   Expected answer points: gather expects combined root result/deadline; fanout reactions are independent.
3. **Synchronous versus asynchronous scatter-gather?**  
   Expected answer points: hold short request open versus durable operation/tasks/results/status for long work.
4. **What completion policies can be used?**  
   Expected answer points: all, quorum, first success, best until deadline, required plus optional; contract completeness.
5. **Why does fanout hurt tail latency?**  
   Expected answer points: root waits for slowest required branch and probability of at least one slow rises with branches.
6. **How do you handle partial failures?**  
   Expected answer points: classify required/optional, deadline, honest partial metadata, fallback/quorum or fail when correctness requires all.
7. **How do you make async aggregation reliable?**  
   Expected answer points: durable operation state, correlation/task IDs, idempotent workers, dedup responses, atomic finalization, timeout/cleanup.
8. **How do you prevent retry amplification?**  
   Expected answer points: one retry owner, global attempt/deadline/concurrency budget, transient classification, idempotency/backoff.
9. **How do you merge sharded search results?**  
   Expected answer points: local top K, comparable scoring, K-way merge, missing shard/completeness and per-shard pagination.
10. **What is request hedging?**  
    Expected answer points: delayed duplicate to equivalent replica for idempotent reads, first response wins; extra load risk.
11. **What should be monitored?**  
    Expected answer points: fanout count, total/completeness, each branch latency/error/retry, operation age, duplicates/late, resource use.
12. **When should you avoid scatter-gather?**  
    Expected answer points: tasks dependent/sequential, fanout unbounded, all-or-nothing low-latency impossible, or precomputed index/view better.
