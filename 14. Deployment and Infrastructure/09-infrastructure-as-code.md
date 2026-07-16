# Infrastructure as Code

## 1. What Infrastructure as Code Is

Infrastructure as Code (IaC) defines infrastructure and policy in machine-readable, version-controlled files and applies changes through repeatable automation.

It can manage:

- Networks and firewalls
- Compute and orchestrators
- Load balancers/DNS
- Databases, queues, storage
- IAM and observability resources
- Kubernetes/cloud resources
- SaaS configuration

## 2. The Problem Before IaC

Manual console or ticket-driven infrastructure creates:

- Undocumented changes
- Environment drift
- Slow repeated provisioning
- Inconsistent security and naming
- Difficult review and audit
- Weak disaster recovery
- "Only one operator knows how"

IaC makes desired infrastructure reviewable, repeatable, testable, and reconstructable.

## 3. Declarative vs Imperative

### Declarative

Describe desired end state:

~~~text
three private subnets
one encrypted database
minimum two application instances
~~~

Tool computes actions to converge.

### Imperative

Describe ordered steps:

~~~text
create subnet
create database
attach policy
~~~

Declarative IaC improves convergence and planning, but scripts remain useful for bounded bootstrapping/migrations. A declarative file can still trigger destructive changes.

## 4. Core Workflow

~~~mermaid
flowchart LR
    W["Write/change code"] --> V["Validate/test/policy"]
    V --> P["Plan / change preview"]
    P --> R["Review/approve"]
    R --> A["Apply"]
    A --> O["Observe actual state"]
    O -->|"drift/new need"| W
~~~

For Terraform-like tools:

~~~text
write -> plan -> apply
~~~

The reviewed plan should match the applied plan; re-plan if environment/state changed before apply.

## 5. Benefits

- Repeatable provisioning
- Version history and peer review
- Consistent environments
- Automated policy/security checks
- Faster recovery and new-region setup
- Reusable standards/modules
- Change preview and dependency graph
- Reduced manual drift
- Auditable ownership

IaC improves infrastructure reproducibility, not application data backup by itself.

## 6. Limitations and New Problems

- Tool state and credentials become critical
- Wrong code can destroy many resources quickly
- Provider/API version changes
- Abstraction/module complexity
- Drift from manual/emergency changes
- Slow plans/applies at large scope
- Secret leakage in source/plan/state/log
- Stateful resource replacement risk
- Bootstrap problem for state store/identity
- Teams may centralize every change into one bottleneck

Automation increases both repeatability and the speed of mistakes. Blast-radius control is essential.

## 7. Desired State and Tool State

Some tools query resources directly; others maintain a state file mapping configuration addresses to real resource IDs and attributes.

State may contain:

- Resource identifiers
- Dependency metadata
- Current known attributes
- Sensitive values returned by providers

Protect state with:

- Remote durable storage
- Encryption
- Least-privilege access
- Versioning/backup
- Locking/concurrency control
- Audit
- Recovery testing

Do not hand-edit state casually. Use supported import/move/state operations with review and backup.

## 8. State Locking

Concurrent applies against the same state can overwrite or conflict.

~~~text
pipeline A reads state
pipeline B reads same state
A applies network change
B applies stale plan -> conflict or unintended result
~~~

Use one writer/lock per state scope, short lock duration, stale-lock recovery procedure, and serial apply where resources overlap.

Independent state scopes can apply concurrently.

## 9. State and Blast Radius

One state containing an entire company creates:

- Slow plans
- Broad credentials
- Large lock contention
- One mistake with huge blast radius
- Coupled release schedules

Too many tiny states create:

- Complex dependencies
- Repeated boilerplate
- Difficult discovery

Split by stable ownership and lifecycle, for example:

~~~text
organization security foundations
regional network/platform
service-owned data/infrastructure
environment
~~~

Avoid splitting resources that must change atomically or have tight lifecycle coupling.

## 10. Modules

A module packages a reusable infrastructure pattern:

~~~text
service module:
  load balancer target
  compute workload
  IAM identity
  logs/alarms
  standard tags
~~~

Good module:

- Encodes safe defaults
- Has small meaningful inputs/outputs
- Is versioned
- Has examples/tests/migration guide
- Allows necessary escape hatches without exposing every raw field

Bad module:

- Hides all provider behavior
- Has hundreds of switches
- Forces unrelated services to upgrade together
- Changes resources destructively in a minor release

## 11. Example Terraform-Like Configuration

~~~hcl
terraform {
  required_version = ">= 1.8"
}

module "orders_service" {
  source  = "./modules/container-service"

  name             = "orders"
  image_digest     = "sha256:abc123"
  desired_count    = 3
  cpu              = 512
  memory           = 1024
  private_subnets  = var.private_subnet_ids
  allowed_callers  = ["api-gateway"]
  log_retention_days = 30
}
~~~

This shows intent. Real provider/module syntax, versions, and required fields depend on the chosen implementation.

