# Backup Storage

## 1. Why Backups Exist

Production storage can be highly durable and replicated, yet data can still be lost logically or operationally through:

- Accidental deletion
- Bad deployment or migration
- Database corruption
- Ransomware/compromised credentials
- Incorrect lifecycle policy
- Region/account failure
- Insider action
- Application bug overwriting correct data

Replication can copy the same bad change quickly. A backup preserves an independently recoverable state from an earlier time.

## 2. What a Backup Is

A backup is a recoverable copy of data and required metadata/configuration, retained according to a policy and validated through restoration.

A complete backup system includes:

- Data capture method
- Schedule/continuous log capture
- Backup storage and catalog
- Retention/lifecycle
- Encryption and access isolation
- Integrity verification
- Restore tooling/runbook
- Periodic restore testing
- RPO/RTO measurement

Bytes that have never been restored are only an assumed backup.

## 3. Backup Versus Replication

| Replication | Backup |
|---|---|
| Maintains current/near-current copy | Preserves historical recovery points |
| Supports availability/failover | Supports recovery from loss/corruption |
| Usually short lag | Scheduled/continuous with retention |
| Deletion/corruption can replicate | Older clean point can remain |
| Fast failover may meet low RTO | Restore may take longer |

High-criticality systems normally use both.

## 4. Backup Versus Failover

- **Failover:** switch service to a healthy replica/standby after infrastructure/service failure.
- **Backup restore:** recreate data/system from a historical recovery point.

Example:

```text
Primary server fails, standby is current -> fail over.
Operator deleted all customers and deletion replicated -> restore/recover from backup.
```

Failover targets availability. Backup targets recoverability.

## 5. Backup Versus Snapshot

A snapshot is a point-in-time representation of storage/database state. It can be a backup mechanism, but only becomes a dependable backup when it has:

- Retention and protection
- Independent failure/security boundary
- Application consistency
- Catalog
- Restore procedure/testing
- RPO/RTO ownership

A snapshot left in the same account with delete permission for production administrators may not survive compromise.

## 6. Full Backup

A full backup copies all selected data at a point in time.

```text
Sunday: Full F1 = all data
```

Advantages:

- Simple restore
- One primary backup set for that point
- Easy independent validation

Disadvantages:

- Long backup window
- High storage/network/I/O
- Frequent full copies are expensive

## 7. Incremental Backup

An incremental backup copies changes since the most recent backup of the relevant chain, whether full or incremental.

```text
Sunday:    Full F1
Monday:    I1 = changes since Sunday
Tuesday:   I2 = changes since Monday
Wednesday: I3 = changes since Tuesday
```

Restore Wednesday state:

```text
restore F1 -> apply I1 -> apply I2 -> apply I3
```

Advantages:

- Small/fast daily backups
- Lower storage/network

Disadvantages:

- Restore chain is longer
- Missing/corrupt link can affect later recovery
- More catalog/dependency complexity

## 8. Differential Backup

A differential backup copies all changes since the last full backup.

```text
Sunday:    Full F1
Monday:    D1 = Monday changes since F1
Tuesday:   D2 = Monday + Tuesday changes since F1
Wednesday: D3 = Monday + Tuesday + Wednesday changes since F1
```

Restore Wednesday state:

```text
restore F1 -> apply D3
```

Advantages:

- Faster/simpler restore than long incremental chain
- Only full + latest differential required

Disadvantages:

- Differential grows each day until next full
- More backup time/storage than incremental later in cycle

## 9. Incremental Versus Differential

| Dimension | Incremental | Differential |
|---|---|---|
| Captures changes since | Last backup in chain | Last full backup |
| Daily backup size | Usually smallest | Grows until next full |
| Restore requires | Full + every incremental | Full + latest differential |
| Backup speed/cost | Better | Moderate |
| Restore complexity/time | Higher | Lower |

This distinction is a frequent interview question.

## 10. How Incremental Backup Works Internally

Systems detect changes using one or more methods:

- Database transaction/WAL/binlog position
- Changed-block tracking bitmap
- File modified metadata/journal
- Snapshot copy-on-write references
- Content chunk hashing/deduplication
- Object version/inventory comparison

The backup catalog records chain/base, time, data ranges, checksums, encryption keys, and recovery metadata.

