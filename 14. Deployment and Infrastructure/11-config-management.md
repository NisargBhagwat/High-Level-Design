# Configuration Management

## 1. What Configuration Is

Configuration is external input that changes how the same application artifact behaves across environments or over time.

Examples:

- Service endpoints
- Timeouts and concurrency limits
- Log level
- Region/environment name
- Cache TTL
- Allowed origins
- Non-secret rollout parameters

Configuration management controls definition, validation, distribution, versioning, rollout, observation, rollback, and retirement of these values.

## 2. The Problem Before Configuration Management

Hard-coded environment behavior causes:

- Separate builds for test and production
- Source change for operational tuning
- Unknown values on different servers
- Manual drift
- No audit or rollback
- Secrets mixed with normal settings

External configuration allows one immutable artifact to run safely in different environments.

## 3. Separate Code, Configuration, Secrets, and Data

| Category | Example | Management |
|---|---|---|
| Code/artifact | Pricing algorithm binary | Build and artifact registry |
| Non-secret config | Timeout = 800 ms | Config management |
| Secret | Database password/private key | Secrets manager |
| Feature flag | New checkout for 5% | Flag platform/lifecycle |
| Business data | Product price/tax rule | Owned database/domain API |

Do not turn configuration into an untyped second database or store secret values in a non-secret config system.

## 4. Static vs Dynamic Configuration

### Static/startup configuration

Loaded when the process starts; change requires restart/redeploy.

**Pros:** one consistent snapshot, simple testing/rollback.  
**Cons:** slower operational change.

### Dynamic configuration

Updated while process runs.

**Pros:** fast tuning/kill behavior.  
**Cons:** propagation skew, partial updates, hot-reload bugs, harder incident correlation.

Use dynamic only where change speed justifies runtime complexity.

## 5. Delivery Mechanisms

### Environment variables

Simple and broadly supported; values are strings and generally fixed for process lifetime.

### Command-line arguments

Explicit but may appear in process listings/logs and become unwieldy.

### Mounted file

Supports structured config and atomic file replacement patterns; application must reload safely.

### Configuration service

Push/poll/watch versioned values; adds control-plane availability/cache/authorization concerns.

### Image/application defaults

Known fallback baseline, but not environment-specific source of truth.

Choose based on size, structure, update frequency, secrecy, and consistency.

## 6. Typed Schema and Validation

Validate at startup or before distribution:

~~~json
{
  "httpTimeoutMs": 800,
  "maxConcurrency": 200,
  "logLevel": "info",
  "inventoryBaseUrl": "https://inventory.internal"
}
~~~

Rules:

- Required/optional fields
- Type
- Range and units
- Enum
- URL/format
- Cross-field constraints
- Deprecated fields
- Schema version

Reject:

~~~text
httpTimeoutMs = "eight seconds"
maxConcurrency = -1
~~~

Fail before receiving traffic, not on the rare request that reads a malformed value.

## 7. Units and Semantics

Ambiguous:

~~~text
timeout = 5
~~~

Better:

~~~text
httpTimeoutMs = 5000
~~~

Document:

- Unit
- Allowed range
- Default
- Owner
- Runtime effect
- Whether zero means disabled
- Update/restart behavior
- Related SLO/dependency

Changing meaning without renaming/versioning is a breaking configuration change.

## 8. Precedence

Possible hierarchy:

~~~text
compiled default
< shared environment config
< service config
< region config
< instance/runtime override
~~~

Too many layers make the effective value impossible to understand.

Requirements:

- Explicit deterministic precedence
- Tool to show effective config and source
- Restrict emergency override
- Audit and expiry
- Avoid per-instance snowflakes

## 9. Versioned Configuration

A configuration release should have:

- Immutable version/revision
- Schema/application compatibility
- Author/reviewer
- Timestamp/reason/ticket
- Target environments/services
- Diff
- Validation result
- Rollout status
- Rollback version

Applications should expose current config version in health/telemetry, not sensitive values.

## 10. Distribution Architecture

~~~mermaid
flowchart LR
    G["Config repository/control plane"] --> V["Validate and publish version"]
    V --> C["Regional/local cache or agent"]
    C --> A1["App instance A"]
    C --> A2["App instance B"]
    A1 --> O["Config-version telemetry"]
    A2 --> O
