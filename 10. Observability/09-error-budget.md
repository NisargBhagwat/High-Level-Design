# Error Budget

## 1. Definition

An error budget is the amount of unreliability allowed by an SLO during its measurement window.

For a ratio SLO:

```text
error budget fraction = 1 - SLO target
```

For `99.9%`, the budget is `0.1%` of eligible events.

## 2. Why It Exists

Without a budget:

- Product pushes change indefinitely, risking reliability.
- Reliability teams seek impossible 100%, slowing innovation.
- Incident severity and priorities remain subjective.

The budget creates a shared quantitative trade-off between feature velocity and reliability.

## 3. Request-Based Example

```text
28-day eligible requests = 100,000,000
SLO = 99.9%
allowed bad requests = 100,000
```

If 80,000 are already bad, only 20,000 remain for the rest of the window.

## 4. Time Approximation

For continuous time-based availability:

```text
30 days * 24 * 60 = 43,200 minutes
0.1% budget ~= 43.2 minutes
```

For request-based SLO, do not automatically convert to downtime; failures during peak traffic consume more budget.

## 5. Budget Consumption

```text
bad events = valid events - good events
budget consumed = bad events / allowed bad events
budget remaining = 1 - consumed
```

Budget can be negative when service exceeds allowed failures.

## 6. Burn Rate

Burn rate is how quickly budget is consumed relative to the sustainable rate.

```text
burn rate = observed bad-event ratio / allowed bad-event ratio
```

For a `99.9%` SLO, allowed ratio is `0.001`. Observed `1%` failure gives burn rate `10`.

At burn rate 10, the entire window budget would be consumed about ten times faster if sustained.

## 7. Why Remaining Percentage Alone Is Insufficient

"50% budget remains" can be safe on the last day or dangerous on day two. Consider:

- Remaining budget
- Time elapsed/remaining
- Current short/long burn rate
- Traffic forecast and known changes

## 8. Multi-Window Burn Alerts

```mermaid
flowchart TD
    S["Fast burn: short + medium windows"] --> P["Page immediately"]
    L["Slow burn: long + longer windows"] --> T["Ticket / investigate"]
    P --> M["Mitigate user impact"]
    T --> R["Reliability work before budget exhausts"]
```

Pairing windows avoids paging on one brief spike while detecting sustained severe incidents. Exact thresholds are policy-specific.

## 9. Error-Budget Policy

Define actions by budget state, for example:

```text
healthy: normal releases
high burn: investigate and reduce risky changes
near exhaustion: reliability review, tighter release gates
exhausted: pause nonessential risk; prioritize recovery work
```

Allow explicit exceptions for urgent security, compliance, or reliability fixes with accountable approval.

## 10. Budget Is Not Permission to Fail Deliberately

The budget is a risk-management tool, not a target to consume. Teams still prevent avoidable incidents.

Unused budget can justify experiments/change; it is not an instruction to cause outages before window ends.

## 11. What Consumes Budget

Anything defined as a bad event:

- Errors/timeouts
- Latency beyond threshold
- Stale data
- Incorrect result
- Missed processing deadline
- Failed critical synthetic transaction

If dependencies or planned maintenance affect users, they normally consume budget unless an explicitly agreed SLI says otherwise.

## 12. Multiple SLOs and Budgets

A service can have availability, latency, and freshness budgets. Passing availability while exhausting latency budget still means reliability is poor.

Avoid combining unlike budgets into one unexplained number. Present each critical journey/objective and an overall policy.

## 13. Shared Dependencies

One dependency may consume budgets of many services. Use service-level symptoms for impact and dependency telemetry for attribution.

Dependency teams can have their own SLOs, but consuming product budget must still influence architecture/redundancy/provider decisions.

## 14. Budget Allocation

Organizations may allocate risk among:

- Releases
- Experiments
- Infrastructure maintenance
- Dependency incidents
- Capacity events

Allocation is planning, not a way to exclude actual user failures from the SLI.

## 15. Release Decisions

Combine budget with change risk:

- Healthy budget + low-risk canary: proceed.
- Fast burn during deployment: halt/rollback.
- Exhausted budget: prioritize reliability and require stricter approval.
- Security fix: deploy through safest accelerated path even when exhausted.

Budget policy should not create dangerous delays for critical fixes.

## 16. Low Traffic and Statistical Noise

In low traffic, a few failures consume large percentages. Use longer windows, synthetics, Bayesian/confidence approaches where mature, or operation-specific deadlines.

Do not hide failures with arbitrary minimums; minimum traffic may suppress paging while still producing a ticket or direct event alert.

## 17. Window Reset Gaming

