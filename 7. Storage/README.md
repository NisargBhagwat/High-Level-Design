# Storage for High-Level System Design

Storage design begins with access semantics, not a product name.

Ask:

> Does the application need a raw disk, a shared file system, or an API-addressed object?

Then evaluate performance, scale, consistency, availability, durability, security, lifecycle, backup, restore, and cost.

This module uses AWS services as examples while keeping the architecture concepts cloud-neutral.

## Learning Path

### Stage 1: Storage Abstractions

1. [Block Storage](./01-block-storage.md)

   Learn blocks, file systems above volumes, IOPS/throughput/latency, database disks, snapshots, replication, and multi-writer risks.

2. [File Storage](./02-file-storage.md)

   Learn paths, metadata, NFS/SMB, shared clients, caching, locking, small-file problems, and distributed file systems.

3. [Object Storage](./03-object-storage.md)

   Learn buckets, keys, whole-object operations, metadata, immutability, direct uploads, versioning, lifecycle, and object-store consistency.

### Stage 2: AWS Storage Services

4. [Amazon S3](./04-amazon-s3.md)

   Learn consistency, classes, lifecycle, versioning, Object Lock, encryption, presigned access, replication, events, cost, and failure behavior.

5. [Amazon EBS](./05-amazon-ebs.md)

   Learn zonal block volumes, volume families, performance limits, snapshots, restoration, Multi-Attach, and database availability.

6. [Amazon EFS and FSx](./06-amazon-efs-and-fsx.md)

   Learn EFS NFS modes and how to choose among FSx for Windows, Lustre, NetApp ONTAP, and OpenZFS.

### Stage 3: Delivery, Recovery, and Analytics

7. [CDN With Object Storage](./07-cdn-with-object-storage.md)

   Learn edge caching, immutable keys, TTL, invalidation, cache keys, private origins, signed URLs/cookies, and multi-region failover.

8. [Multipart Upload](./08-multipart-upload.md)

   Learn large-file chunking, direct presigned parts, resume, checksums, idempotent completion, cleanup, and upload security.

9. [Backup Storage](./09-backup-storage.md)

   Learn full/incremental/differential backups, PITR, RPO/RTO, isolation, immutability, ransomware recovery, and restore testing.

10. [Logs Storage](./10-logs-storage.md)

    Learn centralized collection, hot search, S3 archive, structured logs, backpressure, partitioning, retention, and audit integrity.

11. [Data Lake Basics](./11-data-lake-basics.md)

    Learn lake zones, batch/stream/CDC ingestion, columnar formats, partitioning, compaction, catalog, table formats, quality, and governance.

## The Three Storage Models

```mermaid
flowchart TB
    Q{"What interface does the application need?"}
    Q -->|"Raw disk blocks / in-place low-latency I/O"| B["Block storage"]
    Q -->|"Mounted files, paths, partial writes, locks"| F["File storage"]
    Q -->|"Whole blobs by key through API"| O["Object storage"]
    B --> EBS["AWS: EBS"]
    F --> EFS["AWS: EFS / FSx"]
    O --> S3["AWS: S3"]
```

## Comparison Table

| Dimension | Block | File | Object |
|---|---|---|---|
| Interface | Addressable blocks/device | Files/directories over mount/protocol | PUT/GET/DELETE object by key |
| Partial update | Yes | Yes | Usually rewrite object |
| File hierarchy | Host file system adds it | Native | Prefix convention, not normal directories |
| Locks/rename | Host file system | Protocol/file-system semantics | Different/usually absent |
| Sharing | Normally one host/writer | Many clients | Many API clients |
| Latency | Lowest common cloud option | Network-file latency | API/network latency |
| Capacity model | Provisioned volume common | File-system capacity/mode | Massive elastic namespace |
| Best fit | DB/boot/random I/O | Shared app files, SMB/NFS, HPC | Media, logs, backups, static assets, lake |
| AWS example | EBS | EFS/FSx | S3 |

## Fast Selection Rules

### Choose block storage when

- A database/OS needs a disk device.
- Workload performs low-latency random in-place reads/writes.
- One host or a supported cluster-aware application owns the volume.
- You will manage the file system and snapshots.

### Choose file storage when

- Existing application requires mounted paths.
- Several servers need the same files.
- Partial writes, rename, directory listing, and file locks matter.
- NFS, SMB, Lustre, ONTAP, or OpenZFS compatibility is required.

### Choose object storage when

- Data is an immutable/replaceable blob.
- Access through API is acceptable.
- Capacity/namespace must scale massively.
- Lifecycle, archive, CDN, analytics, or events are valuable.

