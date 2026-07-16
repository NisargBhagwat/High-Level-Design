# Cursor Pagination

## 1. What Cursor Pagination Is

Cursor pagination returns a bounded ordered result plus an opaque continuation token that tells the server where to continue.

~~~http
GET /orders?limit=50
~~~

~~~json
{
  "items": [],
  "page": {
    "nextCursor": "eyJ2IjoxLC4uLn0",
    "hasMore": true
  }
}
~~~

Next request:

~~~http
GET /orders?limit=50&after=eyJ2IjoxLC4uLn0
~~~

A cursor is not necessarily a database cursor. It is an API continuation contract.

## 2. The Problem It Solves

Offset asks the database to start at a numeric position in the current result. Deep positions can be expensive and shift when records are inserted or deleted.

Cursor/keyset pagination says:

> Continue after the last ordered key I observed.

This usually provides:

- Index-friendly deep traversal
- More stable continuation under new inserts
- Bounded response and database work
- Opaque storage details

New problems:

- Direct jump to page 500 is difficult.
- Token design, expiry, and security are required.
- Backward traversal is more complex.
- Mutable sort keys and cross-shard order require care.

## 3. Keyset Pagination

Suppose order is:

~~~sql
ORDER BY created_at DESC, id DESC
~~~

First page:

~~~sql
SELECT id, created_at, status
FROM orders
WHERE tenant_id = :tenant
ORDER BY created_at DESC, id DESC
LIMIT 51;
~~~

If last returned row is:

~~~text
created_at = 2026-07-16T10:00:00Z
id = ord_700
~~~

Next page:

~~~sql
SELECT id, created_at, status
FROM orders
WHERE tenant_id = :tenant
  AND (
    created_at < :cursor_time
    OR (created_at = :cursor_time AND id < :cursor_id)
  )
ORDER BY created_at DESC, id DESC
LIMIT 51;
~~~

Fetch `limit + 1` rows to determine `hasMore`, then return only `limit`.

## 4. Why the Tie-Breaker Matters

If the cursor contains only `created_at`, hundreds of rows with the same timestamp cannot be positioned uniquely.

Use:

~~~text
(created_at, id)
~~~

Requirements:

- The full sort tuple defines a total order.
- Final key is unique.
- Keys are stable/immutable during traversal.
- The database index matches equality filters and sort tuple.

For ascending order, comparison direction reverses.

## 5. Index Design

For:

~~~sql
WHERE tenant_id = ?
  AND status = ?
ORDER BY created_at DESC, id DESC
~~~

Possible index:

~~~text
(tenant_id, status, created_at DESC, id DESC)
~~~

Index order depends on database engine and supported query patterns.

If the API allows arbitrary filters and sorts, one index cannot efficiently support every combination. Expose a bounded set of product-required orderings.

## 6. Cursor Contents

Conceptual payload:

~~~json
{
  "version": 1,
  "scope": "tenant-42",
  "collection": "orders",
  "sort": "-createdAt,-id",
  "filterHash": "sha256:...",
  "last": {
    "createdAt": "2026-07-16T10:00:00Z",
    "id": "ord_700"
  },
  "snapshot": "2026-07-16T10:05:00Z",
  "expiresAt": "2026-07-16T11:05:00Z"
}
~~~

The client should treat it as an opaque string. The server may encode and authenticate this state or store it server-side and return a random handle.

## 7. Opaque Does Not Mean Secure

Base64 encoding is reversible and does not prevent tampering.

Options:

- Sign token with HMAC.
- Encrypt and authenticate token when contents are sensitive.
- Store cursor state server-side and return an unguessable handle.

On receipt:

1. Parse with size limits.
2. Verify signature/authentication.
3. Check token version and expiry.
4. Bind to authenticated tenant/principal.
5. Validate collection, filter, sort, and API version.
6. Execute a parameterized query.

Never concatenate decoded token values into SQL.

## 8. Stateless vs Stateful Cursor

### Stateless token

Token carries signed continuation state.

**Pros:** no lookup/storage; easy horizontal scale.  
**Cons:** larger token; key rotation/versioning; cannot easily revoke; leaks contents unless encrypted.

### Stateful handle

Server stores state:

~~~text
random_cursor_id -> snapshot/filter/position/owner/expiry
~~~

**Pros:** small token; revocable; can represent database snapshot.  
**Cons:** storage, cleanup, availability, affinity/replication, lookup latency.