## 11. Incremental Restore

Traditional chain restore:

1. Select target recovery point.
2. Restore last full backup before target.
3. Apply each incremental in order.
4. Replay transaction logs to exact time if available.
5. Run recovery/integrity checks.
6. Validate application and switch traffic.

Managed snapshot systems can hide the chain and present every incremental recovery point as a full logical restore. Internally changed blocks are reused; the operator restores one selected recovery point.

## 12. Synthetic Full Backup

A backup system can combine a prior full plus incrementals inside backup storage to create a new full recovery point without rereading all source data.

Benefits:

- Reduces production backup load
- Shortens future restore chain

Costs:

- Backup repository processing and complexity
- Must preserve/verifiably merge dependencies

## 13. Reverse Incremental

Some systems keep the newest recovery point as a synthetic full and store reverse deltas to reach older states.

This can make latest restore fast while older restore applies more deltas. It is a product implementation choice, not something every application must implement.

## 14. Database Logical Backup

Logical backup exports database objects/rows/statements.

Examples:

- SQL dump
- Table export
- Schema plus data export

Advantages:

- Portable and inspectable
- Selective table/object restore
- Useful across versions/platforms with caveats

Disadvantages:

- Slow for large databases
- Restore requires rebuilding indexes/constraints
- May not preserve every physical feature
- Consistent export needs transaction/snapshot coordination

## 15. Database Physical Backup

Physical backup copies database data files/pages/blocks plus logs/metadata.

Advantages:

- Faster for large databases
- Preserves physical layout
- Efficient incremental/block backup possible

Disadvantages:

- Engine/version/platform dependent
- Requires correct database recovery procedure
- Harder selective row restore

Use database-native tools because copying live files manually can capture an inconsistent set.

## 16. Transaction-Log Backup and PITR

Point-in-Time Recovery (PITR) combines a base backup/snapshot with continuous or frequent transaction logs.

```mermaid
flowchart LR
    B["Base backup at 00:00"] --> L1["Logs 00:00-01:00"]
    L1 --> L2["Logs 01:00-02:00"]
    L2 --> T["Recover to 01:43:27 before bad DELETE"]
```

Requirements:

- Continuous log archive with no gaps
- Stable log sequence/checkpoints
- Retention covers target
- Time/transaction selection
- Engine recovery process

PITR reduces data loss compared with daily snapshots but restore time still depends on base size and log replay.

## 17. Continuous Data Protection

Continuous Data Protection records changes frequently/continuously to enable fine-grained recovery points.

Trade-offs:

- Low RPO
- More storage/network/catalog load
- Corruption/ransomware can still enter stream
- Retention/isolation and clean-point identification remain necessary

## 18. Application-Consistent Backup

For one database/application:

- Use engine-native backup mode/API.
- Flush/checkpoint transaction logs.
- Quiesce or coordinate writes where required.
- Capture all related volumes/configuration.

For distributed microservices, there may be no global consistent instant. Recovery often uses per-service backups plus event logs/reconciliation/business workflows rather than one cross-service snapshot.

## 19. Crash-Consistent Backup

Represents storage after sudden power loss.

It may be sufficient when:

- File system journals recover.
- Database WAL is intact and supports crash recovery.
- All required volumes are captured coherently.

It is not automatically sufficient for applications with buffered multi-file state or external side effects.

## 20. RPO

Recovery Point Objective is maximum acceptable data loss measured in time.

If backups run every four hours, practical RPO may be up to four hours, plus job failures/replication lag.

Lower RPO requires:

- More frequent snapshots
- Continuous log backup
- Synchronous/asynchronous replicas
- Reliable monitoring and no log gaps

RPO is a business requirement, not just the configured schedule.

## 21. RTO

Recovery Time Objective is maximum acceptable time to restore service.

RTO includes:

- Incident detection and decision
- Provisioning compute/network/identity
- Finding recovery point
- Restoring/copying data
- Decrypting/initializing
- Replaying logs
- Validation
- DNS/traffic switch
- Cache warming/backlog recovery

A backup job completing quickly says nothing about restore RTO.

## 22. Restore-Time Factors

