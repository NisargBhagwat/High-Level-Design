# Object Storage

## 1. Why Object Storage Appeared

File systems provide rich semantics, but very large internet-scale datasets create problems:

- Billions of files stress directory and metadata structures.
- Capacity and namespace must be provisioned/scaled.
- Global applications need API access, not a local mount.
- Media, backups, and logs are usually written once and read as whole blobs.
- Per-file locking and partial updates are unnecessary overhead for many workloads.

Object storage simplifies the interface to scale capacity, durability, and access independently.

## 2. What Object Storage Is

Object storage keeps each value as an object identified by a key inside a bucket/container.

```text
bucket    = user-content-prod
key       = users/123/images/avatar-v7.jpg
data      = image bytes
metadata  = content-type, checksum, owner, tags, encryption, version
```

Clients normally use HTTP/API operations rather than mounting a disk.

## 3. Core Mental Model

```mermaid
flowchart LR
    C["Client/service"] -->|"PUT/GET/HEAD/DELETE key"| G["Object API"]
    G --> M["Metadata/index layer"]
    G --> D["Distributed data storage"]
```

The implementation spreads metadata and object data across many nodes and failure domains while presenting one logical namespace.

## 4. Object Components

An object normally includes:

- Key/name
- Byte payload
- System metadata: size, modified time, checksum/ETag-like identifier
- User-defined metadata
- Content type/encoding
- Tags/labels
- Storage class/tier
- Encryption information
- Version identifier if enabled
- Retention/legal-hold state where supported

Metadata is not a substitute for an application database when rich search, relationships, transactions, or frequent updates are required.

## 5. Bucket or Container

A bucket is a top-level administrative namespace.

It commonly defines:

- Region/location
- Access policies
- Encryption defaults
- Versioning
- Lifecycle rules
- Replication
- Logging/audit
- Event notifications
- Object-lock/retention capabilities

Do not create a bucket per user without evaluating service quotas and policy/operational overhead. Prefixes and metadata often partition tenants inside controlled buckets.

## 6. Key and Prefix

Object keys can look like paths:

```text
logs/service=payment/date=2026-07-14/hour=10/part-0001.json.gz
```

The `/` characters are normally naming conventions. A prefix such as `logs/service=payment/` supports listing/routing/lifecycle patterns, but is not necessarily a real directory.

Key design affects:

- Organization and discoverability
- Partition pruning for analytics
- Lifecycle and access policies
- Tenant isolation
- Distribution/hot-key behavior in some systems
- Ability to create immutable/versioned names

## 7. Basic Operations

Common operations:

- `PUT`: create or replace an object
- `GET`: read an object, often supporting ranges
- `HEAD`: read metadata without payload
- `DELETE`: delete or create deletion marker under versioning
- `LIST`: list keys by prefix
- `COPY`: server-side copy/rewrite
- Multipart upload: upload large object as parts

There is usually no normal `open -> seek -> overwrite 8 KB -> close` interface.

## 8. Whole-Object Semantics

To change a small field inside a JSON object, applications commonly write a new complete object.

This is efficient for immutable blobs, not for hot mutable records.

Good:

- Photos
- Videos
- Documents
- Backup archives
- Log segments
- Analytical files

Poor:

- Bank-account balance updated per transaction
- Shared append-only text file written by many servers
- Database pages requiring low-latency random writes

## 9. Immutable Object Design

Prefer immutable keys/versioned content:

```text
assets/logo.3f92a1.png
videos/video-42/source/v3.mp4
reports/2026-07-14/run-9001.parquet
```

Benefits:

- Safe CDN/browser caching
- No reader sees partial overwrite
- Easy rollback/audit
- Retry can be idempotent by stable key/checksum
- Concurrent writers do not silently replace each other

A database record can point to the currently active object version.

## 10. Object Storage Architecture

A conceptual write:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Object API
    participant M as Metadata service
    participant D as Distributed data nodes
    C->>A: PUT key + bytes + checksum
    A->>D: Store/encode replicas or fragments
    D-->>A: Durability threshold reached
    A->>M: Commit key/version metadata
    M-->>A: Committed
    A-->>C: Success