## Storage Evolution

### Level 0: Local server disk

```mermaid
flowchart LR
    U["User"] --> A["Single server"]
    A --> D["Local disk"]
```

Benefits:

- Simple
- Low latency
- No network storage dependency

Problems:

- Server is a single failure/capacity point.
- Data is tied to one machine.
- Scaling/load balancing creates inconsistent local files.

### Level 1: Persistent network block volume

```mermaid
flowchart LR
    A["Compute"] --> V["Persistent block volume"]
    B["Replacement compute"] -. "reattach after failure" .-> V
```

Solved:

- Compute replacement no longer necessarily loses disk.
- Snapshots and independent volume lifecycle become possible.

New problems:

- Volume is commonly zonal and attached to one host.
- Shared-file access is unsafe without coordination.
- One volume has IOPS/throughput/capacity limits.

### Level 2: Shared network file system

```mermaid
flowchart LR
    A1["App 1"] --> F["Shared file system"]
    A2["App 2"] --> F
    A3["Worker"] --> F
```

Solved:

- All servers see one path namespace.
- File service coordinates metadata and supported lock/cache behavior.

New problems:

- Network and metadata latency
- Shared contention/blast radius
- Small-file/hot-directory limits
- Backup and permissions complexity

### Level 3: Object storage

```mermaid
flowchart LR
    A["Stateless services"] --> O["Object storage"]
    M["Metadata database"] --> A
```

Solved:

- Massive blob capacity/namespace
- Compute-independent API access
- Durability, lifecycle, versioning, replication integrations

New problems:

- No normal partial write/lock/rename
- Database-object dual-write workflow
- Higher per-operation latency
- Metadata/search belongs elsewhere

### Level 4: Direct upload and CDN delivery

```mermaid
flowchart LR
    C["Client"] -->|"presigned upload"| O["Private object storage"]
    C -->|"download"| CDN["CDN edge"]
    CDN --> O
    C --> A["Authorization/metadata API"]
    A --> DB[("Metadata DB")]
```

Solved:

- Application servers avoid large-byte proxy load.
- Edge caches reduce global latency and origin load.

New problems:

- Upload state/finalization/orphan cleanup
- Signed capability security
- Cache key/freshness/private delivery
- Multipart and content validation

### Level 5: Lifecycle, recovery, and analytics

```mermaid
flowchart LR
    HOT["Hot data"] --> WARM["Warm data"]
    WARM --> COLD["Archive"]
    COLD --> DEL["Policy deletion"]
    HOT --> B["Protected backups"]
    O["Object data"] --> L["Data lake/catalog/query"]
```

Storage now needs tiering, immutable backups, restore testing, log archive, table/catalog governance, and cost controls.

## AWS Service Decision Matrix

| Requirement | AWS starting choice | Why |
|---|---|---|
| EC2 boot/data disk | EBS | Persistent block device |
| EC2 database storage | EBS + DB replication | Random low-latency pages/WAL |
| Rebuildable ultra-fast local scratch | EC2 instance store | Host-local performance, no volume durability |
| Shared Linux NFS | EFS | Elastic managed NFS |
| Windows SMB/AD share | FSx for Windows | Windows protocol/identity features |
| HPC/ML parallel file access | FSx for Lustre + S3 | High-throughput POSIX working set + durable objects |
| NetApp workload | FSx for NetApp ONTAP | ONTAP/multiprotocol features |
| ZFS/NFS workload | FSx for OpenZFS | Managed OpenZFS semantics |
| User media/static assets | S3 + CloudFront | Object scale + edge delivery |
| Large upload | S3 multipart + presigned URLs | Direct parallel resumable transfer |
| Backups/archive | AWS Backup/service backups/S3 controls | Retention, vault, lifecycle, restore |
| Long-term logs | CloudWatch/stream/Firehose -> S3 | Hot operations plus cheap archive |
| Data lake | S3 + Glue Catalog + Lake Formation | Object storage, metadata, governance |

## Performance Mental Model

### Block storage

```text
throughput ~= IOPS * average I/O size
```

Check volume and compute-instance caps, queue depth, fsync latency, and sustained versus burst behavior.

### File storage

Separate:

- Data IOPS/throughput
- Metadata operations such as open/stat/list/create/delete
- Client/network latency
- Lock contention

### Object storage

Check:

- Request rate and object-size distribution
- Parallel PUT/GET/ranges
- Multipart part size/concurrency
- First-byte latency
- CDN hit ratio
- Tiny-object request/metadata cost

## Availability, Durability, and Recoverability