Calendar budgets reset at period boundary, potentially making a severely unreliable service appear healthy immediately. Rolling windows prevent abrupt reset but retain prior incidents longer.

Track both operational rolling and contractual calendar views when needed.

## 18. Budget Forecasting

Forecast time to exhaustion using current/recent burn and traffic. Treat forecasts as estimates; traffic mix, releases, and recovery can change.

Trend reliability work completion and recurring budget consumers, not only current remaining percentage.

## 19. Ownership and Governance

Product and engineering jointly agree on SLO and policy. Define:

- Budget owner
- Review cadence
- Release authority/exceptions
- Incident attribution method
- Reliability backlog and deadline
- Escalation when repeatedly exhausted

Avoid using budget as a tool to blame individuals.

## 20. AWS-Oriented Example

CloudWatch metrics/Application Signals can calculate SLO good/total events. Derived metrics/alarms can evaluate burn rates, and deployment pipelines can query budget state before release.

Automated gates need fallback and override procedures when observability data is delayed or wrong.

## 21. Data Quality

Budget decisions depend on trustworthy telemetry. Monitor missing/late metrics, denominator shifts, query changes, deployment instrumentation gaps, and backfill corrections.

Version SLI/budget rules and annotate definition changes. Never silently improve budget by dropping bad telemetry.

## 22. Advantages

- Quantifies acceptable unreliability
- Balances reliability and delivery velocity
- Prioritizes incidents and engineering work
- Enables SLO-based alerting/release gates
- Makes reliability trade-offs shared and explicit

## 23. Limitations and New Problems

- Bad SLI creates misleading budget
- Policy can become rigid/political
- Traffic/window effects confuse interpretation
- Multiple budgets and dependencies complicate ownership
- Telemetry errors can block or permit unsafe releases

## 24. Common Mistakes

- Budget treated as allowed downtime for request-based SLO
- Remaining budget without burn/time context
- No action policy
- Every budget exhaustion automatically blocks security fixes
- Planned/dependency incidents excluded after the fact
- One budget hides latency/correctness failures
- Calendar reset considered full recovery
- Punitive/blame use
- Telemetry gaps treated as good

## 25. Design Checklist

- What SLO and good/valid events generate budget?
- Request-based or time-based calculation?
- Current consumed/remaining and elapsed time?
- What fast/slow burn windows and responses?
- What release/reliability policy at each state?
- How are critical exceptions approved?
- How are multiple SLOs/dependencies represented?
- How are low traffic and window reset handled?
- Is data quality monitored and rules versioned?
- Who owns review and reliability backlog?

## 26. Interview Summary

An error budget is the allowed bad-event fraction implied by an SLO. Calculate consumption from good/valid events and use burn rate to show how fast the budget is disappearing. Multi-window fast and slow burn alerts connect severity to action. A jointly owned policy changes release risk and reliability priorities as budget is consumed, while preserving exceptions for critical security/reliability work. Do not equate request budget directly with downtime, game exclusions, or trust budget calculations without telemetry-quality checks.

## 27. Popular Interview Questions

### 1. What is an error budget?

Expected answer points:

- Allowed unreliability from `1 - SLO` over defined window.
- Bad events/allowed events determine consumption.

### 2. Calculate 99.9% budget.

Expected answer points:

- 0.1% eligible requests/time may be bad by definition.
- 100M requests gives 100k bad requests; time conversion only for time-based SLI.

### 3. What is burn rate?

Expected answer points:

- Observed bad ratio divided by allowed bad ratio.
- Shows speed of budget consumption relative to sustainable rate.

### 4. Why multi-window alerts?

Expected answer points:

- Catch severe fast incidents and persistent slow degradation.
- Pair windows to reduce transient noise.

### 5. What happens when budget is exhausted?

Expected answer points:

- Policy may reduce nonessential release risk and prioritize reliability.
- Critical security/reliability exceptions through accountable safe path.

### 6. Is error budget permission to cause failures?

Expected answer points:

- No; it manages risk/change and prioritization.
- Avoidable incidents still prevented.

### 7. How do dependencies affect budget?

Expected answer points:

- User-visible failures consume product budget regardless of cause.
- Attribute dependency and improve redundancy/contract/design.

### 8. Why not only remaining budget?

Expected answer points:

- Need elapsed time/current burn/forecast; 50% means different things by day.
- Fast burn can exhaust before response.

### 9. Rolling vs calendar budget?

Expected answer points:

- Rolling continuously includes recent history; calendar resets at boundary.
- Use operational vs contractual views and avoid reset gaming.

### 10. What if telemetry is wrong?

Expected answer points:

- Budget/release decisions become unsafe.
- Monitor data quality, version rules, handle delayed/missing data and overrides.
