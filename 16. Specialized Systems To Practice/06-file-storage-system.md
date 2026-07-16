# Design a Cloud File Storage and Sync System

This mock interview designs a service similar to Dropbox, Google Drive, or OneDrive. The central idea is to separate strongly controlled metadata from large immutable byte objects, upload bytes directly through resumable multipart sessions, publish a file version only after integrity checks, and synchronize clients through an ordered change log.

## 1. Interview Prompt

> Design a cloud file storage system. Users can upload, download, organize, share, version, and synchronize files across devices.

## 2. Clarifying Conversation

**Candidate:** Is this only an object-upload API, or a user-facing drive with folders, sharing, versions, and device synchronization?

**Interviewer:** Build the user-facing drive. Support files up to 20 GB, folders, sharing links, versions, and desktop/mobile sync.

**Candidate:** Do multiple users edit file bytes collaboratively in real time?

**Interviewer:** No. Whole-file/version synchronization is enough. A separate interview covers collaborative document editing.

**Candidate:** What consistency should users see?

**Interviewer:** After upload completion, the creator must immediately see the version. Folder rename/move and permissions should be correct. Other devices may synchronize within seconds.

**Candidate:** What scale?

**Interviewer:** 100 million registered users, 10 million uploads and one billion downloads per day, with 10 PB currently stored.

## 3. Functional Requirements

- Create folders and file metadata.
- Upload small and large files with pause/resume/retry.
- Verify byte integrity before publishing a version.
- Download full files and byte ranges.
- Rename, move, copy, delete, and restore.
- Retain file version history according to policy.
- Share with users/groups and optional expiring links.
- Synchronize changes to multiple devices.
- Resolve or expose conflicting offline edits.
- Enforce per-user/tenant quotas.

Out of scope: real-time co-editing, file-content search/OCR, office-format rendering, and enterprise DLP internals.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Durability | Published bytes and metadata survive failures; backups/versioning |
| Availability | Downloads highly available; uploads resumable |
| Metadata correctness | Permission, namespace, version publish, move/rename are transactional |
| Performance | Byte path bypasses application servers; CDN/range requests |
| Scale | Petabytes of blobs; metadata and change streams partitioned |
| Security | Strong authorization, malware controls, encrypted transfer/storage |
| Sync | Ordered per-drive change cursor and idempotent client operations |

## 5. Scale Estimation

Assume average upload size 10 MB:

~~~text
10 million uploads/day x 10 MB = 100 TB new bytes/day
average upload creation ~= 116 files/second
assume 10x peak        ~= 1,160 files/second
~~~

Downloads:

~~~text
1 billion downloads/day ~= 11,600/second average
if average download is 8 MB, origin+edge delivery ~= 8 PB/day
~~~

Bandwidth, CDN egress, multipart operations, and storage lifecycle dominate cost. Metadata QPS includes listing, sync polling, permissions, and chunks, not only upload count.

At 10 PB stored, database rows should contain metadata and object references, never file bytes.

## 6. Core Entities

~~~text
Drive(drive_id, owner/tenant, quota, used_bytes, root_node_id, version)
Node(node_id, drive_id, parent_id, name, type FILE|FOLDER,
     state, current_version_id, created_at, updated_at, version)
FileVersion(file_version_id, node_id, object_id, size, checksum,
            content_type, created_by, created_at, scan_state)
Object(object_id, storage_key, size, checksum, state, ref_count/version)
UploadSession(upload_id, node/parent target, expected_size, checksum,
              object_key, state, expires_at, base_node_version)
Permission(resource_id, principal_id, role, inherited/version)
ShareLink(link_id, resource_id, token_hash, expires_at, policy, state)
Change(drive_id, sequence, entity_id, operation, entity_version, occurred_at)
DeviceCursor(device_id, drive_id, last_sequence)
~~~

Nodes create a logical namespace. File versions reference immutable byte objects.

## 7. API Design

### Initiate upload

~~~http
POST /v1/uploads
Idempotency-Key: device8-upload77