- **Availability:** can clients access data now?
- **Durability:** will stored bytes survive infrastructure failures?
- **Recoverability:** can the business restore correct state after deletion/corruption/compromise?

Examples:

- EBS can be durable within its service design but a zonal volume may be unavailable during AZ failure.
- S3 can be highly durable, but an authorized delete/lifecycle can remove data.
- Replication can keep service available but copy corruption.
- A protected historical backup supports recovery but may take hours to restore.

Never use one word as a replacement for the other two.

## Replication, Versioning, Snapshot, and Backup

| Mechanism | Main purpose | Main limitation |
|---|---|---|
| Replication | Current availability/DR copy | Copies bad changes; async lag/conflicts |
| Versioning | Preserve variants in one object namespace | Same control/account/lifecycle risk; storage cost |
| Snapshot | Point-in-time storage/database recovery | Needs consistency, retention, isolation, testing |
| Backup | Policy-driven historical recoverability | Restore time and operational process |
| Object Lock/WORM | Prevent early mutation/deletion | Wrong retention/key policy and cost risk |

## Full, Incremental, and Differential

```text
Sunday full F
Monday changes A
Tuesday changes B
Wednesday changes C
```

Incremental:

```text
I1=A, I2=B, I3=C
restore F + I1 + I2 + I3
```

Differential:

```text
D1=A, D2=A+B, D3=A+B+C
restore F + D3
```

Managed snapshot services may hide the physical incremental chain and let an operator restore one logical recovery point.

## RPO and RTO

### RPO

Maximum acceptable data loss in time.

Example: `RPO = 5 minutes` means recovery should lose no more than approximately five minutes of accepted changes under the planned failure.

### RTO

Maximum acceptable end-to-end service recovery time.

Includes detection, provisioning, archive retrieval, data restore, log replay, validation, DNS/traffic, and cache/backlog recovery.

Lower RPO/RTO usually costs more through frequent/continuous copies, warm standby, automation, and pre-provisioned capacity.

## End-to-End User Upload Design

### Requirements

- Files up to 50 GB
- Resume on unstable network
- Private until virus scan
- Global fast download
- No app-server byte proxy

### Architecture

```mermaid
flowchart TB
    U["Client"] -->|"initiate/idempotency"| API["Asset API"]
    API --> DB[("Asset + upload session DB")]
    API -->|"initiate/presign"| S3["Private S3 raw prefix"]
    U -->|"multipart parts"| S3
    U -->|"complete manifest"| API
    S3 --> Q["Scan/transcode queue"]
    Q --> W["Workers"]
    W --> PUB["Private S3 published prefix"]
    W --> DB
    C["Authorized viewer"] --> AUTH["Entitlement API"]
    AUTH -->|"signed CDN URL/cookie"| C
    C --> CDN["CloudFront"]
    CDN --> PUB
```

### Correctness decisions

- Backend creates tenant-scoped immutable key and pending session.
- Client receives short-lived exact presigned part URLs.
- Parts upload with bounded concurrency/checksums.
- Backend completes and HEAD-validates size/checksum.
- Raw object remains private and undiscoverable.
- Idempotent worker scans/transcodes versioned object.
- Database status becomes `READY` only after validation.
- CloudFront uses OAC to private published bucket/prefix.
- Signed CDN access checks entitlement.
- Expiry job and S3 lifecycle abort incomplete sessions.

### Failure decisions

- Part failure retries only that part.
- Complete timeout reconciles through HEAD rather than new upload.
- Object without DB finalization is reconciled/cleaned.
- Invalid content moves to quarantine/rejected state.
- Old cached asset is avoided with versioned keys.

## Database Storage Design

```mermaid
flowchart LR
    A["Application"] --> P["Primary DB EC2 + EBS in AZ A"]
    P -->|"database replication"| R["Standby DB EC2 + EBS in AZ B"]
    P -->|"snapshots + logs"| B["Protected backup copies"]
```

Explain in an interview:

- EBS type/IOPS/throughput from workload and instance cap.
- Database WAL/flush semantics.
- Synchronous/asynchronous multi-AZ replication and failover/fencing.
- Application-consistent snapshots and transaction-log PITR.
- Cross-account/region retained backups and restore test.
- Replication handles availability; backup handles corruption/history.

## Shared File Design

Legacy CMS needs `/uploads` on all servers:

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["CMS 1"]
    LB --> A2["CMS 2"]
    A1 --> E["EFS through local-AZ mount target"]
    A2 --> E