```

The exact internal ordering and consistency model are product-specific.

## 11. Replication

Replication stores full copies on different devices/nodes/failure domains.

If three replicas are used:

- Reads can use an available copy.
- One or more failures may be tolerated.
- Storage overhead is roughly multiple copies before optimization.

Replication is simple and fast to repair/read, but costly for large cold datasets.

## 12. Erasure Coding

Erasure coding divides data into fragments plus parity fragments.

Example conceptual code `(k=6, m=3)`:

- Six data fragments reconstruct content.
- Three additional parity fragments provide failure tolerance.
- Any sufficient subset can reconstruct the object.

Benefits:

- Better storage efficiency than full replication for large data.

Costs:

- More CPU/network for encode/reconstruction.
- Small objects can be inefficient.
- Repair complexity and latency.

Systems may replicate hot/small data and erasure-code colder/larger data.

## 13. Durability Versus Availability

- **Durability:** probability that stored data is not permanently lost.
- **Availability:** probability that the data can be accessed now.

An object can remain durable but temporarily unavailable during a regional/network/control-plane incident. A highly available object can still be deleted by an authorized user.

Versioning, retention, replication, and backup address different risks.

## 14. Consistency Models

Questions to ask:

- After successful PUT, does GET immediately return the object?
- Are overwrite and delete strongly consistent?
- Does LIST immediately include/remove the key?
- What happens with concurrent PUTs to one key?
- Are updates atomic per key?
- Is cross-object transaction supported?

Modern Amazon S3 provides strong read-after-write consistency for object PUT/DELETE and LIST behavior documented by AWS, but other object stores may differ.

Strong per-object consistency does not provide a transaction across several keys or a database row plus object.

## 15. Concurrent Writes

Two clients writing the same key can race.

Possible controls:

- Immutable unique keys
- Conditional request using ETag/version precondition
- Object versioning
- External database transaction/version owner
- One logical writer per key

Do not rely on wall-clock timestamps to choose the correct winner across distributed clients.

## 16. Range Reads

HTTP range requests can retrieve selected byte ranges from a large object.

Uses:

- Video seeking
- Parallel download
- Reading file footer/index in Parquet
- Resume download

This is not the same as in-place random writes. Range reads can reduce transfer but request costs and access pattern still matter.

## 17. Multipart Upload

Large objects can be split into independently uploaded parts:

```mermaid
flowchart LR
    F["Large file"] --> P1["Part 1"]
    F --> P2["Part 2"]
    F --> P3["Part 3"]
    P1 --> O["Completed object"]
    P2 --> O
    P3 --> O
```

Advantages:

- Parallel throughput
- Retry failed part only
- Resume with durable upload state

New concerns:

- Track upload ID, part number, ETag/checksum
- Authenticate each part
- Complete exactly the intended parts
- Abort abandoned uploads to avoid cost

See [Multipart Upload](./08-multipart-upload.md).

## 18. Checksums and Integrity

Use checksums to detect corruption during transfer/storage workflows.

Design:

1. Client computes supported checksum.
2. Upload sends checksum/algorithm.
3. Service validates it.
4. Application stores expected checksum/size in metadata database if needed.
5. Download/reprocessing can revalidate.

An ETag is not universally a plain MD5 checksum, especially for multipart or encrypted objects. Use explicit checksum features rather than assumptions.

## 19. Metadata Database Pattern

Store large bytes in object storage and searchable business metadata in a database:

```mermaid
flowchart LR
    API["Document service"] --> DB[("Metadata DB")]
    API --> O["Object storage"]
    DB -->|"objectKey, version, owner, status, checksum"| API
```

The database handles:

- Ownership and authorization
- Search/filtering
- Upload state
- Processing status
- Relationships
- Current object version
- Business lifecycle

The object store handles durable blob bytes.

## 20. Database-Object Dual Write

Creating a database row and uploading an object are not one atomic transaction.

Common workflow:

1. Create upload record in `PENDING` with stable object key.
2. Client uploads directly using restricted signed URL.
3. Client or object event asks service to finalize.
4. Service validates object existence, size, checksum/type.
5. Mark record `READY` in database.
6. Cleanup stale `PENDING` uploads/object orphans.

Never make an object discoverable as ready before validation and authorization metadata are committed.

## 21. Direct Upload

Avoid proxying large bytes through application servers:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application API
    participant O as Object storage
    C->>A: Request upload authorization
    A-->>C: Restricted signed upload URL + object key
    C->>O: Upload bytes directly
    O-->>C: Success/checksum
    C->>A: Complete upload
    A->>O: Verify metadata/object
    A-->>C: Asset ready
```

