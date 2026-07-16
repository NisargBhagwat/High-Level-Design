# Design a Collaborative Document Editing System

This mock interview designs a cloud document editor with simultaneous typing, optimistic local edits, durable revision history, offline reconnect, presence, comments, permissions, and exports. The core decision is a proven concurrency algorithm: this design uses a server-authoritative ordered operation stream with Operational Transformation (OT), then compares a CRDT alternative.

## 1. Interview Prompt

> Design a collaborative document editor similar to Google Docs. Many users can edit the same document in real time and eventually see the same content.

## 2. Clarifying Conversation

**Candidate:** Is the document plain text or structured rich text?

**Interviewer:** Use structured blocks containing text and formatting. Focus concurrency examples on text insert/delete.

**Candidate:** Must clients edit offline and later merge? How many simultaneous editors?

**Interviewer:** Short offline periods should merge automatically. Up to 100 active editors per document, with rare larger view-only audiences.

**Candidate:** Do we need comments, cursor presence, version history, undo, and permissions?

**Interviewer:** Yes. Presence can be approximate. Content and permissions must be durable/correct.

**Candidate:** What scale?

**Interviewer:** 50 million daily users, one million simultaneous editing clients, 100,000 active documents, and up to two million edit operations/second peak.

**Candidate:** Must edits be peer-to-peer?

**Interviewer:** No. A central service can order operations. Discuss CRDTs and multi-region latency.

## 3. Functional Requirements

- Create/open/read/edit structured documents.
- Apply concurrent inserts, deletes, formatting, block operations, and metadata changes.
- Show optimistic local edits immediately.
- Broadcast transformed/merged operations to collaborators.
- Reconnect and synchronize missed/offline edits.
- Show cursors, selections, presence, and typing indicators.
- Support comments/suggestions anchored to evolving content.
- Support per-document viewer/commenter/editor/owner permissions.
- Maintain version history, named versions, undo/redo, export.
- Handle large documents and up to 100 active editors.

Out of scope: spreadsheet formulas, presentation layout, peer-to-peer federation, and inventing a new OT/CRDT algorithm.

## 4. Non-Functional Requirements

| Requirement | Example target |
|---|---|
| Local typing latency | Immediate optimistic application in client |
| Remote edit latency | p95 below 200 ms within region, p99 below 500 ms |
| Durability | Server-acknowledged operation survives failure policy |
| Convergence | All clients applying accepted operations reach same document state |
| Causality/order | One revision order per document in OT design |
| Availability | Reconnect and sync after gateway/session failure |
| Presence | Best effort and droppable |
| Security | Current edit/read permission, tenant isolation, audit |

## 5. Scale Estimation

~~~text
1 million simultaneous editing clients
x average 2 edit operations/second
= 2 million operations/second peak
~~~

If one operation plus metadata averages 300 bytes:

~~~text
2,000,000 x 300 = 600 MB/second before replication/fanout
~~~

Fanout depends on active collaborators. At average five recipients per operation, gateways deliver about 10 million operation frames/second.

Connection count, hot documents, operation history, snapshot cost, and fanout dominate. The average document is small; a 100-editor hot document has one sequencing owner and concentrated fanout.

## 6. Correctness Goals

### Convergence

All replicas that receive the same accepted logical operations converge to equivalent content.

### Causality preservation

If operation B was created after observing A, every replica applies B with that dependency respected.

### Intention preservation

Transform/merge should preserve what the author intended as reasonably defined, not merely produce any deterministic bytes.

### No lost acknowledged edit

After server acknowledgment according to durability contract, operation can be recovered/replayed.

Deterministic last-write-wins on whole document converges but loses concurrent work; it is not an acceptable collaborative editing algorithm.

## 7. Document Model

Use stable structured node IDs:

~~~text
Document
  Block(block_id, type, attributes)
    Text runs / inline marks
  Comment threads anchored to node/range identity
~~~

Operations:

~~~text
InsertText(block_id, position, text)
DeleteText(block_id, position, length)
AddMark(block_id, range, mark, value)
InsertBlock(parent_id, after_block_id, new_block)
MoveBlock(block_id, new_parent, after_id)
DeleteBlock(block_id)
SetAttribute(node_id, key, value)
~~~

Stable IDs reduce fragile absolute paths. Operation schema and transformation rules are versioned.

## 8. Core Entities