```

Decision discussion:

- EFS supports required NFS path with regional/one-zone choice.
- Access point and POSIX identity isolate application path.
- Security groups permit NFS from application only.
- Throughput mode and small-file metadata behavior are load-tested.
- AWS Backup/replication and restore are tested.
- Longer-term redesign may send immutable user media to S3 + CDN and reduce shared-file dependence.

## Log Storage Design

```mermaid
flowchart LR
    APP["Apps/hosts"] --> AG["Agent / CloudWatch Logs"]
    AG --> ST["Subscription / stream"]
    ST --> HOT["Hot search"]
    ST --> FH["Firehose"]
    FH --> S3["S3 compressed partitioned logs"]
    S3 --> ATH["Glue Catalog + Athena"]
```

Key decisions:

- Structured schema and correlation IDs.
- Source redaction of tokens/PII.
- Bounded local buffering and priority under overload.
- At-least-once duplicate/out-of-order tolerance.
- Short hot retention; long S3 retention by class.
- Immutable cross-account audit archive.
- Batch/compaction avoids one object per line.

## Data Lake Design

```mermaid
flowchart LR
    SRC["DB CDC / events / logs / files"] --> RAW["S3 raw"]
    RAW --> ETL["Validate / dedup / transform"]
    ETL --> VAL["Validated Parquet/Iceberg"]
    VAL --> CUR["Curated business tables"]
    CAT["Glue Catalog + Lake Formation"] --> RAW
    CAT --> VAL
    CAT --> CUR
    CUR --> BI["Athena/BI"]
    VAL --> ML["EMR/ML"]