Benefits:

- Application servers avoid bandwidth/CPU buffering.
- Storage handles parallel upload scale.

Security requires short expiry, exact key/prefix, content-size/type controls where supported, and post-upload validation.

## 22. Direct Download

Patterns:

- Public immutable object through CDN
- Private object using signed CDN URL/cookie
- Short-lived signed object-store URL
- Application authorization then redirect
- Application proxy only when transformation/audit/control requires it

Avoid exposing permanent public URLs for private data.

## 23. Versioning

Versioning preserves previous variants of a key.

It helps recover from:

- Accidental overwrite
- Accidental delete
- Application bug

New costs/problems:

- Every version consumes storage.
- Delete may add a marker rather than remove old bytes.
- Lifecycle must expire old versions intentionally.
- Permissions must protect version deletion.
- Application must decide current versus explicit version.

Versioning is useful protection but not independent backup by itself.

## 24. Lifecycle and Tiering

Objects often move through access phases:

```text
hot -> infrequent -> archive -> delete
```

Lifecycle policies can:

- Transition by age/tag/prefix
- Expire current/noncurrent versions
- Remove expired delete markers
- Abort incomplete multipart uploads

Before archiving, consider retrieval delay, retrieval charge, minimum storage duration, compliance retention, and whether an index/catalog can still locate the object.

## 25. Hot, Warm, and Cold Data

- **Hot:** frequent, latency-sensitive access.
- **Warm:** occasional access, moderate latency acceptable.
- **Cold/archive:** rare access, lower cost, restore delay acceptable.

This classification can use storage classes inside one object platform. It does not necessarily require separate application databases.

Applications should keep searchable metadata and storage class/status so archived objects are not treated as instantly available.

## 26. Replication

Object replication can copy objects to another bucket/region/account for:

- Disaster recovery
- Compliance isolation
- Lower read latency near consumers
- Separate ownership/security boundary

Questions:

- Is replication asynchronous?
- Are existing objects backfilled or only new writes?
- Are deletes/delete markers replicated?
- Are encryption keys/policies present at destination?
- How are conflicts handled with bidirectional writes?

Replication is not a time-separated backup when destructive operations or corrupt objects are copied.

## 27. Retention and Object Lock

WORM-like retention prevents overwrite/deletion for a defined period or legal hold.

Use cases:

- Compliance records
- Audit logs
- Ransomware-resistant backup layer

It introduces governance risk: incorrectly retained data may be impossible to delete until expiry and continue costing money. Test policy, key access, legal requirements, and emergency procedures carefully.

## 28. Event Notifications

Object creation/deletion can trigger asynchronous processing:

```mermaid
flowchart LR
    O["Object created"] --> E["Event notification"]
    E --> Q["Queue/event bus"]
    Q --> W["Virus scan / thumbnail / metadata worker"]
```

Assume delivery can be duplicated or reordered unless the product contract says otherwise. Consumers should use object key + version/event ID and verify current authoritative state.

Events may arrive before application metadata finalization; design states and reconciliation accordingly.

## 29. Serving Through a CDN

A CDN caches popular objects near users:

```mermaid
flowchart LR
    U["Global users"] --> C["CDN edge"]
    C --> O["Private object origin"]
```

Use immutable versioned keys and long cache TTLs for assets. Keep origin private and grant only CDN access. For private content, authorize with signed URLs/cookies and define cache-key behavior carefully.

See [CDN with Object Storage](./07-cdn-with-object-storage.md).

## 30. Cost Model

Object-storage cost can include:

- Stored GB-month by tier
- PUT/GET/LIST and other requests
- Data retrieval from cold classes
- Data transfer/egress
- Replication transfer/storage
- Minimum duration/early deletion
- Inventory, analytics, encryption-key calls
- Incomplete multipart parts
- Noncurrent versions

