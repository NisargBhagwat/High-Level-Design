# WebSocket

## 1. What WebSocket Is

**WebSocket** is a protocol that creates a long-lived, full-duplex communication channel between a client and server.

After the connection is established, both sides can send messages independently at any time.

```text
Client <================> Server
        bidirectional
        persistent
```

WebSocket is useful when a system needs low-latency, frequent, two-way communication, such as chat, collaborative editing, multiplayer games, trading dashboards, and live device control.

## 2. The Problem It Solves

Normal HTTP APIs follow a client-initiated request-response model. If the server has new information, it cannot ordinarily send an unsolicited response to a client that has no open request.

A client can poll repeatedly:

```text
Client: Any update? -> Server: No
Client: Any update? -> Server: No
Client: Any update? -> Server: Yes
```

Polling creates repeated headers, requests, server work, and delayed updates. Long polling and SSE improve server-to-client updates, but they are not full-duplex channels.

WebSocket solves this by keeping one connection open for asynchronous messages in both directions.

## 3. Connection Establishment

WebSocket commonly begins with an HTTP request asking the server to upgrade the protocol.

Simplified request:

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: <random-value>
Sec-WebSocket-Version: 13
```

Successful response:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: <derived-value>
```

After the handshake, the connection carries WebSocket frames instead of ordinary HTTP request-response messages.

For production use, `wss://` protects the connection with TLS, just as HTTPS protects HTTP.

## 4. Full-Duplex Communication

Full duplex means both sides can send independently.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WebSocket server
    C->>S: Connect and authenticate
    S-->>C: Connected
    C->>S: Send chat message
    S-->>C: Delivery acknowledgement
    S-->>C: Message from another user
    C->>S: Typing indicator
    S-->>C: Presence update