```

Key decisions:

- Immutable raw source ID/position.
- Idempotent batch/stream/CDC ingestion.
- Transactional table snapshot or staging+manifest publication.
- Moderate partition cardinality and compaction.
- Schema contracts, quality, quarantine, lineage, ownership.
- IAM/S3/KMS/Lake Formation access and privacy deletion.

## Failure-First Storage Analysis

For every store, ask:

1. What if compute dies?
2. What if storage node/device fails?
3. What if Availability Zone fails?
4. What if Region/account/control plane fails?
5. What if an authorized user deletes or overwrites data?
6. What if application writes logically corrupt state?
7. What if encryption key is unavailable?
8. What if volume/file system/bucket reaches cost or capacity limits?
9. What if restore is too slow?
10. What if replica/backup contains the same corruption?
11. What if concurrent writers race?
12. What if an upload/ETL job completes only halfway?

For each failure, name the detection, immediate behavior, preserved state, recovery copy, RPO/RTO, and owner.

## Storage Interview Framework

### 1. Clarify data and semantics

- Data type and object/file/record size distribution
- Read/write ratio and access pattern
- Partial update, append, rename, lock, mount needs
- One or many clients/writers
- Search/transaction requirements

### 2. Estimate scale

- Current/annual bytes
- Objects/files/records count
- Average/peak operations/sec
- I/O size, IOPS, throughput, latency
- Geographic users and transfer
- Retention and growth

### 3. Choose abstraction and service

- Block, file, or object
- Database/catalog for metadata
- CDN/direct transfer
- AWS example and why it matches semantics

### 4. Design data model/layout

- Volume/file system/bucket boundaries
- Key/path/partition scheme
- Immutable version/current pointer
- Metadata and state machine
- File format/compression/compaction

### 5. Design performance and scaling

- IOPS/throughput/instance/network limits
- Parallelism/multipart/range
- File metadata and hot directory/key
- Caching/CDN
- Tiering/lifecycle

### 6. Design correctness

- Consistency model
- Concurrent writer/version/precondition
- Database-object dual write
- Checksum/integrity
- Atomic publication/manifests/table snapshots

### 7. Design availability and recovery

- Failure domains and replicas
- Snapshot/versioning/backup/PITR
- RPO/RTO
- Cross-account/region/immutable copy
- Restore test and failover/failback

### 8. Design security and cost

- Public/private access and tenant isolation
- Encryption/key recovery
- Signed URLs and origin controls
- Privacy/retention/deletion/audit
- Storage/request/retrieval/egress/backup cost

## Sizing Examples

### Object-storage growth

```text
10 million uploads/day * 2 MB average = 20 TB/day raw
30-day hot retention = 600 TB before replicas/versions/derived files
```

Add:

- Thumbnails/renditions
- Multipart overhead while active
- Noncurrent versions
- Replicas/backups
- Compression/dedup where applicable
- Annual growth

### Block I/O

```text
2,000 transactions/s * 6 I/O/transaction = 12,000 IOPS
12,000 IOPS * 16 KB = about 187.5 MiB/s
```

Add checkpoint/backup bursts and headroom, then validate EC2 and EBS caps.

### Log ingestion

```text
50,000 events/s * 1 KB = about 50 MB/s
per day = about 4.32 TB uncompressed
```

Model hot indexed retention separately from compressed S3 retention.

## Common Interview Traps

### "Use S3 because it is scalable"

Also explain why whole-object API, consistency, latency, lifecycle, and lack of partial writes match the data.

### "Use EBS for shared storage"

Normal EBS/local file system is not safe multi-client shared file storage. Use EFS/FSx or cluster-aware design.

### "S3 is eventually consistent"

Current S3 provides strong read-after-write consistency for documented object operations. Cross-system workflows and replication can still be eventual.

### "Snapshots are backups"

Only with consistency, retention, isolation, key access, catalog, and tested restoration.

### "Replication protects from deletion"

Deletion/corruption can replicate. Preserve historical immutable recovery points.

### "Put a CDN and invalidate on every deploy"

Use content-hashed immutable keys and long TTLs; invalidation is exceptional.

### "Store every log line as an S3 object"

Batch/compress into immutable files and compact for analytics.

### "Partition the data lake by every field"

High-cardinality partitions create tiny files and metadata/query overhead.

## Production Checklist

### Semantics

- Correct block/file/object choice
- Concurrency/locking/version behavior understood
- Source of truth and metadata relationship defined
- Checksums and atomic publication/finalization

### Performance

- Load and growth estimated
- IOPS/throughput/latency/metadata operations tested
- Instance/network/service limits checked
- Hot keys/files/directories and small objects/files handled
- CDN/cache/multipart/compaction configured

### Reliability

- Device, host, AZ, region, account, deletion, corruption failures covered
- Replication and backup roles separated
- Versioning/snapshots/PITR/immutable copies retained
- KMS keys and configuration recoverable
- RPO/RTO measured through restore/failover tests

### Security

- Private by default and least privilege
- Tenant/account/prefix/path isolation
- Encryption in transit/at rest
- Signed URLs scoped/short-lived
- Audit data immutable where required
- PII/secrets minimized and deletion lifecycle defined

### Cost and operations

- Capacity, requests, transfer, retrieval, versions, KMS, backups modeled
- Lifecycle and retention automated safely
- Metrics cover saturation, errors, lag, growth, backup, restore
- Named owners and runbooks exist

## Revision Checklist

You are interview-ready for this module when you can explain:

- Block versus file versus object storage from required semantics
- IOPS, throughput, latency, queue depth, and workload I/O size
- Shared-file metadata/caching/locking and small-file behavior
- Object keys, consistency, versioning, lifecycle, checksums, direct access
- S3 versus EBS versus EFS versus each FSx family
- Private S3 + CloudFront OAC, cache key, TTL, immutable deployments
- Multipart initiate/parts/complete/abort/resume and cleanup
- Full/incremental/differential/PITR, RPO/RTO, replication versus backup
- Hot search plus compressed S3 log archive
- Data-lake zones, Parquet, partition pruning, compaction, catalog, governance
- Failure and restore behavior rather than only the happy path

## Suggested Practice Questions

1. Design image upload and global delivery for a social-media application.
2. Design resumable 100 GB video uploads from mobile clients.
3. Select storage for an EC2-hosted high-write SQL database.
4. Migrate a Windows SMB share to AWS.
5. Design shared storage for a containerized legacy CMS.
6. Design ML training over a multi-petabyte S3 dataset.
7. Recover an EBS-backed database after an Availability Zone failure.
8. Protect backups from ransomware with a 15-minute RPO.
9. Compare incremental and differential restore for a 20 TB database.
10. Design centralized logs for 100 microservices across many accounts.
11. Store one year of logs while keeping only seven days searchable.
12. Design an S3 data lake for CDC, events, logs, and partner files.
13. Fix a data lake with millions of 10 KB Parquet files.
14. Serve private paid video through CloudFront without public S3.
15. Delete a user's personal data from active, archived, and lake copies.

## Final Summary

A strong storage design does not stop at "use S3" or "attach EBS." It explains:

- The required access abstraction and consistency
- Data size/count, access pattern, and performance limits
- Concurrent writer and atomic publication behavior
- Failure domains, replication, historical recovery, RPO, and RTO
- Security, encryption keys, tenant access, and privacy lifecycle
- Hot/warm/cold tiers, CDN, archive, restore, and cost
- How the system is monitored, repaired, and tested

Choose storage semantics first. Products then become evidence-backed implementation choices rather than guesses.