~~~text
Document(document_id, tenant_id, title, current_revision,
         snapshot_ref, state, schema_version, home_shard, version)
Operation(document_id, server_revision, operation_id,
          client_id, client_sequence, base_revision,
          operation_type/payload, actor_id, accepted_at)
Snapshot(document_id, revision, object_ref, checksum, schema_version)
Collaborator(document_id, principal_id, role, version)
ClientSession(session_id, document_id, user/device,
              acknowledged_revision, connection, lease_expiry)
Comment(comment_id, document_id, anchor, state, version)
Presence(document_id, session_id, cursor/selection, ttl)
~~~

## 9. API and WebSocket Protocol

### Open document

~~~http
GET /v1/documents/doc-42?atRevision=latest
~~~

Returns snapshot/current content, revision, schema, permissions, and connection token.

### Client operation frame

~~~json
{
  "type": "OPERATION",
  "documentId": "doc-42",
  "operationId": "device7-991",
  "clientSequence": 991,
  "baseRevision": 781,
  "operation": {
    "type": "InsertText",
    "blockId": "block-8",
    "position": 12,
    "text": "distributed "
  }
}
~~~

### Server accepted frame

~~~json
{
  "type": "OPERATION_ACCEPTED",
  "operationId": "device7-991",
  "serverRevision": 784,
  "transformedOperation": {
    "type": "InsertText",
    "blockId": "block-8",
    "position": 15,
    "text": "distributed "
  }
}
~~~

WebSocket provides low-latency frames. HTTPS/history/snapshot remains recovery path.

## 10. High-Level Architecture

~~~mermaid
flowchart LR
    C["Editor clients"] --> GW["Regional WebSocket gateways"]
    GW --> DIR[("Document session directory")]
    GW --> DS["Document collaboration service"]
    DS --> OWN["Per-document ordered owner/leader"]
    OWN --> OP[("Durable operation log")]
    OP --> FAN["Fanout to active gateways"]
    FAN --> GW
    OP --> SNAP["Snapshot/compaction workers"]
    SNAP --> OBJ[("Snapshot object storage")]
    DS --> ACL[("Document metadata/permissions")]
    DS --> PRES["Ephemeral presence service"]
~~~

One logical owner orders operations for a document. Gateways own sockets; operation log/snapshots own content recovery.

## 11. Why Plain Broadcast Is Incorrect

Initial document:

~~~text
cat
~~~

Alice inserts `X` at position 1. Bob concurrently inserts `Y` at position 1.

If clients apply operations in different arrival order without transformation:

~~~text
Alice might see cYXat
Bob might see cXYat
~~~

They diverge or violate one user's intent. WebSocket broadcast provides transport, not concurrency semantics.

The system needs OT, CRDT, locking, or another proven merge model. Whole-document locking avoids concurrency but harms collaboration/availability.

## 12. Operational Transformation Overview

An OT operation is created against a base revision. Server transforms it against every accepted concurrent operation after that base.

~~~text
incoming op B based on revision 10
server current revision 12 with accepted A11, A12

B' = transform(transform(B, A11), A12)
append B' as revision 13
~~~

Transform functions define pair behavior:

- Insert vs insert at same/different positions
- Insert vs delete
- Delete vs delete overlap
- Formatting vs text change
- Block move/delete/attribute conflict

Tie-breaking uses stable client/operation IDs where intentions are otherwise simultaneous.

Use a mature, tested OT engine for the actual document model.

## 13. OT Example

Initial text at revision 10:

~~~text
hello
~~~

Alice operation A:

~~~text
Insert(position=0, text="big ")
~~~

Bob operation B, also based on revision 10:

~~~text
Insert(position=5, text=" world")
~~~

Server accepts A as revision 11. Transform B against A:

~~~text
B position becomes 5 + length("big ") = 9
~~~

Final:

~~~text
big hello world
~~~

Clients transform incoming operations against their unacknowledged local operations so local cursor/content does not jump incorrectly.

## 14. Client-Side OT State

Client maintains:

- Confirmed server snapshot/revision
- One operation sent but not acknowledged (or controlled pipeline)
- Buffered local operations created afterward
- Current optimistic document

When remote/ack operation arrives, client:

1. Identifies own acknowledgment versus remote op.
2. Transforms remote and pending local operations against each other using protocol rules.
3. Applies transformed remote to local view.
4. Updates base revision.
5. Sends next buffered operation.

