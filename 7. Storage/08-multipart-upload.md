# Multipart Upload

## 1. The Large-Upload Problem

A 20 GB upload sent as one HTTP request has poor failure behavior:

```text
upload 19 GB successfully -> network disconnects -> restart all 20 GB
```

Other problems:

- One connection cannot use available bandwidth well.
- Mobile/unstable networks interrupt often.
- Application server must buffer/proxy huge requests.
- Request timeout may expire.
- Resume is difficult.
- Integrity checking/retry is all-or-nothing.

## 2. What Multipart Upload Is

Multipart upload divides one logical object into numbered parts that can be uploaded independently and then assembled by object storage.

```mermaid
flowchart LR
    F["20 GB file"] --> P1["Part 1"]
    F --> P2["Part 2"]
    F --> P3["Part 3"]
    F --> PN["Part N"]
    P1 --> O["One completed object"]
    P2 --> O
    P3 --> O
    PN --> O
```

If part 37 fails, retry part 37 rather than restarting the file.

## 3. Problems It Solves

- Retry at part granularity
- Parallel upload throughput
- Pause/resume across sessions
- Upload while data is generated
- Avoid one giant request timeout
- Direct client-to-object-store data path
- Per-part/full-object integrity validation

It introduces server-side upload state, part tracking, cleanup, concurrency control, and finalization complexity.

## 4. S3 Multipart Lifecycle

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> UPLOADING
    UPLOADING --> UPLOADING: upload/retry part
    UPLOADING --> COMPLETING: client submits part list
    COMPLETING --> COMPLETED: object assembled
    INITIATED --> ABORTED: cancel/expire
    UPLOADING --> ABORTED: cancel/expire
    COMPLETED --> [*]
    ABORTED --> [*]
```

An incomplete upload is not a normal visible completed object, but uploaded parts consume storage/cost until completed or aborted.

## 5. Three Core Steps

### 1. Initiate

Client/backend requests multipart creation for a bucket/key. S3 returns an `uploadId`.

### 2. Upload parts

Each request includes:

- Bucket/key
- Upload ID
- Part number
- Bytes
- Checksum where configured

S3 returns part ETag/checksum information.

### 3. Complete

Client/backend sends the exact list of `(partNumber, ETag)` values. S3 concatenates parts by part number and creates the object.

## 6. S3 Part Limits

Current S3 multipart design supports up to 10,000 part numbers for one upload. The final part can differ in size; other service-specific minimum/maximum part-size and object-size limits apply.

Choose part size so:

```text
number of parts = ceil(file size / part size) <= 10,000
```

Do not hard-code one part size for every possible file without considering maximum file size.

## 7. Part Size Trade-Off

Small parts:

- Less data retried after failure
- More requests, ETags, memory/bookkeeping
- More scheduling overhead
- Risk reaching part-count limit

Large parts:

- Fewer requests and lower bookkeeping
- More data retried when a part fails
- More memory/buffering per concurrent part
- Less parallelism for medium files

Typical systems choose a minimum practical chunk and increase it for very large files.

## 8. Concurrency Trade-Off

Parallel parts improve throughput until limits are reached.

Too much concurrency causes:

- Client memory pressure
- Network congestion
- Battery/CPU cost on mobile
- Browser connection limits
- Request throttling
- KMS/request cost amplification
- Unfairness among users

Use bounded adaptive concurrency, such as 3-8 in-flight parts initially, then tune from measurements and client class.

## 9. Backend-Proxy Architecture

```mermaid
flowchart LR
    C["Client"] --> A["Application server"]
    A --> S["S3 multipart upload"]