~~~

Keep the request data plane independent from a live remote config lookup. Instances should use a validated local snapshot/last-known-good value.

## 11. Push, Poll, and Watch

### Push/watch

Fast propagation, persistent connections and resynchronization complexity.

### Poll

Simple and bounded, update delay equals interval/jitter.

### Deployment/restart

New instance starts with exact config version; slower but easy to reason about.

Use jitter so thousands of instances do not poll simultaneously.

## 12. Consistency and Propagation

Dynamic distribution is usually eventually consistent:

~~~text
instance A config v42
instance B config v41
~~~

Design:

- Values remain safe during overlap.
- Record version with outcomes.
- Define maximum propagation SLO.
- Avoid atomic cross-service assumptions.
- Use staged rollout.
- Provide current-version inventory.

If an update must be atomic with a business state transition, model it as a versioned domain operation/data change rather than casual config.

## 13. Hot Reload

Safe hot reload:

1. Receive new version.
2. Parse and validate fully.
3. Construct new immutable config object.
4. Atomically swap reference.
5. Keep in-flight work on old snapshot if needed.
6. Emit version/result.
7. Roll back to last-known-good on activation failure.

Do not mutate many global fields one by one; requests may observe an inconsistent combination.

Some changes require restart:

- Process heap/runtime flags
- Listening port
- Thread model
- Native library setup
- Dependency initialization that cannot safely rotate

## 14. Dynamic Dependency Configuration

Changing endpoint, timeout, pool, or certificate can require resource rotation.

Example:

1. Build new connection pool with config v8.
2. Verify connectivity.
3. Atomically send new requests to v8 pool.
4. Drain v7 pool.
5. Close after deadline.

Simply replacing a global URL may leave existing connections and in-flight requests in unknown state.

## 15. Safe Rollout

Treat config like code:

- Validate schema/ranges.
- Test in lower environment.
- Canary one instance/cell/tenant.
- Observe technical/business metrics.
- Increase exposure.
- Keep rollback version.

Configuration can cause a bigger incident than code because it may update the entire fleet instantly without compile/test.

## 16. Failure Defaults

On startup:

- Required config missing/invalid: fail before readiness.
- Optional config missing: use documented safe default.

At runtime control-plane outage:

- Continue last-known-good snapshot.
- Alert on staleness.
- Retry with backoff/jitter.
- Never replace valid config with empty/partial response.

If safety/legal config must expire, define fail behavior explicitly; indefinite stale use may be unacceptable.

## 17. Configuration and Timeouts

Timeout values form a budget:

~~~text
client deadline > gateway timeout > service dependency timeout
~~~

Changing one timeout can:

- Increase open connections/concurrency
- Trigger retry amplification
- Move failure to another layer
- Violate client deadline

Validate related settings together. Configuration ownership needs system context, not isolated key editing.

## 18. Configuration and Autoscaling

Settings such as:

- Worker concurrency
- Connection pool size
- Request queue length
- CPU/memory request
- HPA target/max

interact.

Example:

~~~text
double worker concurrency
-> each Pod handles more work
-> database connections double
-> CPU/latency metric changes
-> autoscaling behavior changes
~~~

Load test configuration changes and monitor dependency budgets.

## 19. Multi-Service Changes

Avoid a config switch requiring simultaneous updates across services.

Use:

1. Providers support old and new.
2. Consumers deploy compatible code.
3. Config gradually switches consumers.
4. Verify old use is zero.
5. Remove old support later.

For workflows, persist protocol/policy version rather than re-evaluating mutable config during every step.

## 20. Config as Code

Store non-secret declarative config in version control when appropriate:

- Review/diff/history
- Automated validation
- Environment promotion
- Ownership

But:

- Runtime emergency changes need a controlled path.
- High-frequency dynamic values may not fit pull-request latency.
- Git is not a secret store.
- Merge does not guarantee rollout success.

Reconcile emergency changes back to code after incident.

## 21. Drift and Inventory

Drift can occur between:

- Repository desired version
- Config service published version
- Instance loaded version
- Effective override

Provide inventory:

~~~text
orders prod:
  desired config v42
  98 instances v42
  2 instances v41 (stale)
~~~

