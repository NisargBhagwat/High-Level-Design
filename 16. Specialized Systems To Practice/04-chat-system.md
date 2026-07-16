# Design a Real-Time Chat System

This mock interview designs a chat platform with one-to-one and group conversations, multi-device synchronization, offline history, presence, delivery/read receipts, attachments, and push notifications. The core reasoning concerns long-lived connections, per-conversation ordering, durable message acceptance, fanout, reconnect synchronization, and hot groups.

## 1. Interview Prompt

> Design a chat system similar to WhatsApp, Messenger, or Slack. Users should exchange messages in real time and retrieve history when they reconnect.

## 2. Clarifying Conversation

**Candidate:** Should I support one-to-one chat, ordinary groups, and extremely large broadcast channels?

**Interviewer:** Support one-to-one and groups up to 1,000 members. Discuss what changes for groups with millions of followers.

**Candidate:** Are delivery and read receipts required? How strong is ordering?

**Interviewer:** Yes. Messages in one conversation should appear in server-accepted order. No global order is needed.

**Candidate:** Must users be online on several devices, and should offline devices synchronize history?

**Interviewer:** Yes, up to five devices. Store history for one year.

**Candidate:** Do we require end-to-end encryption?

**Interviewer:** Discuss how it changes the design, but first build server-readable messaging.

**Candidate:** What scale?

**Interviewer:** 100 million daily active users, 20 million concurrent connections, and 5 billion messages per day.

## 3. Functional Requirements

- Create one-to-one and group conversations.
- Send text messages and attachment references.
- Deliver messages in near real time to online member devices.
- Store and paginate conversation history.
- Support offline reconnect/catch-up.
- Support sent, server-accepted, delivered-to-device, and read receipts.
- Show best-effort presence and typing indicators.
- Add/remove members with authorization and membership history.
- Edit/delete messages according to product policy.
- Trigger push notification for eligible offline users.

Out of scope initially: voice/video calls, full-text search, bots/workflows, federation between companies, and complete E2EE key protocol.

## 4. Non-Functional Requirements

| Requirement | Example target |
|---|---|
| Message acceptance | p99 below 200 ms in home region |
| Online delivery | p99 below 500 ms under healthy conditions |
| Durability | Server-accepted message survives zone/process failure |
| Ordering | Total order within a conversation, not globally |
| Availability | Continue across gateway/zone failure; reconnect safely |
| Consistency | Membership/authorization stronger than presence/typing |
| Scale | 20 million sockets, 5 billion messages/day |
| Privacy | Access-controlled history and minimized metadata |

## 5. Scale Estimation

~~~text
5 billion messages/day
5,000,000,000 / 86,400 ~= 58,000 messages/second average
assume 8x peak             ~= 460,000 messages/second peak
~~~

If the average durable message record is 1 KB:

~~~text
5 TB/day logical message data
x 365 days ~= 1.8 PB/year before replication/index/storage overhead
~~~

Fanout is larger than message creation. If an average message has three recipient devices online/offline:

~~~text
about 15 billion device-delivery tasks/day
~~~

Twenty million open sockets also drive memory and file descriptors. At 50,000 sockets per gateway, roughly 400 gateways are required before failover/headroom.

## 6. Message and Receipt Semantics

Use precise states:

~~~text
client-created: device generated client_message_id
server-accepted: durable message_id + conversation sequence assigned
delivered: at least one/all target devices acknowledged, product-defined
read: recipient user/device advanced read cursor past sequence
~~~

The sender seeing one check mark should not be described as "delivered" unless the product contract says so.

Exactly-once transport is not required. The logical message is created once through idempotency; delivery tasks and socket frames may repeat.

## 7. Core Entities

~~~text
User(user_id, profile_version, status)
Device(device_id, user_id, push_token_ref, key_metadata, last_seen)
Conversation(conversation_id, type, home_shard, created_at, version)
Membership(conversation_id, user_id, role, joined_seq, left_seq, version)
Message(conversation_id, seq, message_id, sender_user_id,
        sender_device_id, client_message_id, payload_ref,
        created_at, type, state)
