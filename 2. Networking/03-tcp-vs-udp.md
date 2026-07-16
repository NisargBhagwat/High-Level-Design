# TCP vs UDP

## 1. Why Transport Protocols Exist

IP moves packets between network addresses, but applications need more than basic packet routing. They need a way to identify processes, divide application data, and decide how to handle loss, ordering, congestion, and connection state.

The two foundational transport protocols are:

- **TCP (Transmission Control Protocol)**
- **UDP (User Datagram Protocol)**

Both use port numbers to identify applications, but they provide different guarantees.

## 2. The Problem Above IP

IP delivery is best effort:

- Packets can be lost.
- Packets can arrive out of order.
- Packets can be duplicated.
- Paths and delay can change.
- Packet size is limited.

Different applications want different behavior. A file download requires complete ordered bytes. A real-time game may prefer a recent position update over retransmitting an old one.

TCP provides reliable ordered byte-stream semantics. UDP provides minimal datagram delivery so applications can choose their own behavior.

## 3. Ports, Endpoints, and Flows

An IP address identifies a network interface or endpoint. A port identifies a transport-level application endpoint.

Example:

```text
Client: 192.0.2.10:54000
Server: 203.0.113.20:443
```

A transport flow is commonly distinguished by:

```text
source IP, source port, destination IP, destination port, protocol
```

This tuple lets one server IP handle many simultaneous clients and several services.

## 4. TCP Overview

TCP is connection-oriented and presents an ordered, reliable stream of bytes to the application.

TCP provides:

- Connection establishment
- Sequence tracking
- Acknowledgements
- Retransmission of lost data
- In-order byte delivery
- Duplicate suppression
- Flow control
- Congestion control
- Graceful connection close

The application sees a byte stream, not preserved message boundaries. If an application sends two messages, the receiver must frame them using lengths, delimiters, or a higher-level protocol.

## 5. TCP Three-Way Handshake

A TCP connection commonly starts with:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, client initial sequence
    S-->>C: SYN-ACK, server initial sequence + acknowledgement
    C->>S: ACK
    Note over C,S: Connection established
```

The handshake confirms both directions are reachable and establishes initial sequence state.

Cost:

- At least one network round trip before ordinary application data in the basic model
- State allocated at endpoints
- Exposure to connection-establishment attacks

Connection reuse and modern protocols reduce repeated setup cost.

## 6. TCP Reliability

TCP numbers bytes and acknowledges received data.

Simplified flow:

```text
Sender: bytes 1-1000
Receiver: ACK next expected byte 1001
```

If data appears lost, TCP retransmits it. Duplicate data is recognized by sequence position. The receiving application receives bytes in order.

Important distinction: TCP can confirm delivery to the receiving transport stack, not that the application committed a business operation. An application-level acknowledgement is still required for guarantees such as "payment stored successfully."

## 7. TCP Ordering and Head-of-Line Blocking

TCP delivers bytes in order. If one segment is missing, later bytes may already be available at the network layer but cannot be delivered to the application stream until the gap is recovered.

This is **transport head-of-line blocking**.

For file transfer, ordering is desirable. For independent real-time streams, delaying all later information behind one lost segment can be undesirable.

HTTP/2 multiplexes application streams over one TCP connection, but a lost TCP segment can temporarily delay data for several HTTP/2 streams. HTTP/3 uses QUIC streams over UDP to reduce this cross-stream effect.

## 8. TCP Flow Control

Flow control protects the receiver.

The receiver advertises how much additional data it can buffer. The sender limits unacknowledged data accordingly.

```text
Fast sender -> slow receiver
TCP flow control prevents unlimited receiver-buffer growth.
```

Flow control is different from application backpressure. A service may successfully receive bytes while its database or business worker is overloaded. Application-level queue and concurrency bounds are still required.

## 9. TCP Congestion Control

Congestion control protects the network path.

TCP adapts how much data it sends based on signals such as acknowledgements, loss, and measured path behavior. It starts cautiously or uses previously learned conditions, increases sending when the path appears healthy, and reduces pressure under congestion.

Consequences for system design:

- A new connection may take time to reach high throughput.
- Packet loss can reduce throughput significantly.
- Long-distance paths have larger bandwidth-delay requirements.
- Reusing established connections improves many workloads.
- Many competing connections can interact unfairly or inefficiently.

## 10. TCP Connection Close and Failure

A graceful close allows each direction to finish. Abrupt reset indicates immediate termination.

Failures can leave one side unaware for a while, especially when no data is exchanged. Applications use:

- Request deadlines
- Read/write timeouts
- Idle timeouts
- Keepalive probes
- Protocol heartbeats

Timeout does not prove the remote application performed no work. It only means the expected communication did not complete in time.

## 11. TCP Advantages

- Reliable ordered byte delivery
- Duplicate suppression at the stream level
- Receiver flow control
- Network congestion control
- Broad support across systems and networks
- Good fit for correctness-sensitive request-response and file transfer
- Mature tooling and infrastructure

## 12. TCP Disadvantages and New Problems

- Connection setup adds latency.
- Per-connection state consumes resources.
- Retransmission can delay newer data.
- Ordered delivery causes head-of-line blocking.
- Byte stream does not preserve application message boundaries.
- Half-open and idle connections require cleanup.
- A transport acknowledgement does not provide business-level exactly-once behavior.

## 13. UDP Overview

UDP is connectionless and message-oriented. Each send creates a datagram with preserved boundaries.

UDP provides:

- Source and destination ports
- Length and checksum information
- Independent datagram delivery
- Very small protocol overhead

UDP does not inherently provide:

- Connection handshake
- Guaranteed delivery
- Guaranteed ordering
- Retransmission
- Duplicate suppression
- Flow control
- Congestion control for the application

Applications or higher-level protocols add the guarantees they need.

## 14. UDP Datagram Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Datagram 1
    C->>S: Datagram 2
    Note over C,S: Datagram 2 may arrive first
    C->>S: Datagram 3
    Note over C,S: Datagram 3 may be lost
```