{
  "parentId": "folder-42",
  "name": "design.pdf",
  "size": 734003200,
  "checksum": "sha256:...",
  "baseNodeVersion": 12
}
~~~

Response returns `uploadId`, part size, and short-lived scoped upload URLs or credentials.

### Complete upload

~~~http
POST /v1/uploads/up-77/complete

{
  "parts": [
    {"partNumber": 1, "etag": "...", "checksum": "..."}
  ]
}
~~~

### List folder

~~~http
GET /v1/folders/folder-42/children?cursor=...&limit=100
~~~

### Sync changes

~~~http
GET /v1/drives/d-8/changes?after=seq-991&limit=500
~~~

### Download

~~~http
POST /v1/files/node-9/download-session
-> short-lived authorized CDN/object URL
~~~

Management commands use idempotency and expected entity version where concurrent edits matter.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    C["Web/mobile/desktop clients"] --> API["Metadata, upload, sync APIs"]
    API --> MDB[("Metadata and permissions store")]
    API --> U["Upload session service"]
    U --> OBJ[("Object storage")]
    C -->|"multipart bytes"| OBJ
    OBJ --> EV["Object completion events"]
    EV --> SCAN["Integrity/malware processors"]
    SCAN --> PUB["Version publisher"]
    PUB --> MDB
    MDB --> CH["Per-drive change log"]
    C --> CDN["CDN / download edge"]
    CDN --> OBJ
~~~

Application servers control authorization and metadata. Clients transfer large bytes directly to object storage using narrowly scoped temporary capabilities.

## 9. Why Separate Metadata and Bytes

Metadata needs:

- Transactions and conditional versions
- Folder listing and namespace uniqueness
- Permission checks
- Small low-latency records
- Change-log emission

Bytes need:

- Massive durability and capacity
- Streaming/range access
- Multipart transfer
- CDN distribution
- Lifecycle tiers

Putting blobs in a relational database increases backup, replication, cache, and query costs. Putting namespace/permission truth only in object keys makes atomic moves/sharing/versioning difficult.

## 10. Namespace and Path Model

Do not use the full path as immutable file identity. Renaming a top-level folder would require rewriting every descendant key.

Use stable node IDs and parent links:

~~~text
node_id = file-9
parent_id = folder-42
name = design.pdf
~~~

Enforce unique active child name within a parent using a unique constraint/conditional key:

~~~text
(drive_id, parent_id, normalized_name)
~~~

Path resolution walks/cache-resolves ancestors. Folder listing uses parent ID. Moves update parent/name metadata, not blob bytes.

For huge/deep trees, detect cycles on folder move and enforce depth limits or maintain ancestry data carefully.

## 11. Upload Lifecycle

~~~mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> UPLOADING
    UPLOADING --> ASSEMBLED: complete multipart
    ASSEMBLED --> VERIFYING
    VERIFYING --> READY: checksum and scan pass
    VERIFYING --> QUARANTINED: scan/policy fails
    READY --> PUBLISHED: metadata transaction
    INITIATED --> ABORTED: expiry/cancel
    UPLOADING --> ABORTED: expiry/cancel
~~~

An uploaded object is not automatically a visible file version. Publishing is a metadata transition after the object exists, size/checksum match, and required scanning policy is satisfied.

## 12. Multipart and Resumable Upload

For a large file:

1. Initiate upload and choose part size/count.
2. Client uploads parts in parallel directly to object storage.
3. Client persists upload ID and completed part metadata locally.
4. Failed parts retry independently.
5. Complete request supplies ordered part list/checksums.
6. Storage assembles and validates.
7. Platform verifies then publishes version.

Benefits:

- Uses available bandwidth in parallel.
- Retry only failed parts.
- Pause/resume across unstable networks.
- Application tier does not proxy gigabytes.

Abandoned multipart uploads consume storage/cost until lifecycle aborts them. Upload session expiry and cleanup are mandatory.

## 13. Integrity and Checksums

Use a cryptographic or strong supported checksum according to threat/integrity needs. Verify:

- Each part during transfer where supported
- Full assembled object against client-declared checksum
- Stored object metadata before publication
- Optional checksum on download/client disk

ETag is not universally a full-object content hash, especially with multipart/encryption. Do not use it blindly as SHA-256 identity.

Malware/content scanning occurs in an isolated environment with no trust in file extension. Very large files may need streaming or policy-specific scan limits.

## 14. Publish Version Transaction

After object is ready, one metadata transaction:

1. Verify upload session is completable and not expired.
2. Verify current parent/file version against `baseNodeVersion`.
3. Create immutable `FileVersion` referencing object.
4. Create node or update `current_version_id`.
5. Reserve/update quota accounting.
6. Append outbox/change-log record.
7. Mark upload published.
8. Commit.

Retrying completion returns the same version. If the object exists but transaction never commits, garbage collection later removes the unreferenced object.

## 15. Download Flow

1. Client requests a download session for stable node/version ID.
2. Metadata service authenticates and resolves effective permission.
3. It verifies version/object is ready and not quarantined/deleted.
4. It returns short-lived scoped signed URL/cookie.
5. Client downloads through CDN/object storage with range support.

Range requests enable resume and media preview. Authorization capability expiry limits leakage, but revocation is not immediate for already issued URLs unless duration is short or an authorization edge is used.

For public shared files, CDN cache improves throughput. Private cache keys/policies must not expose bytes across users.

## 16. Metadata Storage and Transactions

Relational storage is natural for namespace, uniqueness, permissions, and multi-row version publication. A distributed key-value model also works if access patterns and conditional transactions are designed explicitly.

Important operations:

- Create child if normalized name absent
- Rename/move with expected version
- Publish one file version and change event atomically
- Update permission with audit/version
- Paginate children by `(parent_id, name, node_id)` cursor
- Fetch change log by `(drive_id, sequence)`

Avoid offset pagination in folders that change concurrently.

## 17. Metadata Partitioning

Partition by `drive_id` or tenant so common folder/version/permission transactions remain local.

Problems:

- One enterprise drive can become a hot/large partition.
- Sharing across drives creates cross-partition references.
- Moving ownership across drives becomes a copy/migration workflow.

Large tenants can be assigned dedicated cells/shards or subpartitioned by subtree with a routing map. Start with a coherent drive ownership boundary before inventing distributed namespace transactions.

## 18. Change Log and Device Sync

Every committed metadata change appends an ordered per-drive sequence:

~~~text
991 FILE_VERSION_PUBLISHED node-9 version-13
992 NODE_RENAMED           node-2 version-8
993 PERMISSION_CHANGED     folder-7 version-4
~~~

Device stores last applied sequence. On reconnect:

1. Fetch changes after cursor.
2. Apply idempotently by entity/version.
3. Fetch current entity when a gap/unknown version exists.
4. Advance cursor only after local durable application.

WebSocket/push can hint that changes exist, but polling/change log is authoritative. Compact old log only after retention; stale devices may require a full snapshot then resume from snapshot watermark.

## 19. Offline Conflicts

Two devices edit version 12 offline and both upload:

- First publishes version 13.
- Second completion includes `baseNodeVersion=12` and detects conflict.

Policies:

- Create a conflicted copy with device/user suffix.
- Preserve both immutable versions and ask user to resolve.
- Auto-merge only for formats with a proven merge engine.
- Last-write-wins is simple but can silently lose work and should be explicit.

Whole-file storage cannot intelligently merge arbitrary binary files.

## 20. Sharing and Permission Model

Roles might include `OWNER`, `EDITOR`, `COMMENTER`, `VIEWER`.

Effective access considers:

- Direct user/group grant
- Inherited folder grant
- Link capability policy
- Tenant boundary/external-sharing policy
- Resource state and legal hold
- Deny/block rules if supported

Permission checks need current-enough data. Cache with version and invalidation; sensitive revocation may use short TTL/online check.

Moving a node between folders can change inherited permission. Compute and audit the effective-security consequence before commit.