DeviceCursor(device_id, conversation_id, delivered_seq, read_seq)
Connection(connection_id, user_id, device_id, gateway_id, lease_expiry)
~~~

Membership history matters: a user may be allowed to see messages only after `joined_seq` and before `left_seq`.

## 8. Client Protocol

Use HTTPS for authentication, conversation management, and history. Use WebSocket for bidirectional low-latency frames.

Send frame:

~~~json
{
  "type": "SEND_MESSAGE",
  "requestId": "r-77",
  "conversationId": "c-42",
  "clientMessageId": "device9-18291",
  "payload": {"kind": "TEXT", "text": "Hello"}
}
~~~

Server acknowledgement:

~~~json
{
  "type": "MESSAGE_ACCEPTED",
  "requestId": "r-77",
  "clientMessageId": "device9-18291",
  "messageId": "m-991",
  "conversationId": "c-42",
  "sequence": 781
}
~~~

Delivery frame contains the same stable identifiers. Client acknowledges highest contiguous sequence or explicit message IDs according to protocol.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    C["Mobile/web clients"] --> LB["Global and regional load balancing"]
    LB --> GW["WebSocket gateways"]
    GW --> SD[("Connection/session directory")]
    GW --> MS["Message service"]
    MS --> MEM[("Conversation/membership store")]
    MS --> LOG["Partitioned conversation log"]
    LOG --> STORE[("Message history store")]
    LOG --> F["Fanout/delivery workers"]
    F --> GW
    F --> PUSH["Offline push adapter"]
    GW --> PRES["Presence service"]
~~~

WebSocket gateways manage connections and backpressure. Message service validates/commits. The conversation log decouples durable acceptance from device fanout.

**Trade-off:** persistent WebSockets provide low-latency bidirectional delivery, but create connection ownership, heartbeat, backpressure, reconnect, and regional routing state. Durable history remains separate so a lost gateway never means a lost message.

## 10. Connection Establishment

1. Client obtains/refreshes authentication token through HTTPS.
2. Client opens `wss` connection to nearest healthy gateway.
3. Gateway authenticates user/device and validates token revocation policy.
4. Gateway registers `(user, device, connection, gateway)` with lease.
5. Client sends its per-conversation sync cursors or a global inbox cursor.
6. Server sends missed events/history pages.
7. Heartbeats renew connection and detect half-open sockets.

The connection directory is soft state. Gateway owns the live socket; directory entries expire if heartbeat/lease stops.

Sticky routing can reduce directory lookups but cannot replace reconnect handling when a gateway fails.

## 11. Send Message Flow

~~~mermaid
sequenceDiagram
    participant C as Sender device
    participant G as WebSocket gateway
    participant M as Message service
    participant D as Durable conversation log/store
    participant F as Fanout workers
    participant R as Recipient gateways
    C->>G: SEND_MESSAGE(client_message_id)
    G->>M: Authenticated send command
    M->>M: Check membership, limits, payload
    M->>D: Conditional dedupe + assign seq + commit
    D-->>M: message_id, sequence
    M-->>C: MESSAGE_ACCEPTED
    D-->>F: Committed message event
    F->>R: Device delivery tasks
    R-->>F: Delivery acknowledgements/events
~~~

The server acknowledges only after durable commit according to the selected replication policy. Online fanout can happen immediately after the committed log event.

## 12. Idempotent Message Creation

Mobile networks often lose acknowledgements. The sender retries the same `client_message_id`.

Uniqueness scope:

~~~text
(sender_device_id, client_message_id)
~~~

In the same transactional/partition operation:

- Check/insert dedupe key.
- Assign conversation sequence.
- Store message.
- Return existing outcome for duplicate retry.

If a client reuses the ID with different payload hash, return conflict. Dedupe retention should cover offline/retry windows; business IDs can be retained with the message for longer.

## 13. Per-Conversation Ordering

Messages need one server-accepted order per conversation.

Approaches:

### Single partition owner

Hash `conversation_id` to one logical leader/partition. The owner appends and assigns increasing sequence numbers.

