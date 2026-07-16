# Backup and Restore

## 1. Why Backups Are a Reliability Topic

Replication and high availability keep current service running, but they can copy bad state:

```text
operator deletes table -> deletion reaches replicas
application corrupts records -> replicas contain corruption
ransomware encrypts files -> synchronized copies are encrypted
```

Backup and restore preserve historical recovery points so the system can return to a known-good state.

## 2. What a Backup Is

A backup is a protected, cataloged, recoverable copy of data and required configuration retained by policy.

A reliable backup system includes:

- Scope and ownership
- Capture method/schedule
- Application consistency
- Retention and immutability
- Independent failure/security boundary
- Encryption and key recovery
- Integrity checks
- Restore automation/runbook
- Periodic restoration and business validation

Backup success without restore evidence is incomplete.

## 3. What Restore Is

Restore is the process of reconstructing usable system state from a recovery point.

It includes more than copying bytes:

```mermaid
flowchart LR
    D["Declare incident + target time"] --> P["Select clean recovery point"]
    P --> I["Restore into isolated environment"]
    I --> V["Validate data, security, application"]
    V --> R["Replay/reconcile valid later work"]
    R --> T["Controlled traffic switch"]
```

## 4. Backup Versus Replication

- Replication maintains current/near-current copies for availability.
- Backup retains historical points for recoverability.

Replication may provide seconds-level failover but cannot recover an old clean state unless it also retains history. Backups may preserve history but require a longer restore.

Use both for critical data.

## 5. Backup Versus Snapshot

A snapshot is a point-in-time storage/database representation. It becomes a dependable backup only when it is:

- Scheduled and retained
- Protected from production credentials
- Application-consistent enough
- Copied across failure/security domains as required
- Cataloged and monitored
- Restored and validated regularly

An ad hoc snapshot in the production account is not a complete strategy.

## 6. Full Backup

Copies all selected data.

```text
Sunday: Full F1
```

Pros:

- Simple restore point
- Fewer chain dependencies
- Easy independent verification

Cons:

- Long source scan/window
- High I/O, network, and storage
- Expensive at high frequency

## 7. Incremental Backup

Copies changes since the previous backup in the chain.

```text
Sunday: Full F1
Monday: I1 since F1
Tuesday: I2 since I1
Wednesday: I3 since I2
```

Traditional restore:

```text
F1 -> I1 -> I2 -> I3
```

Pros: smaller/faster backup jobs.
Cons: longer/dependent restore chain.

Managed block snapshots can store incrementally while exposing each point as a complete logical restore.

## 8. Differential Backup

Copies all changes since the last full backup.

```text
Sunday: Full F1
Monday: D1 = Monday changes
Tuesday: D2 = Monday + Tuesday changes
Wednesday: D3 = Monday + Tuesday + Wednesday changes
```

Restore:

```text
F1 -> latest differential D3
```

It trades larger later backup jobs for a shorter restore chain than traditional incrementals.

## 9. Point-in-Time Recovery

PITR combines a base backup/snapshot with continuous/frequent transaction logs.

```mermaid
flowchart LR
    B["Base at 00:00"] --> L1["Transaction logs"]
    L1 --> L2["More logs"]
    L2 --> T["Recover to 10:14:59 before bad change"]
```

Requirements:

- No gaps in log archive
- Retention covers target
- Correct base/log sequence
- Engine-supported recovery
- Tested log replay performance

## 10. Logical Versus Physical Database Backup

### Logical

Exports schemas/rows/statements.

- Portable/selective
- Slower at large scale
- Rebuilds indexes and may omit physical details

### Physical

Copies pages/files/blocks plus recovery logs.

- Fast/efficient for large databases
- Engine/version/platform-specific
- Requires correct recovery procedure

Use database-native methods rather than copying arbitrary open files.

## 11. Crash-Consistent Versus Application-Consistent

### Crash-consistent

Looks like sudden power loss. File system/database recovery logs may make it usable.

### Application-consistent

Application/database coordinates flush, checkpoint, quiesce, and related volumes before capture.