- Backup size and location
- Full/incremental chain length
- Archive retrieval delay
- Network bandwidth
- Parallel restore capacity
- Snapshot lazy initialization
- Transaction-log volume
- Index rebuild
- Encryption/key availability
- Infrastructure recreation
- Application validation

Measure restoration, do not estimate only from storage throughput marketing numbers.

## 23. Retention Policy

Retention balances recovery needs, compliance, and cost.

Common grandfather-father-son style:

- Daily recovery points for 30 days
- Weekly for 12 weeks
- Monthly for 12 months
- Yearly for required years

Also define:

- Transaction-log retention
- Legal holds
- Noncurrent/object versions
- Deletion approval
- Data-subject deletion exceptions/requirements

## 24. 3-2-1-1-0 Rule

A useful principle:

- 3 copies of data
- 2 different storage/media/failure mechanisms
- 1 copy offsite/off-region
- 1 copy offline, air-gapped, or immutable
- 0 unverified errors through restore/integrity testing

In cloud, "different media" can be interpreted as independent services/accounts/failure and control planes, not merely three copies in one bucket.

## 25. Backup Isolation

Protect backups from production compromise:

- Separate backup account/project/subscription
- Dedicated backup roles and MFA/approval
- Cross-account copy
- Immutable vault/Object Lock/WORM
- Network isolation
- Separate KMS keys and recovery administrators
- Deny production roles deletion
- Audit every policy/retention change

If ransomware credentials can delete production and all backups, backup storage failed its threat model.

## 26. Immutability

Immutable backups cannot be modified/deleted before retention ends.

Benefits:

- Ransomware/insider protection
- Compliance

Risks:

- Wrong retention consumes cost.
- Sensitive data cannot be deleted early under compliance mode.
- Key loss still makes data unusable.
- An immutable corrupt backup is still corrupt.

Use multiple recovery points and verification.

## 27. Encryption and Key Recovery

Backups should be encrypted in transit and at rest.

Key design must include:

- Who can encrypt/decrypt?
- Can production admins delete/disable the key?
- Is the key available in DR account/region?
- Is key policy/configuration backed up?
- What happens during rotation?
- Can legal/audit staff access without broad production rights?

Losing the encryption key is equivalent to losing the backup.

## 28. Deduplication and Compression

Backup repositories reduce cost using:

- Block/chunk deduplication
- Incremental changed blocks
- Compression
- Synthetic full references

Trade-offs:

- More CPU/catalog complexity
- Shared chunks increase blast radius of corruption
- Encryption before dedup can reduce dedup effectiveness
- Restore depends on metadata/catalog integrity

Protect and back up the backup catalog itself.

## 29. Backup Catalog

The catalog answers:

- What resource was backed up?
- Which recovery points exist?
- Full/incremental/log dependencies?
- Retention/expiration?
- Region/account/vault/location?
- Encryption key?
- Integrity/restore-test status?
- Application owner/data classification?

Without a catalog, an incident wastes RTO locating usable data.

## 30. Restore Strategy

Safe general workflow:

```mermaid
flowchart LR
    I["Incident + target time"] --> C["Choose clean recovery point"]
    C --> N["Restore into isolated new resource"]
    N --> V["Integrity + security + app validation"]
    V --> R["Reconcile newer valid events"]
    R --> S["Controlled traffic switch"]
```

Prefer non-destructive restore to a new resource. Preserve the failed system for investigation and avoid overwriting the only evidence/copy.

## 31. Restore Validation

Validate more than "job succeeded":

- File/database can open
- Checksums/engine consistency pass
- Required tables/files/counts exist
- Application starts and key workflows work
- Permissions/identity/configuration are correct
- Latest acceptable transaction is present
- Malware/compromise is absent
- Performance meets RTO after initialization

Automate tests but include periodic realistic disaster exercises.

## 32. Clean Recovery Point

During corruption/ransomware, latest backup may already contain damage.

Determine clean point using:

- Audit/application logs
- Database transaction timeline
- Malware indicators
- Backup comparison
- Business reconciliation
- Incident forensics

Retention must extend before the likely compromise-detection window.

## 33. Ransomware Recovery

Plan:

1. Isolate compromised identities/systems.
2. Preserve evidence.
3. Protect remaining backup copies/keys.
4. Select clean recovery point.
5. Restore in isolated environment.
6. Patch/rotate credentials and remove persistence.
7. Validate data/application/security.
8. Reconcile valid post-backup transactions if possible.
9. Return traffic gradually.

Restoring vulnerable infrastructure without removing attacker access repeats the incident.

## 34. Data Deletion and Compliance

Backups may contain personal data after production deletion.

Define:

- Backup retention legal basis
- Whether individual deletion from backup is technically/legal required
- Restore procedure that re-applies deletion/tombstone ledger
- Legal holds
- Expiry enforcement
- Access/audit limitations

A restored old backup must not silently resurrect deleted users into active systems.

## 35. Backup Monitoring

Monitor:

- Coverage: all required resources selected
- Last successful recovery point age
- Backup failures and duration
- Bytes/change rate
- Copy/replication lag
- Retention/expiration and vault policy changes
- Immutable lock status
- Encryption/key health
- Restore-test success/duration
- RPO/RTO compliance
- Orphan/unprotected resources
- Cost and growth

Alert on missed recovery objectives, not only failed jobs.

## 36. AWS Backup

AWS Backup centralizes policies and recovery points for supported AWS resources.

Concepts include:

- Backup plans and schedules
- Resource assignment by tags/identifiers
- Backup vaults
- Lifecycle/retention
- Cross-region and cross-account copies
- Vault Lock/logically air-gapped approaches where supported
- Restore jobs and restore testing
- Audit controls

Service support and feature behavior vary by resource; check current documentation.

## 37. AWS Restore Behavior

AWS Backup generally creates a new resource for restore for many supported types, helping avoid destructive overwrite, with documented exceptions.

Restore time has no universal fixed SLA and varies with resource, size, load, and initialization. Automated restore testing can measure practical completion and run validation workflows.

## 38. S3 as Backup Storage

Backup files can be stored in a dedicated S3 bucket/account using:

- Versioning
- Object Lock
- Lifecycle to archive classes
- Cross-region/account replication/copy
- Checksums/inventory
- Least-privilege roles

Do not let application roles overwrite/delete backup prefixes. A backup program should upload immutable named recovery artifacts/manifests, verify them, and test retrieval from archive tiers.

## 39. EBS Backup Example

- Database-native consistency hook/checkpoint.
- Scheduled EBS snapshots.
- Transaction logs copied continuously to protected storage.
- Cross-account/region snapshot copies.
- Retention/vault protection.
- Quarterly automated and human restore test.
- Restore volume, initialize blocks, recover DB to target time, validate query/application.

## 40. Object Storage Versioning Is Not Enough

S3 versioning helps recover overwritten/deleted objects, but:

- Privileged user can delete versions.
- Lifecycle can expire versions.
- Account/region/key compromise remains.
- Application metadata database may be missing.
- No tested full-system restore exists.

Add independent protected backup/copy and restore runbook according to risk.

## 41. Multi-Region DR Relationship

DR may use:

- Hot/warm standby replicas for low RTO/RPO
- Backups in another region for catastrophic recovery
- Infrastructure as code
- Configuration/secrets/key recovery
- DNS/traffic failover

Replication handles rapid infrastructure failure. Backup handles corruption/history. DR is the complete people/process/technology plan using both.

## 42. Failure Scenarios

### Backup job says success but restore fails

Validation was insufficient or dependencies/config/keys are missing. Automate restore tests and application checks.

### Incremental chain is broken

Restore cannot reach target. Use catalog/integrity monitoring, periodic full/synthetic full, redundant copy.

### Backup account is compromised with production

Isolation was not real. Separate identity/control, immutable retention, and key administration.

### Latest backup contains corruption

Select older clean point and replay/reconcile only valid later transactions. Retain enough history.

### Archive restore misses RTO

Keep a warmer recent recovery tier or pre-provision/parallelize. Storage tier must match recovery objective.

### Data restored but application cannot authenticate

Identity, secrets, DNS, certificates, config, and KMS were not included in DR scope.

## 43. Common Misconceptions

### "Incremental restore is as simple as full restore"

Managed systems may hide the chain, but traditional restore needs full plus ordered incrementals and potentially logs.

### "Replication is a backup"

Replication can copy deletion/corruption and often has little history.