```

Advantages:

- Backend controls/scans every byte inline.
- Client does not receive storage capability.

Disadvantages:

- Doubles data path through application.
- App bandwidth/CPU/memory scales with files.
- Longer connections and failures.

Use when regulatory/transformation requirements demand proxying; otherwise direct upload is generally better.

## 10. Direct Presigned Multipart Architecture

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Upload API
    participant S as S3
    C->>A: Initiate(filename, size, checksum, idempotencyKey)
    A->>A: Authorize + create PENDING row/key
    A->>S: CreateMultipartUpload
    S-->>A: uploadId
    A-->>C: session + presigned part URLs
    par Parallel part uploads
        C->>S: PUT part 1
        S-->>C: ETag/checksum
        C->>S: PUT part 2
        S-->>C: ETag/checksum
    end
    C->>A: Complete(session, parts)
    A->>A: Validate ownership/part manifest
    A->>S: CompleteMultipartUpload
    S-->>A: completed object metadata
    A->>S: HEAD/check integrity
    A->>A: Mark UPLOADED/VALIDATING
```

The backend stays in the control path but not the byte path.

## 11. Upload Session Database

Store durable session state:

```text
session_id
user_id / tenant_id
bucket
object_key
upload_id
expected_size
expected_checksum
part_size
status
expires_at
created_at / updated_at
completed_object_version
```

Optionally store uploaded-part manifests on backend; alternatively query/receive the client list and validate against the object store. Never trust another user's upload ID/key.

## 12. Idempotent Initiation

Client can time out after backend creates multipart upload but before receiving response.

Without idempotency, retry creates multiple sessions and orphan parts.

Use:

- Client-provided idempotency key scoped to user/operation
- Unique database constraint
- Return existing active session for same request
- Stable intended object identity

If parameters differ under same idempotency key, reject rather than silently reuse.

## 13. Presigning Part URLs

Two patterns:

- Return URLs for all parts after initiation.
- Generate URLs on demand for part ranges.

All-at-once is simple but can return thousands of long URLs and expire before use. On-demand reduces response size and allows controlled continuation.

Each URL should authorize only:

- Exact bucket/key
- Exact upload ID
- Exact part number
- Short expiration
- Required signed headers/checksum where applicable

## 14. Uploading a Part Twice

In S3, uploading the same part number again for the same upload ID replaces the prior part for that number.

This enables retry, but creates a rule:

- Keep only the ETag/checksum from the successful latest upload for each part number.

Completion with a stale ETag can fail or assemble an unintended manifest if client state is wrong.

## 15. Part Ordering

Parts can be uploaded out of order. Completion lists them and S3 assembles in ascending part-number order.

Example:

```text
network completion order: 3, 1, 4, 2
object byte order:         1, 2, 3, 4
```

The client must map file byte ranges deterministically to part numbers.

## 16. ETag Tracking

For each successful part, persist/retain:

```json
{
  "partNumber": 7,
  "etag": "returned-value"
}
```

The completion request requires the exact part list.

Do not treat the completed multipart object's ETag as a normal MD5 checksum of the entire file.

## 17. Checksums

Integrity can be verified at:

- Each part transfer
- Full completed object
- Application metadata layer

Recommended flow:

1. Choose a supported checksum algorithm at initiation.
2. Upload parts with checksums as required.
3. Complete with correct manifest/full checksum behavior.
4. Validate server response/HEAD metadata.
5. Store expected size/checksum in asset record.

Checksums detect corruption, not malicious content. Virus scanning and content validation are separate.

## 18. Resume Upload

To resume:

1. Load upload session from backend/local state.
2. Verify session owner/status/expiry.
3. Obtain uploaded-part list from durable client/backend or object-store `ListParts` for verification.
4. Upload missing/failed parts.
5. Complete with authoritative part ETags.

The browser's local storage alone is not a reliable source if the user changes device. Backend session state improves cross-reload/device control.

## 19. Pause and Cancel

Pause means stop sending parts while keeping upload active until policy expiry.

Cancel means:

1. Mark session cancelling/aborted idempotently.
2. Stop client tasks.
3. Abort multipart upload.
4. Mark session aborted.

Part requests already in flight can race with abort. Follow provider guidance and cleanup/recheck if necessary.

## 20. Incomplete Upload Cleanup

S3 charges for uploaded parts until completion or abort.

Use two controls:

- Application job aborts expired/cancelled sessions promptly.
- S3 Lifecycle `AbortIncompleteMultipartUpload` removes sessions older than a safety threshold.

The lifecycle rule is a final safety net, not an exact user-session scheduler.

## 21. Completion Idempotency

Completion can time out after S3 assembles the object.

