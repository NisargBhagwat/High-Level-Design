# CI/CD

## 1. What CI/CD Means

### Continuous Integration (CI)

Developers integrate small changes frequently. Automation builds and tests each change and provides fast feedback.

### Continuous Delivery

Every successful change produces a release-ready artifact that can be promoted to production through a controlled action.

### Continuous Deployment

Every change that passes automated gates is automatically deployed to production without a manual release decision.

Continuous delivery and continuous deployment are not the same.

## 2. The Problem Before CI/CD

Manual build and release processes cause:

- "Works on my machine" differences
- Undocumented steps and configuration
- Large infrequent releases
- Slow feedback and defect discovery
- Artifact changes between environments
- Production credentials on engineer machines
- Inconsistent testing and approval
- Difficult audit and rollback

CI/CD converts release knowledge into a repeatable, versioned, observable pipeline.

## 3. End-to-End Pipeline

~~~mermaid
flowchart LR
    C["Commit / pull request"] --> CI["CI: build and verify"]
    CI --> A[("Immutable artifact registry")]
    A --> D["Deploy same digest"]
    D --> S["Staging verification"]
    S --> P["Progressive production rollout"]
    P --> V["Technical + business verification"]
    V -->|"healthy"| DONE["Promote"]
    V -->|"regression"| R["Pause / rollback / roll forward"]
~~~

The pipeline should answer:

- What source produced this artifact?
- Which tests and policies passed?
- Who/what approved it?
- Which exact artifact/config is deployed?
- What happened during verification?

## 4. CI Practices

- Small, frequent changes
- Short-lived branches or trunk-based integration
- Automated build/test on every pull request
- Required review and status checks
- Reproducible local/CI commands
- Fast feedback for common failures
- Main branch remains releasable
- Broken build is repaired quickly

Long-lived branches postpone integration and create large conflict/testing risk.

## 5. Pipeline as Code

Store workflow definition in version control:

- Review changes
- Track history
- Test/lint syntax
- Reuse templates
- Reproduce behavior
- Audit approvals

Risks:

- A malicious workflow change can exfiltrate secrets.
- Shared templates can change many pipelines.
- Unpinned third-party actions/plugins can introduce supply-chain risk.

Protect pipeline code with review, ownership, immutable references, and environment permission boundaries.

## 6. Typical CI Stages

Order cheap/high-signal checks early:

1. Formatting/lint/static type checks
2. Unit/domain tests
3. Build/compile
4. Dependency, license, and secret scanning
5. Static security analysis
6. Component/integration tests
7. API/event/schema compatibility
8. Container/image scan
9. SBOM/provenance/signing
10. Publish immutable artifact

Parallelize independent checks, but preserve understandable failure reporting and do not publish before required gates pass.

## 7. Test Layers

| Test | Purpose |
|---|---|
| Unit | Fast domain/function behavior |
| Component | Service through public interface with owned dependencies |
| Contract/schema | Producer/provider compatibility |
| Integration | Real database/broker/external protocol |
| End-to-end | Small number of critical journeys |
| Security | Code/dependency/image/policy and active checks |
| Performance | Capacity, latency, resource regression |
| Resilience | Timeout, retry, duplicate, dependency failure |

A pipeline with thousands of unit tests can still deploy an incompatible database migration. Test risk at the correct boundary.

## 8. Build Once, Promote the Same Artifact

Unsafe:

~~~text
build staging image -> test
build production image separately -> deploy untested bytes
~~~

Safe:

~~~text
commit -> artifact digest
       -> test -> staging -> production
~~~

Environment differences enter through controlled configuration and secrets, not code rebuild.

Record:

- Source revision
- Builder identity
- Dependency/base inputs
- Artifact digest
- SBOM
- Test/policy results
- Signature/provenance

## 9. Artifact Repository

Store deployable outputs:

- Container images
- Packages/binaries
- Infrastructure modules
- Deployment manifests/charts
- Migration bundles

Requirements:

- Immutable versions
- Access control
- Encryption
- Vulnerability inventory/scanning
- Retention and legal policy
- Cross-region/DR availability where needed
- Audit and provenance

Deleting the old artifact before the rollback window closes makes rollback theoretical.

## 10. Environment Promotion

Common path:

~~~text
development -> test -> staging -> production
~~~

Principles:

- Same artifact digest
- Environment-specific config validated separately
- Increasingly production-like dependencies and traffic
- Clear promotion evidence
- No manual binary mutation

Staging cannot reproduce all production scale/data. Progressive production release and observability remain necessary.

## 11. Deployment Stage

The CD stage may perform:

- Precondition/capacity checks
- Infrastructure/config compatibility check
- Database expand migration
- Deploy immutable artifact
- Startup/readiness validation
- Smoke/synthetic journey
- Rolling/blue-green/canary traffic control
- Metric/business analysis
- Promotion or rollback/forward
- Release annotation and audit

A pipeline job ending successfully does not prove the application is healthy after delayed effects.

## 12. Manual Approval

Manual approval can be useful for:

- High-risk production changes
- Regulated separation of duties
- Irreversible data migrations
- Major customer events
- Insufficient automated confidence

Bad approval:

~~~text
click approve because pipeline has waited two hours
~~~

Good approval presents:

- Exact artifact and change
- Risk and blast radius
- Test/security evidence
- Infrastructure/database plan
- Rollout and rollback/forward
- Current SLO/error budget

Automate routine evidence; reserve human judgment for meaningful risk.

## 13. Progressive Delivery

Integrate rollout strategies:

- Rolling: replace batches.
- Blue-green: validate parallel environment and switch.
- Canary: expose stages/cohorts and compare.
- Feature flags: release compatible behavior separately.

Pipeline should:

1. Deploy a bounded stage.
2. Wait for meaningful volume/time.
3. Evaluate technical/business guardrails.
4. Promote, pause, or reverse.
5. Continue post-release observation.

## 14. Database Migrations

Do not couple a destructive migration to application start on every replica.

Safer:

- Dedicated migration job with one execution owner
- Expand-first backward-compatible changes
- Lock/timeout and failure behavior
- Bounded backfill separate from deploy
- Metrics/progress/reconciliation
- Later contract/removal

The pipeline must know whether migration is:

- Transactional/reversible
- Long-running
- Blocking
- Destructive
- Compatible with old/new app

Rollback of application does not automatically rollback data.

## 15. Configuration and Secrets

Configuration:

- Versioned/validated
- Environment scoped
- Reviewed and auditable
- Promoted with clear application compatibility

Secrets:

- Retrieved with short-lived CI/runtime identity
- Never stored in workflow source/artifacts/logs
- Restricted by repository, branch, environment, and job
- Rotated and audited

Prefer OIDC/workload federation from CI to cloud over long-lived cloud access keys.

## 16. CI Runner Security

Runners execute repository code and dependencies.

Threats:

- Untrusted pull request reads production secret
- Dependency/install script compromises runner
- Persistent self-hosted runner retains data/credential
- Cache/artifact poisoning
- Docker socket/host privilege escape
- Third-party action changes

Controls:

- Ephemeral isolated runners for untrusted builds
- No production credentials in pull-request jobs
- Short-lived scoped identity
- Pin third-party actions/plugins by immutable version/digest
- Separate build and deploy permissions
- Signed artifact promotion rather than rebuilding
- Sanitize caches/artifacts and restrict fork workflows

## 17. Supply-Chain Security

Pipeline can establish:

~~~text
source identity -> reviewed commit -> controlled build
-> dependencies/SBOM -> signed provenance -> artifact digest
-> policy-verified deployment
~~~

Controls:

- Branch protection and signed/verified source where required
- Dependency pinning and review
- Secret/SAST/SCA/image scanning
- SBOM
- Build provenance/attestation
- Artifact signing
- Admission/deployment policy
- Continuous re-scan of deployed artifacts

No single scan guarantees a secure release.

## 18. Pipeline Concurrency

Two deployments racing can:

- Apply releases out of order.
- Run conflicting migrations.
- Overwrite configuration.
- Misattribute metrics.

Use:

- One active production deployment per service/environment when needed
- Queue/cancel superseded releases safely
- Deployment locks/leases
- Monotonic release/version check
- Idempotent steps

Do not serialize every independent service globally; scope concurrency to shared state and blast radius.

## 19. Monorepo and Multi-Service Pipelines

In a monorepo:

- Determine affected components from dependency graph.
- Run shared contract/integration checks.
- Build only changed artifacts when safe.
- Preserve per-service artifact/version and independent deployment.

Risks:

- Incorrect change detection misses dependency.
- One global pipeline recreates lockstep.
- Shared libraries require compatibility/testing.

Repository layout does not decide deployment unit; ownership and contracts do.

## 20. Rollback vs Roll Forward

Rollback when:

- Artifact/config change is reversible.
- Old version remains compatible with current data/events.
- Stable artifact and capacity are available.

Roll forward when:

- Data migration cannot reverse safely.
- External effects occurred.
- Security patch cannot be removed.
- A small fix is safer than restoring old.

Pipeline should support both and stop further exposure immediately. Feature flags can disable behavior but should not be the only recovery mechanism.

## 21. Observability

Pipeline metrics:

- Build/test duration and queue time
- Failure/flakiness rate
- Artifact age/provenance coverage
- Deployment frequency and lead time
- Change failure and recovery time
- Rollback/forward rate
- Approval wait time

Release health:

- Version-attributed error/latency/saturation
- Business outcomes
- Data migration/reconciliation
- Security/policy failures
- Queue/backlog

Measure pipeline quality without rewarding unsafe deployment volume.

## 22. Failure Modes

| Failure | Required behavior |
|---|---|
| Test flaky | Quarantine/fix owner; do not normalize random reruns |
| Artifact upload fails | Retry idempotently; never deploy partial/unverified artifact |
| Deploy job dies | Reconcile actual environment before resume |
| Metrics unavailable | Pause/fail according to policy, not assume success |
| Migration partially succeeds | Durable progress/idempotency and operator recovery |
| Rollback fails | Stop exposure, incident path, forward repair |
| Runner compromised | Revoke identity, isolate artifacts, audit/rebuild |
| Old pipeline deploys late | Monotonic/concurrency guard prevents regression |

## 23. AWS Example

One possible implementation:

~~~text
GitHub/CodeCommit -> GitHub Actions or CodeBuild
-> ECR/S3/CodeArtifact immutable artifact
-> CodePipeline orchestration
-> CodeDeploy/ECS/EKS/Lambda rollout
-> CloudWatch/application metrics gate
~~~

Use OIDC/IAM roles for short-lived pipeline access, separate build and production deploy roles, and CloudTrail/audit logs. AWS services are examples; pipeline properties matter more than product names.

## 24. Common Mistakes

- Rebuilding per environment
- Deploying a mutable tag
- Production secret available to untrusted PR
- Huge slow pipeline with ignored failures
- Rerunning flaky tests until green
- Only unit tests, no contracts/migration/resilience
- Manual undocumented production step
- Pipeline success treated as user success
- No concurrency control
- Shared template change breaks every service
- Rollback ignores data/events
- Old artifacts deleted too early
- Continuous deployment adopted without reliable gates/operations

## 25. CI/CD Checklist

- CI gives fast deterministic feedback on every integrated change.
- Pipeline definition and shared templates are versioned/reviewed.
- Required test/security/compatibility gates match risk.
- One immutable artifact is built, signed, and promoted by digest.
- Artifact registry retention and DR support rollback/recovery.
- Build and deploy identities are short-lived and least privilege.
- Untrusted code cannot access production secrets/runners.
- Database migration is compatible, single-owner, observable, and recoverable.
- Deployment uses progressive stages and business signals.
- Missing telemetry and partial pipeline failure pause safely.
- Concurrency prevents stale/out-of-order production deploys.
- Rollback and roll-forward include config, data, events, and side effects.

## 26. Popular Interview Questions

1. **What is CI/CD?**  
   Expected answer points: frequent automated integration/build/test; delivery keeps release-ready artifact, deployment automatically releases passing changes.
2. **Continuous delivery versus continuous deployment?**  
   Expected answer points: production-ready with controlled/manual decision versus automatic production promotion.
3. **Why build once and promote?**  
   Expected answer points: production runs tested exact bytes; digest traceability, no environment rebuild drift.
4. **What stages belong in CI?**  
   Expected answer points: lint/type/unit/build, dependency/security/secret, component/integration/contract, artifact scan/SBOM/provenance.
5. **How do you secure CI runners?**  
   Expected answer points: ephemeral isolation, untrusted PR has no prod secrets, short-lived identity, pin actions, separate build/deploy, cache controls.
6. **How should database migrations be deployed?**  
   Expected answer points: dedicated one-owner job, expand-compatible, bounded backfill, observable/idempotent, contract later.
7. **What is progressive delivery?**  
   Expected answer points: staged rolling/blue-green/canary/flags with technical/business analysis and promote/pause/reverse.
8. **When is manual approval useful?**  
   Expected answer points: meaningful high-risk/regulated/irreversible judgment with evidence; not a routine blind wait.
9. **Rollback versus roll forward?**  
   Expected answer points: rollback only if old compatible/reversible; data/effects/security may require stop and forward fix/reconcile.
10. **How do you prevent two deployments racing?**  
    Expected answer points: scoped environment lock/concurrency, monotonic version, cancel/queue, idempotent reconciliation.
11. **What should be measured for CI/CD?**  
    Expected answer points: feedback/queue/flaky/failure, lead/deploy/change failure/recovery plus release business/SLO outcomes.
12. **What does pipeline success prove?**  
    Expected answer points: configured steps passed; production health still needs rollout, telemetry, delayed effects and reconciliation.