## 21. Share Links

Generate high-entropy random token, store only hash where feasible:

~~~text
public URL token -> hash lookup -> share policy -> resource
~~~

Policy includes expiration, optional password/authentication/domain, download permission, and state.

Knowledge of a link is a bearer capability. Protect against referrer leakage, enumeration, logs, and long-lived browser history. Revocation stops future session issuance, but already downloaded bytes cannot be recalled.

## 22. Versioning, Delete, and Restore

- File update creates immutable new version.
- Soft delete marks node deleted and emits sync change.
- Trash retention allows restore.
- Permanent purge removes logical references after policy/hold checks.
- Object garbage collection deletes bytes only when no live version/reference/retention rule remains.

Reference count alone can be corrupted by partial failures. Combine transactional reference records with periodic mark-and-sweep/reconciliation before physical deletion.

Backups and replicated copies follow a documented deletion schedule; do not promise immediate physical erasure everywhere.

## 23. Deduplication

### Server-side whole-object dedupe

Use checksum plus size as a candidate, then verify equality and security scope before reusing object.

### Chunk-level dedupe

Split files into content-defined/fixed chunks and store manifest. Saves space/bandwidth for similar versions but creates much more metadata, garbage collection, and integrity complexity.

Security/privacy risks:

- Cross-user dedupe can reveal whether another user possesses known content.
- Convergent encryption weakens confidentiality properties.
- Hash collision must not substitute for verification.

Begin without global dedupe unless storage/version workload justifies it. Per-tenant dedupe is safer.

## 24. Quota Accounting

Clarify whether quota counts:

- Logical current file bytes
- All retained versions/trash
- Physical deduplicated bytes
- Shared files against owner or each recipient

User-facing quota should be stable and explainable, usually logical ownership rather than fluctuating physical dedupe.

Reserve expected bytes at upload initiation or publication. Expire reservation on abandoned upload. Prevent concurrent uploads from all passing a stale quota check through an atomic reservation ledger/counter with reconciliation.

## 25. Caching and CDN

- CDN caches immutable version URLs/objects; version ID in key avoids invalidation on update.
- Metadata cache stores nodes, permissions, and folder pages with version/short TTL.
- Local client cache stores content by immutable object/version checksum.
- Negative metadata caching is brief because files may be created/restored.

Hot shared files are served by CDN. Origin shield/request coalescing protects object storage and transformation services.

Do not cache mutable "latest file" bytes under one long-lived public key. Resolve latest metadata, then redirect to immutable version.

## 26. Previews and Derived Artifacts

After publication, asynchronous workers can generate thumbnails, PDF previews, media metadata, or virus reports.

Derived artifact key includes source version and processor version:

~~~text
preview/{file_version_id}/{processor_version}/page-1.webp
~~~

Status is `PENDING`, `READY`, `FAILED`, or `UNSUPPORTED`. Preview failure must not corrupt original file. Workers are sandboxed because parsers process untrusted files.

## 27. Multi-Region Design

### Metadata

Assign drive/tenant a home region for strongly ordered namespace changes, or use globally consistent metadata storage. Reads may use replicas with read-your-write routing after mutation.

### Bytes

Upload to nearest allowed region, replicate object according to durability/residency policy, then publish only when required durability condition is met.

### Downloads

CDN and regional object replicas provide global access.

### Failover

Promote metadata authority with term/fencing. Upload sessions need home/region metadata; incomplete sessions may resume in original region or restart. Replicated bytes without committed metadata remain garbage, not visible files.

## 28. Reliability and Disaster Recovery

- Multi-zone metadata replication and point-in-time recovery
- Object versioning/replication and tested restore
- Durable change-log retention for client/rebuild recovery
- Checksums and periodic integrity verification
- Idempotent completion and event processing
- Lifecycle cleanup for abandoned uploads and unreferenced objects
- Reconciliation among metadata, quota ledger, object inventory, and references
- Cell isolation for large tenants

Object-store durability does not protect against authorized accidental deletion unless versioning/backup/retention is designed.

