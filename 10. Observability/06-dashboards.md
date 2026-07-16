# Dashboards

## 1. What a Dashboard Is

A dashboard is a curated visual view of telemetry used to understand system health, user impact, changes, dependencies, and capacity.

A useful dashboard answers operational questions. It is not a collection of every available chart.

## 2. The Problem Before Dashboards

Raw metrics, logs, and traces require queries and product knowledge. During an incident, responders need a shared, fast view of:

- Is the service failing?
- Which users/Regions/operations are affected?
- When did it begin?
- What changed?
- Which dependency/resource is likely responsible?

Dashboards turn agreed queries into repeatable decision surfaces.

## 3. Dashboard Hierarchy

### Executive/business

Critical journeys, availability/SLO, transaction outcomes, broad trends.

### Service overview

Golden signals, SLO/error budget, dependencies, deployments.

### Component/resource

Database/cache/queue/runtime/node details for diagnosis.

### Incident/change

Focused view for a known issue, release, migration, or event.

Start broad and provide drill-down links.

## 4. Service Overview Layout

```mermaid
flowchart TB
    S["SLI / SLO and current user impact"] --> G["Latency | Traffic | Errors | Saturation"]
    G --> C["Deployments / config / feature changes"]
    C --> D["Dependencies and Regions"]
    D --> R["Resource and queue diagnosis"]
    R --> L["Linked traces / logs / runbooks"]
```

Put user symptoms at the top and likely causes below.

## 5. Audience and Decision

Before adding a panel, state:

- Who uses it?
- What decision will they make?
- What healthy/unhealthy looks like?
- What comparison or threshold is meaningful?
- Where should they drill next?

A chart without a decision is often telemetry decoration.

## 6. Time Windows

Support:

- Recent incident: minutes/hours
- Deployment comparison: before/after or canary/control
- Daily/weekly seasonality
- Capacity trend: weeks/months

Always show timezone and avoid comparing incomplete current periods with completed historical periods.

## 7. Aggregation and Segmentation

Begin with global/service view, then split by bounded dimensions:

- Region/AZ
- Operation/route
- Status/error category
- Client platform/version
- Deployment version
- Tenant tier (not every tenant as one panel)

Overall averages can hide one failing Region or operation. Too many splits make the dashboard unreadable.

## 8. Percentiles and Distributions

Show p50 for typical behavior and p95/p99 or SLO threshold for tail behavior. Distinguish successful and failed-request latency.

Use correctly aggregated histograms. Do not average instance p99 values.

## 9. Rates and Ratios

Prefer normalized signals:

```text
error ratio = failed requests / eligible total requests
cache hit ratio = hits / (hits + misses)
```

Also show total traffic/denominator. A 100% error rate from one test request differs from millions of failures.

## 10. Deployment and Change Markers

Overlay:

- Deployments/canary weights
- Configuration and feature-flag changes
- Database migrations
- Autoscaling events
- Dependency incidents

Change correlation accelerates diagnosis, but temporal correlation is not proof of cause.

## 11. Comparing Baselines

Useful comparisons:

- Current vs previous hour/day/week
- Canary vs stable
- Region A vs Region B
- Version N vs N-1
- Forecast/capacity threshold

Account for traffic mix and seasonality before declaring regression.

## 12. Visualization Choice

- Time-series line: trend/rate/latency
- Single value: current SLO/burn/backlog with context
- Heatmap: latency distribution over time
- Table: top bounded operations/errors/dependencies
- Bar: categorical comparison
- Service map: dependency flow, not sole health source

Avoid gauges/pie charts when a trend or exact comparison is more useful.

## 13. Units, Scales, and Axes

- Label units clearly.
- Do not mix seconds and milliseconds.
- Start axes appropriately; avoid visual exaggeration.
- Use log scale only when explained/useful.
- Avoid dual axes that imply false correlation.
- Display missing data distinctly from zero.

## 14. Thresholds and Colors

Colors should represent meaning consistently and remain accessible. A red line should correspond to an actual threshold/SLO, not arbitrary decoration.

Do not depend only on color; add labels/annotations and ensure contrast.

## 15. SLO Dashboard

Include:

- SLI success/total and objective/window
- Current compliance
- Remaining/consumed error budget
- Fast and slow burn rates
- Breakdown by critical journey/Region
- Recent incidents and changes

An SLO dashboard connects telemetry to user reliability rather than infrastructure vanity metrics.

## 16. Queue Dashboard

Show arrival/completion/error rate, backlog count/bytes, oldest message age, processing latency, retries/DLQ, consumer concurrency/saturation, and dependency health.

Backlog alone lacks whether it is growing and when users miss deadlines.

## 17. Dashboard Variables

Variables for environment, service, Region, operation, version, and tenant tier improve reuse. Constrain values and default to production-safe broad view.

