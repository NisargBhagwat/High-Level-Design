# Read-Your-Writes Consistency

## 1. Definition

Read-your-writes (RYW) consistency is a client/session guarantee:

> After a client successfully writes version `V`, that same client will not later read a version older than `V`.

Other clients may temporarily see older data.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Write API
    participant R as Read API
    participant S as Replicated store

    U->>W: Change display name
    W->>S: Commit version 42
    S-->>W: Success, version 42
    W-->>U: Success, version 42
    U->>R: Read profile; minimum version=42
    R->>S: Read version >=42
    S-->>R: Version 42 or later
    R-->>U: Updated profile
```

## 2. The Problem It Solves

Without RYW:

1. A write goes to the leader.
2. The response says success.
3. The user refreshes immediately.
4. The read goes to a lagging replica or cache.
5. The user's update appears to have disappeared.

This damages user trust even if replicas converge seconds later.

RYW provides intuitive behavior to the writer without forcing globally strong reads for everyone.

## 3. RYW Versus Strong Consistency

| Property | Read-your-writes | Linearizable strong consistency |
|---|---|---|
| Scope | One client/session | All clients for protected scope |
| Own completed write visible | Yes | Yes |
| Other client's latest write visible | Not required | Required if completed before read |
| Coordination cost | Often moderate | Usually higher |
| Good for | User experience | Global invariants and latest-value decisions |

RYW is not a substitute for strong consistency when one client's decision depends on another client's latest write.

## 4. RYW Versus Monotonic Reads

- **RYW:** protects versions written by the client.
- **Monotonic reads:** protects any version already observed by the client.

Example:

- User did not write order status `SHIPPED`, but saw it.
- A later read should not show `PROCESSING`.
- That requires monotonic reads, not only RYW.

Systems often combine both as session consistency.

## 5. Implementation 1: Read From the Leader

After a write, route that user's reads to the leader.

```mermaid
flowchart LR
    U["User"] --> API["API"]
    API --> L[("Leader")]
    L -. "Async replication" .-> F[("Follower")]
    API -->|"Normal stale reads"| F
    API -->|"Writer reads"| L
```

### Advantages

- Simple correctness model
- Leader already has committed writes
- No session-version protocol required

### Disadvantages

- Leader read load increases.
- Remote users pay leader-region latency.
- Routing must know which data/leader handled the write.
- Failover must update routing safely.

Use this for low write rates or a short post-write window.

## 6. Implementation 2: Sticky Session or Replica Affinity

Route the client to the same replica/session coordinator that accepted or observed the write.

Advantages:

- Low routing complexity in some topologies
- Better locality

Disadvantages:

- Load imbalance
- Session state loss after failover
- Same replica may not accept writes in leader-follower systems
- Multiple devices or regions break simple affinity
- Affinity alone does not prove the replica is current

Sticky routing is an optimization, not a complete guarantee unless version progress is enforced.

## 7. Implementation 3: Version or Session Token

The write response returns a version, logical timestamp, or log position.

```http
HTTP/1.1 200 OK
ETag: "profile-42"
X-Commit-Version: 42