```

There is no requirement to alternate one client request with one server response. The application defines its own message types and semantics.

## 5. WebSocket Frames and Messages

The protocol splits data into frames and supports:

- Text messages
- Binary messages
- Ping frames
- Pong frames
- Close frames
- Fragmentation of larger messages

Applications still need a message envelope:

```json
{
  "type": "chat.message.send",
  "requestId": "req-123",
  "conversationId": "conv-8",
  "payload": {
    "clientMessageId": "msg-client-77",
    "text": "Hello"
  }
}
```

The protocol gives a transport channel, not a complete business protocol. The application must define message types, versions, validation, authorization, acknowledgements, and errors.

## 6. Connection Lifecycle

A production WebSocket connection passes through several states:

1. Resolve and connect to the endpoint.
2. Complete TLS and WebSocket handshake.
3. Authenticate the user or device.
4. Register subscriptions, rooms, or topics.
5. Exchange messages.
6. Detect idle, half-open, or broken connections.
7. Close normally or reconnect after failure.

Connections are not permanent. Mobile network changes, server deployments, proxy timeouts, laptop sleep, and regional failures will disconnect clients.

## 7. Authentication and Authorization

Authentication may occur during the initial connection or immediately afterward.

Common approaches:

- Secure cookie included with the handshake
- Short-lived access token sent through an allowed authentication mechanism
- One-time connection ticket obtained through an authenticated HTTPS call

Avoid long-lived credentials in URL query strings because URLs may appear in logs and monitoring systems.

Authorization must also be checked for each subscription and operation:

- Can this user join conversation `conv-8`?
- Can this device subscribe to account `acct-42`?
- Can this user edit document `doc-7`?

Authenticating the connection once does not authorize every message forever. Permissions can change while the connection remains open.

## 8. Heartbeats and Dead-Connection Detection

A connection may appear open even when the remote endpoint or network path has disappeared. Use ping/pong heartbeats or application-level heartbeats.

```text
Server -> ping
Client -> pong
```

If the peer does not respond within the allowed period, close the connection and release its resources.

Heartbeat intervals balance:

- Faster failure detection
- Network and battery use
- Proxy idle timeouts
- Server workload

TCP keepalive alone may be too slow or differently configured for application requirements.

## 9. Reconnection

Clients must assume disconnection will happen.

A responsible reconnection strategy uses:

- Exponential backoff
- Random jitter
- Maximum retry delay
- Retry limits or long-term offline mode
- Fresh authentication when needed
- Resubscription after reconnect
- Recovery from the last confirmed event or sequence

Immediate retries from millions of clients after a server outage can create a reconnect storm and prevent recovery.

## 10. Delivery Guarantees

WebSocket by itself does not provide durable messaging or business-level exactly-once delivery.

If a connection breaks after a message is sent, the sender may not know whether the server processed it.

Applications can add:

- Client-generated message IDs
- Server acknowledgements
- Sequence numbers
- Deduplication
- Durable message storage
- Replay from the last confirmed sequence

Example chat flow:

1. Client creates `clientMessageId = abc`.
2. Client sends the message.
3. Server stores it durably and deduplicates by sender plus ID.
4. Server acknowledges the durable message ID.
5. On reconnect, client retries unacknowledged messages.
6. Server returns the existing result for duplicates.

This can provide effectively-once user experience even though the transport can reconnect and repeat messages.

## 11. Message Ordering

Messages on one healthy connection are delivered in order at the protocol level. End-to-end business ordering becomes harder when:

- A client reconnects to another server.
- Messages travel through different partitions or workers.
- Multiple users write concurrently.
- A message is retried.
- Persistence and broadcast happen asynchronously.

Use a server-assigned sequence number per conversation, document, or stream when clients need a stable order. A single global sequence may become a scalability bottleneck and is usually unnecessary.

## 12. Backpressure and Slow Consumers

The server may produce messages faster than a client can receive or process them. If the server buffers without limits, one slow client can consume excessive memory.

Possible policies:

- Bound each connection's outgoing queue.
- Drop replaceable updates, such as intermediate cursor positions.
- Coalesce updates, such as keeping only the latest stock price.
- Disconnect clients that remain too slow.
- Persist durable messages for later replay.
- Apply producer-side rate limits.

The right choice depends on message value. A typing indicator can be dropped; a financial transaction event cannot.

## 13. Scaling from One WebSocket Server

### Stage 1: Single server

```text
Clients <-> WebSocket server
```

The server keeps a map of connected users and sockets. This is simple but limited by one machine and is a single point of failure.

### Stage 2: Multiple servers behind a load balancer

```mermaid
flowchart TB
    C1["Clients"] --> LB["Load balancer"]
    LB --> W1["WebSocket server 1"]
    LB --> W2["WebSocket server 2"]
    LB --> W3["WebSocket server 3"]
```

Each connection remains attached to one server for its lifetime. A user connected to server 1 cannot be reached through server 2's local memory.

### Stage 3: Add a shared event backbone

```mermaid
flowchart TB
    C1["Client A"] <--> W1["WebSocket server 1"]
    C2["Client B"] <--> W2["WebSocket server 2"]
    W1 <--> B["Pub/Sub or event backbone"]
    W2 <--> B
    W3["WebSocket server 3"] <--> B
    W1 --> D[("Durable message store")]
    W2 --> D