### "Snapshots are always consistent"

Storage consistency is not automatically application/multi-volume consistency.

### "Backup success proves recoverability"

Only restore and application validation provide evidence.

### "Off-region copy is safe from ransomware"

Not if same credentials can delete it or key. Isolation and immutability matter.

## 44. Design Checklist

- Business RPO and RTO per system/data class?
- Failure/threats: hardware, deletion, corruption, account, region, ransomware?
- Full/incremental/differential/snapshot/log/PITR method?
- Application consistency and multi-volume/service boundaries?
- Schedule, chain, retention, and clean-point history?
- 3-2-1-1-0/isolation implementation?
- Separate account/region/control and immutable copy?
- Encryption key availability and independent administration?
- Backup catalog and dependency metadata protected?
- Archive retrieval time/cost compatible with RTO?
- Restore to new isolated resource and validation procedure?
- Reapply deletion/privacy records after old restore?
- Metrics for coverage, age, copies, lock, key, restore test?
- Named owner and regular disaster exercise?

## 45. Official References

- [AWS Backup restore behavior](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-a-backup.html)
- [AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)
- [AWS Backup controls](https://docs.aws.amazon.com/aws-backup/latest/devguide/controls-and-remediation.html)
- [AWS Backup vaults](https://docs.aws.amazon.com/aws-backup/latest/devguide/vaults.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

## 46. Interview Summary

A backup is an independently retained and tested recovery copy, not merely replication or an unprotected snapshot. A full backup copies everything; an incremental copies changes since the previous backup and restores full plus every incremental; a differential copies changes since the last full and restores full plus latest differential. Use transaction logs/PITR for low RPO, immutable isolated copies for ransomware, encryption with recoverable keys, a protected catalog, and retention long enough to find a clean point. RPO is acceptable data loss; RTO includes the entire detection, restore, validation, and traffic-switch process. Restore testing is the proof.

## 47. Popular Interview Questions

### 1. Full versus incremental versus differential backup?

Expected answer points:

- Full copies all; incremental changes since last backup; differential changes since last full.
- Restore chains: full+all incrementals versus full+latest differential.

### 2. Backup versus replication?

Expected answer points:

- Replication supports current availability and copies changes quickly.
- Backup preserves historical isolated points for deletion/corruption recovery.

### 3. Backup versus failover?

Expected answer points:

- Failover switches to healthy standby for availability.
- Backup restore reconstructs historical state after data loss/corruption.

### 4. What are RPO and RTO?

Expected answer points:

- RPO is maximum data loss in time.
- RTO is maximum end-to-end service recovery time; measure via tests.

### 5. How does incremental backup work and restore?

Expected answer points:

- Changed blocks/log/files tracked since prior point; catalog stores chain.
- Restore base full then incrementals in order, unless managed snapshot abstracts chain.

### 6. What is PITR?

Expected answer points:

- Base backup plus continuous transaction-log replay to chosen time/transaction.
- Requires no log gaps, retention, recovery validation.

### 7. What is the 3-2-1-1-0 rule?

Expected answer points:

- 3 copies, 2 mechanisms/media, 1 offsite, 1 offline/immutable, 0 unverified errors.
- Interpret using independent accounts/services/regions and restore tests in cloud.

### 8. How do you protect backups from ransomware?

Expected answer points:

- Separate identity/account/key, immutable WORM/vault lock, least privilege, audit.
- Multiple clean points, isolated restore, security remediation before return.

### 9. Crash-consistent versus application-consistent backup?

Expected answer points:

- Sudden-power-loss storage view versus coordinated app/database flush/checkpoint and volumes.
- Engine-native backup and restore validation.

### 10. Why can backup restore miss RTO?

Expected answer points:

- Archive retrieval, chain/log replay, bandwidth, initialization, provisioning, validation.
- Keep warmer copies/automation and measure full exercises.

### 11. Is S3 versioning a backup?

Expected answer points:

- Useful local version recovery, but privileged delete/lifecycle/account/key risks remain.
- Add protected independent retention and full-system restore process.

### 12. How do you validate a backup?

Expected answer points:

- Restore to isolated resource, run checksums/engine and application/business checks.
- Measure time/RPO, validate identity/config/keys, audit results.