{"name":"Asha","version":42}
```

The client sends the minimum acceptable version on subsequent reads:

```http
GET /profiles/123
X-Min-Version: 42
```

The read service:

1. Selects a replica.
2. Checks its applied version.
3. Serves if `applied_version >= 42`.
4. Otherwise waits briefly, routes to a fresher replica/leader, or returns a retryable response.

### Advantages

- Works across stateless application servers.
- Allows any sufficiently current replica.
- Makes the guarantee explicit.

### New Problems

- Client/gateway must preserve the token.
- Versions need a comparable scope.
- Waiting can increase tail latency.
- Multi-key reads may need multiple partition versions.

## 8. Implementation 4: Time-Bounded Primary Routing

After a write, mark the user/session as "read primary until time T."

Example:

```text
profile written at 10:00:00
route profile reads to leader until 10:00:05
```

Benefits:

- Easy to add to existing systems.
- Avoids passing exact storage versions.

Problems:

- It assumes replication catches up within the window.
- A lag spike can violate RYW after the window ends.
- A long window wastes leader capacity.
- Wall-clock timestamps and multiple services complicate behavior.

This is a practical heuristic, not a formal guarantee unless backed by a proven lag bound.

## 9. Implementation 5: Write-Through Response and Client Overlay

Return the committed object and let the client display it while background replicas catch up.

For lists or feeds, the client can temporarily overlay the newly created item on top of stale query results.

Advantages:

- Immediate UX
- Reduces repeated reads

Problems:

- Another device may not have the overlay.
- Server validation or later transformation may differ.
- It is UI behavior, not a storage consistency guarantee.

Use it with server-side RYW where correctness matters.

## 10. Caches Complicate RYW

Even if the database path is correct, an old cache entry can hide the write.

Strategies:

- Invalidate/update the cache after source commit.
- Bypass cache when a minimum-version token is present.
- Store a source version with each cache entry.
- Reject cached value if `cache.version < session.min_version`.
- Cache immutable data by versioned key.

```text
session minimum version = 42
cache entry version = 40
decision = bypass cache and fetch version >= 42
```

## 11. CDN and Browser Cache Effects

RYW can fail before the request reaches the service:

- Browser serves cached response.
- CDN edge serves stale profile page.
- Service worker returns old data.
- API gateway caches GET response.

Use appropriate cache-control, user-specific cache keys, versioned URLs, invalidation, or bypass on session-version requests.

Never place private user state in a shared cache without correct authorization-aware keys and headers.

## 12. Multiple Devices and Sessions

If a user writes on phone and reads on laptop, a token stored only on the phone does not help.

Options:

- RYW is defined per session only; document that limitation.
- Store the user's last-known version in server-side session state.
- Include version in a user/account metadata record.
- Route all user-owned data to a home region.
- Use globally strong reads for workflows requiring cross-device immediacy.

Increasing scope from session to user increases coordination and state management.

## 13. Multiple Partitions

A page may read data from several partitions:

```text
profile partition version >= 42
settings partition version >= 17
posts partition version >= 105
```

One scalar token may not represent all dependencies.

Options:

- Carry a map/vector of partition positions.
- Define RYW only for the resource just written.
- Build a materialized user view with one version.
- Route composite read to the authoritative service.

The consistency scope must match the API promise.

## 14. Failover and Version Tokens

After leader failover, a token may refer to a write the new leader does not contain if acknowledged writes were not durably replicated.

Then the system cannot honestly satisfy RYW.

Possible behaviors:

- Block until the version is recovered.
- Return an explicit consistency/unavailable error.
- Fail over only to a replica containing all committed versions.
- Admit potential acknowledged-write loss in the durability contract.

RYW depends on write durability, not only read routing.

## 15. Timeout Before Write Response

If the client never received success, should RYW apply?

The operation may have committed. Use:

- Idempotency key
- Operation status endpoint
- Retry with the same key
- Response containing the original result/version

After resolving the operation as successful, the returned version becomes the client's minimum.

## 16. Security and Authorization

RYW is useful but insufficient for security-critical state.

Example: administrator revokes a user's role.

- The revoked user is not necessarily the writer.
- Their session can still read an old permission version.
- Global or bounded revocation behavior is required.

Use authoritative policy checks, short token lifetimes, policy epochs, or push invalidation depending on the risk. Do not rely on per-writer consistency for access control.

## 17. Example: Profile Update

Design:

1. `PUT /me/profile` writes to leader.
2. Database returns commit version `781`.
3. API returns profile and `X-Min-Version: 781`.
4. Client stores token for profile resource.
5. `GET /me/profile` sends token.
6. Gateway bypasses stale cache.
7. Read service uses any replica at version `>=781`, otherwise routes to leader.

Other users can read local replicas and briefly see the prior profile.

## 18. Example: User Creates a Post

The post store may commit before timeline fan-out finishes.

RYW options:

- Direct `GET /posts/{id}` reads authoritative post store.
- The user's timeline overlays their newly created post.
- Timeline query merges pending own-post IDs with asynchronous feed results.
- Response marks distribution status if needed.

RYW for the post does not mean every follower's feed already includes it.

## 19. Observability

Track:

- Reads carrying minimum-version tokens
- Percentage served locally versus routed to leader
- Wait time for replica catch-up
- Token-too-new/unavailable errors
- Replica applied positions
- Cache bypasses caused by version
- RYW violations detected by synthetic tests
- Failover behavior for previously acknowledged versions

The user-facing guarantee should have a measurable implementation.

## 20. Failure Scenarios

### Request Switches Regions

New region is behind.

Solution: carry version token and route/wait instead of trusting locality.

### Cache Invalidation Is Lost

Old cached profile remains.

Solution: version cache entries and bypass when session minimum is newer.

### Client Drops Token

Read becomes ordinary stale read.

Solution: gateway/server-side session propagation for clients that cannot manage tokens.

### Replica Never Reaches Version

Possible stale promotion or lost write.

Solution: alert, route to authoritative node, and do not wait forever.

### Token Grows Across Partitions

Session vector becomes large.

Solution: scope guarantees by resource/domain or compress into server-side session state.

## 21. Common Misconceptions

### "Sticky sessions always provide RYW"

Only if the selected node has the write and remains authoritative/current.

### "Invalidating the cache guarantees RYW"

Invalidation can race or fail. Versions or authoritative reads give a stronger contract.

### "RYW gives everyone the latest data"

No. It normally applies only to the writer's session.

### "A five-second primary window is guaranteed"

Only if replication lag is strictly bounded below five seconds in all relevant failures.

### "RYW protects inventory decisions"

Not when another client's latest reservation matters. Use strong authoritative consistency.

## 22. Design Guidelines

- Define whether the guarantee is per request, session, user, device, or account.
- Return a storage version or commit token from writes.
- Propagate the token through gateways and stateless services.
- Make caches version-aware or bypass them.
- Use bounded waits and deterministic fallback routing.
- Preserve committed versions across failover.
- Combine RYW with monotonic reads for coherent sessions.
- Do not use RYW as the only protection for global invariants or authorization.
- Test region switching, cache races, failover, and token loss.

## 23. AWS Example Without Product Dependence

A profile service may write to an authoritative database node, return a commit/version marker, and serve later requests from an AWS read replica only after its replication position reaches that marker. A stale cache entry is bypassed. The guarantee comes from version-aware routing, not from the managed service name.

## 24. Interview Summary

- RYW ensures a client never reads a version older than its own successful write.
- It is normally a session/client guarantee, not global strong consistency.
- Implement with leader reads, version tokens, sufficiently current replicas, or carefully scoped affinity.
- Version tokens are stronger than fixed time-window heuristics.
- Caches, CDNs, multiple devices, partitions, and failover all affect the guarantee.
- RYW does not protect decisions that depend on another client's latest update.
- Combine it with monotonic reads and durable commit semantics for a coherent session.

## 25. Popular Interview Questions

### 1. What is read-your-writes consistency?

Expected answer points:

- After successful write version `V`, the same client reads version `V` or later.
- Other clients may still see stale data.
- It is a session guarantee.

### 2. How is RYW different from strong consistency?

Expected answer points:

- RYW protects only the writer/session.
- Linearizability constrains all clients in real time.
- RYW usually needs less coordination.

### 3. How do you implement RYW with read replicas?

Expected answer points:

- Return a commit/log version.
- Read only from a replica that has reached it, or wait/route to leader.
- Use bounded timeout and fallback.

### 4. Are sticky sessions enough?

Expected answer points:

- Not automatically.
- The node must contain and preserve the required version.
- Failover, multi-device access, and replica lag break simple affinity.

### 5. How does caching affect RYW?

Expected answer points:

- Stale cache may hide the write.
- Version entries, invalidate/update after commit, or bypass based on minimum version.

### 6. What happens after failover?

Expected answer points:

- New leader must contain acknowledged version.
- Otherwise RYW cannot be satisfied honestly.
- Quorum durability and safe promotion are prerequisites.

### 7. How do you support RYW across devices?

Expected answer points:

- Move minimum-version state from device to account/server session, use home-region routing, or stronger reads.
- Clarify the promised scope.

### 8. What is the difference between RYW and monotonic reads?

Expected answer points:

- RYW covers own writes.
- Monotonic reads cover every version already observed.
- They are complementary session guarantees.

### 9. Can a fixed primary-routing window guarantee RYW?

Expected answer points:

- Only with a strict replication-lag bound.
- Otherwise it is a heuristic.
- Version-aware routing is more precise.

### 10. Is RYW enough for an inventory service?

Expected answer points:

- No for reservation decisions involving concurrent users.
- Use atomic authoritative conditional writes.
- RYW remains useful for showing the requester their reservation.