```

When client A sends a message for client B:

1. Server 1 authenticates and validates it.
2. The system stores durable business data if required.
3. An event is published to the appropriate channel or partition.
4. Server 2 receives the event.
5. Server 2 sends it to client B's local connection.

The event backbone may be ephemeral for replaceable live signals or durable for messages that require replay.

## 14. Connection Registry and Routing

The system may need to know which server owns a user's connection.

Options include:

- Broadcast an event to all relevant gateway servers and let each check local connections.
- Store a distributed mapping such as `user -> gateway instance` with a short lease.
- Partition users or rooms consistently across gateway groups.
- Route through topic subscriptions so only interested servers receive an event.

The mapping must handle disconnects and server crashes. Leases, TTLs, and periodic renewal prevent stale ownership from lasting forever.

## 15. Load Balancing Considerations

The load balancer must support WebSocket upgrade and long-lived connections.

Important concerns:

- Maximum concurrent connections
- Idle timeout
- Connection draining during deployments
- Health checks
- TLS termination
- Uneven connection lifetime and activity
- Server capacity measured by connections, messages, bytes, and CPU

Simple round robin balances new connections, not ongoing message load. One server may hold quiet connections while another handles highly active rooms.

Sticky sessions are not always necessary because a WebSocket is already attached after connection establishment. On reconnect, the client may land on another server, so shared state and recovery still matter.

## 16. Deployment and Graceful Draining

Terminating a server immediately disconnects every attached client.

A graceful deployment can:

1. Remove the server from new connection routing.
2. Mark it as draining.
3. Allow existing connections to finish or send a reconnect instruction.
4. Wait for a bounded drain period.
5. Close remaining connections cleanly.
6. Shut down the instance.

Clients must still implement reconnection because graceful behavior cannot cover crashes.

## 17. Presence Is Harder Than It Looks

"Online" can mean:

- A WebSocket connection currently exists.
- The app is in the foreground.
- The user interacted recently.
- At least one of several devices is connected.

Connection presence is usually tracked with short leases and heartbeats. Exact global presence is expensive and often unnecessary. Many systems expose approximate states such as online, recently active, or offline.

## 18. Security Risks

- Authenticate connections and revalidate expired credentials.
- Authorize every room, topic, and command.
- Use `wss://` in production.
- Validate origin where browser-based cross-site connection risk matters.
- Apply message size and rate limits.
- Validate every message schema.
- Prevent one user from subscribing to another user's private channel.
- Avoid logging secrets and sensitive payloads.
- Protect the handshake and connection infrastructure from exhaustion attacks.

A long-lived connection increases the duration for which compromised credentials or stale permissions may remain active. Define expiry and reauthentication behavior.

## 19. WebSocket vs Durable Messaging

WebSocket delivers data over a live connection. A message broker stores and routes messages between backend components.

They often work together:

```text
Producer service -> Durable broker -> WebSocket gateway -> Connected client
```

If the client is offline, the durable system or application database retains important data. WebSocket alone does not provide offline storage or replay.

## 20. Advantages

- Low-latency server-to-client and client-to-server messaging
- One long-lived connection instead of repeated polling requests
- Full-duplex communication
- Supports text and binary messages
- Good fit for interactive real-time applications
- Lower repeated header overhead after connection establishment

## 21. Disadvantages and New Problems

- Every connection consumes server and network resources.
- Connection state complicates horizontal scaling and deployments.
- Reconnection, resubscription, and replay must be designed.
- WebSocket does not provide durable delivery by itself.
- Backpressure and slow consumers can exhaust memory.
- Standard HTTP caching does not apply to message traffic.
- Debugging and observability require connection-aware tooling.
- Proxies and load balancers need compatible timeout and upgrade settings.

## 22. When to Use WebSocket

Good fit:

- Chat and messaging
- Multiplayer games
- Collaborative editing
- Live trading or operational dashboards
- Interactive device control
- Frequent bidirectional events

Avoid or reconsider when:

- Updates are infrequent and normal HTTP polling is sufficient.
- Communication is only server-to-client and SSE meets the requirements.
- Messages must be durable between backend services; use a broker.
- Clients cannot maintain long-lived connections reliably.
- The added operational complexity has no user-visible benefit.

## 23. Real-World Example: Chat System

For a chat message:

1. The sender transmits a message with a client-generated ID.
2. The gateway authenticates, authorizes, validates, and rate-limits it.
3. The chat service stores the message durably.
4. The service publishes a message-created event.
5. Gateway servers subscribed for recipients push the message.
6. Connected clients acknowledge receipt as required.
7. Offline clients load missing messages from durable storage later.

Typing indicators may use ephemeral pub/sub and can be dropped. Chat messages require durable storage and replay. Different event types deserve different guarantees.

## 24. Design Guidelines

- Use WebSocket only when real-time or bidirectional behavior justifies it.
- Define an explicit, versioned application message protocol.
- Authenticate connections and authorize each action.
- Use message IDs, acknowledgements, and deduplication for important writes.
- Design reconnection with exponential backoff and jitter.
- Let clients recover from a cursor or last sequence.
- Bound per-connection queues and message sizes.
- Define slow-consumer behavior by message value.
- Use heartbeats and clean up dead connections.
- Gracefully drain servers during deployment.
- Separate ephemeral signals from durable business events.
- Monitor active connections, connection churn, message rate, queue depth, delivery latency, errors, and reconnects.