## 12. Resource Lifecycle

An infrastructure change may be:

- In-place update
- Replacement (create new/destroy old)
- Additive
- Destructive
- Data migration

The plan must highlight replacement of:

- Database
- Persistent disk
- Static IP
- Queue/topic
- DNS name/certificate
- Encryption key

Use lifecycle safeguards such as deletion protection, prevent-destroy policy, retention, snapshots, and explicit approvals. Safeguards must have a controlled emergency/change process, not be bypassed routinely.

## 13. Dependencies

IaC tools build dependency graphs from references and explicit relationships.

Example:

~~~text
VPC -> subnet -> load balancer -> service
IAM role -> service
database -> service configuration
~~~

Avoid unnecessary explicit dependencies because they reduce parallelism and create coupling. Cycles indicate boundaries or ownership need redesign.

Cross-state outputs create contracts. Publish stable minimal values rather than exposing another team's entire state.

## 14. Drift

Drift occurs when actual infrastructure differs from declared/known state:

- Manual console change
- Incident hotfix
- External controller
- Provider default change
- Resource deleted outside IaC

Handle:

1. Detect through scheduled plan/config inventory.
2. Determine whether code or actual state is correct.
3. Import/update code or reconcile resource.
4. Review security/customer impact.
5. Prevent recurrence with access/policy.

Do not automatically overwrite every drift without understanding an active incident or external controller.

## 15. Importing Existing Infrastructure

Migration from manual resources:

1. Inventory ownership and dependencies.
2. Write matching configuration.
3. Import/map existing resource.
4. Run plan until no unintended change appears.
5. Add tests/policy/lifecycle protection.
6. Move changes to pipeline.
7. Restrict manual mutation.

Importing state does not generate perfect maintainable code automatically and does not prove every undocumented dependency is captured.

## 16. Testing and Validation

### Static

- Format and syntax
- Type/reference validation
- Lint
- Security/compliance policy
- Secret scanning
- Cost estimate

### Plan-level

- Unexpected destroy/replacement
- IAM/network widening
- Resource count/region
- Module/provider version changes

### Runtime

- Deploy into ephemeral/test account
- Connectivity/security checks
- Resilience and failover
- Backup/restore
- Policy verification

IaC unit tests cannot prove a cloud service behaves correctly under production load.

## 17. Policy as Code

Automated policy can require:

- Encryption and logging
- Approved regions/instance types
- Required tags/owners
- No public database
- Restricted security-group ranges
- Backup/deletion protection
- Trusted modules/images

Policy needs:

- Versioning/tests
- Clear error explanation
- Exception workflow with owner/expiry
- Staged rollout
- Metrics on violations

A broken global policy can block every deployment. Canary and rollback policy changes.

## 18. IaC in CI/CD

Pull request:

~~~text
format/validate -> security/policy -> speculative plan
-> reviewer sees exact add/change/destroy
~~~

Merge/apply:

~~~text
re-plan with protected identity -> approval if required
-> lock -> apply -> verify -> release state
~~~

Do not apply an old reviewed plan after unrelated changes. Separate plan and apply identities; production apply uses short-lived least-privilege credentials.

## 19. Secrets in IaC

Marking an input "sensitive" often hides UI output; it may still exist in state.

Avoid:

- Secret plaintext in source
- Secret on command line/log
- Generating value and exposing it in plan/state without protection
- Broad state read access

Prefer:

- Create secret container/metadata with IaC.
- Put value through dedicated secret lifecycle.
- Reference secret identifier from workload.
- Use workload identity to retrieve at runtime.

Understand exactly what provider stores in state.

## 20. Environment Strategy

Options:

### Separate directories/configuration

Explicit differences, some duplication.

### Modules with environment variables

Reusable, but too many conditionals can hide behavior.

### Separate accounts/projects/subscriptions

Stronger security/quota/blast-radius boundary.

Production should not be one boolean inside a shared mutable workspace with broad credentials.

Promote module/artifact versions while keeping environment-specific capacity, domains, and policies explicit.

## 21. IaC and Configuration Management

- **IaC:** provisions infrastructure resources and desired topology.
- **Configuration management:** configures operating systems/app runtime on existing resources.
- **Image baking:** builds immutable machine/container image.
- **Application deployment:** selects artifact and rollout.
- **GitOps:** continuously reconciles declared state from Git through an operator.

Boundaries overlap. Prefer immutable replacement for application/runtime when practical; use configuration management for host settings, legacy/stateful systems, and controlled runtime configuration.

## 22. GitOps

GitOps pattern:

~~~text
approved Git desired state -> in-environment reconciler
-> applies and reports drift/status
~~~

Benefits:

- Pull-based credentials
- Continuous reconciliation
- Git audit/history

Risks:

- Bad merge automatically propagates.
- Emergency manual change is reverted unless recorded.
- Secret handling and multi-repo ordering.
- Reconciler compromise has broad power.

Git is desired-state history, not a secret store or database backup.