Protocol/client/server OT versions must be compatible. A transformation bug is a data-corruption risk and needs property/model tests.

## 15. Server Operation Flow

~~~mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Document owner
    participant L as Durable operation log
    participant F as Collaborator gateways
    C->>G: operation ID, base revision
    G->>O: authenticated command
    O->>O: authorize, dedupe, transform to current
    O->>L: append next revision durably
    L-->>O: committed revision
    O-->>C: accepted transformed operation
    L-->>F: committed operation event
    F-->>C: collaborator operations
~~~

Owner acknowledges after operation append reaches configured durability. Fanout can retry/duplicate; clients deduplicate by revision/operation ID and fill gaps.

## 16. Idempotency and Revision Assignment

Client operation key:

~~~text
(document_id, client_id, client_sequence/operation_id)
~~~

Owner transaction/append condition:

- If operation ID already exists, return original server revision/result.
- Verify base revision is within retained transform history.
- Transform to current revision.
- Assign exactly next revision under document owner/term.
- Append and update current revision.

Lost acknowledgment causes safe retry. A stale old owner cannot append after failover because log accepts only current term/fencing token.

## 17. Persistence, Snapshots, and Compaction

Replaying millions of operations on every open is too slow.

Periodically:

1. Read latest valid snapshot at revision S.
2. Apply operations S+1 through target T.
3. Validate document invariants/checksum.
4. Write immutable snapshot T.
5. Atomically update snapshot pointer after durability.
6. Retain operation history needed for active clients/offline merge/audit policy.

Open reads snapshot plus tail operations. Named/version history can reference snapshots/revision ranges.

Compaction must not remove operations still needed to transform old client edits unless clients beyond a threshold are forced to resync/rebase.

## 18. Offline Reconnect

Client stores:

- Last confirmed revision/snapshot identity
- Ordered local offline operations with stable IDs
- Current optimistic state

Reconnect cases:

### History retained and compatible

Send offline operations based on old revision; server/client OT transforms through intervening accepted operations.

### Too old or schema changed

Fetch current snapshot. Rebase offline changes using supported merge/import logic; if transformation history unavailable or semantic conflict is unsafe, create a recovered copy or explicit conflict UI.

Short offline merge is a requirement; unlimited offline edits across major schema changes need CRDT/local-first design or stronger branch merge semantics.

## 19. CRDT Alternative

A sequence/tree CRDT assigns stable identifiers to inserted elements/nodes and defines commutative merge for concurrent operations.

### Benefits

- Peers can accept operations offline without one central revision at creation.
- Operations can merge in different delivery order and converge under CRDT rules.
- Attractive for local-first/peer-to-peer/multi-writer systems.

### Costs

- Identifier/tombstone/metadata growth and garbage collection.
- Rich-text tree/move/format/undo semantics are complex.
- Causal context and membership/keying still matter.
- Convergence does not automatically guarantee intuitive intention.

For a centralized cloud editor with short offline windows, OT with one document order is defensible. For long offline/masterless collaboration, a proven CRDT may be preferred. Do not hand-roll either.

## 20. OT vs CRDT Decision

| Dimension | Server-authoritative OT | Operation/state CRDT |
|---|---|---|
| Online ordering | Central revision order | Causal/identifier merge; server still may relay |
| Offline | Rebase through retained history | Natural operation merge if metadata retained |
| Operation size | Usually compact positions | Stable IDs/context can be larger |
| Rich schema | Transform pair matrix complex | Data-type/merge semantics complex |
| Tombstones/GC | Operation history compaction | CRDT metadata/tombstone GC challenge |
| Centralized product | Strong fit | Also possible |
| Peer/local-first | Weaker | Stronger fit |

An interview should pick one and trace it end to end, then state the alternative.

## 21. Document Partitioning and Hot Documents

Partition by `document_id`; route all edit commands to one logical owner. Different documents scale independently.

Hot document with 100 editors:

- One owner batches/appends operations while preserving order.
- Gateways aggregate/coalesce cursor events.
- Fanout uses tree/pub-sub to regional gateways rather than owner writing every socket.
- View-only users receive snapshots/deltas from cache/CDN/read replicas, not full editing session.
- Apply operation/size/rate limits and split very large structured docs by block/subdocument only if semantics support it.

Sharding one text document across independent writers creates cross-block move/range/undo complexity. Keep one operation authority unless measured need and structure justify subdivision.

