# SLI, SLO, and SLA

## 1. Definitions

### Service Level Indicator (SLI)

A quantitative measurement of service behavior, such as successful-request ratio or latency-threshold success.

### Service Level Objective (SLO)

An internal reliability target for an SLI over a defined window.

### Service Level Agreement (SLA)

A formal external/business agreement that may include commitments, exclusions, support terms, and financial/service consequences.

```text
SLI = measurement
SLO = target
SLA = contractual/business commitment
```

## 2. The Problem Before SLOs

Teams otherwise say:

- "The service should be highly available."
- "Latency should be fast."
- "We need five nines."

These are ambiguous. SLOs define which user experience, how measured, over what window, and how much failure is acceptable.

## 3. User-Centered SLIs

Choose what users/business care about:

- Request success
- Request latency below threshold
- Correctness
- Data freshness
- Durability
- Coverage/completeness
- Workflow completion before deadline

CPU and memory are useful diagnostics, but rarely direct user SLIs.

## 4. Good Events and Valid Events

A common ratio SLI:

```text
SLI = good events / valid eligible events
```

Example:

```text
good = eligible checkout requests completed correctly in <= 2 seconds
valid = all eligible checkout attempts received at service boundary
```

Define every inclusion, exclusion, and outcome explicitly.

## 5. Availability SLI

```text
availability = successful eligible requests / eligible requests
```

Questions:

- Which status/business outcomes are successful?
- Are client validation errors eligible?
- What about timeouts after unknown write outcome?
- Is partial/degraded response good?
- Where is measurement taken?

HTTP status alone may not represent business success.

## 6. Latency SLI

Threshold-based SLI:

```text
good = requests completed <= 300 ms
objective = 99% good over 28 days
```

This maps naturally to error budgets. Percentile targets are useful too, but "p99 < 300 ms" must define aggregation/window and avoid averaging percentiles.

## 7. Freshness SLI

For data pipelines/feed/search:

```text
freshness = now - newest fully processed source event time
good = freshness <= 5 minutes
```

Measure from source business time through final user-visible state, not only one queue.

## 8. Correctness SLI

Correctness can use reconciliation, invariant checks, sampled validation, or user outcome:

```text
correct orders / validated completed orders
```

Correctness is harder to observe than status/latency but cannot be ignored for financial/data systems.

## 9. Durability SLI

Durability concerns acknowledged data remaining recoverable/correct. It may be measured through lost acknowledged writes, replication/backup verification, or recovery tests rather than frequent request ratio.

Do not claim extreme durability solely because a vendor advertises storage durability; end-to-end application workflow can lose data before storage.

## 10. Measurement Point

Options:

- Client real-user telemetry
- Edge/load balancer
- API/application
- Synthetic monitor
- Workflow/database reconciliation

Measure as close to user experience as feasible. Server metrics may miss DNS, network, CDN, client, or response-delivery failure. Client data has sampling/privacy/offline caveats.

## 11. SLO Specification

A complete SLO includes:

- Service/user journey and owner
- SLI formula and event source
- Good/valid event definitions
- Objective percentage/threshold
- Rolling or calendar window
- Scope: Region, plan, client, endpoint
- Exclusions and low/no-traffic behavior
- Measurement delay/data quality
- Error-budget response policy

## 12. Window Choice

### Rolling window

Always looks back fixed duration, such as 28 days. Smooth continuous operational view.

### Calendar window

Resets monthly/quarterly. Aligns billing/contracts but behavior changes near boundaries.

Choose deliberately. A short outage has different effect depending on window and traffic.

## 13. Request-Based vs Time-Based

### Request/event-based

Weights by traffic. Ten failed requests affect ratio according to total requests.

### Time-based

Marks intervals good/bad. Useful for continuous availability but can hide/overweight impact based on interval size.

Traffic-weighted SLIs match user requests; low-traffic critical services may need synthetic/time-based safeguards.

## 14. Composite Journeys

Checkout success depends on login, inventory, payment, order persistence, and response. A service can meet individual API SLO while end-to-end journey fails.

Define top-level journey SLO and supporting service SLIs. Do not multiply objectives blindly without dependency/traffic semantics.

## 15. Multiple SLOs

One service may have:

- Availability SLO
- Latency SLO
- Freshness SLO
- Correctness SLO

Tier by critical operations. Admin export and payment authorization should not necessarily share one objective.

## 16. Choosing Target

Balance:

- User/business need
- Current measured baseline
- Dependency limits
- Cost/engineering effort
- Competitive/regulatory obligations
- Consequence of failure

100% is usually unrealistic and removes room for safe change. Do not promise more than the system and dependencies can support.

## 17. SLO vs SLA Margin

Internal SLO is often stricter than external SLA, leaving operational margin before contractual breach.

Example:

```text
internal SLO: 99.95%
external SLA: 99.9% under defined terms
```

An SLA can have exclusions and service credits; it is not just a percentage copied from the SLO.

## 18. Dependencies

If a critical dependency offers weaker reliability than your SLO, options include caching, fallback, redundancy, asynchronous workflow, alternate provider, or a realistic objective.