## 29. Security and Privacy

- Authenticate every metadata action and reauthorize before signed download issuance.
- Use least-privilege, short-lived upload/download capabilities restricted to object key, operation, size, checksum/content type, and expiry.
- Encrypt in transit and at rest; manage tenant keys if required.
- Validate names/paths and prevent traversal/confusable-name abuse.
- Scan untrusted files in isolated workers.
- Protect against archive bombs and parser exploits.
- Audit permission, link, delete, restore, admin, and legal-hold changes.
- Redact signed URLs/tokens and file names/content from logs.
- Rate-limit sharing, scraping, upload, and download abuse.
- Apply retention, residency, legal hold, export, and deletion policies across replicas/derived artifacts.

Client-side zero-knowledge encryption limits server scanning, preview, search, dedupe, and recovery. State that trade-off explicitly.

## 30. Observability and SLOs

Measure:

- Metadata API latency/error/conflict by operation
- Upload initiation, part throughput/retry, completion success, abandoned bytes
- Verification/scan/preview queue age and failure
- Time from complete request to published version
- Download first-byte/throughput, CDN hit ratio, origin egress
- Change-log lag, client sync gap, full-resync rate
- Permission denial/revocation propagation
- Quota reservation drift
- Object-reference/orphan reconciliation
- Hot drive/folder/object partitions
- Replication lag and restore tests

Synthetic tests upload known bytes/checksum, publish, download/range-verify, rename/share/revoke, and synchronize another device.

## 31. AWS Mapping Example

- S3 for immutable objects, multipart upload, checksums, lifecycle, replication, and versioning as appropriate
- CloudFront for global private/public delivery using signed URLs/cookies
- Aurora or DynamoDB for metadata, permissions, versions, sessions, and change log
- SQS/EventBridge for scan, publish, preview, and cleanup workflows
- Lambda/ECS/EKS sandboxed workers depending on file size/tooling
- KMS, IAM, STS, Secrets Manager, WAF, GuardDuty/security tooling
- S3 Inventory/Athena or batch systems for object/reference reconciliation
- CloudWatch/OpenTelemetry for observability

Do not expose a broad bucket credential to clients; capabilities are narrowly scoped and short-lived.

## 32. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Part upload fails | Retry only that part; session remains resumable |
| Complete request repeats | Idempotency returns same published version or current state |
| Object assembled but metadata commit fails | Object stays invisible and is retried or later garbage-collected |
| Metadata commits but change notification fails | Transactional outbox/change record is replayed |
| Two devices publish from same base | First succeeds; second produces explicit conflict/copy |
| Permission revoked after URL issued | Short capability expiry/edge check bounds access; future issuance denied |
| Sync client misses events | Fetch by cursor; gap/full snapshot at watermark |
| Malware scan fails | Object remains quarantined; retry/manual policy, never public |
| One metadata shard fails | Failover within cell; unrelated drives remain isolated |
| Region fails during upload | Resume original replicated session if supported or restart safely; no partial visible file |

## 33. Common Interview Mistakes

- Sending 20 GB uploads through application servers
- Storing blobs inside metadata database
- Using path as immutable file identity/object key
- Publishing before full checksum/scan policy completes
- Treating object upload event as exactly once
- No idempotent completion or orphan cleanup
- Offset pagination for mutable folders/change history
- Last-write-wins without explaining lost offline edits
- Assuming ETag is always full-object hash
- Reference-count deletion without reconciliation
- Long-lived broad signed URLs/credentials
- Claiming object replication is backup
- Ignoring abandoned multipart storage cost

## 34. Five-Minute Interview Answer