## 25. Common Misconceptions

### "WebSocket guarantees message delivery"

It provides an ordered connection while healthy, not durable application-level delivery across disconnects.

### "One open connection means no scaling problem"

Connections consume file descriptors, memory, network state, and heartbeat work. Active messages and fanout can dominate capacity.

### "Sticky sessions solve WebSocket scaling"

They can preserve routing while a mapping remains valid, but crashes and reconnects still require shared state and recovery.

### "WebSocket replaces Kafka or a queue"

WebSocket connects live clients. Brokers provide backend buffering, durability, routing, and replay.

### "All real-time features require WebSocket"

Polling, long polling, or SSE may be simpler when updates are infrequent or one-directional.

## 26. Interview-Ready Summary

WebSocket provides a persistent, full-duplex channel after an HTTP-based handshake. It is well suited to frequent, low-latency bidirectional interaction. At scale, multiple gateway servers need shared event routing, durable storage for important messages, bounded buffers, heartbeats, reconnection with jitter, sequence-based recovery, authentication, per-message authorization, and graceful connection draining. WebSocket is a transport, not a durability or exactly-once guarantee.

## 27. Popular Interview Questions

### 1. What is WebSocket?

Expected answer: A protocol providing a persistent, full-duplex communication channel so client and server can send messages independently.

### 2. How is a WebSocket connection established?

Expected answer: Commonly through an HTTP upgrade handshake, followed by WebSocket frames over the established connection. `wss` protects it with TLS.

### 3. WebSocket vs HTTP polling?

Expected answer: Polling repeatedly asks for updates and is simple but wasteful or delayed. WebSocket maintains a connection and supports immediate two-way messages at greater operational complexity.

### 4. WebSocket vs SSE?

Expected answer: WebSocket is bidirectional and supports binary data. SSE is server-to-client over HTTP and is simpler for one-way event streams with native reconnection semantics.

### 5. How do you scale WebSocket servers horizontally?

Expected answer: Put gateway instances behind a compatible load balancer, route cross-instance events through pub/sub or a broker, store durable data separately, and support reconnect and resubscription to any healthy instance.

### 6. Does WebSocket guarantee exactly-once delivery?

Expected answer: No. Use message IDs, acknowledgements, deduplication, durable storage, and replay to achieve the required business behavior.

### 7. How do you handle disconnected clients?

Expected answer: Reconnect with backoff and jitter, authenticate again, restore subscriptions, and fetch or replay events after the last confirmed sequence.

### 8. How do you handle slow consumers?

Expected answer: Bound outgoing queues, apply backpressure, coalesce or drop replaceable updates, persist critical events, and disconnect clients that remain too slow.

### 9. How do you detect dead connections?

Expected answer: Use ping/pong or application heartbeats with a timeout, then close and clean up unresponsive connections.

### 10. How do you deploy WebSocket servers without disconnecting everyone at once?

Expected answer: Stop routing new connections, drain existing connections for a bounded period, optionally tell clients to reconnect, and ensure clients always support unexpected reconnects.

### 11. Do WebSockets need sticky sessions?

Expected answer: An established connection is naturally pinned to one server. Sticky reconnects are optional and cannot replace shared routing, state recovery, and failure handling.

### 12. How do you preserve message order?

Expected answer: One connection is ordered, but distributed processing needs server-assigned sequence numbers within an appropriate scope such as a conversation or document.

### 13. When should you avoid WebSocket?

Expected answer: When updates are rare, only one-way, adequately handled by polling/SSE, or require durable backend messaging rather than live client connectivity.

### 14. How would you design presence?

Expected answer: Define what online means, track connection leases and heartbeats per device, aggregate approximately per user, and expire stale records after failures.

### 15. What should be monitored?

Expected answer: Active and new connections, reconnect rate, authentication failures, message throughput, delivery latency, per-connection queue depth, dropped messages, heartbeat failures, and instance saturation.