**Benefits:** straightforward order and pagination.  
**Costs:** a single giant conversation is a hot partition.

### Database conditional sequence

Atomically increment conversation version and insert message. Simple initially, but a hot row can bottleneck.

### Time-based IDs alone

Insufficient for strict order because clocks skew and concurrent IDs need deterministic tie-breaking. They can provide sortable IDs, not authoritative conversation sequencing by themselves.

Global ordering is unnecessary and would reduce scale/availability.

## 14. Message Storage and Partitioning

Primary access:

~~~text
get messages for conversation C after/before sequence S, limit N
~~~

Use composite key:

~~~text
partition key: conversation_id or conversation_id + sequence_bucket
sort key:      sequence
~~~

Long-lived/high-volume conversations need buckets, for example every million messages or month. A conversation metadata record maps sequence range to bucket.

Immutable message body and separate edit/delete events preserve audit/history. A materialized current view applies those events for reads.

Attachments live in object storage; message contains authorized object reference and metadata, not large bytes.

## 15. History Pagination and Synchronization

Use cursor pagination:

~~~http
GET /v1/conversations/c-42/messages?beforeSeq=781&limit=50
~~~

Sequence cursor is stable while new messages arrive; offset pagination is not.

Reconnect protocol options:

- Per-conversation last received/read sequence
- Per-user ordered inbox/event stream cursor
- Hybrid: inbox tells changed conversations, client fetches each history gap

For thousands of conversations, sending every cursor is expensive. A user inbox stream of conversation updates is more efficient, with history as source of truth.

Client must deduplicate messages by ID and detect sequence gaps. Receiving sequence 783 after 781 triggers fetch/retry for 782 rather than assuming it never existed.

## 16. Delivery Fanout

For an ordinary group:

1. Read membership version/snapshot valid for message sequence.
2. Produce delivery/inbox update per recipient user or device.
3. Look up current connections.
4. Push to online gateways.
5. Schedule push notification for eligible offline recipients.

Avoid one database row per device if a user-level inbox cursor plus per-device acknowledgement is sufficient.

Delivery is at least once. Gateways/clients deduplicate by `message_id` or `(conversation_id, seq)`.

## 17. Large Group and Broadcast Scaling

A million-member channel cannot create and persist a million delivery tasks for every post at high rate.

Choices:

- **Fanout-on-write:** fast reads, enormous write amplification.
- **Fanout-on-read:** store once in channel log; subscribers pull/merge after notification hint.
- **Hybrid:** push ordinary groups, pull massive channels; push only to currently online/active cohort.

For broadcast channels:

~~~text
store message once -> publish channel version/sequence hint
client/inbox records last seen -> fetch channel log
~~~

The product may not need individual delivered/read receipts for millions of followers. Clarifying semantics is the main scaling solution.

## 18. Hot Conversation

One conversation leader can bottleneck on sequence assignment and log writes.

Mitigations:

- Cap group size/message rate for ordinary chat.
- Treat high-scale channels as broadcast/pull model.
- Batch appends where latency allows.
- Separate body storage from small ordered metadata log.
- Replicate reads and cache recent history.
- Partition fanout recipients independently after one ordered append.

Sharding one strict conversation across writers reintroduces ordering coordination. Change product semantics before adding an expensive global merge.

## 19. Presence and Last Seen

Presence is ephemeral and eventually consistent:

~~~text
ONLINE if one device has a live lease
AWAY after inactivity threshold
OFFLINE after all leases expire/disconnect
~~~

Gateway heartbeats update a regional presence aggregator. Fanout presence only to authorized interested contacts/current conversations, not every user globally.

Use coalescing/debounce so mobile network flapping does not emit constant status changes. Privacy settings can hide presence/last-seen.

Do not use presence as a security decision. A stale online indicator is acceptable; stale membership authorization is not.

## 20. Typing Indicators

Typing events are transient:

- Not durably stored in message history
- Short TTL
- Rate-limited/debounced at client and server
- Droppable under overload
- Scoped to active conversation members