On retry:

1. Check database session status.
2. HEAD the intended key/version and validate size/checksum/session metadata.
3. If correct object already exists, mark/finalize idempotently.
4. Otherwise retry complete if upload still active.
5. Never create a new key/object silently without understanding state.

Completion is a distributed outcome and needs reconciliation.

## 22. Concurrent Complete/Abort Race

Client, expiry job, and user cancellation may race.

Use a session state machine and optimistic version/conditional transitions:

```text
UPLOADING -> COMPLETING -> UPLOADED
UPLOADING -> ABORTING   -> ABORTED
```

Only one transition from `UPLOADING` wins. The loser checks authoritative S3 and DB state before further action.

## 23. Object-Key Collision

If two uploads use the same key:

- One completed object can replace another.
- Versioning may preserve both but current selection can be wrong.

Use unique immutable key containing tenant/asset/upload UUID or content hash. Keep human filename as metadata, not the authoritative key.

## 24. Size Validation

Client-declared size can be false.

Controls:

- Account/user quota before initiation
- Part count/size policy
- Track uploaded bytes where feasible
- HEAD final object and compare expected/allowed size
- Reject/delete/quarantine oversized object
- Rate/concurrency limits

Presigned authorization alone may not enforce every business size rule, so final validation is mandatory.

## 25. Content-Type Validation

Do not trust filename extension or client `Content-Type`.

After upload:

- Inspect magic bytes/content signature.
- Scan malware.
- Decode image/video/document safely.
- Enforce dimensions/duration/page/type constraints.
- Store sanitized derived output under a separate key.
- Quarantine/reject invalid content.

Serve user content from isolated domain to reduce browser-origin risk.

## 26. Upload Processing Pipeline

```mermaid
flowchart LR
    U["Completed raw upload"] --> Q["Processing queue"]
    Q --> V["Virus/content validation"]
    V --> T["Thumbnail/transcode"]
    T --> R["READY metadata"]
    V -. "invalid" .-> X["Quarantine/Delete + REJECTED"]
```

Events may duplicate; workers use asset/session ID and versioned state transitions. The raw object remains private until ready.

## 27. Browser Considerations

- CORS allows required PUT and signed headers.
- Expose response headers such as ETag if client must read them.
- Bound concurrent `Blob.slice()` uploads.
- Avoid holding all parts in memory.
- Retry only failed parts with backoff/jitter.
- Handle URL expiry by requesting fresh URL, not restarting upload.
- Persist progress carefully and verify with backend/S3 after reload.

## 28. Mobile Considerations

- Background execution may stop.
- Networks change between Wi-Fi/cellular.
- Battery and memory are limited.
- File handle/URI may become invalid.
- Concurrency should adapt downward.
- Resume token/session should survive app restart.
- Upload on approved network policy where user chooses.

## 29. Retry Policy

Retry transient part failures:

- Network reset/timeout
- `5xx`
- Rate limiting according to response

Do not blindly retry:

- Invalid/expired signature: request new URL.
- Authorization/session revoked: stop.
- Checksum mismatch: reread/recompute and retry boundedly.
- Invalid part policy: fix client/session.

Use exponential backoff with jitter and cap per-part attempts/time.

## 30. Backpressure and Fairness

At high scale, thousands of users can each start many parallel parts.

Control:

- Per-user/tenant active uploads
- Per-upload concurrency
- Global initiation rate
- Presign request rate
- Storage/KMS quotas
- Daily byte quota
- Priority for paid/interactive workloads

Direct upload protects application bandwidth but not cost or object-store request quotas.

## 31. Security

- Authenticate/authorize initiation and completion.
- Backend generates unpredictable tenant-scoped key.
- Presign exact operation/key/upload ID/part number with short TTL.
- Never accept arbitrary bucket/key from client.
- Keep raw bucket/prefix private.
- Encrypt and restrict KMS key.
- Prevent path/key data leakage.
- Validate content after upload.
- Audit session/complete/abort actions.
- Rate limit and quota to prevent storage-cost abuse.

## 32. Node.js-Style Backend Pseudocode

