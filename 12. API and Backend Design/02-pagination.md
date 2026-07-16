# Pagination

## 1. What Pagination Is

Pagination divides a large ordered collection into bounded responses.

Instead of:

~~~http
GET /orders
~~~

returning millions of records, the client requests a limited page:

~~~http
GET /orders?limit=50&offset=0
~~~

Pagination is both a performance control and a public consistency contract.

## 2. The Problem Before Pagination

An unbounded collection response can cause:

- Large database scans
- High memory use in database, server, gateway, and client
- Long locks or snapshots
- Large network transfer and serialization cost
- Timeouts and retries
- Poor mobile/client experience
- One request consuming unfair capacity

Adding a server timeout does not solve the resource waste. The API must bound the amount of work and data per response.

## 3. Pagination Contract

A complete contract defines:

- Default and maximum page size
- Stable sort order and tie-breaker
- Filtering semantics
- Navigation mechanism
- Whether total count is included
- Behavior when data changes between requests
- Cursor/token expiry and invalid-token behavior
- Empty/end-of-results representation
- Authorization scope

Example response:

~~~json
{
  "items": [],
  "page": {
    "limit": 50,
    "next": "opaque-token",
    "hasMore": true
  }
}
~~~

The next link/token should preserve the original filter and ordering contract.

## 4. Main Pagination Strategies

| Strategy | Request idea | Strength | Main weakness |
|---|---|---|---|
| Page number | `page=5&pageSize=20` | Human-friendly | Deep-page cost and data shift |
| Offset/limit | `offset=80&limit=20` | Simple/random access | Scan/skip cost and duplicates/gaps |
| Cursor/keyset | `after=token&limit=20` | Stable continuation and scale | No cheap arbitrary page jump |
| Time window | `from=t1&to=t2` | Natural for time-series | Boundary/late-event complexity |
| Continuation token | Opaque backend state | Hides storage details | Token lifecycle/vendor coupling |

Cursor pagination has a dedicated chapter because its keyset and token design require deeper treatment.

## 5. Page-Number Pagination

~~~http
GET /products?page=3&pageSize=25
~~~

The server commonly converts this to:

~~~text
offset = (page - 1) x pageSize
~~~

### Advantages

- Familiar to users
- Supports direct page navigation
- Easy to show "page 3 of 20" when count is available

### Disadvantages

- Same database cost as offset for deep pages
- Insertions/deletions shift boundaries
- Total page count can be expensive or stale
- Page number has no meaning without a fixed order/filter

Good for small, relatively stable administrative collections.

## 6. Offset/Limit Pagination

~~~http
GET /orders?limit=50&offset=1000
~~~

Example SQL:

~~~sql
SELECT id, created_at, status, total
FROM orders
WHERE tenant_id = :tenant
ORDER BY created_at DESC, id DESC
LIMIT :limit OFFSET :offset;
~~~

Always use deterministic ordering. `created_at` alone may contain ties, so `id` is the unique tie-breaker.

## 7. Offset Performance at Scale

Many databases still locate or scan skipped rows:

~~~text
offset 0:       locate 50 rows
offset 100,000: locate/skip 100,000, then return 50
~~~

An index matching:

~~~text
(tenant_id, created_at DESC, id DESC)
~~~

can avoid a full sort and table scan, but deep offset still requires walking/skipping index entries in many engines.

Offset pagination is not automatically bad. It is appropriate when:

- Result sets are bounded.
- Deep navigation is rare.
- Random page access is required.
- Data changes slowly.
- Database tests show acceptable cost.

## 8. Data Changes: Duplicates and Gaps

Initial order:

~~~text
[A, B, C, D, E, F]
~~~

Client requests first page of three:

~~~text
[A, B, C]
~~~

New item X is inserted at the front:

~~~text
[X, A, B, C, D, E, F]
~~~

Second request with offset 3 returns:

~~~text
[C, D, E]
~~~

C is duplicated.

If an earlier item is deleted, an item may be skipped. Offset identifies a position in the current result, not a continuation after a stable item.

## 9. Stable Ordering

Every paginated collection needs a total order.

Bad:

~~~sql
ORDER BY created_at DESC
~~~

If multiple rows share the timestamp, the database may choose any tie order.

Good:

~~~sql
ORDER BY created_at DESC, id DESC
~~~

Requirements:

- Sort columns have documented direction and null handling.
- Final tie-breaker is unique and immutable.
- Matching index supports filters and order.
- The same order is used for every page.

Random order must use a stable seed/snapshot if pagination is expected.

## 10. Filters and Sorts

Example:

~~~http
GET /orders?status=PAID&sort=-createdAt&limit=50&offset=0
~~~

Validate an allowlist:

- Supported filter fields and operators
- Sort fields and directions
- Maximum range/window
- Search text length
- Page size

Allowing arbitrary sort/filter combinations creates unpredictable database plans and indexing requirements.

The backend can expose a small product-focused query language rather than translating any client field directly into SQL.

## 11. Maximum Page Size

If the client requests:

~~~http
GET /orders?limit=1000000
~~~

Options:

- Reject with a validation error.
- Clamp to the documented maximum.

Rejecting is explicit and prevents the client from believing one million were requested. Clamping can be convenient but should return the applied limit.

Choose limits from:

- Payload size
- Per-item serialization cost
- Database query cost
- Client usability
- Gateway timeout/response limits
- Fairness and abuse risk

Use a separate export/batch API for complete large datasets.

## 12. Total Count

Response:

~~~json
{
  "items": [],
  "page": {
    "offset": 100,
    "limit": 50,
    "total": 2840193
  }
}
~~~

Exact filtered count can be as expensive as another large query and can change immediately.

Alternatives:

- Omit total
- Return `hasMore`
- Return an approximate count
- Cache/precompute count
- Calculate only when explicitly requested
- Provide count through a separate endpoint

Document whether count is exact, approximate, and from the same snapshot as items.

## 13. Snapshot Consistency

Possible guarantees:

### Live view

Each page queries current data. New/deleted records may change later pages.

### Snapshot view

All pages reflect data as of a fixed snapshot or high-water mark.

Advantages:

- Repeatable export
- No shifting from later inserts

Costs:

- Snapshot storage/transaction lifetime
- Token state and expiry
- Old versions of data may need retention

Interactive feeds often accept live semantics. Financial exports may require snapshot semantics.

## 14. Time-Window Pagination

For logs/events:

~~~http
GET /events?from=2026-07-16T10:00:00Z&to=2026-07-16T11:00:00Z&limit=1000
~~~

Challenges:

- Many events share a timestamp.
- Late events arrive with an earlier event time.
- Boundaries can overlap or omit records.
- Clock skew affects event time.

Use a unique tie-breaker, explicit inclusive/exclusive bounds, and distinguish event time from ingestion/sequence time.

## 15. Navigation Links

A response can provide links:

~~~json
{
  "items": [],
  "links": {
    "self": "/orders?limit=50&offset=100",
    "next": "/orders?limit=50&offset=150",
    "previous": "/orders?limit=50&offset=50"
  }
}
~~~

Advantages:

- Server owns URL construction.
- Client does not reimplement offset/filter rules.
- Contract can evolve internally.

Links must preserve filters, sort, tenant scope, and API version without reflecting untrusted host headers.

## 16. Empty and End Responses

An empty page is normally a successful collection result:

~~~http
200 OK
~~~

~~~json
{
  "items": [],
  "page": {
    "hasMore": false
  }
}
~~~

Do not return 404 merely because a valid collection currently contains no items. Return 404 when the collection parent itself is not found or not visible, according to the authorization policy.

## 17. Authorization and Data Isolation

Apply authorization before pagination:

~~~text
authorized filtered ordered set -> page
~~~

Not:

~~~text
global page -> remove unauthorized records
~~~

Filtering after pagination produces short pages, leaks collection density, and can skip accessible records.

Cursor/token must be scoped to:

- Authenticated principal or tenant
- Collection
- Filter/order
- Version

Never trust client-supplied offset/cursor contents as authorization.

## 18. Caching

First pages of public stable collections may cache well. Deep/live personalized pages often do not.

Cache key must include:

- API version
- Normalized filters and sort
- Page/cursor
- Authorization variation where relevant
- Representation encoding

Offset pages can become stale when insertions shift positions. Cursor pages can still become stale when item contents change.

## 19. Failure and Retry Behavior