There is no built-in handshake. This can reduce startup delay, but the application has less evidence about reachability and must handle missing or duplicate data where relevant.

## 15. UDP Message Boundaries

UDP preserves datagram boundaries:

```text
send datagram A
send datagram B
receiver reads A and B as separate datagrams if delivered
```

This differs from TCP's continuous byte stream.

Datagrams should fit safe path-size assumptions. IP fragmentation is fragile because losing one fragment prevents reconstructing the entire datagram. Applications usually avoid large UDP datagrams or implement deliberate fragmentation and recovery at a higher layer.

## 16. Why Applications Choose UDP

UDP gives applications control over timeliness and reliability.

Examples:

- A voice call can skip an old lost audio packet rather than play it late.
- A game can replace an old position with a newer update.
- DNS can retry a small query if no response arrives.
- A modern protocol can implement independent reliable streams in user space.

Low protocol overhead alone is not enough reason. The application must still behave responsibly under congestion and avoid overwhelming networks or receivers.

## 17. UDP Advantages

- No transport connection handshake
- Low protocol overhead
- Preserves datagram boundaries
- Supports one-to-many and multicast patterns where network support exists
- Applications can choose per-message reliability and ordering
- Good fit for latency-sensitive, loss-tolerant traffic
- Foundation for newer transports such as QUIC

## 18. UDP Disadvantages and New Problems

- Delivery is not guaranteed.
- Datagrams may be reordered or duplicated.
- Application must handle retransmission if needed.
- No built-in receiver flow control.
- Application or higher protocol must implement congestion control.
- NAT and firewall mappings may expire quickly without traffic.
- Large datagrams risk fragmentation and loss.
- Debugging application-specific reliability is complex.

## 19. TCP vs UDP Comparison

| Property | TCP | UDP |
|---|---|---|
| Model | Connection-oriented byte stream | Connectionless datagrams |
| Setup | Three-way handshake | No transport handshake |
| Delivery guarantee | Reliable while connection succeeds | Best effort |
| Ordering | In-order bytes | No ordering guarantee |
| Message boundaries | Not preserved | Preserved |
| Retransmission | Built in | Application/protocol responsibility |
| Flow control | Built in | Not built in |
| Congestion control | Built in | Application/protocol responsibility |
| Head-of-line blocking | Yes within the byte stream | Not inherently across datagrams |
| Typical uses | HTTPS, SSH, database connections, file transfer | DNS, voice/video media, games, QUIC |

## 20. Reliability Can Be Built Above UDP

UDP is not limited to unreliable applications. A higher-level protocol can add:

- Handshake
- Encryption
- Sequence numbers
- Acknowledgements
- Selective retransmission
- Congestion control
- Flow control
- Independent streams

QUIC is the major example. It runs over UDP so it can evolve transport behavior in user space while providing reliable encrypted streams to HTTP/3.

Therefore, "UDP means unreliable application" is incorrect. UDP itself does not provide reliability, but a protocol above it can.

## 21. QUIC and HTTP/3

