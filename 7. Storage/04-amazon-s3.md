# Amazon S3

## 1. What Amazon S3 Is

Amazon Simple Storage Service (S3) is AWS managed object storage.

It stores objects in buckets and is commonly used for:

- User uploads and media
- Static assets
- Backups and archives
- Logs
- Data lakes
- Machine-learning datasets
- Software artifacts
- Event-driven file processing

S3 is not a mounted POSIX file system and not a transactional record database.

## 2. Why Use S3 Instead of Server Disks

Initial design:

```mermaid
flowchart LR
    U["User"] --> A["App server"]
    A --> D["Local /uploads disk"]
```

Problems after scaling:

- Upload exists only on one server.
- Load-balanced requests reach another server.
- Server replacement can lose data.
- Disk capacity must be managed.
- Backups and global delivery are difficult.
- Application carries all upload/download bandwidth.

S3 separates blob storage from compute and exposes it through an API.

## 3. Bucket

A bucket is the top-level S3 container and policy boundary.

Important bucket-level decisions:

- AWS Region
- Naming
- Public access settings
- Object ownership
- Versioning
- Default encryption
- Lifecycle
- Replication
- Logging/audit
- Event notifications
- Object Lock where required

Bucket names are globally constrained by S3 naming rules; object data remains in the selected Region unless explicitly transferred or replicated.

## 4. Object and Key

An S3 object contains bytes and metadata under a key:

```text
s3://media-prod/users/123/videos/video-42/source/v3.mp4
```

```text
bucket = media-prod
key    = users/123/videos/video-42/source/v3.mp4
```

Keys form a flat namespace. Slashes support prefix-based organization and console presentation; they are not normal file-system directories.

## 5. Object Metadata and Tags

### System metadata

- Size
- Last modified time
- Storage class
- Version ID
- ETag/checksum information
- Encryption information

### User-defined metadata

Specified during upload and returned with the object. Updating it normally requires rewriting/copying the object.

### Object tags

Separate key-value labels useful for lifecycle, access, cost, replication, and governance policies.

Keep rich searchable business metadata in a database/catalog rather than depending on S3 metadata scans.

## 6. Core S3 APIs

```text
PutObject
GetObject
HeadObject
DeleteObject
ListObjectsV2
CopyObject
CreateMultipartUpload
UploadPart
CompleteMultipartUpload
AbortMultipartUpload
```

Application code should use current AWS SDK transfer managers/high-level clients for retries, checksums, multipart, and connection management unless low-level control is required.

## 7. S3 Consistency

Amazon S3 provides strong read-after-write consistency for object PUT and DELETE operations in all AWS Regions. After a successful write, subsequent reads and lists reflect it according to the documented model.

Updates to one key are atomic: readers see an old or new complete object, not partial bytes.

This does not provide:

- Atomic transaction over several keys
- Atomic object + relational database update
- Automatic conflict prevention between concurrent writers
- Immediate cross-region replication

## 8. Concurrent Updates

If two writers PUT the same key, design the winner explicitly.

Safer choices:

- Immutable versioned key per upload
- Conditional requests using current ETag/preconditions
- S3 Versioning plus application pointer to selected version
- Database row with optimistic version controlling current key

For static assets, content-hashed names remove overwrite races and improve caching.

## 9. Strong Consistency Does Not Remove Workflow States

Example upload spans:

1. Database metadata
2. S3 object
3. Virus scan/transcode
4. Publication to users

S3 may be strongly consistent while the business workflow remains distributed. Use states:

```text
PENDING_UPLOAD -> UPLOADED -> VALIDATING -> READY
                                  |
                                  `-> REJECTED