If a typing event is lost, the system should not retry it after the user already sent the message.

## 21. Delivery and Read Receipts

Represent receipts as monotonic cursors where conversation ordering exists:

~~~text
device delivered through sequence 780
user read through sequence 775
~~~

This is much smaller than one row/event per message. For sparse or noncontiguous delivery, gaps need explicit handling.

Group receipt fanout can be expensive. Product options:

- Exact per-user receipts for small groups
- Aggregate read count for medium groups
- No individual receipts for broadcast channels

Receipt updates are idempotent `max(existing, incoming)` operations and can be batched.

## 22. Multi-Device Semantics

- Sender's other devices should receive accepted message.
- Each device has independent delivery cursor.
- User read cursor may be max across devices if product wants read state synchronized.
- Device revocation stops future delivery and key access.
- New device history access depends on retention and encryption policy.

Avoid assuming one user equals one socket. Connection directory maps a user to zero or many device connections.

## 23. Attachment Flow

1. Client requests upload session after authorization/size/type checks.
2. Service returns scoped pre-signed multipart upload URLs.
3. Client uploads directly to object storage with checksum.
4. Scanner validates malware/type and marks object `READY`.
5. Chat message references immutable attachment ID.
6. Recipient downloads through short-lived authorized URL/CDN token.

Message should not reference an uncommitted upload unless UI represents `PROCESSING`. Apply lifecycle cleanup to abandoned uploads.

## 24. Edit and Delete Semantics

Append events:

~~~text
MESSAGE_CREATED seq 781
MESSAGE_EDITED  target 781, edit_version 2
MESSAGE_DELETED target 781, reason USER_DELETE
~~~

Authorization and time window are checked against authoritative state. Clients apply versioned events idempotently.

Deletion may mean hide from ordinary view, remove attachment access, retain compliance record, or cryptographically delete content. Clarify policy; do not promise all replicas/backups instantly erase.

## 25. Backpressure on WebSocket Gateways

Each connection has a bounded outbound buffer.

If a client is slow:

1. Coalesce/drop transient presence and typing events.
2. Send a sync-required marker instead of unlimited message frames.
3. Close connection when buffer/deadline exceeds limit.
4. Client reconnects and fetches durable history from cursor.

Never let one slow socket consume unbounded gateway memory. TCP backpressure alone does not define product recovery semantics.

## 26. Push Notifications for Offline Users

Push is a hint, not message history.

- Delay briefly to avoid notifying a device that receives socket delivery immediately.
- Respect mute, quiet hours, privacy preview, and notification preference.
- Collapse multiple messages where provider supports it.
- Avoid including sensitive plaintext on lock screen.
- Expired/rotated device tokens update device status.

Opening the app synchronizes from server; it does not trust push payload as authoritative.

## 27. Multi-Region Design

### Regional connections

Clients connect to nearest region. Session directory knows gateway ownership.

### Conversation home

Hash each conversation to a home region/partition that assigns order and commits messages. A remote sender forwards to home, paying cross-region write latency.

### Alternatives

- User home region simplifies inbox but conversations span users.
- Multi-leader conversation writes improve local latency but require conflict/order merge and weaker semantics.

For strict conversation order, one active home leader is clean. Replicate log to DR region and use term/fencing during failover. New region must not accept sequence numbers concurrently with old leader.

Delivery fanout can happen regionally after committed event distribution.

## 28. End-to-End Encryption Impact

With E2EE:

- Clients encrypt message content; server stores ciphertext.
- Each device has identity/session keys; group membership changes require key distribution/rotation.
- Server can route using metadata but cannot render/search/moderate plaintext normally.
- Multi-device history and new-member access need explicit key protocol.
- Push previews may be encrypted/limited.
- Abuse reporting may require user-selected message evidence.
- Backups need separate encryption/key recovery decisions.

E2EE does not hide all metadata: sender/recipient IDs, timing, group membership, size, IP, and delivery information can remain visible unless separately protected.

Do not invent a cryptographic protocol in an interview. State that a reviewed protocol/library is required.

## 29. Security and Privacy