## 22. Multi-Region Collaboration

Clients connect to nearest gateway, but each active document has a home collaboration region/owner.

~~~text
client region -> local gateway -> document home owner -> durable append
                                      -> fanout back to regions
~~~

This adds cross-region edit latency for distant collaborators but preserves one OT order.

Options:

- Dynamically place home near majority of active editors between sessions.
- Regional fanout/presence remains local.
- Migrate owner only with quiesce/term/fencing and operation-log handoff.
- CRDT multi-region acceptance can reduce latency but changes consistency/complexity.

Do not run two unfenced OT revision assigners for one document.

## 23. Presence, Cursor, and Selection

Presence messages contain session/user display info, document revision/context, cursor/selection anchor, typing state, and TTL.

Properties:

- Ephemeral, not operation log.
- Rate-limited/coalesced around 5-20 updates/second maximum depending UX.
- Dropped under backpressure.
- Removed by lease expiry.
- Visible only to authorized active collaborators.

Cursor positions must transform/anchor through edits. Stable node IDs and relative positions are more robust than one absolute document character index.

## 24. Comments and Anchors

Comment anchor references stable block/node plus range/relative positions and creation revision/context.

As edits occur:

- Transform anchor with text operations.
- If anchored text deleted, collapse to nearby position or mark orphaned while retaining quoted context.
- Comment thread state/version is durable and independently permissioned.

Comment create/resolve operations may be part of document operation stream or separate transactional service with ordered events. If separate, snapshot/read model merges by revision/version.

## 25. Undo and Redo

Collaborative undo should undo the user's intention, not blindly remove the last global operation.

Store inverse/context for each local accepted operation or compute semantic inverse:

- Undo insert -> delete the still-existing inserted element range/IDs.
- Undo delete -> reinsert deleted content relative to transformed context.
- Undo formatting -> restore prior mark for intended range.

Transform inverse against subsequent operations. Another user's later edits inside affected content complicate behavior.

Use proven selective-undo support from the chosen OT/CRDT engine and define UX limits.

## 26. Permissions and Revocation

Roles: owner, editor, commenter, viewer.

At connection:

- Authenticate and authorize document.
- Issue short-lived session capability tied to user/document/role/version.

At every edit/comment command:

- Gateway/owner verifies session and current-enough permission version.
- Sensitive revocation event closes/downgrades active sessions quickly.
- Owner performs authoritative check on stale/missing version.

Previously received document bytes cannot be recalled. Revocation prevents future access/edits and invalidates share links/tokens.

## 27. Version History and Restore

History UI maps revisions to time/author/change summaries and snapshots. A restore should create a new operation/version representing desired old content, not delete all later audit history.

~~~text
revision 100 current
restore content from revision 70
-> revision 101 RESTORE_FROM(70) / structured replacement operation
~~~

Large replacement needs size/rate controls and can be represented by snapshot switch with retained lineage under document owner transaction.

Named versions pin snapshot/history retention.

## 28. Large Documents

Controls:

- Structured block tree and block-level incremental rendering.
- Lazy load distant sections/media.
- Snapshot compression and operation batching.
- Maximum document/node/operation/paste sizes.
- Split embedded files/images into object storage.
- Background spellcheck/index/export uses snapshots, not locks live editor.
- Rebase/compact operation history.

One huge paste should be one bounded batch operation/object reference where possible, not a million individual character operations.

## 29. Export and Derived Processing

Export request specifies document revision and format. Worker reads immutable snapshot+tail at that revision, renders asynchronously, stores result, and returns status/download capability.

Spellcheck/search/index/preview consumers process versioned snapshots/operations and may lag. They never write content bypassing operation authority.

Derived results include revision so client discards suggestions for stale text.

## 30. Backpressure and Slow Clients

Each connection has bounded outbound operation/presence queue.

If slow:

1. Drop/coalesce presence/cursor first.
2. Batch consecutive compatible operations.
3. Send `RESYNC_REQUIRED` when operation gap/buffer exceeds bound.
4. Disconnect; client fetches snapshot+tail and rebases pending local edits.

Never drop accepted content operations silently while pretending client is current. A revision gap is detectable and repairable.

## 31. Security and Privacy

