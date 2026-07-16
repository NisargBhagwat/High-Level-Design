# Feature Flags

## 1. What a Feature Flag Is

A feature flag is a runtime-controlled decision that changes application behavior without requiring a new code deployment.

~~~javascript
const useNewPricing = await flags.getBooleanValue(
  "new-pricing-engine",
  false,
  { targetingKey: account.id, plan: account.plan }
);
~~~

Feature flags separate **deployment** of code from **release** of behavior.

## 2. The Problem Before Feature Flags

Without flags:

- Incomplete work stays on long-lived branches.
- Deploying code immediately exposes behavior to everyone.
- Rollback requires another binary deployment.
- Internal/beta testing needs separate builds.
- A failing optional integration may require emergency code release.

Flags let compatible dormant code reach production, then enable it gradually or disable it quickly.

## 3. Deployment vs Release

~~~text
deployment: new code artifact is running
release: users are allowed to experience new behavior
~~~

Example:

1. Deploy old and new pricing paths behind a disabled flag.
2. Enable for employees.
3. Enable for 1% of accounts.
4. Compare outcomes.
5. Increase exposure.
6. Make new path permanent and delete flag/old path.

A flag changes behavior; it does not solve incompatible database or event changes by itself.

## 4. Main Flag Types

### Release flag

Temporary control for a feature rollout.

### Operational flag / kill switch

Disables an expensive or unhealthy optional path.

### Experiment flag

Assigns stable cohorts to variants for product measurement.

### Permission/entitlement

Long-lived business rule for plan/access. This should usually be modeled as an authorization/entitlement system, not an informal release flag.

### Configuration flag

Chooses runtime behavior/value. Too many flags can become an untyped, unaudited configuration system.

Record flag type, owner, expected lifetime, and failure default.

## 5. Architecture

~~~mermaid
flowchart LR
    A["Administrator / pipeline"] --> CP["Flag control plane"]
    CP -->|"rules/version updates"| SDK["Application SDK / local cache"]
    REQ["Request context"] --> SDK
    SDK -->|"value + reason"| APP["Application behavior"]
    SDK --> OBS["Evaluation telemetry/audit"]
~~~

The application should normally evaluate from a local/in-process or nearby cache rather than make a remote control-plane call on every request.

## 6. Evaluation Inputs

An evaluation may use:

- Flag key
- Default value
- User/account targeting key
- Environment
- Region
- Application/service version
- Plan/tenant class
- Device/app version
- Time window

Minimize context. Do not send personal or secret data merely because a flag system supports arbitrary attributes.

The targeting key should be stable and opaque enough for deterministic cohorting without exposing sensitive identity.

## 7. Deterministic Percentage Rollout

Concept:

~~~text
bucket = hash(flagKey + salt + targetingKey) mod 10000
serve variant if bucket is inside configured range
~~~

Properties:

- Same identity receives same variant.
- Increasing 5% to 10% can preserve existing cohort if ranges are stable.
- Different flags use independent salts/keys.

Do not use a new random number on every request for multi-step user experiences.

Anonymous users need a stable device/session identifier if stickiness is required, with privacy and reset behavior defined.

## 8. Server-Side vs Client-Side Evaluation

### Server-side

- Rules and credentials stay in trusted backend.
- Good for business logic and security-sensitive behavior.
- Backend needs low-latency flag data/cache.

### Client-side

- Useful for UI presentation and experiments.
- Flag keys/rules/values may be visible.
- Client can be old/offline and cache stale state.
- Never use a client flag alone to authorize protected server actions.

Server remains source of truth for permissions and business invariants.

## 9. Failure Defaults

Every evaluation supplies a default:

~~~javascript
const enabled = await client.getBooleanValue(
  "optional-recommendations",
  false,
  context
);
~~~

Choose by risk:

- Optional/new feature: usually fail off.
- Critical safety control: default to safest known behavior.
- Kill switch: decide whether stale last-known-good or local emergency override is safer.
- Entitlement: server authorization fails according to security policy, not UI flag.

A universal "fail open" or "fail closed" rule is wrong; define the consequence for each flag.

## 10. Availability and Caching

The application data plane should tolerate temporary flag-control-plane failure.

Options:

- Local SDK cache with push/poll updates
- Last-known-good configuration
- Bootstrapped defaults bundled with app
- Bounded file/sidecar cache