Avoid arbitrary regex/query variables that make slow expensive queries or leak unauthorized tenant data.

## 18. Links and Investigation Workflow

Panels should link to:

- More detailed dashboard
- Alert/runbook
- Filtered logs
- Representative traces/exemplars
- Deployment/configuration history
- Ownership/on-call information

Preserve selected time range and dimensions in links.

## 19. Refresh and Query Cost

Every auto-refreshed panel consumes backend resources. Optimize:

- Recording/preaggregation rules
- Reasonable refresh interval
- Bounded time range/cardinality
- Limited panel count
- Caching
- Query budgets/timeouts

An overloaded observability backend during an incident is especially damaging.

## 20. Dashboard as Code

Version dashboard definitions with review, environment templating, ownership, tests/linting, and deployment history.

Benefits: repeatability and rollback. New problems: generated unreadable definitions, drift from UI edits, and migration across backend versions.

## 21. Ownership and Lifecycle

Every dashboard should have owner, purpose, audience, data sources, last review, and deprecation policy.

Delete or archive unused dashboards. Outdated panels produce false confidence.

## 22. AWS-Oriented Example

CloudWatch dashboards can combine service/custom metrics, logs queries, alarms, and annotations. ServiceLens/Application Signals can connect service health and traces.

Use recording/metric math carefully and link to X-Ray traces and Logs Insights searches.

## 23. Testing

Validate with known incidents and synthetic failures:

- Does error/latency appear?
- Can user impact be segmented?
- Are deploy markers correct?
- Does missing telemetry look distinct?
- Do links preserve context?
- Are queries fast during broad time range?
- Can new on-call find cause/runbook?

## 24. Advantages

- Shared fast understanding
- Repeatable investigation path
- Trend/change/dependency visualization
- SLO and capacity communication

## 25. Limitations and New Problems

- Can hide detail through aggregation
- Stale/broken queries create false confidence
- Too many panels and colors overwhelm
- Backend query/cardinality cost
- Dashboard watching is not alerting

## 26. Common Mistakes

- Every metric on one dashboard
- Infrastructure first, user impact hidden
- Average latency only
- No traffic denominator
- No Region/version/operation segmentation
- Missing shown as zero
- No deploy annotations or drill-down
- Expensive auto-refresh queries
- No owner/review
- NOC screen treated as alert system

## 27. Design Checklist

- Who is the audience and what decision?
- Are SLO/user symptoms first?
- Are golden signals and business outcomes covered?
- Which bounded dimensions expose localized failures?
- Are distributions, rates, denominators, units, missing data correct?
- Are changes/deployments annotated?
- Can panels drill to logs/traces/runbooks?
- Are query cost/cardinality/refresh bounded?
- Is dashboard versioned, owned, tested, reviewed?

## 28. Interview Summary

A dashboard is a decision-oriented view, not a metric inventory. Organize service dashboards from user SLI/SLO and golden signals through changes, dependencies, resources, then linked logs/traces/runbooks. Use correct rates, denominators, percentiles/distributions, segmentation, units, missing-data semantics, and deployment annotations. Control query cost, manage dashboards as reviewed owned code, and test them against real failure scenarios. Dashboards support investigation; alerts initiate timely response.

## 29. Popular Interview Questions

### 1. What belongs on a service dashboard?

Expected answer points:

- SLI/SLO and golden signals first, business outcome, dependencies, resources.
- Deployment markers and links to logs/traces/runbook.

### 2. Why not show every metric?

Expected answer points:

- Cognitive/query cost and unclear decision path.
- Hierarchy from overview to diagnostic drill-down.

### 3. How show latency?

Expected answer points:

- p50/tail/heatmap and SLO threshold, success/error separately.
- Correct histogram aggregation, never average p99.

### 4. Why show denominator?

Expected answer points:

- Ratios without traffic volume misrepresent impact/sample size.
- Display error count/rate and eligible total.

### 5. Why deployment annotations?

Expected answer points:

- Quickly correlate behavior changes with release/config/migration.
- Correlation is clue, not proof.

### 6. How detect localized failure?

Expected answer points:

- Segment by Region/AZ/operation/version/client/tenant tier.
- Keep bounded and start from global overview.

### 7. Dashboard vs alert?

Expected answer points:

- Dashboard supports understanding; alert actively notifies actionable urgency.
- Humans should not watch dashboards continuously.

### 8. How control dashboard cost?

Expected answer points:

- Recording rules, bounded range/cardinality, fewer panels, sensible refresh/cache.
- Query budgets and backend monitoring.

### 9. What is dashboard as code?

Expected answer points:

- Version/review/template/deploy definitions for consistency/rollback.
- Manage UI drift and backend migration.

### 10. How validate dashboard usefulness?

Expected answer points:

- Replay known incidents/fault injection and test navigation/missing data/query speed.
- New on-call can identify impact and next action.