GET page requests should be safe to retry, but:

- A live dataset may return changed items.
- Cursor may expire.
- Snapshot may have been released.
- Backend may invalidate unsupported tokens after version retirement.

Use machine-readable errors:

~~~json
{
  "type": "https://api.example.com/problems/invalid-page-token",
  "title": "Invalid page token",
  "status": 400,
  "code": "INVALID_PAGE_TOKEN"
}
~~~

Tell clients whether to restart, reduce page size, or retry later.

## 20. Offset vs Cursor Decision

Use offset/page number when:

- Collection is small/stable.
- Direct page jump is a product requirement.
- Exact page count is useful and affordable.
- Deep-page performance is measured and acceptable.

Use cursor/keyset when:

- Collection is large or frequently changing.
- Sequential next/previous navigation is sufficient.
- Stable continuation and deep traversal matter.
- An index can support keyset predicates.

Use a snapshot/export job when:

- Every record must be processed exactly once from a defined dataset.
- The result is very large.
- Long-running interactive requests are inappropriate.

## 21. Real-World Example

An admin order table initially uses:

~~~http
GET /orders?page=1&pageSize=50
~~~

At 10,000 orders it works well. At 100 million:

- Page 1 remains fast.
- Page 20,000 becomes slow.
- New orders create duplicates between requests.
- Exact count consumes significant database capacity.

Evolution:

1. Keep page-number pagination for small date-bounded admin searches.
2. Require a maximum date range.
3. Add an index matching tenant, filter, sort, and unique ID.
4. Offer cursor pagination for deep browsing.
5. Move complete exports to an asynchronous snapshot job.
6. Return approximate count or omit it on expensive searches.

Each interface uses the pagination behavior that matches its requirement.

## 22. AWS Example

AWS SDKs commonly expose paginator/continuation-token abstractions for service APIs. DynamoDB uses a last-evaluated key style continuation rather than a numeric page.

An application can expose its own opaque token rather than leaking the database-specific token directly, preserving authorization and future storage migration.

## 23. Pagination Checklist

- Every page has a bounded default and maximum size.
- Order is deterministic with a unique immutable tie-breaker.
- Filters/sorts are allowlisted and indexed.
- Offset deep-page cost is measured.
- Duplicate/gap semantics under mutation are documented.
- Total count cost and exactness are explicit.
- Snapshot requirements are decided.
- Authorization occurs before paging.
- Tokens/links preserve filter, order, scope, and version.
- Empty/end behavior is consistent.
- Invalid/expired token errors are actionable.
- Large complete exports use a suitable batch design.

## 24. Popular Interview Questions

1. **Why is pagination necessary?**  
   Expected answer points: bound DB, memory, serialization, network, client, timeout, and fairness cost.
2. **Page-number, offset, and cursor pagination differences?**  
   Expected answer points: UX/random access, skip cost, mutation consistency, sequential continuation.
3. **Why does deep offset become slow?**  
   Expected answer points: database/index must walk or discard skipped rows; matching index helps sort but not all skip cost.
4. **How can offset pagination duplicate an item?**  
   Expected answer points: insertion before next offset shifts positions; repeated boundary item.
5. **Why is deterministic ordering required?**  
   Expected answer points: same row order across requests; ties need unique immutable key; index support.
6. **Should an API always return total count?**  
   Expected answer points: no; exact filtered count may be expensive/stale; hasMore, approximate, cached, separate.
7. **How do you choose page-size limits?**  
   Expected answer points: payload, query/serialization cost, client use, gateway limit, fairness/abuse; default and maximum.
8. **What is snapshot pagination?**  
   Expected answer points: fixed dataset/high-water mark across pages; repeatability versus state/retention/expiry cost.
9. **How should authorization interact with pagination?**  
   Expected answer points: filter authorized set first; tokens scoped; never page globally then remove.
10. **When would you use an async export instead of pagination?**  
    Expected answer points: huge complete dataset, defined snapshot, long processing, object output/status API.
11. **What belongs in a pagination response?**  
    Expected answer points: items, applied limit, next/navigation, hasMore; optional exactness/total; stable contract.
12. **How do filters affect pagination design?**  
    Expected answer points: token/links bind filter and sort; index combinations; validation; changing filter restarts traversal.