Choose based on snapshot needs, sensitivity, token size, and traversal duration.

## 9. Binding Filter and Sort

This is unsafe:

~~~text
first: status=PAID, after=cursor
next:  status=FAILED, after=same-cursor
~~~

The position may have no meaning under a different set/order.

Options:

- Put normalized filter/sort in the signed token.
- Store them behind a stateful cursor.
- Store a canonical filter hash and require matching request parameters.

Changing filters or sort should start a new traversal.

## 10. Live Cursor Semantics

With descending creation order:

1. Client fetches newest page.
2. New records arrive before the first page.
3. Client continues after the old last key.

New records are not inserted into already traversed pages, so the client avoids the common offset duplicate.

However:

- A record deleted before reading is absent.
- A record whose sort key changes can move and duplicate/skip.
- Updates to non-sort fields may appear in their latest state.
- Backdated inserts may appear on later pages.

Cursor pagination improves continuation; it does not automatically create a snapshot.

## 11. Snapshot and High-Water Mark

For "all records as of traversal start," include a high-water mark:

~~~text
WHERE sequence_id <= :snapshot_high_water
  AND sequence_id > :last_seen
ORDER BY sequence_id ASC
~~~

This excludes later records.

For mutable/deleted data, a true database snapshot or versioned history may be needed. Long-lived transactions are often unsafe for APIs because they hold resources and old row versions.

Alternatives:

- Materialized export snapshot
- Change sequence/log offset
- Temporal/versioned table
- Server-side cursor state with bounded TTL

## 12. Mutable Sort Keys

Sorting by mutable `updated_at` or score creates movement.

Example:

- Item appears on page 1.
- Update changes `updated_at`.
- It moves ahead of the cursor.
- It may be missed or repeated depending on direction.

Options:

- Accept and document live-feed semantics.
- Use immutable creation/sequence order.
- Freeze ranking/snapshot.
- Deduplicate by ID on client/consumer.
- Use a search engine point-in-time plus search-after feature.

There is no token trick that makes a changing order immutable.

## 13. Forward and Backward Pagination

Common arguments:

~~~text
first: number of items forward
after: forward cursor
last: number of items backward
before: backward cursor
~~~

Backward query may reverse comparator and database order:

~~~sql
WHERE (created_at, id) > (:cursor_time, :cursor_id)
ORDER BY created_at ASC, id ASC
LIMIT 51;
~~~

Then reverse results before returning to preserve public descending order.

Do not accept ambiguous combinations such as both `after` and `before` unless semantics are explicitly designed.

## 14. Cursor Expiry and Key Rotation

Tokens need bounded lifetime when:

- Snapshot/state is retained temporarily.
- Authorization or filters may change.
- Signing keys rotate.
- Internal schema support is retired.

Return an actionable error:

~~~http
400 Bad Request
Content-Type: application/problem+json
~~~

~~~json
{
  "type": "https://api.example.com/problems/cursor-expired",
  "title": "Cursor expired",
  "status": 400,
  "code": "CURSOR_EXPIRED",
  "restartFrom": "/orders?limit=50"
}
~~~

During signing-key rotation, verify with current and selected previous keys until valid tokens expire.

## 15. Token Versioning

Include an internal token version:

~~~json
{"version": 2}
~~~

It is different from the public API version.

The decoder can:

- Continue reading old token versions for their TTL.
- Migrate decoded state to a new query path.
- Reject unsupported tokens with a restart instruction.

Do not promise that opaque cursors are permanent bookmarks unless the system can support that.

## 16. Sharded and Distributed Collections

A global sorted collection across shards is harder.

Options:

### Query all shards and merge

Cursor carries last key and per-shard continuation.

**Problem:** fan-out cost, large tokens, tail latency.

### Globally sortable key

Use time/sequence plus unique ID and route/query an index organized by that key.

**Problem:** global sequencing or index maintenance.

### Search/index service

Use a distributed search index with point-in-time/search-after semantics.

**Problem:** index freshness and separate capacity.

### Partitioned API

Require tenant, region, category, or time range so one/few partitions are queried.

**Problem:** client cannot request an unrestricted global list.

The HLD should state whether global ordering is truly required.

## 17. Cursor Size and Transport Limits

Tokens travel in URLs and logs:

- Keep them reasonably small.
- Do not include secrets or raw personal data.
- Avoid logging full tokens.
- Respect gateway/proxy URL and header limits.
- Use URL-safe encoding.
- Reject oversized tokens before expensive parsing.