```

Only `READY` content should be discoverable/served.

## 10. Storage Classes

S3 offers classes for different access/availability/retrieval needs, including conceptually:

- Standard frequent-access storage
- Intelligent tiering for unknown/changing patterns
- Infrequent-access classes
- One-zone infrequent access
- Archive classes with different retrieval latency/cost
- Express One Zone/directory-bucket workloads for specific high-performance needs

Do not memorize prices for HLD. Compare:

- Access frequency
- Availability/failure-domain requirement
- First-byte/retrieval latency
- Retrieval/request cost
- Minimum storage duration
- Object-size overhead
- Regional/service compatibility

## 11. Hot, Warm, and Archive Example

Video platform policy:

```text
0-30 days: frequent-access class
31-180 days: infrequent-access class
after 180 days: archive class
delete after legal/business retention ends
```

Keep thumbnails and popular renditions hot even if source masters are archived. Product UI should represent `RESTORE_REQUIRED` rather than pretending archived content is instantly downloadable.

## 12. S3 Intelligent-Tiering

Useful when access patterns are unknown or change over time. S3 monitors access and moves eligible objects among access tiers according to service behavior/configuration.

Evaluate:

- Monitoring/automation charges
- Object size distribution
- Whether archive access tiers are enabled
- Required restore latency
- Compliance retention

It optimizes storage tiering; it does not decide whether business data should be deleted.

## 13. Lifecycle Policies

Lifecycle rules can transition or expire objects using prefix/tag/age filters.

They can manage:

- Current versions
- Noncurrent versions
- Delete markers
- Incomplete multipart uploads

Example conceptual policy:

```text
prefix=logs/
after 30 days  -> colder class
after 365 days -> expire
incomplete multipart uploads -> abort after 7 days
```

Lifecycle actions are asynchronous and should not be used as an exact-to-the-second business scheduler.

## 14. Versioning

With S3 Versioning, overwrites create new versions and deletes normally create a delete marker.

Benefits:

- Recover accidental overwrite/delete
- Preserve object history
- Support replication/object-lock workflows

Costs:

- Each version consumes full object storage, not a diff.
- Noncurrent-version lifecycle is essential.
- Explicit version deletion must be protected.

Suspending versioning does not erase existing versions.

## 15. Delete Semantics

Unversioned bucket:

- DELETE removes the object according to service behavior.

Versioning-enabled bucket:

- Normal DELETE creates a current delete marker.
- Older versions remain retrievable if permission allows.
- Permanent deletion targets a specific version.

An application listing only current keys may think data is gone while billed noncurrent versions remain.

## 16. Object Lock

S3 Object Lock provides WORM-style protection using:

- Retention periods
- Legal holds
- Governance/compliance retention modes according to policy

Use cases:

- Regulatory records
- Immutable audit logs
- Protected backup copies

Object Lock works with versions and requires careful governance. A wrong long retention can make data undeletable and expensive until the retention expires.

## 17. Encryption at Rest

Common server-side choices include:

- S3-managed keys
- AWS KMS keys
- Dual-layer KMS options where required
- Customer-provided key mechanisms in specialized cases

Choose from:

- Key-control/audit requirement
- Cross-account access
- Request/key-service cost and quotas
- Replication and disaster recovery
- Key deletion/recovery risk

Default encryption does not replace bucket access control. KMS permissions and S3 permissions must both allow access when KMS is used.

## 18. Encryption in Transit

Use HTTPS/TLS and policies that deny insecure transport where appropriate.

For private workloads, VPC endpoints can keep traffic on AWS networking paths and allow endpoint policy controls. They do not automatically grant bucket access; IAM, bucket, access point, and key policies still apply.

## 19. Public Access Protection

Keep buckets private by default:

- Enable S3 Block Public Access at suitable account/bucket scope.
- Use bucket-owner-enforced object ownership for modern centralized ownership where appropriate.
- Avoid public ACLs.
- Grant CDN or service roles exact access.
- Review access points and bucket policies.
- Monitor public-policy changes.

For public websites/media, prefer private S3 origin behind CloudFront rather than public bucket access.

## 20. IAM, Bucket Policies, and Access Points

Access can be controlled through:

- Identity policies
- Bucket policy
- Access point policy
- VPC endpoint policy
- KMS key policy
- Organization controls/service control policies
- Object ownership/ACL settings

All relevant policy layers must allow the action, and any explicit deny wins.

Access points can provide separate named access policies/network origins for different applications over one bucket.

## 21. Presigned URLs

A presigned URL grants time-limited permission to perform a specific S3 operation using the signer's authority.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application
    participant S as S3
    C->>A: Request upload for filename/size
    A->>A: Authenticate, authorize, allocate key
    A-->>C: Short-lived presigned PUT/part URLs
    C->>S: Upload directly
    C->>A: Complete upload
    A->>S: HEAD/checksum verification
    A-->>C: Ready after processing
```