Tiny objects can be request/metadata expensive even if byte volume is small. CDN, compaction, lifecycle, and request patterns matter.

## 31. Performance Design

Improve throughput with:

- Parallel requests
- Multipart upload/download
- Range GET
- CDN for repeated global reads
- Keep compute near storage region
- Connection reuse and current SDKs
- Compression appropriate to access pattern
- Larger analytical files
- Avoid one hot mutable key

Object storage has higher per-operation latency than local block storage and is not a substitute for a transactional cache/database.

## 32. Small-Object Problem

Billions of tiny objects create:

- Request cost
- Listing/catalog overhead
- Poor analytical scan efficiency
- High per-object metadata overhead
- Slow migration/replication/inventory

For logs/analytics, compact small records into larger compressed columnar files. For individual random records, a database may be better.

## 33. Security

Use:

- Block public access by default
- Least-privilege identity and bucket policies
- Private network endpoints where useful
- Encryption at rest and in transit
- Separate KMS key policy review
- Short-lived signed access
- Access logging/audit trails
- Tenant/prefix restrictions
- Object ownership controls
- Malware/content validation pipeline

Object keys are often visible in logs and URLs. Do not put secrets or sensitive personal data directly in names.

## 34. Failure Scenarios

### Upload succeeds but API times out

Retry may overwrite or duplicate. Use stable key/upload ID, checksum, conditional completion, and query object metadata.

### Database row exists but object is missing

Keep state `PENDING`, reconcile, retry/expire; never show it as ready.

### Object exists but database finalize failed

Retry finalize idempotently or clean orphan after safety window.

### Popular object overloads origin

CDN, cache controls, request coalescing, and immutable versioning reduce origin calls.

### Accidental overwrite/delete

Recover version if retained; use least privilege, retention/backup, and lifecycle safeguards.

### Region unavailable

Serve replicated destination/failover if RTO requires it; account for asynchronous RPO and DNS/application routing.

### Archive retrieval is too slow

Storage class did not meet RTO. Keep required hot copy, pre-restore, or choose faster tier.

## 35. Logs in Object Storage

Store logs as immutable compressed segments:

```text
logs/service=checkout/date=2026-07-14/hour=10/region=ap-south-1/part-00017.json.gz
```

Object storage is excellent for long retention and analytics, but poor for tailing/appending one file. Buffer/stream records, write periodic objects, catalog/partition them, and use a search system for recent interactive troubleshooting.

See [Logs Storage](./10-logs-storage.md).

## 36. Object Storage for Data Lakes

Object storage separates durable data from compute engines:

- Ingest raw immutable data
- Catalog schema/location
- Transform into compressed columnar formats
- Partition for pruning
- Query with independent engines
- Apply governance and lifecycle

See [Data Lake Basics](./11-data-lake-basics.md).

## 37. Object Versus File Versus Block

| Requirement | Block | File | Object |
|---|---|---|---|
| Random in-place writes | Excellent | Yes | Poor |
| Mounted file path | Through host FS | Native | No/native API |
| Many shared clients | Specialized | Native purpose | API clients |
| Massive archive scale | Costly/awkward | Possible | Excellent |
| CDN/HTTP delivery | Needs server | Needs server | Natural origin |
| File locks/rename | Host FS | Supported by protocol | Generally absent/different |
| Database pages | Excellent | Product-dependent | Poor |
| Media/logs/backups/lake | Possible but awkward | Possible | Excellent |

## 38. Advantages

- Massive scalable namespace and capacity
- High durability through distributed storage
- API access independent of host/mount
- Strong fit for immutable unstructured data
- Lifecycle, versioning, replication, retention
- Easy CDN/analytics/event integration
- Compute and storage scale separately

## 39. Limitations and New Problems

- Higher latency than block/local file access
- Whole-object replacement rather than partial write
- No normal file locks/atomic directory rename
- Cross-object/database transactions absent
- Listing/search metadata limitations
- Egress, request, retrieval, and version cost
- Application needs upload/finalization/orphan state machine
- Large-scale lifecycle/privacy/governance complexity

## 40. Common Misconceptions

### "Object storage is an infinite file system"