For multiple volumes/services, independent snapshots can represent different moments. Define whether replay/reconciliation can recover consistency.

## 12. Backup Scope

Inventory all state required for service:

- Databases and object/file/block data
- Transaction/event logs
- Search indexes if not reproducible quickly
- Configuration and feature flags
- Infrastructure as code
- Secrets/certificates recovery process
- IAM/identity dependencies
- KMS key policies/keys
- DNS/network configuration
- Application artifacts/schema migrations
- External integration state

Restoring the database without keys, configuration, and application version can still miss RTO.

## 13. Reproducible Versus Backed-Up Data

Not all data needs a backup if it can be recreated within RTO from protected sources.

Examples:

- Search index rebuilds from database/events.
- Cache is discarded.
- Thumbnail regenerates from source image.

Document rebuild dependency, duration, capacity, and code/schema compatibility. "Reproducible" is false if rebuild takes three days but RTO is two hours.

## 14. Recovery Point Objective

RPO is maximum acceptable data loss measured in time.

Configured schedule is not necessarily actual RPO:

```text
hourly backup + last two jobs failed = actual recovery gap > 2 hours
```

Monitor age of the latest usable protected recovery point, log gaps, and copy lag.

## 15. Recovery Time Objective

RTO covers:

- Detection/decision
- Access approval
- Recovery-point selection
- Infrastructure provisioning
- Archive retrieval/data copy
- Decryption and initialization
- Log replay/index rebuild
- Application validation
- Traffic switch and cache/backlog recovery

Measure the whole process.

## 16. Retention

Example tiered policy:

- Hourly for 48 hours
- Daily for 30 days
- Weekly for 12 weeks
- Monthly for 12 months
- Yearly according to legal policy

Retention must cover:

- Business rollback window
- Corruption/ransomware detection delay
- Audit/legal requirements
- Data deletion/privacy obligations
- Cost

## 17. 3-2-1-1-0 Principle

- 3 copies
- 2 independent storage/media/mechanisms
- 1 offsite/off-region
- 1 offline/air-gapped/immutable
- 0 unverified errors after recovery testing

In cloud, independence means separate failure and control boundaries, not merely three objects in one account/bucket.

## 18. Backup Isolation

Use:

- Dedicated backup account/project
- Cross-account copies
- Separate backup administration roles
- Immutable vault/WORM retention
- MFA/approval for policy changes
- Dedicated KMS keys/key admins
- Network isolation where useful
- Audit of every delete/retention/key change

Production application roles should not delete backups.

## 19. Immutability and Air Gap

- **Immutable:** cannot change/delete before retention expires.
- **Offline/physical air gap:** disconnected medium.
- **Logical air gap:** isolated account/vault with controlled access and immutability.

Cloud designs commonly use logical isolation and WORM controls. Ensure the same compromised identity cannot remove retention or destroy encryption keys.

## 20. Encryption and Keys

Backups need encryption in transit/at rest, but recoverability needs keys.

Ask:

- Is destination key available after source-account/Region failure?
- Can production admins disable/delete it?
- Is key policy/configuration recoverable?
- Can restore role decrypt and create resources?
- How is rotation handled?

Losing a key is permanent data loss even when backup bytes remain.

## 21. Backup Catalog

Catalog records:

- Protected resource and owner
- Recovery point time/type
- Full/incremental/log dependencies
- Region/account/vault
- Encryption key
- Retention/lock
- Integrity check
- Restore-test result/duration
- Data classification

Protect the catalog; an incident cannot spend hours guessing which files form a chain.

## 22. Integrity Verification

At backup time:

- Validate job completion and expected bytes/records.
- Store/check checksums/manifests.
- Detect transaction-log gaps.
- Compare resource inventory to coverage.

At restore time:

- Engine/file-system consistency checks
- Row/table/object count and business invariants
- Malware/security scan
- Application smoke/workflow test
- Performance/RTO validation

## 23. Selecting a Clean Recovery Point

Latest recovery point can contain the same corruption.

Use:

- Incident/audit timeline
- Database/log sequence
- Malware indicators
- Data-quality/business invariants
- Comparison across recovery points
- Known deployment/config change