Restrict:

- Exact bucket/key
- Short expiration
- Operation/method
- Required headers/checksum/content constraints where supported
- Caller's allowed size/type in application workflow

A signed URL is a bearer capability during its validity. Do not log/share it carelessly.

## 22. Direct Upload Architecture

Database record example:

```text
asset_id
owner_id
object_key
expected_size
expected_checksum
status
created_at
expires_at
```

Workflow requirements:

- Key generated by backend, not trusted client path
- Idempotency key for initiating upload
- Multipart session state for large files
- Final HEAD/checksum/size validation
- Content scanning/transcoding
- Stale session/orphan cleanup
- Authorization checked again when serving

## 23. Direct Download Architecture

Public immutable content:

```text
Client -> CloudFront -> private S3 origin
```

Private content:

```text
Client -> authorization API -> signed CloudFront URL/cookie -> edge -> S3
```

Presigned S3 GET can be simpler but may bypass CDN caching/edge controls. Choose based on reuse, global distribution, authorization scope, and egress/cost.

## 24. Multipart Upload

S3 multipart upload consists of:

1. Initiate and receive upload ID.
2. Upload numbered parts, independently/in parallel.
3. Record each part number and returned ETag/checksum.
4. Complete with exact ordered part list.
5. Or abort on cancellation/expiry.

S3 supports up to 10,000 parts; current AWS documentation recommends considering multipart for objects around 100 MB or larger. Part-size/concurrency choice should come from file size, network, memory, retry cost, and request limits.

See [Multipart Upload](./08-multipart-upload.md).

## 25. Checksums

Use S3-supported checksum algorithms/end-to-end validation.

Do not assume:

```text
ETag == MD5(file)
```

Multipart and encryption can make that false. Record expected checksum and object size in business metadata for high-integrity workflows.

## 26. S3 Events

S3 can send object events to supported AWS destinations/integrations.

Typical flow:

```mermaid
flowchart LR
    S["S3 object created"] --> E["Notification/EventBridge"]
    E --> Q["SQS queue"]
    Q --> W["Scanner/transcoder"]
    W --> D[("Asset metadata DB")]
```

Design consumers for duplicates, retries, and possible ordering differences. Verify key/version and current database state before applying side effects.

Avoid notification loops where output written by a processor matches the same input trigger prefix.

## 27. Replication

S3 replication options can copy objects within or across Regions and accounts.

Use cases:

- Disaster recovery
- Compliance isolation
- Lower-latency regional copies
- Security-domain/account separation

Define:

- Replication scope/filter
- Destination ownership and KMS permissions
- Existing-object backfill
- Delete-marker behavior
- Replication lag/RPO monitoring
- Failover and failback source of truth

Asynchronous replication can lose the newest writes during source-region disaster.

## 28. Same Key in Multiple Regions

Avoid uncontrolled active-active writes to the same logical object in different buckets/regions.

Safer models:

- One writer region, replicated read copies
- Region-owned key prefixes
- Immutable globally unique keys
- Database/global coordinator selects current version
- Explicit conflict-resolution/version vector if true multi-writer is necessary

Replication does not automatically merge conflicting objects.

## 29. CloudFront Integration

CloudFront can cache S3 objects at edge locations.

Use Origin Access Control (OAC) for a private S3 bucket origin in modern designs, with an S3 bucket policy allowing the distribution.

Design:

- Immutable keys and long TTLs
- Correct `Cache-Control` and content type
- Query/header/cookie cache-key minimization
- Signed URLs/cookies for private content
- Versioned deployment instead of frequent invalidation
- Origin failover only where semantics are understood

See [CDN with Object Storage](./07-cdn-with-object-storage.md).

## 30. Static Website Hosting Caveat

S3 website endpoints support website behavior but differ from normal private S3 REST origins. CloudFront OAC is designed for supported S3 bucket origins, not an S3 website endpoint configured as a custom origin.

For modern secure delivery, use CloudFront with a private S3 bucket origin unless website-endpoint-specific behavior is required and secured appropriately.