```js
async function initiateUpload(user, input) {
  validateQuota(user, input.size);

  const session = await db.reserveUpload({
    sessionId: randomUUID(),
    idempotencyKey: input.idempotencyKey,
    userId: user.id,
    objectKey: `tenants/${user.tenantId}/raw/${randomUUID()}`,
    expectedSize: input.size,
    expectedChecksum: input.checksum,
    status: "CREATING"
  });

  if (session.status === "UPLOADING") return session;

  const claimed = await db.claimInitializationLease(session.sessionId);
  if (!claimed) return waitForActiveSession(session.sessionId);

  try {
    const created = await s3.createMultipartUpload({
      bucket: PRIVATE_BUCKET,
      key: session.objectKey,
      checksumAlgorithm: "CRC64NVME",
      contentType: "application/octet-stream",
      metadata: { uploadSessionId: session.sessionId }
    });

    return await db.activateUpload(session.sessionId, created.uploadId);
  } catch (error) {
    await db.releaseInitializationLease(session.sessionId, error);
    throw error;
  }
}
```

`reserveUpload` uses a unique `(userId, idempotencyKey)` constraint and returns the existing compatible session on retry. The database records durable intent before the network call and no database transaction is held while S3 responds.

There is still an unavoidable dual-write gap: the process can crash after S3 creates the multipart upload but before `activateUpload` stores its upload ID. A reconciliation job finds `CREATING`/expired initialization leases, lists matching incomplete uploads by the exact key and expected initiation window, adopts one valid upload, aborts extras, or starts again. The session metadata helps validate a completed object; it should not be assumed to be available in an incomplete-upload listing. The S3 lifecycle rule is the final orphan-cleanup safety net.

## 33. Completion Pseudocode

```js
async function completeUpload(user, sessionId, parts) {
  const session = await db.getUploadForUpdate(sessionId);
  authorizeOwner(user, session);
  assertState(session, ["UPLOADING", "COMPLETING"]);
  validatePartManifest(parts, session.expectedSize);

  const claimed = await db.compareAndSetStatus(
    sessionId,
    "UPLOADING",
    "COMPLETING"
  );
  if (!claimed) return reconcileCompletion(sessionId);

  try {
    await s3.completeMultipartUpload({
      bucket: PRIVATE_BUCKET,
      key: session.objectKey,
      uploadId: session.uploadId,
      parts
    });

    const object = await s3.headObject(PRIVATE_BUCKET, session.objectKey);
    validateCompletedObject(object, session);
    await db.markUploadedAndAddOutboxEvent(
      sessionId,
      object.versionId,
      "UploadCompleted"
    );
  } catch (error) {
    await reconcileCompletion(sessionId, error);
  }
}
```

An outbox relay publishes `UploadCompleted` reliably after the database transaction. Production code also needs exact SDK types, lease timeouts, conditional updates, and product-specific error classification.

## 34. Observability

Track:

- Sessions initiated/completed/aborted/expired
- Completion success rate and duration
- Bytes/parts uploaded
- Part retry/error rate by client/network
- Active and abandoned uploads
- Uploaded-parts storage/cost
- Presign and KMS errors
- Checksum/size/content validation failures
- Orphan S3 uploads/objects
- Processing queue age and ready latency
- Per-tenant usage/quota abuse

## 35. Failure Scenarios

### Initiate succeeds in S3 but DB write fails

Orphan upload ID. Log durable recovery intent if possible; reconciliation lists/aborts stale uploads and lifecycle is safety net.

### DB session exists but client never uploads

Expiry job marks aborted and calls abort; lifecycle eventually cleans remaining parts.

### Part succeeds but response is lost

Retry same part number replaces/reconfirms it, or list parts and continue. Use latest returned ETag.

### Complete succeeds but API times out

HEAD key/version/checksum and finalize DB idempotently rather than starting a second object.

### URL expires halfway

Completed parts remain; backend issues new short-lived URLs for missing parts if session is authorized/active.

### Client lies about parts

Backend validates manifest/session constraints and final object size/checksum before ready.

### Upload is malware

Keep raw object private/quarantined; scan before publishing or generating public URL.

## 36. Advantages