- Authenticate each WebSocket and bind trusted user/device identity.
- Reauthorize membership at send and history read.
- Version membership to handle removal races.
- Encrypt in transit and at rest; E2EE if required.
- Rate-limit spam, connection creation, message sends, invites, and attachment uploads.
- Scan attachments in isolated workers.
- Protect push tokens and connection directory.
- Audit group membership/admin and legal moderation actions.
- Minimize metadata retention and support deletion/export policy.
- Prevent insecure direct object references in conversation/message APIs.
- Use short-lived scoped download URLs.

## 30. Reliability and Failure Handling

- Gateway failure: sockets reconnect; durable cursors recover missed messages.
- Message service failure before commit: client retries same ID.
- Failure after commit before ack: retry returns original accepted outcome.
- Fanout worker failure: log redelivery and idempotent device/inbox update.
- Session directory stale: push attempt fails; history sync remains authoritative.
- Conversation leader failure: quorum election, higher term/fencing, continue sequence safely.
- Region failure: promote replicated log within declared RPO/RTO.
- Push provider failure: messages remain in chat; push can retry/expire.

The history store/log is recovery state. Socket delivery is an optimization.

## 31. Observability and SLOs

Measure:

- Active connections, connect/auth/reconnect rate by region
- Gateway memory, event-loop/CPU, outbound queue, dropped transient events
- Message acceptance p50/p95/p99 and error
- Commit-to-online-delivery latency
- Log/fanout lag and per-partition hot spots
- Duplicate send and sequence-gap rate
- History query latency and sync gap size
- Delivery/read cursor lag
- Presence staleness
- Push success/invalid token
- Conversation leader failover time

Trace by request/message/conversation ID in logs, not metric labels. Synthetic clients should connect, send, receive, reconnect, and verify history/order.

## 32. AWS Mapping Example

- Route 53/Global Accelerator and load balancers for regional entry
- API Gateway WebSocket APIs or long-lived connection services on ECS/EKS/EC2
- DynamoDB for conversation metadata, membership, cursors, or message partitions; Aurora is also possible for relational metadata
- Kinesis or MSK for partitioned committed message/fanout streams
- ElastiCache for ephemeral connection/presence routing
- S3 and CloudFront for attachments
- SNS/mobile push provider adapters for offline hints
- KMS, Secrets Manager, IAM, WAF, CloudWatch, and OpenTelemetry for security/operations

At 20 million sockets, verify managed-service quotas and economics before selecting a connection platform.

## 33. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Sender retries after lost ack | Dedupe returns same message ID and sequence |
| Recipient gets same frame twice | Client deduplicates by message ID/sequence |
| Sequence gap is observed | Client/gateway fetches durable missing range |
| WebSocket gateway dies | Lease expires, clients reconnect and sync cursors |
| Slow client stops reading | Drop transient data, bounded buffer, disconnect/sync later |
| Group membership removed during send | Authoritative membership/version defines whether send/read is allowed |
| Fanout falls behind | Acceptance may continue within backlog budget; online latency SLO alerts/backpressure |
| Conversation home region partitions | Only quorum/fenced leader writes; unavailable rather than split order |
| Attachment scanner fails | Attachment stays processing/quarantined; message does not expose unsafe bytes |
| Push notification duplicates | App treats push as hint and deduplicates/syncs history |

## 34. Common Interview Mistakes

- Saying WebSocket stores messages
- Assuming one user has one connection
- Global message ordering
- Acknowledging before durable commit
- No client message ID for retry
- Fanout-on-write to million-member channels
- Persisting every typing event
- Treating presence as strongly consistent
- Unbounded outbound socket buffers
- Offset pagination for live history
- Storing attachment bytes in message database
- Calling server-readable design end-to-end encrypted
- No reconnect gap protocol

## 35. Five-Minute Interview Answer

