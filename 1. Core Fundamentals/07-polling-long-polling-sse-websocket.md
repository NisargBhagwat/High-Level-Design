# Polling vs Long Polling vs SSE vs WebSocket

## 1. The Core Problem: Delivering Updates

Many applications need information that changes after the page or app first loads:

- Order status
- Notifications
- Chat messages
- Sports scores
- Stock prices
- Job progress
- Collaborative edits

Ordinary HTTP is client initiated. The server cannot return a new response unless the client has made a request. Systems therefore need a strategy for discovering or delivering updates.

The four common choices are:

1. Short polling
2. Long polling
3. Server-Sent Events (SSE)
4. WebSocket

The correct choice depends on update frequency, direction, latency requirement, scale, reliability, browser support, and operational complexity.

## 2. Quick Comparison

| Characteristic | Short polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Connection style | Repeated short requests | Repeated waiting requests | Long-lived HTTP stream | Long-lived upgraded connection |
| Direction | Client asks, server responds | Client asks, server responds later | Server to client | Both directions |
| Update latency | Up to polling interval | Usually low | Low | Low |
| Empty traffic | Potentially high | Lower | Low | Low |
| Browser API | `fetch`/timer | `fetch`/timer | `EventSource` | `WebSocket` |
| Binary data | Normal HTTP support | Normal HTTP support | Text events | Text and binary |
| Automatic browser reconnect | Application controlled | Application controlled | Built into EventSource behavior | Application controlled |
| Standard HTTP caching | Possible per response | Usually not useful | Not ordinary response caching | No |
| Bidirectional real time | No | No | No | Yes |
| Operational complexity | Low | Medium | Medium | High |
| Good fit | Infrequent updates | Moderate one-way updates | Continuous one-way events | Frequent two-way interaction |

## 3. Short Polling

### How it works

The client sends a request at a fixed or adaptive interval.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Any update?
    S-->>C: No change
    Note over C: Wait 5 seconds
    C->>S: Any update?
    S-->>C: No change
    Note over C: Wait 5 seconds
    C->>S: Any update?
    S-->>C: Order shipped
```

Example:

```javascript
async function checkOrder() {
  const response = await fetch("/api/orders/847");
  const order = await response.json();
  renderStatus(order.status);
}

const timer = setInterval(checkOrder, 5000);
```

Production code must stop polling when the view closes, avoid overlapping requests, back off on errors, and handle authentication expiry.

### Problem it solves

Polling works with normal HTTP infrastructure and allows a client to discover changes without any special persistent protocol.

### Advantages

- Simplest approach to implement and debug
- Works through almost all HTTP infrastructure
- Naturally recovers because every poll is a new request
- Easy authorization and observability using existing APIs
- Appropriate when updates are infrequent or delay is acceptable

### Disadvantages

- Many requests may return no change.
- Update latency is bounded by the polling interval.
- Short intervals reduce latency but increase load.
- Repeated request headers and authentication add overhead.
- Synchronized clients can create periodic traffic spikes.

### Scale example

If 100,000 clients poll every 5 seconds:

```text
100,000 / 5 = 20,000 requests per second
```

The system receives 20,000 RPS even when nothing changes.

### Optimizations

- Increase the interval when updates are unlikely.
- Stop polling after a terminal state such as `DELIVERED`.
- Add random jitter so clients do not poll simultaneously.
- Use `ETag` or a version parameter to avoid returning unchanged bodies.
- Return a lightweight status endpoint rather than the full resource.
- Poll only while the relevant screen is active.
- Back off during errors and server overload.

### Best use cases

- A report that takes minutes to generate
- Order status where a 10-second delay is acceptable
- A small administrative dashboard
- A low-scale MVP

## 4. Long Polling

### How it works

The client sends a request. If no event is available, the server keeps the request open until:

- An event occurs
- A timeout is reached
- The connection fails

After receiving a response, the client immediately creates the next long-poll request.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /events?after=105
    Note over S: Wait until event or timeout
    S-->>C: Event 106
    C->>S: GET /events?after=106
    Note over S: Wait again
    S-->>C: Timeout/no event
    C->>S: GET /events?after=106
```

### Problem in short polling

Short polling wastes requests when nothing changes and adds update delay. Long polling allows the server to respond when data becomes available.

### Advantages

- Lower update latency than interval polling
- Fewer empty responses
- Uses familiar HTTP requests
- Can work where WebSocket support is unavailable
- Each response can use normal HTTP authentication and status semantics

### Disadvantages and new problems