- Authenticate users/devices/services and authorize document/tenant on every operation/read.
- High-entropy share links with role, expiry, domain/auth restrictions, revocation.
- Encrypt transit/storage; customer-managed/client-side keys if requirements justify trade-offs.
- Sanitize pasted/imported/exported rich content and URLs; sandbox converters.
- Prevent IDOR, cross-tenant cache/pub-sub leakage, and session-token replay.
- Rate-limit connection, operation, paste, comment, export, and sharing abuse.
- Audit permission, share, restore, export, admin access, and deletion.
- Minimize document text in logs/traces; operation payload is sensitive.
- Retention/deletion across snapshots, logs, search, exports, backups according to policy.

End-to-end/client-side encryption limits server OT, indexing, moderation, export, and recovery unless clients/secure execution perform them.

## 32. Reliability and Recovery

- Operation log replicated across zones and acknowledged by durability policy.
- Snapshot immutable/checksummed and reconstructable from prior snapshot+log.
- Owner failover uses consensus term/fencing and resumes next revision.
- Gateways reconnect clients and detect revision gaps.
- Idempotent operation IDs handle lost acknowledgments/replay.
- Periodic snapshot/log checksum and document invariant verification.
- Repair/quarantine path for transformation/schema bug; never silently discard operation.
- Backup metadata/snapshots/log and test point-in-time restore into new lineage.

Presence loss is acceptable; acknowledged content loss is not.

## 33. Observability and SLOs

- Active connections/editors/documents and hot-document distribution
- Local-submit to server-ack and commit-to-remote-delivery p50/p95/p99
- Operation transform count/latency by base-revision gap/type
- Duplicate/rejected/stale/invalid operation rate
- Revision gap/resync/offline-rebase/conflict rate
- Owner routing/migration/failover time
- Operation-log lag/durability and snapshot age/build failure
- Gateway outbound buffer/drop/disconnect
- Presence staleness
- Permission revocation propagation
- Document divergence/invariant/checksum failures (critical)

Synthetic test opens two clients, performs concurrent edits, disconnects/reconnects, and verifies identical final revision/content.

## 34. AWS Mapping Example

- Route 53/Global Accelerator and regional WebSocket gateways on API Gateway/ECS/EKS/EC2 after connection-scale testing
- DynamoDB/Aurora or a consensus-backed partitioned log/store for document metadata, operation IDs, revisions, and permissions
- MSK/Kinesis for committed operation fanout/derived consumers, while authoritative revision append remains correctly ordered
- ElastiCache for ephemeral session/presence routing
- S3 for immutable snapshots, exports, and embedded media
- SQS/EventBridge/Step Functions for snapshot/export/index workflows
- KMS/IAM/WAF/CloudWatch/OpenTelemetry for security and operations

Use a mature OT/CRDT library/engine rather than implementing transformation pairs from scratch.

## 35. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Client retries after lost ack | Operation ID returns same server revision/result |
| Two users insert concurrently | Owner transforms/ordered append; clients transform pending operations and converge |
| Gateway dies | Clients reconnect, fetch missing revisions/snapshot, resend unacked IDs |
| Slow client misses many ops | Detect gap, resync snapshot+tail, rebase pending local operations |
| Document owner fails | Higher-term fenced owner continues next revision from durable log |
| Snapshot worker fails | Operation log remains source; retry idempotently, old snapshot still valid |
| Permission revoked mid-session | Revocation version closes/downgrades connection; subsequent edits rejected |
| Offline client is older than retained transform history | Current snapshot and explicit rebase/recovered copy/conflict path |
| Presence service fails | Editing continues; cursors disappear/stale then recover |
| Bad operation/schema crashes parser | Validate/quarantine, preserve raw op/history, stop affected doc rather than corrupt |

## 36. Common Interview Mistakes

- Saying WebSockets solve concurrent editing
- Whole-document last-write-wins
- Naming OT/CRDT without an operation flow/example
- Two independent regional revision leaders
- Acknowledging operation before durable append
- No client operation ID or revision-gap repair
- Dropping content ops for slow clients without resync marker
- Infinite operation replay with no snapshots/compaction
- Compaction removes history needed by offline clients silently
- Presence stored as durable document history
- Absolute cursor/comment offsets with no transformation
- Global undo instead of per-user intention-aware undo
- Hand-writing an unproven rich-text CRDT/OT in interview implementation

## 37. Five-Minute Interview Answer

