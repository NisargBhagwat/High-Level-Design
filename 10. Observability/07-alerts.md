# Alerts

## 1. What an Alert Is

An alert is an automated notification that a condition requires attention. A page is an urgent alert requiring immediate human action; lower urgency may create a ticket or informational notification.

The goal is not to detect every anomaly. It is to trigger the right response before unacceptable user/business impact.

## 2. The Problem Before Alerting

Dashboards require someone to look at them. Failures at night or during unattended periods can persist unnoticed.

Alerting continuously evaluates telemetry and routes actionable conditions to an owner.

## 3. Page, Ticket, and Informational

### Page

Urgent user impact or imminent severe failure; action needed now.

### Ticket

Actionable but can wait for business hours, such as capacity trend or expiring certificate.

### Informational

Useful context/change notification, not an action request. Often better as dashboard annotation/event than alert.

## 4. Symptom vs Cause Alerts

Page primarily on user-visible symptoms:

- High critical-journey error rate
- Latency SLO burn
- Data freshness beyond objective
- Processing deadline missed

Cause signals such as CPU or replica lag help diagnosis or predict capacity, but paging on every possible cause creates noise.

## 5. Actionability

Every alert should answer:

- What user/business impact exists?
- What urgency and owner?
- What immediate safe action is available?
- Which dashboard/runbook/log/trace?
- When does it resolve/escalate?

If no human action exists, automate it or remove/downgrade the alert.

## 6. Alert Lifecycle

```mermaid
flowchart LR
    D["Telemetry condition"] --> F["Pending / for-duration"]
    F --> A["Firing"]
    A --> R["Route / group / deduplicate"]
    R --> H["Human or automation"]
    H --> X["Acknowledge / mitigate"]
    X --> Z["Resolved / reviewed"]
```

## 7. Threshold Alerts

Static thresholds are simple and explainable:

```text
critical checkout error ratio > 5% for 5 minutes
```

Choose from SLO/capacity/business impact, not arbitrary round numbers. Include minimum traffic to avoid one failure out of one request.

## 8. Dynamic and Anomaly Alerts

Anomaly detection can identify deviations from baseline/seasonality. It is useful for unknown patterns but can be noisy and difficult to explain.

Use bounds, minimum impact, sustained duration, and human review. An anomaly is not automatically an incident.

## 9. Duration and Debouncing

A `for`/pending period filters brief blips. Too short creates flapping; too long delays response.

Use hysteresis: fire at one threshold and resolve at a safer threshold/time. Consider missing-data behavior explicitly.

## 10. Multi-Window Burn-Rate Alerting

SLO burn-rate alerts can combine:

- Fast burn over short and medium windows for severe incidents
- Slow burn over longer windows for persistent degradation

Requiring both windows reduces transient noise while protecting the error budget. Exact windows/multipliers depend on SLO and response policy.

## 11. Alert Grouping

One dependency failure can trigger hundreds of instance alerts. Group by service/Region/incident cause and page one owner while preserving affected dimensions.

Do not group unrelated tenants or Regions so broadly that localized impact disappears.

## 12. Deduplication and Inhibition

- Deduplicate repeated evaluations of same incident.
- Inhibit child/cause alerts when a known parent outage explains them.
- Suppress planned maintenance through reviewed time-bounded silence.

Silencing does not fix telemetry. Every silence needs owner, reason, scope, and expiry.

## 13. Routing and Escalation

Route by service, severity, environment, Region, and ownership. Maintain primary/secondary escalation and incident commander path.

Avoid routing based on mutable labels with no ownership registry. Test contact/on-call schedules regularly.

## 14. Alert Content

Include:

- Clear symptom and affected service/Region/journey
- Current value, threshold, duration, traffic/denominator
- SLO/budget impact and severity
- Start time and recent changes
- Dashboard, logs/traces, runbook
- Owning team and escalation

Do not include credentials or sensitive user data.

## 15. Runbooks

A runbook should provide:

- Verification steps
- Safe immediate mitigations
- Diagnostic decision tree
- Rollback/failover/degradation procedures
- Communication/escalation
- Recovery validation
- Known false-positive conditions

Keep it executable and current; link directly from alert.

## 16. Flapping

An alert that repeatedly fires/resolves causes fatigue. Fix with correct window, hysteresis, minimum volume, grouped signals, and underlying instability.

Do not solve flapping by permanent silence.

## 17. Alert Fatigue

Symptoms:

- Pages ignored or auto-acknowledged
- Many nonactionable notifications
- Duplicate alerts for same event
- Stale runbooks/owners
- Low percentage requiring action

Review alert quality and delete/automate/downgrade noisy rules.

## 18. Black-Box and White-Box Alerts

- Black-box checks service from user perspective and can detect total monitoring/application failure.
- White-box uses internal metrics for detailed diagnosis.

Use both. External synthetic checks should not be the only SLI if they cover one location/account/path.

## 19. Missing Data

Define whether absence means healthy, unhealthy, or unknown. For heartbeat/scrape/critical events, absence may be the incident.