- Many waiting requests consume connection and server resources.
- Every event or timeout requires reconnection.
- Proxy and load-balancer timeouts must be coordinated.
- Disconnect and reconnect boundaries can lose or duplicate events without a cursor.
- Bursty events can create rapid request cycles.
- Server implementations must avoid blocking one expensive thread per waiting request.

### Reliable cursor pattern

The client includes the last event it has processed:

```http
GET /events?after=106&timeout=30
```

The server returns events after 106. If the response is lost, the client asks again with the same cursor. The server may resend an event, so the client should deduplicate by event ID.

### Best use cases

- Moderate-frequency notifications
- Compatibility fallback for environments without streaming support
- Systems already built around request-response infrastructure

## 5. Server-Sent Events (SSE)

### How it works

SSE keeps an HTTP response open and sends a sequence of text events from server to browser. The content type is `text/event-stream`.

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

id: 106
event: order-status
data: {"orderId":"847","status":"SHIPPED"}

id: 107
event: notification
data: {"message":"Your order is nearby"}

```

Browser example:

```javascript
const events = new EventSource("/api/events");

events.addEventListener("order-status", (event) => {
  const update = JSON.parse(event.data);
  renderStatus(update.status);
});

events.onerror = () => {
  // EventSource normally attempts to reconnect.
};
```

### Problem in long polling

Long polling returns one batch and reconnects. SSE keeps one HTTP response open and continuously streams server events, reducing reconnection and repeated header overhead.

### Event IDs and recovery

The server can include an `id` field. On reconnect, the client can communicate the last observed event ID. The server may then replay missed events if it retains them.

The transport's reconnect support does not create replay storage automatically. The application needs an event log or database when missed events must be recovered.

### Advantages

- Simple server-to-browser event stream
- Uses HTTP and works well through compatible proxies
- Browser API supports reconnection behavior
- Event IDs support recovery design
- Easier than WebSocket for one-way notifications
- Text event format is easy to inspect

### Disadvantages and new problems

- Server-to-client only; client commands use separate HTTP requests.
- Native event data is text, so binary data needs another representation or endpoint.
- Long-lived connections consume resources.
- Proxy buffering must be disabled or configured correctly.
- Idle timeouts may require heartbeat comments or events.
- Connection limits and behavior vary across browser and HTTP versions.
- Authorization changes and credential expiry need lifecycle handling.

### Best use cases

- Notification feed
- Job progress
- Live dashboards
- News or sports updates
- AI-generated text streaming
- Operational logs shown in a browser

## 6. WebSocket

### How it works

WebSocket creates a persistent full-duplex channel. Both sides can send whenever needed.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: WebSocket handshake
    S-->>C: Connection established
    C->>S: Chat message
    S-->>C: Acknowledgement
    S-->>C: Message from another user
    C->>S: Typing indicator
```

### Problem in SSE

SSE is one-way. Interactive applications still need separate requests for client-to-server actions. WebSocket puts both directions on one low-latency channel and supports binary messages.

### Advantages

- Full-duplex, low-latency communication
- Low repeated-header overhead after connection
- Text and binary messages
- Good fit for frequent interaction
- Server and client can send independently

### Disadvantages and new problems

- More complex connection lifecycle and scaling
- Application-controlled reconnect and resubscription
- No built-in durable delivery or replay
- Backpressure and slow-consumer problems
- Proxies and load balancers require correct long-lived connection support
- Harder to use ordinary HTTP caching, inspection, and request tracing
- Each connection consumes resources

WebSocket is covered in depth in [WebSocket](./06-websocket.md).

## 7. The Evolution of Solutions

```mermaid
flowchart TD
    P["Short polling"] -->|"Too many empty requests or too much delay"| LP["Long polling"]
    LP -->|"Repeated reconnects and one response per wait"| SSE["SSE"]
    SSE -->|"Need frequent client-to-server messages or binary data"| WS["WebSocket"]
    WS -->|"Need durable backend delivery and replay"| B["Add a message broker or durable event store"]
```

This is not a maturity ladder where WebSocket is always best. Each step adds capability and operational cost. Use the simplest mechanism that meets the requirements.

## 8. Choosing by Requirements

### Choose short polling when

- Updates are infrequent.
- Several seconds of delay is acceptable.
- Client count is modest.
- Simplicity is more valuable than real-time behavior.

### Choose long polling when

- Low-delay server updates are needed.
- SSE or WebSocket is unavailable.
- Request-response compatibility is important.

### Choose SSE when

- Updates flow mainly from server to browser.
- Text events are sufficient.
- Automatic reconnect and simple HTTP streaming are useful.
- Client actions can use ordinary HTTP APIs.

### Choose WebSocket when

- Both sides send frequent, low-latency messages.
- Binary messages are useful.
- The product is interactive, such as chat, gaming, or collaboration.
- The team can operate persistent connection infrastructure.