Trade-off:

~~~text
long cache -> available but slower kill/release propagation
short cache -> fresher but more control-plane dependency/load
~~~

Measure configuration age, provider state, evaluation errors, and propagation time.

## 11. Flag State Consistency

During propagation:

- Different instances may evaluate different versions.
- One service may enable before another.
- Client cache may be hours old.

Design for eventual flag consistency:

- Business state remains compatible under both values.
- Do not require atomic cross-service flag switch.
- Include rule/config version in telemetry.
- Use orchestrated workflow/config rollout when atomic sequencing is truly required.
- Avoid one request being evaluated differently at multiple layers; propagate decision where appropriate.

## 12. Flag and Database Migration

Safe sequence:

1. Expand schema.
2. Deploy code that handles both flag values and both data forms.
3. Backfill and verify.
4. Enable new write path gradually.
5. Enable new read path.
6. Stop old behavior.
7. Remove old schema and flag later.

Unsafe:

~~~text
flag on -> write new format
flag off -> old code cannot read it
~~~

The off path must remain valid during rollback window.

## 13. Flag and Distributed Workflows

If several services independently evaluate a flag, they may disagree.

Better patterns:

- Workflow owner evaluates once and passes a versioned intent.
- Event records the business decision that was made.
- Each service remains compatible with old/new intent.
- Do not use a rapidly changing flag to reinterpret historical events.

Example:

~~~json
{
  "pricingPolicyVersion": "v2",
  "calculatedTotal": 4999
}
~~~

Persist the decision/version when audit and replay require it.

## 14. Feature Flags vs Configuration

Both alter runtime behavior, but:

- Release flag is temporary and cohort-aware.
- Operational config is often long-lived and environment/service scoped.
- Secret is confidential and needs separate lifecycle/security.
- Authorization entitlement determines permitted access.

Do not store database passwords in a flag system or use an unaudited boolean as payment authorization.

## 15. Feature Flags vs Deployment Strategies

| Mechanism | Controls |
|---|---|
| Rolling | Instance replacement |
| Blue-green | Environment traffic switch |
| Canary | Exposure to new version/cohort |
| Feature flag | Runtime behavior within deployed version |

They combine:

~~~text
canary deploy compatible binary -> flag enabled for canary cohort
-> verify -> deploy binary globally -> expand flag -> remove old code/flag
~~~

Flags offer fast behavior rollback, but only when old path remains healthy and data-compatible.

## 16. Kill Switches

A kill switch disables risky optional behavior:

- Recommendations
- Expensive search enrichment
- Third-party integration
- New payment method
- High-cost background job

Requirements:

- Independent control path
- Known safe default
- Fast bounded propagation
- RBAC and audit
- Regular test
- Degraded user behavior
- No dependence on the failing component it disables

A kill switch that has never been exercised is only a theory.

## 17. Flag Lifecycle and Debt

Every flag needs metadata:

- Owner/team
- Description and type
- Created date
- Expected removal date
- Default and safe fallback
- Services/clients using it
- Dependencies
- Current rollout
- Audit/change history

Lifecycle:

~~~text
proposed -> active development -> progressive rollout
-> fully on/off -> code cleanup -> archived/deleted
~~~

Temporary flags left indefinitely multiply code paths, tests, incidents, and cognitive load.

## 18. Testing Strategy

Test:

- Default/fallback value
- Flag off
- Flag on
- Important targeted cohorts
- Provider unavailable/stale
- Rule/config propagation
- Mixed application versions
- Data created under each variant
- Rollback after new writes
- Unauthorized flag administration

Do not test every mathematical combination of dozens of independent flags. Prevent unnecessary dependencies, define supported combinations, and remove flags quickly.

## 19. Observability

Record without excessive cardinality/privacy:

- Flag key
- Variant/value class
- Rule/reason
- Configuration version
- Application version
- Evaluation error/default use
- Cohort dimensions permitted by policy

Correlate variants with:

- Errors and latency
- Resource/dependency use
- Business conversion/success
- Data correctness

Do not log the entire evaluation context or personal attributes.

## 20. Security and Governance

- Separate read/evaluate from administer permission.
- Use environment-scoped credentials and workload identity.
- Require stronger review for payment/security/privacy flags.
- Audit who changed what, when, why, and rollout.
- Protect SDK keys; client-side keys must not have admin power.
- Validate rule types and targeting fields.
- Define emergency access with expiration.
- Avoid flags that bypass server authorization.