Retain enough history to go before the compromise/corruption began.

## 24. Non-Destructive Restore

Prefer restoring into a new isolated resource/environment:

- Preserves failed system for forensics.
- Avoids overwriting only current copy.
- Allows validation before traffic.
- Enables comparison/reconciliation.

After validation, switch endpoint/traffic or migrate repaired data deliberately.

## 25. Restore Order

A distributed application may require ordered recovery:

1. Identity/KMS/network/configuration
2. Authoritative databases
3. Messaging/event infrastructure and checkpoints
4. Application services
5. Derived indexes/caches/read models
6. External integrations
7. Traffic

Dependency graph and data cut must be compatible.

## 26. Restoring Distributed Services

Independent microservice backups rarely form one global transaction.

Recovery methods:

- Restore each source-of-truth service to compatible target times.
- Replay durable domain events/outbox logs.
- Rebuild projections.
- Reconcile cross-service business states.
- Compensate or manually review ambiguous workflows.

Define business invariants such as paid orders without inventory and automate reconciliation reports.

## 27. Replaying Newer Valid Work

Restoring to T1 can discard valid work between T1 and incident time.

Possible recovery:

- Transaction-log PITR to just before corruption
- Replay immutable events after clean point
- Re-import external provider records
- Re-enter approved transactions
- Reconcile with audit/payment systems

Replay must be idempotent and exclude corrupt/malicious operations.

## 28. Data Privacy After Restore

An old backup can resurrect data deleted for privacy/legal reasons.

Maintain a protected deletion/tombstone ledger or post-restore process that reapplies required deletions before reopening service.

Access to backups should be narrower than production because they contain historical sensitive data.

## 29. Ransomware Recovery

1. Isolate compromised identities/systems.
2. Freeze backup policy/key changes.
3. Preserve evidence.
4. Identify clean point.
5. Restore to isolated patched environment.
6. Rotate credentials/keys as required.
7. Validate security and business data.
8. Reconcile valid later transactions.
9. Switch traffic gradually.

Restoring without removing attacker access repeats the incident.

## 30. Restore Testing

Test on schedule based on criticality:

- Automated sample recovery points
- Full service game day
- Cross-account/Region restore
- Archive-tier retrieval
- Lost-key/permission scenario
- Point-in-time database recovery
- Individual item and whole-system recovery

Record actual RPO, RTO, manual steps, errors, and remediation.

## 31. Monitoring

Track:

- Backup coverage by resource/tag/account
- Latest successful usable point age
- Transaction-log continuity
- Job/copy failures and duration
- Cross-region/account copy lag
- Retention/vault-lock policy drift
- Key health/access
- Restore-test pass rate and time
- Unprotected new resources
- Backup growth/cost
- RPO/RTO compliance

## 32. AWS Example

AWS Backup can centrally schedule and monitor supported resources, use backup vaults, copy recovery points across accounts/Regions, and automate restore testing for supported resource types.

Other examples:

- EBS/RDS snapshots and database PITR
- S3 Versioning/Object Lock/lifecycle
- DynamoDB PITR/backups
- Cross-region/cross-account copies

Support and semantics vary by resource; use current service documentation and application-native consistency guidance.

## 33. Failure Scenarios

### Backup job succeeds but application restore fails

Only bytes were checked. Add engine and business workflow validation.

### Incremental chain has a missing part

Target point cannot restore. Monitor chain/catalog, periodically create full/synthetic full, retain independent copy.

### All backups deleted with production

Same credentials/control boundary. Use separate account/admin/key and immutable retention.

### Restore takes longer than RTO

Archive retrieval, bandwidth, initialization, log replay, or provisioning was untested. Keep warmer recent copy or improve automation/capacity.

### Backup is clean but code cannot read it

Schema/application version drift. Retain recovery artifacts/migrations and test old recovery points with current process.

### Restore reintroduces deleted personal data

Reapply protected deletion ledger before service and fix backup privacy process.

## 34. Advantages

- Recovers from deletion/corruption/ransomware
- Preserves historical points
- Supports audit/compliance
- Enables isolated investigation and rollback
- Complements replicas/failover