## 9. Decision Flow

```mermaid
flowchart TD
    A{"Are updates required?"} -->|No| HTTP["Normal HTTP request-response"]
    A -->|Yes| B{"Is several-second delay acceptable and updates infrequent?"}
    B -->|Yes| P["Short polling"]
    B -->|No| C{"Is communication primarily server to client?"}
    C -->|Yes| D{"Can the client consume an HTTP event stream?"}
    D -->|Yes| SSE["SSE"]
    D -->|No| LP["Long polling"]
    C -->|No| WS["WebSocket"]
```

After selecting the transport, separately decide durability, ordering, replay, authentication, and scale. The transport does not answer those questions by itself.

## 10. Scaling Architecture

All four methods may eventually require multiple servers.

```mermaid
flowchart TB
    C["Clients"] --> LB["Load balancer"]
    LB --> G1["Connection/API server 1"]
    LB --> G2["Connection/API server 2"]
    G1 <--> E["Event backbone"]
    G2 <--> E
    E <--> D[("Durable event or application store")]
```

For polling, any stateless server can read the latest state from shared storage.

For long polling, SSE, and WebSocket, servers hold active connections. An event backbone sends updates to the server that owns each interested connection.

Important capacity dimensions include:

- Concurrent connections
- New connections per second
- Requests or messages per second
- Bytes per second
- Fanout per event
- Outgoing buffer memory
- Heartbeat load
- Reconnect rate

## 11. Durability, Replay, and Transport

A crucial interview distinction is:

- **Transport:** How does a live client receive data now?
- **Durability:** Where is important data stored if the client is offline?
- **Replay:** How does the client recover missed data?

Example chat design:

- WebSocket provides the live path.
- A database stores messages durably.
- A sequence or cursor identifies the last received message.
- An HTTP or WebSocket recovery request loads messages after that cursor.

Changing from polling to WebSocket does not eliminate the need for durable storage.

## 12. Ordering and Deduplication

Any mechanism can experience retries or reconnects around uncertain boundaries.

Use:

- Stable event IDs
- Monotonic sequence numbers within a useful scope
- Client cursor or last event ID
- Idempotent processing
- Deduplication where repeated events matter

Do not promise global ordering unless the use case truly requires it. Ordering within one order, conversation, or device is easier to scale than ordering every event in the system.

## 13. Backpressure

Backpressure occurs when updates are produced faster than clients can consume them.

Polling naturally limits consumption to request frequency but may read increasingly large backlogs. Streaming connections can build memory queues.

Choose a policy by data type:

- **Critical durable event:** store and replay later.
- **Latest-state update:** coalesce old values and send only the newest.
- **Ephemeral signal:** drop if stale.
- **Overloaded client:** slow, rate-limit, or disconnect it.

An unlimited per-client buffer is not a valid production strategy.

## 14. Failure and Recovery Comparison

### Short polling

Failure is isolated to one request. The next poll naturally retries, but write and cursor semantics still matter.

### Long polling

Reconnect after response, timeout, or failure. Include the last processed cursor to avoid gaps.

### SSE

Reconnect using the last event ID where supported by the design. The server needs retention if replay is required.

### WebSocket

Detect failure with heartbeat, reconnect with backoff and jitter, reauthenticate, resubscribe, and recover from the last confirmed sequence.

## 15. Security Considerations

For every option:

- Use TLS: HTTPS, SSE over HTTPS, or `wss`.
- Authenticate the caller.
- Authorize each resource, subscription, or channel.
- Validate query parameters and messages.
- Apply rate, connection, and payload limits.
- Avoid credentials in URLs.
- Handle token expiry during long-lived connections.
- Prevent one tenant from receiving another tenant's events.

Long-lived connections also require limits on connection duration, idle time, subscription count, and memory use.

## 16. Real-World Selection Examples

### Food delivery order status

If a 5-10 second delay is acceptable, adaptive polling is simple. For smoother live tracking, SSE can stream driver location and status. WebSocket is useful only if the client also sends frequent live data over the same channel.

### Chat application

WebSocket suits frequent bidirectional messages, typing indicators, and acknowledgements. Durable messages still belong in a database or message system.

### Report generation

Poll a job-status endpoint every several seconds, with increasing intervals. A permanent real-time connection is usually unnecessary.

### Live news feed

SSE is often a good fit because updates flow mainly from server to browser. Client interactions can use REST APIs.

### Collaborative document editor

WebSocket supports frequent edits and presence in both directions. Conflict resolution, operation ordering, and durable document state remain separate design problems.

## 17. Common Mistakes and Misconceptions