QUIC combines transport and security features over UDP:

- Encrypted connection establishment
- Reliable streams
- Congestion and flow control
- Stream-level loss recovery
- Connection migration across network changes

If a packet for one QUIC stream is lost, independent streams can continue, reducing cross-stream transport head-of-line blocking compared with multiplexing over one TCP stream.

QUIC is more complex than raw UDP and should not be described as an unreliable protocol merely because UDP carries its packets.

## 22. Common Use Cases

### HTTP/1.1 and HTTP/2

Typically use TCP because web requests need reliable ordered delivery.

### HTTP/3

Uses QUIC over UDP to provide reliable independent streams and modern encrypted transport.

### DNS

Common small queries use UDP; TCP is supported for larger, truncated, or special operations.

### Live voice and video

Often use real-time protocols over UDP because late packets may be less useful than missing packets. Control or fallback paths may use reliable transport.

### Online games

Frequently use UDP for fast state updates while adding sequence, acknowledgement, and reliability only for selected events.

### Database connections

Usually use TCP because queries, responses, and transactional commands require ordered reliable delivery.

### Messaging systems

Often use TCP or a reliable higher-level transport because durable protocols require clear ordered framing and acknowledgements.

## 23. Load Balancing TCP and UDP

A Layer 4 load balancer routes connections or flows using transport and IP information.

### TCP load balancing

The load balancer tracks established connections. Long-lived connections can cause uneven load because new-connection distribution does not rebalance existing connections.

### UDP load balancing

There is no TCP-style connection, but the load balancer commonly tracks flow tuples for a period so related datagrams reach a consistent backend.

Health checks, timeout behavior, and source-address handling differ by implementation and must match the protocol.

## 24. NAT and Connection State

Network Address Translation devices map internal addresses and ports to external ones.

TCP mappings can follow connection state. UDP mappings are inferred from recent datagrams and may expire after inactivity.

Long-lived clients may need keepalive or heartbeat traffic, but intervals should be chosen carefully to avoid wasting bandwidth and battery.

Connections also consume ephemeral client ports and server file descriptors. Connection pooling and bounded concurrency prevent resource exhaustion.

## 25. Security Considerations

Neither TCP nor UDP encrypts application data by itself.

- TLS commonly secures protocols over TCP.
- QUIC includes TLS-based security.
- Datagram TLS can secure suitable UDP applications.
- Application authentication and authorization remain necessary.

UDP source addresses can be spoofed more easily because no transport handshake confirms return-path reachability. This enables reflection and amplification attacks when a small request produces a large response. Servers should avoid open amplification behavior and validate clients where appropriate.

TCP faces attacks such as SYN floods that consume connection-establishment resources. SYN cookies, rate controls, distributed edge capacity, and backlog protection are examples of mitigations.

## 26. Choosing Between TCP and UDP

Choose TCP or a reliable stream protocol when:

- Every byte matters.
- Ordered delivery is required.
- The application benefits from mature reliable semantics.
- Latency of retransmission is preferable to data loss.
- The traffic is ordinary web, API, database, or file transfer.

Choose UDP or a suitable UDP-based protocol when:

- Timeliness matters more than delivery of every old message.
- The application needs message-level control over reliability.
- One-to-many datagrams or real-time media patterns apply.
- A protocol such as QUIC already provides the needed guarantees.

Do not hand-build a transport protocol unless the problem truly requires it. Proven protocols handle many difficult congestion, loss, and security cases.

## 27. Real-World Example: Multiplayer Game

Different events need different semantics:

- Player position: UDP update with sequence number; older updates can be discarded.
- Voice audio: UDP; lost old packets are skipped.
- Match purchase: reliable idempotent HTTPS operation.
- Chat history: reliable delivery and durable storage.
- Login: secure reliable request-response.

A system can use both transport families. Choose per interaction, not once for the entire product.

## 28. Failure Scenarios

### Packet loss

TCP retransmits and may delay later bytes. UDP applications decide whether to retry, skip, or repair.

### Reordering

TCP hides reordering from the application. UDP consumers use sequence numbers if order matters.

### Duplicate delivery

TCP suppresses duplicate stream bytes. UDP applications must detect duplicate datagrams if they matter. Business-level duplicate requests remain possible over either protocol.

### Network path change

A TCP connection identified by endpoint tuples may break when the client changes networks. QUIC supports connection migration using connection identifiers, subject to protocol and policy.

### Receiver overload

TCP flow control slows the sender at transport level. UDP traffic can overrun buffers unless the application or protocol implements control.

## 29. Design Guidelines