> I choose server-authoritative OT for this centralized product. Documents are structured stable-ID block trees. Clients apply edits optimistically and send a stable operation ID plus base revision through WebSocket. One logical home owner per document reauthorizes, deduplicates, transforms the operation through accepted revisions since its base, appends the next revision durably under a fencing term, then acknowledges and fans out. Clients transform remote operations against their unacknowledged local buffer and repair revision gaps.
>
> The operation log is authoritative history; immutable snapshots every bounded operation/size interval make opens fast. Opening reads snapshot plus tail. Short offline edits rebase through retained history; clients older than transform/schema retention fetch current snapshot and use explicit merge/recovered-copy behavior. A CRDT is a valid alternative for long offline/peer multi-writer needs, trading stable identifiers/tombstones/GC and rich-text semantics for order-independent merge. I use a proven engine either way.
>
> Regional gateways own sockets/presence, while document edits route to one home region; presence/cursors are TTL-based and droppable. Slow clients drop presence then receive resync-required, never silent content loss. Permissions are versioned and rechecked; revocation closes sessions. I monitor ack/fanout latency, transform gap/cost, revision gaps/resync, owner failover, snapshot age, hot docs, buffer pressure, permission propagation, and any divergence/invariant failure.

## 38. Design Checklist

- Document structure, offline window, editor count, history, comments, permissions clarified
- Operation/fanout/connection scale estimated
- Convergence, causality, intention, acknowledgment semantics stated
- Chosen OT model plus concrete transform example explained
- Client pending-buffer and server ordered owner flow traced
- Idempotent operation/revision/fencing and lost-ack handling covered
- Snapshot/compaction/history retention and open path designed
- Offline rebase/too-old conflict behavior explicit
- OT versus CRDT trade-off included
- Hot document, regional home, presence, cursor/comment anchors, undo handled
- Backpressure/resync, security, observability, and recovery covered

## 39. Popular Interview Questions

1. **Why are WebSockets insufficient for collaborative editing?**  
   Expected answer points: transport only; concurrent position-dependent operations arrive in different orders and need OT/CRDT/locking convergence semantics.
2. **What is Operational Transformation?**  
   Expected answer points: operation against base revision transformed through concurrent accepted ops; one document order, pair rules, client pending transform.
3. **How would you demonstrate OT with an example?**  
   Expected answer points: concurrent insert shifts later position; server accepts one, transforms second, both clients transform pending/remote and converge.
4. **OT versus CRDT?**  
   Expected answer points: central ordered compact positions/rebase history versus identifier/causal merge/offline flexibility; both rich-text complex, CRDT metadata/GC.
5. **When does server acknowledge an edit?**  
   Expected answer points: after authorized deduplicated transformed operation durably appends with revision under current owner term, before every client receives.
6. **How do you handle lost acknowledgments?**  
   Expected answer points: stable client operation ID/sequence; retry returns original server revision/result; payload mismatch conflict.
7. **How do clients reconnect?**  
   Expected answer points: last confirmed revision, fetch snapshot/tail/gaps, dedupe, resend unacked, transform/rebase pending offline ops.
8. **Why use snapshots?**  
   Expected answer points: bound replay/open latency, immutable revision/checksum, build from snapshot+tail, retain operation history for offline/audit policy.
9. **How do you partition documents?**  
   Expected answer points: document ID to one logical owner; independent scale, hot doc batches/fanout tree; subdivision only with structural semantics.
10. **How do multiple regions work?**  
    Expected answer points: nearest gateways, document home owner for OT order, regional fanout, owner migration/failover with quiesce/term/fencing; CRDT alternative.
11. **How do cursor and comments survive edits?**  
    Expected answer points: stable node/relative anchors transformed with operations; deleted content collapse/orphan with quoted context; not absolute global offset only.
12. **How does collaborative undo work?**  
    Expected answer points: selective per-user semantic inverse transformed against later ops; not last global operation; proven engine support.
13. **How do you handle slow clients?**  
    Expected answer points: bounded queue, drop/coalesce presence, batch ops, resync-required/disconnect, snapshot+tail; never silent content op loss.
14. **What happens when permission is revoked?**  
    Expected answer points: versioned ACL/revocation event, close/downgrade sessions, authoritative check on command, prior bytes cannot be recalled.
15. **How do you test convergence?**  
    Expected answer points: property/model tests over concurrent operation permutations, multi-client simulation, offline/reconnect/failover/schema, compare revision/content/invariants.