> I separate transactional metadata from immutable byte objects. Stable node IDs form a parent-child namespace, while each file version references an object ID. Clients initiate an upload, receive short-lived scoped multipart capabilities, upload parts directly with checksums, then call complete. The object is assembled, integrity-checked and scanned; only then does one metadata transaction publish the version, update quota, and append a drive change event. Completion is idempotent, and unreferenced objects are garbage-collected.
>
> Downloads authorize metadata first and return short-lived CDN/object URLs with range support. Folder listing and change synchronization use cursor pagination. Every metadata mutation has an ordered per-drive sequence; devices persist a cursor and apply entity versions idempotently. Offline uploads carry a base version, so concurrent edits create an explicit conflict rather than silently overwriting bytes.
>
> Metadata is partitioned by drive/tenant, with dedicated cells for very large tenants. CDN caches immutable versions; current metadata resolves to them. Sharing uses versioned ACLs and high-entropy expiring capabilities. Multi-region design keeps one metadata authority per drive while bytes replicate and download globally. I monitor publication latency, multipart failures/orphans, sync lag, permission propagation, quota drift, CDN/origin traffic, integrity, and restore tests.

## 35. Design Checklist

- Product scope, maximum size, sync, version, sharing, retention clarified
- Byte and metadata QPS/storage/bandwidth estimated
- Metadata source of truth separated from object bytes
- Stable node identity and namespace uniqueness explained
- Direct multipart resumable upload designed
- Checksums, scanning, publish transaction, and idempotency covered
- Download authorization, range, CDN, and revocation trade-off included
- Per-drive ordered change cursor and full-resync path designed
- Offline conflict policy explicit
- Permissions/share links/current authorization handled
- Versions, quota, dedupe, garbage collection, and orphan reconciliation covered
- Multi-region ownership, security, observability, and DR included

## 36. Popular Interview Questions

1. **Why separate metadata from file bytes?**  
   Expected answer points: transactional namespace/permission/small queries versus massive immutable streaming/durability/CDN/lifecycle; independent scale and backup.
2. **How do large uploads work?**  
   Expected answer points: initiate scoped multipart session, parallel direct parts, checksum, resume, ordered completion, verify/scan, metadata publish.
3. **When is an uploaded file visible?**  
   Expected answer points: only after assembled object passes required integrity/policy and idempotent metadata transaction publishes version.
4. **How do you avoid orphaned objects?**  
   Expected answer points: upload/session states, publication references, lifecycle abort, delayed mark-and-sweep/inventory reconciliation.
5. **How do devices synchronize?**  
   Expected answer points: ordered per-drive change log, durable cursor, idempotent entity versions, push hint, gap/full snapshot at watermark.
6. **How do offline edit conflicts work?**  
   Expected answer points: base version/CAS; preserve both/conflicted copy or format-aware merge; arbitrary binaries cannot safely auto-merge.
7. **How are folders represented?**  
   Expected answer points: stable node ID, parent ID/name, sibling unique constraint; path not identity; move updates metadata.
8. **How do private downloads use a CDN?**  
   Expected answer points: authorize first, short-lived signed URL/cookie, immutable version key, scoped cache policy; revocation bounded by token TTL.
9. **How do you enforce quota with concurrent uploads?**  
   Expected answer points: define logical accounting, atomic reservation, expiry/release, publish adjustment, reconciliation.
10. **Should the service deduplicate files?**  
    Expected answer points: optional whole/chunk dedupe benefits versus metadata/GC/encryption/privacy side channel; per-tenant scope and verification.
11. **How do delete and version retention interact?**  
    Expected answer points: logical soft delete/trash, immutable versions, policy/hold, remove references, physical GC only after safe mark/reconcile.
12. **What if metadata commits but event publication fails?**  
    Expected answer points: transactional outbox/change record, relay/replay, idempotent consumers; sync state recoverable.
13. **How does multi-region work?**  
    Expected answer points: drive metadata home/consistent owner, byte upload/replication policy, global CDN reads, fenced failover, read-your-write routing.
14. **How does client-side encryption change the design?**  
    Expected answer points: server sees ciphertext; scanning/preview/search/dedupe/recovery limited; key management and sharing move to clients.
15. **What should be monitored?**  
    Expected answer points: upload throughput/retry/orphan, publish/scan lag, metadata conflicts, sync gap, permission revoke, quota drift, CDN/origin, integrity/restore.