- Start from delivery, ordering, timeliness, and congestion requirements.
- Use established application protocols rather than raw sockets where possible.
- Reuse TCP connections to reduce handshake and slow-start costs.
- Set connection, read, write, and idle timeouts.
- Keep UDP datagrams within safe size bounds.
- Add sequence IDs and deduplication to UDP messages when needed.
- Apply congestion control and rate limits to UDP traffic.
- Distinguish transport delivery from business completion.
- Monitor retransmissions, packet loss, round-trip time, connection failures, resets, and socket saturation.
- Test mobile network changes, loss, reordering, and delayed packets for real-time systems.

## 30. Common Misconceptions

### "TCP guarantees the application processed the request"

TCP guarantees ordered transport delivery while the connection succeeds, not database commit or business success.

### "UDP is always faster"

It has less built-in work, but an application may need to add reliability and congestion behavior. Performance depends on requirements and implementation.

### "UDP always loses data"

Datagrams can arrive successfully; delivery is simply not guaranteed by UDP. Higher protocols can add guarantees.

### "TCP preserves messages"

TCP presents a byte stream. The application protocol must frame messages.

### "One TCP connection means one request"

Connections can carry many sequential or multiplexed requests depending on the application protocol.

### "Packet order is the same as business-event order"

Transport ordering applies to one connection or stream. Distributed producers, retries, and storage still need business-level ordering design.

## 31. Interview-Ready Summary

TCP provides a connection-oriented, reliable, ordered byte stream with retransmission, duplicate suppression, flow control, and congestion control. Its handshake, per-connection state, retransmission delay, and head-of-line blocking are trade-offs. UDP provides independent best-effort datagrams with minimal built-in behavior, allowing applications or higher-level protocols to choose reliability and timeliness. QUIC demonstrates that reliable encrypted streams can be built over UDP. Select transport according to delivery, ordering, latency, congestion, and operational requirements, and never confuse transport acknowledgement with durable business completion.

## 32. Popular Interview Questions

### 1. What is the difference between TCP and UDP?

Expected answer: TCP is a connection-oriented reliable ordered byte stream with flow and congestion control. UDP is connectionless best-effort datagrams without built-in delivery or ordering guarantees.

### 2. Explain the TCP three-way handshake.

Expected answer: Client sends SYN, server returns SYN-ACK, client sends ACK. This confirms both directions and establishes sequence state.

### 3. Why is a three-way rather than two-way handshake used?

Expected answer: Both sides need to confirm reachability and acknowledge each other's initial sequence information, reducing confusion with stale segments.

### 4. How does TCP provide reliability?

Expected answer: Sequence numbers, acknowledgements, retransmission, checks, duplicate suppression, and ordered delivery.

### 5. What is TCP head-of-line blocking?

Expected answer: Later bytes in one TCP stream wait for a missing earlier segment even if they have arrived.

### 6. What is the difference between flow control and congestion control?

Expected answer: Flow control protects the receiver's buffer capacity; congestion control protects the network path from excessive sending.

### 7. Does TCP guarantee exactly-once business processing?

Expected answer: No. A response can be lost after the server commits. Applications need idempotency, durable state, and status recovery.

### 8. When would you choose UDP?

Expected answer: For latency-sensitive or message-oriented traffic where old lost data can be skipped, or when a proven UDP-based protocol such as QUIC provides required guarantees.

### 9. Why does DNS use both UDP and TCP?

Expected answer: UDP is efficient for common small queries; TCP handles truncated or larger responses and reliable operations such as zone transfer.

### 10. Why can UDP be used for reliable HTTP/3?

Expected answer: QUIC implements reliability, encryption, congestion control, flow control, and independent streams above UDP.

### 11. What is the difference between a TCP byte stream and a UDP datagram?

Expected answer: TCP does not preserve application send boundaries; UDP preserves each datagram boundary if delivered.

### 12. Why should large UDP datagrams be avoided?

Expected answer: They may fragment at the IP layer; loss of one fragment loses the whole datagram, and network devices may handle fragments poorly.

### 13. How do long-lived TCP connections affect load balancing?

Expected answer: They remain attached to selected backends, so balancing new connections may not balance ongoing requests or activity.

### 14. How do you detect a broken but idle connection?

Expected answer: Use transport keepalive or application heartbeats and explicit idle deadlines; do not assume silence means health.

### 15. Can the same application use both TCP and UDP?

Expected answer: Yes. A game can use UDP for time-sensitive position updates and HTTPS/TCP for login, purchases, and durable operations.