Do not assume provider SLA automatically guarantees your end-to-end SLA.

## 19. Low and No Traffic

One failure out of one request produces 0% success. Strategies:

- Longer windows
- Synthetic transactions
- Minimum-event gates for paging
- Time-based availability
- Explicit critical job deadline

Do not hide real low-volume critical failures merely to avoid noisy percentages.

## 20. Exclusions

Exclusions should be narrow, objective, and auditable: invalid client requests or explicitly unsupported endpoints, for example.

Broadly excluding maintenance, dependency failures, overload, or "known incidents" can make the SLO meaningless to users.

## 21. Data Quality

An SLO is only as trustworthy as telemetry. Monitor:

- Missing/late/duplicate events
- Schema/version changes
- Client vs server count discrepancy
- Clock/attribution errors
- Query/rule changes
- Measurement pipeline availability

Version SLI definitions and backtest changes.

## 22. Example: Checkout SLO

```text
Journey: create checkout order
Valid: authenticated non-test requests accepted at public edge
Good: exactly one correct order result returned in <= 2 seconds
Objective: 99.9% good over rolling 28 days
Excluded: explicit client validation failures before business processing
Data: edge request + durable order outcome reconciliation
```

This combines availability, latency, and correctness more meaningfully than `HTTP 5xx rate` alone.

## 23. AWS-Oriented Example

CloudWatch/Application Signals can calculate service-level indicators/objectives from request metrics and alarms. Synthetics provides external checks; RUM can add client experience.

The team still defines good/valid semantics, business outcomes, windows, exclusions, and response policy.

## 24. SLO Review

Review when product, architecture, traffic, dependencies, telemetry, or user expectations change. Analyze whether:

- Objective predicts user dissatisfaction
- Budget policy drives useful decisions
- Some journeys need separate SLOs
- Target is too loose or unattainable
- Measurement is gameable or incomplete

## 25. Advantages

- Shared quantitative reliability definition
- User-focused prioritization
- Objective alerting and release decisions
- Connects engineering cost with business need
- Enables error-budget policy

## 26. Limitations and New Problems

- Poor SLI can optimize wrong behavior
- Complex journey/correctness measurement
- Telemetry pipeline dependency
- Targets can become political/gameable
- Contract SLA interpretation adds legal/business complexity

## 27. Common Mistakes

- SLI/SLO/SLA used interchangeably
- CPU uptime called user availability
- HTTP 200 treated as correctness
- No good/valid definition or window
- Average latency objective
- Percentiles averaged across instances
- Broad incident/maintenance exclusions
- Provider SLA copied as application SLO
- No error-budget action policy
- Missing telemetry treated as good

## 28. Design Checklist

- What critical user journey/outcome?
- What availability, latency, freshness, correctness, durability indicators?
- Exact good/valid events and measurement point?
- What scope, threshold, objective, and window?
- What exclusions and low/no-traffic handling?
- How are dependencies and degraded outcomes counted?
- How is measurement data quality monitored/versioned?
- What SLO vs SLA margin and contractual terms?
- What error-budget/alert/release policy follows?

## 29. Interview Summary

An SLI measures service behavior, an SLO sets an internal target over a window, and an SLA is an external agreement with business consequences. Define user-centered good events divided by valid events for critical journeys, including latency, correctness, freshness, or durability where needed. Specify scope, measurement point, window, exclusions, low traffic, and data quality. Keep operational margin between SLO and SLA, account for dependencies, and connect SLOs to error-budget alerts and release policy.

## 30. Popular Interview Questions

### 1. SLI vs SLO vs SLA?

Expected answer points:

- Measurement, internal objective, external contractual/business commitment.
- SLA includes terms/consequences, not only percentage.

### 2. What makes a good SLI?

Expected answer points:

- Closely represents user/business outcome and is measurable/reliable.
- Explicit good and valid event definitions.

### 3. How define availability SLI?

Expected answer points:

- Successful eligible events / eligible events at meaningful boundary.
- Define errors, client faults, degraded/unknown outcomes.

### 4. How define latency SLO?

Expected answer points:

- Proportion below user-meaningful threshold or correctly aggregated percentile.
- Window/scope/success-error semantics.

### 5. Request-based vs time-based SLI?

Expected answer points:

- Traffic-weighted events vs good/bad intervals.
- Different low-traffic and impact weighting.

### 6. Rolling vs calendar window?

Expected answer points:

- Continuous lookback vs fixed billing/report period/reset.
- Operational smoothness vs contractual alignment.

### 7. Why SLO stricter than SLA?

Expected answer points:

- Operational safety margin before external breach.
- SLA terms/exclusions/credits differ.

### 8. How handle low traffic?

Expected answer points:

- Longer/time-based windows, synthetics, job deadlines, minimum volume for alerts.
- Do not ignore critical failures.

### 9. Can server uptime be user availability?

Expected answer points:

- Often no; misses network/client/business correctness and partial failures.
- Measure near user journey, supplement internal signals.

### 10. How choose an SLO target?

Expected answer points:

- User/business need, consequence, baseline, dependency/cost capability.
- Avoid arbitrary nines/100%; review and link to policy.