> Clients use HTTPS for management/history and authenticated WebSockets for real-time frames. Gateways own sockets and maintain leased connection-directory entries. Sending uses a stable device client-message ID. The message service rechecks membership, conditionally deduplicates, assigns a sequence through the conversation's home partition, and durably commits before acknowledging.
>
> A committed partitioned log drives fanout. Ordinary groups fan out to recipient inbox/device tasks; clients and gateways deduplicate. Massive channels switch to store-once plus pull because per-member write amplification is unacceptable. History is keyed by conversation and sequence bucket with cursor pagination. Reconnect uses inbox/conversation cursors and repairs gaps, so socket delivery is only a low-latency optimization.
>
> Presence and typing are TTL-based droppable soft state. Delivery/read receipts use monotonic cursors. Gateways bound every outbound buffer and force slow clients to reconnect and sync. Conversations have one active regional home leader for order, replicated with terms/fencing for failover. Attachments upload directly to object storage and are scanned before authorized download. I monitor socket pressure, acceptance and delivery latency, stream lag, hot conversations, sequence gaps, reconnects, and failover.

## 36. Design Checklist

- Chat types, group size, devices, retention, receipts, and E2EE clarified
- Connections, messages, delivery, and read semantics separated
- QPS, storage, socket count, and fanout estimated
- Durable acknowledgement and idempotent retry explained
- Per-conversation ordering scope and owner defined
- Message/history partition and cursor pagination designed
- Reconnect, dedupe, and sequence-gap recovery included
- Ordinary versus massive group fanout distinguished
- Presence/typing treated as soft droppable state
- Multi-device cursors and push hints handled
- Socket backpressure and attachment pipeline included
- Region failover, security, observability, and E2EE impact covered

## 37. Popular Interview Questions

1. **Why use WebSocket for chat?**  
   Expected answer points: long-lived bidirectional low-latency delivery; still need authentication, heartbeats, routing, backpressure, reconnect, and durable history.
2. **How do you guarantee message ordering?**  
   Expected answer points: order only per conversation; one partition/leader assigns sequence at durable append; terms/fencing on failover; no global order.
3. **How do you avoid duplicate messages when clients retry?**  
   Expected answer points: stable `(device_id, client_message_id)`, conditional dedupe with commit, payload hash conflict, return original outcome.
4. **When does the server acknowledge a send?**  
   Expected answer points: after durable replicated commit according to policy, before all recipient deliveries; define accepted versus delivered/read.
5. **How do offline users receive messages?**  
   Expected answer points: durable inbox/history and cursors; push is optional hint; reconnect fetches missing ranges.
6. **How do you support multiple devices?**  
   Expected answer points: user maps to many device connections/cursors; sender's other devices sync; read aggregation policy; revocation/key handling.
7. **How do you design message storage?**  
   Expected answer points: conversation ID plus sequence/bucket, cursor range reads, immutable events/current view, attachments external.
8. **How do you handle million-member groups?**  
   Expected answer points: change to broadcast/pull or hybrid, store once, sequence hint, active-cohort push; relax individual receipts.
9. **How is presence implemented?**  
   Expected answer points: leased connection soft state, TTL/heartbeat, aggregate devices, debounce, privacy; eventually consistent and not authorization.
10. **How do delivery/read receipts scale?**  
    Expected answer points: monotonic per-device/user cursors, batching; exact small groups, aggregate/none for huge channels.
11. **What happens when a gateway fails?**  
    Expected answer points: sockets reconnect, directory lease expires, client submits cursors, durable history fills gaps; idempotent resend.
12. **How do you handle slow clients?**  
    Expected answer points: bounded buffers, drop/coalesce ephemeral events, sync-required marker, disconnect and cursor recovery.
13. **How would end-to-end encryption change the design?**  
    Expected answer points: client ciphertext/key protocol, group/device key rotation, limited search/moderation/preview, metadata remains, reviewed crypto.
14. **How do regions coordinate?**  
    Expected answer points: nearest connections, conversation home leader for writes/order, committed event regional fanout, replicated log and fenced failover.
15. **What should be monitored?**  
    Expected answer points: sockets/reconnect/buffers, acceptance and online delivery latency, partition/fanout lag, hot conversations, duplicates/gaps, cursor and failover health.