Alert separately on monitoring pipeline failure so a flat empty graph is not considered success.

## 20. Capacity Alerts

Alert on predicted time-to-exhaustion and sustained saturation rather than CPU at a universal percentage.

Examples: disk fills within 24 hours, connection pool queue grows, quota reaches projected peak. Usually ticket/page according to time-to-impact.

## 21. Deployment Alerts

Canary comparison can automatically halt/rollback when errors/latency/business outcomes regress significantly with enough traffic.

Avoid changing alert rules during rollout in a way that hides regression. Annotate version and canary population.

## 22. AWS-Oriented Example

CloudWatch Alarms evaluate metrics/composite conditions and route via SNS/incident tooling. Composite alarms can reduce duplicate cause pages. Route 53/CloudWatch Synthetics can provide external checks.

SLO burn-rate calculations may use metric math/derived metrics or dedicated SLO tooling.

## 23. Metamonitoring

Test the full path:

```text
synthetic signal -> metric/log ingest -> rule evaluation -> router -> pager -> acknowledgement
```

Monitor rule errors, evaluation delay, notification failures, silences, on-call delivery, and telemetry absence.

## 24. Alert Review Metrics

Measure:

- Alerts/pages per shift/team/service
- Time to acknowledge and mitigate
- Actionable percentage
- Duplicate/flapping count
- False positive/negative incidents
- Alerts with missing/stale runbooks
- Incident detected by user before alert

Use post-incident reviews to improve rules.

## 25. Testing

- Unit-test alert queries with fixtures.
- Validate rule syntax and labels in CI.
- Fire test alert through routing.
- Inject controlled failure/game day.
- Test low/no traffic and missing data.
- Test silences/inhibition/escalation.
- Verify resolution and runbook action.

## 26. Advantages

- Detects unattended failure quickly
- Routes actionable urgency to owner
- Supports SLO/error-budget response
- Enables automated mitigation/escalation

## 27. Limitations and New Problems

- Noise/fatigue and desensitization
- Threshold/anomaly tuning
- Monitoring pipeline dependency
- Duplicate cascades
- Incorrect alerts can trigger harmful automation

## 28. Common Mistakes

- Page on every CPU spike/log error
- No user impact, owner, or action
- No minimum traffic/denominator
- One alert per instance during service outage
- Missing data treated healthy
- Permanent broad silences
- Stale/missing runbook
- No metamonitoring
- Alert generated but delivery never tested

## 29. Design Checklist

- Is this page, ticket, or information?
- What user/business symptom and SLO impact?
- Is there immediate actionable response and owner?
- What threshold/window/minimum traffic/hysteresis?
- How are groups, duplicates, dependencies, and Regions handled?
- What happens with missing data?
- Are route/escalation/runbook links correct?
- Are silences scoped, owned, expiring?
- Is end-to-end delivery and alert quality measured/tested?

## 30. Interview Summary

Alerts should notify humans only for urgent actionable symptoms; tickets handle nonurgent work and dashboards/events provide context. Prefer user-facing SLO/error/latency symptoms, use minimum traffic, sustained windows, hysteresis, grouping, deduplication, and multi-window burn rates. Every page needs owner, impact, current value, runbook, dashboard, and escalation. Treat missing data and monitoring failure explicitly, test the entire notification path, and continuously remove noisy, duplicate, or nonactionable alerts.

## 31. Popular Interview Questions

### 1. What should page a human?

Expected answer points:

- Urgent user/business impact or imminent severe failure with action now.
- Symptoms/SLO burn, owner and runbook.

### 2. Symptom vs cause alert?

Expected answer points:

- Page on user-facing errors/latency/freshness; cause metrics aid diagnosis/prediction.
- Avoid every possible infrastructure cause page.

### 3. What makes an alert actionable?

Expected answer points:

- Clear impact, owner, urgency, safe action, runbook/context.
- If no human action, automate/remove/downgrade.

### 4. Why use a `for` duration?

Expected answer points:

- Filters transient blips and reduces flapping.
- Balance detection delay with noise.

### 5. What is burn-rate alerting?

Expected answer points:

- Rate at which SLO error budget is consumed.
- Multi-window fast/slow alerts connect severity to budget.

### 6. How reduce alert storms?

Expected answer points:

- Group/deduplicate/inhibit child alerts, route service-level symptom.
- Preserve localized dimensions and diagnose root dependency.

### 7. How handle missing metrics?

Expected answer points:

- Explicit healthy/unhealthy/unknown semantics; absence can be failure.
- Metamonitor telemetry/scrape/export/rules.

### 8. What is alert fatigue?

Expected answer points:

- Too many nonactionable/duplicate/flapping pages causing ignored signals.
- Review metrics, delete/automate/downgrade/tune.

### 9. Black-box vs white-box monitoring?

Expected answer points:

- External user-perspective availability versus internal causes/details.
- Use both; independent black box catches monitoring/system-wide failure.

### 10. How test alerts?

Expected answer points:

- Query/rule CI, test notification route, fault injection/game days.
- Low traffic, missing data, grouping/silence/escalation and runbook execution.