A compromised flag control plane can change production behavior broadly. Treat it as critical infrastructure.

## 21. Performance

In-process evaluation should be very fast, but costs can grow with:

- Remote evaluation on every request
- Large rule sets
- High-cardinality contexts
- Synchronous telemetry export
- Flag evaluation inside tight loops

Evaluate once per relevant request/workflow, cache configuration, batch telemetry, and fail independently from analytics export.

## 22. A/B Experiment Concerns

Experiments need:

- Stable assignment
- Mutually exclusive cohorts where required
- Exposure logging
- Sample-size/duration design
- Guardrail metrics
- Avoidance of cross-device/account contamination
- Privacy/consent policy
- Clear stop and decision criteria

Do not infer product causality from a release canary whose traffic was not randomized/representative.

## 23. AWS Example

AWS AppConfig can store/deploy application configuration and feature flags with validation and controlled rollout. A workload may retrieve/cache evaluated configuration through its approved integration.

Other options include a dedicated third-party/open-source flag platform or application-owned config service. AWS Lambda aliases and deployment routing control code version exposure, which is related but not the same as evaluating a runtime feature flag.

Use CloudWatch/application telemetry for variant outcomes and IAM for flag administration/evaluation permissions.

## 24. Common Mistakes

- Flag used as authorization
- Remote network call for every evaluation
- No explicit default/failure behavior
- Random assignment per request
- Cross-service atomic consistency assumed
- New writes make old path unusable
- Personal/secrets in evaluation context/logs
- No owner/removal date
- Nested/dependent flags create impossible combinations
- Kill switch depends on failing service
- Client flag exposes protected backend operation
- Fully enabled flag and dead code retained forever

## 25. Feature Flag Checklist

- Flag type, owner, purpose, default, and removal date are recorded.
- Deployment and release responsibilities are separate.
- Targeting is deterministic and privacy-safe.
- Client-side flags never replace server authorization.
- Evaluation uses local cache/last-known-good and bounded propagation.
- Control-plane failure/default behavior is tested.
- Both paths are data/API/event compatible during rollback window.
- Distributed workflow records/passes decision where required.
- Technical/business metrics include variant and config version.
- Administration is least privilege, reviewed, and audited.
- Kill switch has safe degraded behavior and regular exercise.
- Flag and old code are removed after rollout.

## 26. Popular Interview Questions

1. **What is a feature flag?**  
   Expected answer points: runtime-controlled behavior decision; separates code deployment from feature release.
2. **What problems do feature flags solve?**  
   Expected answer points: gradual exposure, internal testing, short-lived branch integration, kill switch, experiment; add path/config debt.
3. **How is a feature flag different from canary deployment?**  
   Expected answer points: behavior inside a version versus traffic exposure to a version; can be combined.
4. **Server-side versus client-side evaluation?**  
   Expected answer points: trusted business logic/rules versus UI/offline visibility; client flag never authorizes server action.
5. **How do percentage rollouts remain sticky?**  
   Expected answer points: deterministic hash of flag/salt/target key into stable bucket; avoid per-request random.
6. **What happens if the flag service is down?**  
   Expected answer points: local/near cache, last-known-good/default, explicit per-flag risk behavior, monitor staleness/propagation.
7. **How do flags interact with database changes?**  
   Expected answer points: expand-compatible schema, both paths read/write safely, gradual switch, cleanup/contract after rollback window.
8. **Why are flags not authorization?**  
   Expected answer points: client/evaluation state can be stale/manipulated and release intent differs from enforceable server permission.
9. **What is feature-flag debt?**  
   Expected answer points: permanent branches/combinations, tests and cognitive risk; owner/expiry/lifecycle and remove old path.
10. **How do distributed services use one flag safely?**  
    Expected answer points: tolerate propagation skew, evaluate once at owner/pass or persist decision/version, compatible contracts.
11. **What makes a good kill switch?**  
    Expected answer points: independent, fast, safe default/degradation, audited/RBAC, tested, not dependent on failed component.
12. **What should flag telemetry contain?**  
    Expected answer points: key, variant, reason/config/app version, default/error and outcome correlation without sensitive/high-cardinality context.