- Resumable large uploads
- Part-level retries
- Parallel throughput
- Direct storage data path
- Better unreliable-network behavior
- Upload can start before full stream is known

## 37. Limitations and New Problems

- Upload-session database/state machine
- Presigned URL management
- Part manifest/ETag/checksum handling
- Incomplete-part storage cost
- Complete/abort/race reconciliation
- Content validation after upload
- Quota/cost abuse despite bypassing app servers

## 38. Common Misconceptions

### "Each part becomes a separate final object"

No. Completion assembles parts into one object.

### "Parts must upload in order"

No. They can upload independently; part numbers define final order.

### "ETag is always MD5"

No. Use explicit supported checksums, especially for multipart/encryption.

### "Abandoned uploads expire automatically immediately"

S3 retains and bills parts until complete/abort; configure lifecycle cleanup.

### "Direct upload removes backend responsibility"

Backend still authorizes, allocates key/session, enforces quota, validates, finalizes, and reconciles.

## 39. Design Checklist

- Maximum/typical file size and client/network types?
- Multipart threshold and dynamic part-size formula?
- Maximum 10,000-part constraint considered?
- Bounded client concurrency/memory?
- Backend proxy or direct presigned upload?
- Durable session/idempotency key/state machine?
- Exact key/upload ID/part-number authorization?
- Part ETag/checksum tracking and full integrity validation?
- Resume across reload/device and URL refresh?
- Complete/abort/expiry races and reconciliation?
- Application abort job plus lifecycle safety net?
- Final size/type/malware validation before READY?
- Per-user bytes, session, and request quotas?
- Event/queue publication made reliable?
- Metrics for abandoned parts, failures, latency, and cost?

## 40. Official References

- [S3 multipart upload overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Abort a multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/abort-mpu.html)
- [S3 Lifecycle incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)

## 41. Interview Summary

Multipart upload divides one large object into numbered independently retriable parts and assembles them only on completion. It improves throughput, pause/resume, and unstable-network recovery, but requires durable upload state, bounded concurrency, exact part ETags/checksums, idempotent completion, and cleanup. In a scalable design, the backend authorizes and stores a pending session, gives short-lived exact presigned part URLs, the client uploads directly, and the backend completes, HEAD-validates, scans, and marks the asset ready. Abort expired sessions and configure lifecycle as a safety net for billed incomplete parts.

## 42. Popular Interview Questions

### 1. Why use multipart upload?

Expected answer points:

- Retry failed chunks, parallel throughput, resume large uploads.
- Avoid restarting/proxying one huge request.

### 2. What are the multipart steps?

Expected answer points:

- Initiate/upload ID, upload numbered parts, complete with part number + ETag list.
- Abort when cancelled/expired.

### 3. How do you choose part size?

Expected answer points:

- File size, maximum part count, retry cost, requests, memory, concurrency.
- Increase part size for very large files; current service limits apply.

### 4. Do parts need to upload in order?

Expected answer points:

- No; upload independently/out of order.
- Final object concatenates ascending part numbers.

### 5. How do you resume an upload?

Expected answer points:

- Persist session/upload ID and successful parts; list/verify parts.
- Refresh URLs, upload missing parts, complete with authoritative manifest.

### 6. What if complete succeeds but response is lost?

Expected answer points:

- Treat as unknown, HEAD/validate object and reconcile session.
- Idempotent finalization, no blind new object.

### 7. How do you clean abandoned multipart uploads?

Expected answer points:

- App expiry/abort job plus S3 lifecycle `AbortIncompleteMultipartUpload` safety net.
- Monitor incomplete storage/cost.

### 8. How do you secure direct multipart upload?

Expected answer points:

- Backend-generated tenant key, owner session, exact short presigned part URLs.
- Quota, final size/checksum/type scan, private raw object.

### 9. How do you verify integrity?

Expected answer points:

- Supported per-part/full-object checksums and final size/HEAD.
- Do not assume multipart ETag is MD5.

### 10. What data should the backend store?

Expected answer points:

- Session/owner/key/upload ID, expected size/checksum, part policy/status/expiry.
- Part manifest or authoritative verification, completed version, processing state.