## 23. Rollback

Reverting IaC code creates a new plan; it does not guarantee reversal.

Examples:

- Reverting database engine version may be unsupported.
- Reverting subnet change may require replacement.
- Restoring deleted database needs backup, not code revert.
- DNS/identity effects persist.

Before apply:

- Classify reversible/destructive changes.
- Back up state/data.
- Define traffic migration and roll-forward.
- Use create-before-destroy/blue-green where appropriate.

Infrastructure recovery often favors forward repair or replacement plus data restore.

## 24. Disaster Recovery

IaC helps recreate:

- Network
- Compute/platform
- IAM/policies
- Databases/storage resources
- Monitoring

It does not recreate:

- Database contents
- Object data
- Secrets/keys unless separately recovered
- Container artifacts if registry unavailable
- DNS delegation/cert dependencies automatically

DR combines IaC, data backup/replication, artifact availability, secrets/keys, dependencies, and tested runbooks.

## 25. Bootstrap Problem

IaC may need:

- State bucket/database
- Lock service
- CI identity
- KMS key
- Organization/account structure

These foundations cannot always be created using the same already-dependent pipeline.

Use a small separately controlled bootstrap stack with:

- Minimal manual steps
- Strong audit and recovery
- Infrequent change
- Clear ownership
- Backup/replication

Document how to recover the tool that recovers everything else.

## 26. AWS Example

Options:

- AWS CloudFormation: declarative AWS resource stacks
- AWS CDK: synthesize CloudFormation from programming languages
- Terraform/OpenTofu: provider-based IaC across AWS and other APIs
- AWS Config/CloudTrail: inventory, compliance, and audit support

Example workflow:

~~~text
pull request -> validate/security -> plan/change set
-> review replacement/IAM/network effects
-> protected role apply
-> health/policy/backup verification
~~~

Use separate AWS accounts and narrowly scoped roles for stronger environment boundaries.

## 27. Common Mistakes

- One state for everything
- State stored locally/unencrypted/unlocked
- Secrets assumed safe because output is masked
- Blind apply without reviewed current plan
- Mutable floating module/provider versions
- Huge module with every possible option
- Manual changes never returned to code
- Auto-reconciling unknown incident drift
- Destructive replacement not highlighted/protected
- Production and test share identity/state
- `terraform destroy` treated as normal cleanup for stateful production
- IaC assumed to replace data backup/DR

## 28. IaC Checklist

- Desired resources and ownership are represented in version control.
- State is remote, encrypted, versioned, locked, audited, and recoverable.
- State scopes match team/lifecycle/blast radius.
- Modules are small, versioned, tested, and have safe defaults.
- Provider/module versions are controlled.
- Plan is current, reviewed, and highlights destroy/replacement/security change.
- Stateful resources have deletion protection, backup, and migration plan.
- CI identity is short-lived and least privilege.
- Secrets are not in source/logs and state sensitivity is understood.
- Drift detection and emergency-change reconciliation exist.
- Apply has verification and rollback/roll-forward strategy.
- DR includes data, secrets/keys, artifacts, DNS, and bootstrap.

## 29. Popular Interview Questions

1. **What is Infrastructure as Code?**  
   Expected answer points: machine-readable versioned desired infrastructure applied repeatably through automation and review.
2. **What problem does IaC solve?**  
   Expected answer points: manual drift, inconsistency, slow provisioning, weak audit/recovery; adds state/tool/blast-radius risks.
3. **Declarative versus imperative?**  
   Expected answer points: specify desired end state and reconcile versus ordered steps; both can be useful.
4. **Why does Terraform-like IaC need state?**  
   Expected answer points: map code addresses to real resources/known attributes and calculate changes; sensitive critical data.
5. **How should IaC state be protected?**  
   Expected answer points: remote durable encrypted versioned storage, lock, least privilege/audit, backup/restore.
6. **What is infrastructure drift?**  
   Expected answer points: actual differs from declaration/state due manual/external change; detect, decide source of truth, reconcile.
7. **How do you organize state files?**  
   Expected answer points: stable ownership/lifecycle/blast radius; avoid one global lock and too many tight cross-state dependencies.
8. **How do you handle secrets in IaC?**  
   Expected answer points: avoid plaintext/source/log, sensitive may remain in state, manage value in secret system and reference identifier.
9. **What is policy as code?**  
   Expected answer points: automated versioned infrastructure/security rules with tests, clear failures, exceptions and safe rollout.
10. **Can you rollback IaC by reverting Git?**  
    Expected answer points: creates reverse plan but resource/API/data changes may be irreversible; inspect and use backup/forward/replace.
11. **IaC versus configuration management?**  
    Expected answer points: provision topology/resources versus configure existing systems; overlap, immutable images and deployment/GitOps distinctions.
12. **Does IaC solve disaster recovery?**  
    Expected answer points: recreates topology only; data, keys/secrets, artifacts, DNS/dependencies and tested RTO/RPO remain.