No. It has different API, key, update, rename, lock, and consistency semantics.

### "A slash creates a folder"

Usually it is just part of the key/prefix convention.

### "High durability means no backup is needed"

Durability does not protect against authorized deletion, logical corruption, bad lifecycle, account compromise, or retention mistakes.

### "ETag is always MD5"

No. Multipart/encryption/implementation can produce other semantics; use explicit checksums.

### "Direct upload means no backend security"

Backend still authorizes key/size/type, validates final object, and controls metadata/discovery.

## 41. Design Checklist

- What object size distribution and count?
- Immutable or frequently overwritten?
- Required GET/PUT/LIST consistency?
- Key/prefix/tenant/partition design?
- Database metadata and source-of-truth relationship?
- Direct upload/download authorization flow?
- Multipart threshold, part size/concurrency, cleanup?
- Checksum and content validation?
- Versioning, lifecycle, retention, and delete behavior?
- Hot/warm/archive retrieval RTO?
- Replication RPO and failover behavior?
- CDN cache key, TTL, invalidation/version strategy?
- Event duplication/order and consumer idempotency?
- Public-access prevention, encryption, keys, and audit?
- Request, retrieval, egress, versions, and tiny-object cost?
- Backup/recovery beyond built-in durability?

## 42. AWS Example Without Product Dependence

Amazon S3 is the AWS object-storage example. It stores objects in buckets, provides strong per-object read-after-write consistency, supports versioning, lifecycle, replication, event integration, multiple storage classes, checksums, multipart upload, and Object Lock.

Use these as examples of general object-storage capabilities, not as a reason to skip requirement analysis. Exact limits, costs, classes, and regional features change over time.

## 43. Official References

- [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

## 44. Interview Summary

Object storage stores complete blobs plus metadata under keys in buckets and exposes API operations such as PUT, GET, HEAD, LIST, and DELETE. It scales and distributes far better than one mounted namespace for media, logs, backups, and data lakes, but gives up normal partial writes, locks, and directory transactions. Prefer immutable versioned keys, explicit checksums, a database for searchable business metadata, direct restricted uploads, CDN for global reads, lifecycle/tiering for cost, and version/retention/backup for recovery. Design the database-object dual write with pending/finalized states and reconciliation.

## 45. Popular Interview Questions

### 1. What is object storage?

Expected answer points:

- Objects are bytes + metadata addressed by key in bucket/container.
- Accessed through API, optimized for whole objects and massive scale.

### 2. Object versus file storage?

Expected answer points:

- Object has key/API and whole-object operations; no normal locks/rename/partial write.
- File has mounted hierarchy, byte updates, directories, locks.

### 3. Why use object storage for media and backups?

Expected answer points:

- Durable elastic capacity, immutable blobs, lifecycle/archive, API/CDN access.
- Better economics/operations than app-server disks.

### 4. How do you store user uploads?

Expected answer points:

- Metadata row pending, restricted signed direct upload, checksum/type/size validation, finalize ready.
- Cleanup orphan/missing uploads and serve privately/CDN as required.

### 5. How do you handle concurrent writes to one key?

Expected answer points:

- Immutable unique keys preferred.
- Conditional ETag/version, versioning, or database-controlled current pointer.

### 6. Durability versus availability?

Expected answer points:

- Probability data is not permanently lost versus accessible now.
- Versioning/backup also address logical deletion/corruption threats.

### 7. What is erasure coding?

Expected answer points:

- Data + parity fragments reconstruct after failures with lower overhead than full replicas.
- Adds encode/rebuild CPU/network and small-object complexity.

### 8. Why is ETag not always a checksum?

Expected answer points:

- Multipart/encryption/product behavior changes it.
- Use explicit supported checksum and validate end to end.

### 9. How do lifecycle and archive work?

Expected answer points:

- Transition/expire by age/tag/prefix, including versions/incomplete uploads.
- Consider retrieval delay/cost, minimum duration, retention, and RTO.

### 10. Is object-storage consistency enough for multi-object transactions?

Expected answer points:

- Strong per-key operations do not create atomic transaction across keys/database.
- Use state machine, manifest/current pointer, database transaction, and reconciliation.