Alert on prolonged skew and identify whether instances cannot fetch/reload or were omitted from targeting.

## 22. Security

Even non-secret config can be sensitive:

- Internal endpoints
- Tenant routing
- Security controls
- Rate limits
- Feature exposure

Controls:

- Least-privilege read/write
- Environment isolation
- Encryption in transit/at rest
- Audit/change review
- Prevent client override of server policy
- No secrets in normal config
- Validate untrusted values and size
- Emergency access expiration

## 23. Observability

Measure:

- Loaded/desired config version
- Fetch/update latency
- Validation/activation failures
- Staleness age
- Instances by version
- Default/fallback use
- Reload duration/resource errors
- Outcome changes by config version

Annotate dashboards and traces with version, not full values.

## 24. Kubernetes and AWS Example

Kubernetes ConfigMaps can provide non-confidential key-value/file configuration. A rollout can reference a versioned ConfigMap name or checksum annotation so a new Pod revision loads an exact snapshot.

AWS examples:

- AWS AppConfig for validated staged dynamic configuration/feature flags
- Systems Manager Parameter Store for parameter storage/use cases
- Environment/service configuration in ECS/EKS/Lambda deployment definitions

Do not treat ConfigMap as secret storage. Product choice does not remove schema, rollout, cache, audit, and compatibility design.

## 25. Common Mistakes

- Rebuilding artifact for each environment
- Mixing secrets/business data with config
- No types/ranges/units
- Too many override layers
- Remote lookup on every request
- Partial in-place hot reload
- Fleet-wide instant change
- Missing config treated as empty
- No version in telemetry
- Atomic cross-service switch assumed
- Timeout/pool/concurrency changed independently
- Emergency override never returned to code

## 26. Configuration Checklist

- Value is correctly classified as config, secret, flag, code, or domain data.
- Schema defines type, unit, range, default, and cross-field rules.
- Precedence and effective-value source are visible.
- Config version is immutable, reviewed, audited, and compatible.
- Application validates before readiness and swaps snapshots atomically.
- Restart-required versus hot-reload behavior is explicit.
- Data plane uses local/last-known-good state during control-plane failure.
- Propagation SLO and mixed-version safety are defined.
- Rollout is staged and outcomes are attributed by config version.
- Related timeout/pool/concurrency/autoscaling settings are tested together.
- Access is least privilege and secrets are excluded.
- Drift, stale instances, rollback, and emergency override are operational.

## 27. Popular Interview Questions

1. **What is configuration management?**  
   Expected answer points: external non-secret behavior values with validation, version, distribution, rollout, observation and rollback.
2. **Why separate config from code?**  
   Expected answer points: same immutable artifact across environments, operational changes without rebuild, less drift; config still governed.
3. **Configuration versus secret versus feature flag?**  
   Expected answer points: non-confidential operating value, confidential credential, cohort/runtime release decision; separate lifecycle/security.
4. **Static versus dynamic config?**  
   Expected answer points: startup snapshot/restart simplicity versus runtime update speed with propagation/hot-reload complexity.
5. **How do you validate configuration?**  
   Expected answer points: typed schema, required/default, unit/range/enum/format, cross-field and application compatibility before readiness.
6. **What if the config service is down?**  
   Expected answer points: local/last-known-good snapshot, backoff/jitter, staleness alert, never replace with empty; explicit expiry policy.
7. **How do you hot reload safely?**  
   Expected answer points: parse/validate complete immutable snapshot, atomically swap, drain/rotate resources, telemetry and last-known-good.
8. **How do you roll out a risky config change?**  
   Expected answer points: version/test/canary, technical/business signals, gradual promotion, rollback version and audit.
9. **Why is precedence dangerous?**  
   Expected answer points: many layers hide effective value and drift; deterministic order, inspect source, bounded override.
10. **How do configs change across services?**  
    Expected answer points: provider/consumer compatibility, staged switch, version persisted/passed, no atomic propagation assumption.
11. **What config should be observable?**  
    Expected answer points: version, load/update/validation/staleness/default and outcome dimension; not full sensitive values.
12. **ConfigMap versus Secret in Kubernetes?**  
    Expected answer points: non-confidential versus confidential object; base64 not encryption, both need access/update behavior and external manager may be preferred.