If state becomes large, use a server-side handle.

## 18. Node.js Token Example

This simplified example signs a JSON payload. Production code needs key IDs, canonical serialization, expiry checks, scope validation, size limits, and secret management.

~~~javascript
import crypto from "node:crypto";

function base64url(value) {
  return Buffer.from(value).toString("base64url");
}

export function encodeCursor(payload, secret) {
  const body = base64url(JSON.stringify(payload));
  const signature = crypto
    .createHmac("sha256", secret)
    .update(body)
    .digest("base64url");

  return `${body}.${signature}`;
}

export function decodeCursor(token, secret) {
  const [body, supplied] = token.split(".");
  if (!body || !supplied) throw new Error("INVALID_CURSOR");

  const expected = crypto
    .createHmac("sha256", secret)
    .update(body)
    .digest();
  const actual = Buffer.from(supplied, "base64url");

  if (
    expected.length !== actual.length ||
    !crypto.timingSafeEqual(expected, actual)
  ) {
    throw new Error("INVALID_CURSOR");
  }

  return JSON.parse(Buffer.from(body, "base64url").toString("utf8"));
}
~~~

Signing detects tampering but does not hide payload. Encrypt if confidentiality is required.

## 19. API Response Design

Example:

~~~json
{
  "items": [
    {
      "id": "ord_701",
      "createdAt": "2026-07-16T10:01:00Z"
    }
  ],
  "pageInfo": {
    "hasNextPage": true,
    "hasPreviousPage": false,
    "startCursor": "opaque-start",
    "endCursor": "opaque-end"
  }
}
~~~

Only include fields the API can implement correctly. For example, `hasPreviousPage` may require an extra query or known traversal state.

## 20. AWS Example

DynamoDB returns a `LastEvaluatedKey` that the caller supplies as an exclusive start key. An application-facing API can wrap it in its own signed opaque token that also binds tenant, filter, API version, and expiry.

This avoids exposing table/index details and allows a later storage migration.

## 21. Cursor Checklist

- Public order is deterministic and documented.
- Sort tuple ends in a unique immutable tie-breaker.
- Matching index supports filter and comparison.
- Query uses keyset comparison, not hidden deep offset.
- Token is opaque to clients.
- Token is signed/authenticated or stored behind random handle.
- Principal, collection, filter, sort, and version are bound.
- Expiry, key rotation, and token version are designed.
- Live versus snapshot mutation semantics are explicit.
- Mutable sort-key behavior is accepted or eliminated.
- Forward/backward and end behavior are tested.
- Shard fan-out and global-order cost are addressed.

## 22. Popular Interview Questions

1. **What is cursor pagination?**  
   Expected answer points: opaque continuation after ordered key/state; bounded page; usually keyset query.
2. **Why is cursor pagination faster than deep offset?**  
   Expected answer points: index seeks/continues after key rather than walking and discarding all prior rows.
3. **Why does a cursor need a unique tie-breaker?**  
   Expected answer points: total deterministic order; timestamps/scores tie; avoid missing or repeating equal-key rows.
4. **What should a cursor contain?**  
   Expected answer points: position tuple, filter/sort/scope/version, optional snapshot/expiry; opaque and bounded.
5. **Is Base64 enough to secure a cursor?**  
   Expected answer points: no; reversible and tamperable; HMAC/authenticated encryption or stateful handle.
6. **Stateless versus stateful cursor?**  
   Expected answer points: signed self-contained scale/no lookup versus small/revocable/snapshot handle with storage/cleanup.
7. **Does cursor pagination guarantee no duplicates?**  
   Expected answer points: not always; live mutation/deletion/mutable sort/backdated insert; document or snapshot/deduplicate.
8. **How do you paginate backward?**  
   Expected answer points: before cursor, reverse comparator/order, fetch extra, reverse result for public order.
9. **How do filters interact with cursors?**  
   Expected answer points: bind normalized filter/order; changed query restarts; prevent token reuse in different scope.
10. **How do you implement snapshot pagination?**  
    Expected answer points: high-water mark, versioned data, point-in-time/search snapshot, stateful token; TTL/resource trade-off.
11. **How would you paginate across shards?**  
    Expected answer points: fan-out merge/per-shard positions, global index/key, partition requirement; tail/token/freshness cost.
12. **Why wrap a database continuation token?**  
    Expected answer points: hide storage schema, bind authorization/filter/version, sign/expire, enable backend migration.