### "WebSocket is always the most scalable choice"

Persistent connections reduce repeated requests but introduce connection state, fanout, backpressure, and reconnect storms. Scale depends on workload.

### "SSE and WebSocket store missed events"

They are delivery mechanisms. Durable storage and replay must be added.

### "Long polling is the same as polling with a longer interval"

No. Long polling holds a request open until an event or timeout; interval polling returns immediately each time.

### "Real-time means exactly-once"

Low latency and delivery guarantee are different properties.

### "One connection per user is the only capacity metric"

Active message rate, bytes, fanout, and slow-client buffers can matter more than connection count.

### "SSE is bidirectional because it uses HTTP"

The SSE stream is server-to-client. Client-to-server operations use separate HTTP requests.

## 18. Design Guidelines

- Begin with update frequency, latency, and direction requirements.
- Use the simplest mechanism that meets those requirements.
- Add jitter to interval polling and reconnect attempts.
- Include a cursor or sequence for gap recovery.
- Separate live transport from durable storage.
- Bound connection count, message size, buffers, and subscriptions.
- Define behavior for slow and offline clients.
- Plan authentication expiry and permission changes.
- Test proxy timeouts, server restarts, network switching, and reconnect storms.
- Measure end-to-end update latency, not only server processing time.

## 19. Interview-Ready Summary

Short polling repeatedly asks for updates and is simplest but trades request load against latency. Long polling holds each request until an event or timeout, reducing empty responses but repeatedly reconnecting. SSE keeps an HTTP server-to-client text stream and is effective for one-way browser updates. WebSocket provides persistent full-duplex text or binary communication for interactive systems but requires the most connection management. None of these mechanisms automatically provides durable storage, replay, exactly-once processing, or global ordering.

## 20. Popular Interview Questions

### 1. Compare polling, long polling, SSE, and WebSocket.

Expected answer: Compare connection lifecycle, update direction, latency, empty traffic, browser support, binary support, reconnect behavior, scaling complexity, and ideal use cases.

### 2. How does long polling differ from short polling?

Expected answer: Short polling returns immediately and repeats after an interval. Long polling keeps the request open until an event or timeout and reconnects immediately afterward.

### 3. When would you choose SSE over WebSocket?

Expected answer: When updates are primarily server-to-browser, text events are sufficient, and simpler HTTP streaming and reconnect behavior are preferable to full duplex.

### 4. Why is polling expensive at scale?

Expected answer: Request volume is driven by client count and interval even when no data changes. Each poll adds connection, header, authentication, application, and storage work.

### 5. How do you optimize polling?

Expected answer: Adaptive intervals, jitter, stopping at terminal state, conditional requests, lightweight status endpoints, visibility awareness, and backoff during failures.

### 6. Does WebSocket replace a message broker?

Expected answer: No. WebSocket is a live client-server transport; a broker provides backend durability, buffering, routing, consumer coordination, and replay.

### 7. How does a client recover missed events?

Expected answer: Persist events or state, assign IDs or scoped sequence numbers, send the last processed cursor on reconnect, replay after that cursor, and deduplicate repeats.

### 8. How do you scale SSE or WebSocket across many servers?

Expected answer: Load balance connections, use a shared event backbone or connection registry to route events, externalize durable state, and support reconnection to any healthy server.

### 9. What is backpressure?

Expected answer: The consumer cannot keep up with the producer. Bound buffers and choose whether to slow, coalesce, drop, persist, or disconnect based on event importance.

### 10. What happens during a reconnect storm?

Expected answer: Many clients reconnect simultaneously after an outage, overloading recovering servers. Use exponential backoff, jitter, admission control, and gradual capacity restoration.

### 11. Which mechanism would you use for job progress?

Expected answer: Polling is often sufficient for low-frequency progress; SSE is useful for smooth server-to-client updates. WebSocket is unnecessary unless frequent bidirectional interaction is needed.

### 12. Which mechanism would you use for chat?

Expected answer: Usually WebSocket for live bidirectional communication, plus durable message storage, IDs, acknowledgements, deduplication, and cursor-based recovery.

### 13. Does SSE guarantee delivery?

Expected answer: No. It can reconnect and carry event IDs, but durable retention and replay must be implemented by the application.

### 14. How do long-lived connections affect deployments?

Expected answer: Servers should stop accepting new connections, drain or redirect existing ones, and clients must reconnect with backoff after graceful or unexpected closure.

### 15. How do you choose among the four in an interview?

Expected answer: State requirements first: direction, frequency, acceptable latency, number of clients, message size, browser constraints, offline recovery, and operational complexity. Then justify the simplest suitable option and address scaling and failures.