## 31. Data Transfer and Acceleration

Options depend on use case:

- Direct regional S3 endpoint
- CloudFront for cached downloads
- S3 Transfer Acceleration for certain long-distance transfers
- Multipart parallelism
- AWS Direct Connect/VPN/private endpoints for enterprise paths
- Data transfer appliances/services for very large migrations

Benchmark from actual users/regions. Acceleration adds cost and does not fix slow client disk or tiny serial uploads.

## 32. S3 Selective Read and Range GET

Range GET supports partial object download. Analytics formats such as Parquet include metadata enabling engines to read selected columns/ranges.

For video, range requests enable seeking. For large downloads, parallel ranges can improve throughput within client/network limits.

## 33. Performance and Key Design

Modern S3 scales request rates across prefixes without historical random-prefix tricks for normal workloads. Still design keys for business partitioning, analytics pruning, lifecycle, security, and hot-object behavior.

For very high throughput:

- Parallelize independent requests.
- Use multipart/range operations.
- Keep compute in same Region where possible.
- Reuse connections/current SDKs.
- Cache repeated reads.
- Request quota guidance/load test.

One extremely popular object is better served through CloudFront.

## 34. S3 for Logs

Store immutable compressed objects partitioned by time/source:

```text
s3://central-logs/account=123/region=ap-south-1/service=api/date=2026-07-14/hour=10/part-0001.json.gz
```

Use Firehose/agents/stream processing to batch records into objects. Avoid one PUT per log line and avoid appending to one object.

Lifecycle old logs and use Object Lock/isolated account when audit immutability requires it.

## 35. S3 for Backups

S3 can hold backup files and service-managed backup data, but a backup design also needs:

- Version/retention policy
- Cross-account/cross-region isolation
- Object Lock where appropriate
- Encryption/key recovery
- Backup catalog and integrity checks
- Restore testing and bandwidth planning
- Protection from lifecycle mistakes

Do not expose backup buckets to application write/delete roles.

## 36. S3 for Data Lakes

S3 separates data from query engines. Organize zones such as:

```text
raw/
validated/
curated/
```

Use columnar compressed files, partitioning, Glue Data Catalog, Lake Formation/IAM governance, and query engines such as Athena/EMR/Redshift Spectrum according to needs.

Avoid many tiny files and uncontrolled schema/data duplication.

## 37. Cost Optimization

Review:

- Storage by class and noncurrent versions
- Request counts by operation
- Data transfer/egress
- Retrieval charges and restore operations
- Replication bytes
- KMS request costs
- Incomplete multipart uploads
- Tiny-object overhead
- Minimum storage-duration effects
- CDN hit ratio

Useful controls:

- Lifecycle and Intelligent-Tiering
- Compression/compaction
- CDN caching
- Delete stale versions/uploads
- Storage inventory/analytics
- Cost allocation tags/accounts

## 38. Observability

Monitor:

- Request count and bytes
- Error codes and latency
- Throttling/retries
- Object count/total bytes by prefix/class/version
- Replication lag/failures
- Lifecycle results
- Public access/policy changes
- KMS errors/throttling
- Event delivery/consumer lag/DLQ
- Incomplete multipart uploads
- CDN hit ratio/origin fetches
- Backup/restore tests

Use CloudTrail data-event logging selectively based on audit and cost requirements.

## 39. Failure Scenarios

### PUT returns success, API metadata update fails

Object is orphaned. Idempotently finalize or clean after safety window.

### Application creates metadata first but upload never occurs

Expire `PENDING_UPLOAD` record and abort multipart session.

### Presigned URL is leaked

Short expiry/exact key limits impact; revoke credentials/policy if needed and quarantine object. Signed URL itself cannot generally be recalled individually without changing authorization conditions.

### KMS permission is removed

S3 object exists but reads fail. Treat key policy and key durability as part of storage availability.

### Lifecycle deletes data too early

Version/replica/backup may recover it only if independently retained. Test policies on scoped prefixes and protect changes.

### Region fails

Fail over to replicated bucket only with known replication RPO, application metadata availability, DNS/CDN routing, and destination permissions.

## 40. Common Misconceptions

### "S3 is eventually consistent"