## 35. Limitations and New Problems

- Storage, transfer, and operations cost
- Backup consistency and chain complexity
- Restore can be slow
- Keys/catalog/configuration must survive
- Historical sensitive data increases risk
- Clean-point selection and reconciliation are difficult
- Untested backups provide false confidence

## 36. Common Misconceptions

### "Replication is enough"

It copies destructive/logical changes and usually has little historical isolation.

### "Incremental backup is hard to restore in every managed service"

Traditional chains require ordered parts; managed snapshot services can expose each incremental point as a complete logical restore.

### "Versioning means no independent backup"

Version deletion, lifecycle, account/Region/key compromise, and application metadata remain risks.

### "Restore time equals data-copy time"

It also includes detection, provisioning, replay, validation, and traffic recovery.

### "Backups must include every cache/index"

Rebuildable state can be excluded only when source and rebuild fit RTO.

## 37. Design Checklist

- Which data/configuration is authoritative or reproducible?
- Failure threats and business RPO/RTO?
- Full/incremental/differential/snapshot/log/PITR method?
- Application/multi-volume consistency?
- Schedule and actual usable-point age monitoring?
- Retention long enough for detection/legal needs?
- Separate account/Region/admin/key and immutable copy?
- Backup catalog and chain integrity protected?
- Archive tier compatible with RTO?
- Non-destructive restore and dependency order?
- Distributed-service reconciliation/event replay?
- Privacy deletion/tombstones after restore?
- Automated application-level restore validation?
- Named owner and regular full game day?

## 38. Official References

- [AWS Well-Architected backup practices](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS Backup and recovery guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/backup-recovery/aws-backup.html)
- [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)

## 39. Interview Summary

Backup and restore recover historical correct state after deletion, corruption, or compromise; replication/failover keep a current service available. Full backup copies all data, incremental copies changes since the previous backup, differential copies changes since the last full, and PITR replays logs from a base to a chosen time. Reliability requires application consistency, isolated immutable copies, recoverable encryption keys, a protected catalog, retention long enough to find a clean point, non-destructive restore, distributed-state reconciliation, and measured application-level restore tests against RPO/RTO.

## 40. Popular Interview Questions

### 1. Backup versus replication?

Expected answer points:

- Backup preserves historical isolated points for corruption/deletion.
- Replication maintains current copies for availability and can copy bad state.

### 2. Full, incremental, and differential backup?

Expected answer points:

- Full all data; incremental since previous backup; differential since last full.
- Restore full+all incrementals versus full+latest differential.

### 3. What is PITR?

Expected answer points:

- Restore base then replay continuous transaction logs to selected moment.
- Requires complete log chain, retention, and tested engine recovery.

### 4. Snapshot versus backup?

Expected answer points:

- Snapshot is capture mechanism/recovery point.
- Backup strategy adds consistency, retention, isolation, catalog, security, testing.

### 5. Crash-consistent versus application-consistent?

Expected answer points:

- Sudden-power-loss state versus coordinated flush/checkpoint/quiesce and related volumes.
- Use database/application-native backup guidance.

### 6. How do you protect backups from ransomware?

Expected answer points:

- Separate account/admin/key, immutable WORM/vault, least privilege and audit.
- Multiple points, isolated restore, remediate compromise first.

### 7. How do backups meet RPO and RTO?

Expected answer points:

- Frequency/log capture determines potential loss; restore architecture/process determines time.
- Monitor actual usable age and test end to end.

### 8. What should a restore test validate?

Expected answer points:

- Data/engine integrity, keys/permissions/config, application/business workflows.
- Duration, point achieved, security, traffic readiness.

### 9. How do you restore microservices consistently?

Expected answer points:

- Restore service-owned authorities, replay events/rebuild projections.
- Reconcile cross-service invariants and ambiguous workflows.

### 10. Can derived data be excluded from backup?

Expected answer points:

- Yes if source is protected and rebuild is deterministic within RTO.
- Protect code/schema/checkpoints and test rebuild capacity/time.