Current S3 provides strong read-after-write consistency for documented object operations. Cross-system workflows and replication remain eventually consistent.

### "S3 Versioning is free incremental history"

Each version is a complete billable object.

### "Glacier is a separate API product I must always use directly"

S3 archive storage classes are managed through S3 object/storage-class and restore workflows.

### "A private bucket means every object is safe"

IAM/bucket/access point/KMS policies, signed URLs, application authorization, and data classification all matter.

### "Lifecycle runs exactly at the configured timestamp"

Lifecycle is asynchronous policy enforcement, not an exact scheduler.

## 41. Design Checklist

- Region, bucket boundaries, accounts, and ownership?
- Object key/version and tenant isolation scheme?
- Public access blocked and private origin design?
- Business metadata database and upload state machine?
- Direct upload/download and signed access constraints?
- Content size/type/checksum/malware validation?
- Multipart threshold, concurrency, and stale-abort lifecycle?
- Storage classes and retrieval RTO?
- Versioning/noncurrent lifecycle/delete semantics?
- Object Lock/legal retention if required?
- Encryption/key policy, quotas, and disaster recovery?
- Replication filter, destination, lag, failover/failback?
- CDN cache key, TTL, signed access, invalidation/versioning?
- Events: duplicate/order/retry/DLQ/reconciliation?
- Cost: versions, requests, egress, retrieval, KMS, tiny objects?
- Monitoring, inventory, audit, and restore testing?

## 42. Official References

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
- [S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

## 43. Interview Summary

S3 is AWS object storage: objects live under keys in regional buckets and are accessed through APIs. It provides strong per-object read-after-write consistency, but no transaction across objects or an application database. Use immutable/versioned keys, a metadata database and pending-to-ready upload state machine, short restricted presigned URLs for direct transfer, explicit checksums, lifecycle/storage classes for cost, versioning/Object Lock/backups for recovery, asynchronous replication for DR, and CloudFront with private-origin access for delivery. Design events, multipart cleanup, KMS policies, noncurrent versions, and restore behavior explicitly.

## 44. Popular Interview Questions

### 1. What is S3 and when would you use it?

Expected answer points:

- Managed object storage for media, logs, backups, static assets, data lakes.
- API/whole-object model, not database/block/POSIX file system.

### 2. What is S3's consistency model?

Expected answer points:

- Strong read-after-write for documented PUT/DELETE/GET/LIST behavior.
- Per-key atomicity, not multi-key/database transaction or synchronous replication.

### 3. How would you design large user uploads to S3?

Expected answer points:

- Backend authorizes pending record/key and presigned multipart/direct upload.
- Track parts/checksum, complete/verify, scan, mark ready, clean stale sessions.

### 4. S3 Versioning versus replication versus backup?

Expected answer points:

- Versioning retains variants in bucket; replication copies asynchronously; backup adds isolated retention/catalog/restore testing.
- Use combinations for distinct threats.

### 5. How do S3 storage classes work?

Expected answer points:

- Match frequency, availability, retrieval latency/cost, minimum duration.
- Lifecycle/Intelligent-Tiering manage movement; product must handle archive restore delay.

### 6. How do you secure private S3 content?

Expected answer points:

- Block public access, least privilege, encryption/KMS, private CDN origin/OAC.
- App authorization plus short signed URL/cookie, audit and tenant controls.

### 7. Why put CloudFront in front of S3?

Expected answer points:

- Edge latency, origin offload, caching, TLS/security/private signed delivery.
- Immutable keys, cache-control, correct cache key and private OAC origin.

### 8. What happens if object upload succeeds but DB update fails?

Expected answer points:

- Distributed dual write; keep pending state, stable key/idempotent finalize, reconciliation/orphan cleanup.
- Do not expose until ready.

### 9. How do you recover from accidental S3 deletion?

Expected answer points:

- Versioning if old version retained; replication/backup/Object Lock depending threat.
- Least privilege and protected retention, then tested restore.

### 10. What costs are commonly missed with S3?

Expected answer points:

- Requests, egress, retrieval/minimum duration, replication, KMS calls.
- Noncurrent versions, tiny objects, incomplete multipart uploads, low CDN hit ratio.
