# Load Balancing in System Design

This guide explains load balancing from first principles, then connects each concept to real-world architectures and AWS services. It is designed for revision before system design interviews.

## 1. Why Load Balancing Exists

A single server has limited CPU, memory, network capacity, and availability. If all traffic goes to one server:

- The server can become overloaded.
- A server failure can make the entire application unavailable.
- Maintenance and deployments can cause downtime.
- Capacity is limited to the size of one machine.

A load balancer provides one entry point and distributes traffic across multiple healthy backends.

```text
Clients
   |
   v
Load Balancer
   |------> Server A
   |------> Server B
   `------> Server C
```

The load balancer improves:

- **Scalability:** New servers can be added behind the same endpoint.
- **Availability:** Traffic is not sent to unhealthy servers.
- **Performance:** Work is distributed instead of concentrating on one server.
- **Maintainability:** Servers can be deployed, drained, or replaced individually.
- **Security:** Backends can remain private while the load balancer is public.

## 2. What a Load Balancer Actually Does

The basic request lifecycle is:

1. A client resolves the application's domain using DNS.
2. DNS returns the address of the load-balancing entry point.
3. The client opens a connection to the load balancer.
4. The load balancer selects a healthy backend using a routing rule and balancing algorithm.
5. It forwards the connection or request to that backend.
6. It returns the backend's response to the client.

Depending on its layer and configuration, a load balancer may also:

- Terminate TLS certificates.
- Route by host name or URL path.
- Perform health checks.
- Maintain session affinity.
- Drain connections during deployment.
- Produce access logs and metrics.
- Integrate with a WAF or authentication service.

## 3. Layer 4 vs Layer 7

The two load-balancer types most commonly discussed in system design are Layer 4 and Layer 7.

### 3.1 Layer 4 Load Balancer

Layer 4 operates at the transport layer. It makes routing decisions using connection-level information such as:

- Source and destination IP addresses
- Source and destination ports
- Transport protocol, normally TCP or UDP

```text
TCP :443  -> Backend pool A
TCP :3306 -> Backend pool B
UDP :53   -> Backend pool C
```

A pure Layer 4 load balancer does not understand HTTP concepts such as:

- Domain in the HTTP `Host` header
- URL path such as `/orders`
- HTTP method such as `GET` or `POST`
- Cookies, API keys, or JWT claims
- HTTP request or response body

#### When to choose Layer 4

Choose Layer 4 when:

- The application uses TCP, UDP, or a custom binary protocol.
- Very high throughput and low connection-processing overhead matter.
- The backend must terminate TLS itself.
- Static IP addresses or source-IP preservation are required.
- Routing by HTTP host, path, headers, or cookies is unnecessary.
- The workload has many long-lived connections.

Real-world examples include:

- Multiplayer game servers using UDP or TCP
- DNS servers on UDP/TCP port 53
- MQTT or custom IoT gateways
- Private PostgreSQL, MySQL, or Redis proxies
- SMTP and IMAP infrastructure
- Real-time media using RTP, WebRTC-related UDP, or custom protocols
- High-volume WebSocket gateways that only need connection forwarding

#### AWS example

AWS Network Load Balancer (NLB) is the usual Layer 4 choice. It supports TCP, TLS, UDP, and TCP_UDP listeners. A listener maps a protocol and port to a target group.

```text
Game client
   |
UDP :9000
   |
AWS NLB
   |------> Game server A
   `------> Game server B
```

### 3.2 Layer 7 Load Balancer

Layer 7 operates at the application layer and understands HTTP/HTTPS requests.

It can route using:

- Host: `api.example.com` vs `admin.example.com`
- Path: `/users/*` vs `/orders/*`
- HTTP method
- Headers
- Query parameters
- Cookies

```text
api.example.com/users/*   -> User service
api.example.com/orders/*  -> Order service
admin.example.com/*       -> Admin service
```

Layer 7 load balancers commonly provide:

- TLS termination
- HTTP-to-HTTPS redirects
- Host- and path-based routing
- Cookie-based stickiness
- HTTP access logs
- WAF integration
- Authentication integration
- Weighted routing for canary or blue-green releases

#### When to choose Layer 7

Choose Layer 7 for:

- Websites and mobile backends
- REST and GraphQL APIs
- HTTP/HTTPS microservices
- Path- or domain-based routing
- Web traffic requiring WAF protection
- TLS termination at the edge
- A shared entry point for multiple services

#### AWS example

AWS Application Load Balancer (ALB) is the usual Layer 7 choice.

```text
Internet
   |
AWS ALB
   |-- /users/*  -> User-service target group
   |-- /orders/* -> Order-service target group
   `-- /media/*  -> Media-service target group
```

### 3.3 Comparison

| Requirement | Layer 4 | Layer 7 |
|---|---:|---:|
| TCP and UDP forwarding | Yes | Usually HTTP-focused |
| Route by IP and port | Yes | Yes, as part of listener setup |
| Route by domain or URL path | No | Yes |
| Inspect cookies or HTTP headers | No | Yes |
| Raw protocol or custom binary traffic | Yes | No |
| TLS pass-through | Yes | Possible only in specific products/configurations |
| TLS termination | Product dependent | Common |
| WAF and HTTP rules | No | Yes |
| Lowest connection-processing overhead | Usually | No |

**Interview rule:** Start with Layer 7 for normal web applications. Choose Layer 4 when the protocol is not HTTP or when connection-level behavior is the main requirement.

## 4. Can Layer 4 Route by Domain?

A pure Layer 4 load balancer cannot route using an HTTP domain because the domain is application-layer data.

For this request:

```text
https://api.example.com/users
```

Layer 4 mainly sees:

```text
Destination IP: 203.0.113.10
Destination port: 443
Protocol: TCP
```

Layer 7 can additionally see:

```text
Host: api.example.com
Path: /users
Method: GET
```

TLS ClientHello may contain the domain in SNI. Some networking products inspect SNI or select a certificate using it, but this should not be confused with full HTTP host/path routing. SNI cannot provide URL-path routing.

## 5. Load-Balancing Algorithms

An algorithm decides which healthy backend receives a new request or connection.

### 5.1 Round Robin

Requests are distributed in sequence:

```text
Request 1 -> A
Request 2 -> B
Request 3 -> C
Request 4 -> A
```

Use it when servers have similar capacity and requests have roughly similar cost. It is a good baseline for stateless HTTP services.

Limitation: Equal request counts do not guarantee equal work. One request may take 10 milliseconds while another takes 10 seconds.

### 5.2 Weighted Round Robin

Servers receive traffic according to configured weights.

```text
Server A: weight 3
Server B: weight 2
Server C: weight 1
```

Use it when:

- Backend servers have different capacities.
- A new application version should receive only a small percentage of traffic.
- Traffic is being gradually migrated between target groups.

### 5.3 Least Connections

The next connection goes to the backend with the fewest active connections.

```text
Server A: 100 connections
Server B:  30 connections <- next connection
Server C:  50 connections
```

It is useful for long-lived TCP or WebSocket connections.

Limitation: Connection count is not always equal to workload. Some WebSockets may be idle while others send many messages.

### 5.4 Least Outstanding Requests / Least Response Time

Traffic is sent toward the backend with fewer in-flight requests or better observed response behavior.

Use it when request duration varies significantly, such as search, reports, or compute-heavy endpoints.

Limitation: It requires accurate measurements and may react to temporary latency noise.

### 5.5 Random and Power of Two Choices

- **Random:** Select any healthy backend randomly.
- **Power of two choices:** Randomly select two backends and choose the less-loaded one.

Power of two choices achieves good load distribution without comparing every backend.

### 5.6 IP Hash

The backend is selected by hashing the client IP.

```text
hash(client IP) -> Server B
```

It can provide basic client affinity, but NAT and corporate proxies may cause many users to share one source IP and overload one backend.

### 5.7 Consistent Hashing

A stable application key is hashed onto a logical ring or partition map:

```text
hash(userId, roomId, or tenantId) -> Backend
```

When a backend is added or removed, only part of the keyspace moves. Use consistent hashing when stable ownership matters:

- Chat-room or WebSocket connection ownership
- Distributed caches
- Stateful stream processing
- Tenant affinity
- Partitioned workers

### 5.8 Strategy Selection

| Workload | Good starting strategy |
|---|---|
| Stateless REST API | Round robin or least outstanding requests |
| Unequal backend capacity | Weighted round robin |
| Long-lived TCP/WebSocket connections | Least connections |
| Stateful room/user ownership | Consistent hashing |
| Variable request duration | Least outstanding requests/response time |
| Legacy local sessions | Cookie affinity, as a temporary solution |

These are general load-balancing algorithms. A managed product may expose only a subset and may use an internal flow-hash algorithm rather than letting you select every strategy. In an interview, separate the architectural algorithm from the exact options provided by ALB, NLB, NGINX, HAProxy, Envoy, or another implementation.

## 6. Health Checks

A load balancer must send traffic only to healthy backends.

```text
GET /health/ready -> 200: send traffic
GET /health/ready -> 500: remove target from rotation
```

Useful health-check concepts:

- **Interval:** How frequently the target is checked.
- **Timeout:** How long to wait for a response.
- **Healthy threshold:** Consecutive successes required before registration.
- **Unhealthy threshold:** Consecutive failures required before removal.
- **Readiness:** Whether the application can receive traffic now.
- **Liveness:** Whether the process should be restarted.

A shallow check that always returns `200` can hide broken dependencies. A check that verifies every dependency can also cause cascading failure. A practical readiness check verifies the application is initialized and can serve its core function without making every optional dependency mandatory.

## 7. Stateless Services and Session Affinity

Horizontal scaling works best when application servers are stateless.

Bad design:

```text
User session exists only in Server A memory
```

Better design:

```text
Any app server -> shared Redis/session database
```

### Sticky sessions

Session affinity sends a user repeatedly to the same backend using a cookie, client IP, or another key.

Use it only when necessary because it:

- Creates uneven load.
- Makes failure recovery more visible.
- Complicates deployments and scaling.
- Does not protect the session if that server fails.

Prefer externalizing session state to Redis or a database.

## 8. TLS Patterns

### TLS termination

```text
Client --HTTPS--> Load Balancer --HTTP/HTTPS--> Backend
```

The load balancer owns the certificate and decrypts the request. Benefits include centralized certificate management and HTTP-aware routing.

### TLS pass-through

```text
Client --encrypted TCP--> L4 Load Balancer --encrypted TCP--> Backend
```

The backend terminates TLS. Use it when end-to-end encryption or backend-owned certificates are required.

### TLS re-encryption

```text
Client --HTTPS--> Load Balancer --new HTTPS connection--> Backend
```

The load balancer terminates the client connection and creates a separate encrypted connection to the backend.

## 9. WebSockets and Real-Time Applications

A WebSocket starts as an HTTP request and upgrades to a persistent TCP connection.

```text
HTTP Upgrade request -> persistent full-duplex WebSocket connection
```

Both Layer 4 and Layer 7 can support WebSockets:

- Use **Layer 7** when you need path/host routing, TLS termination, WAF, cookies, or normal HTTP APIs alongside WebSockets.
- Use **Layer 4** when you mainly need efficient forwarding of many long-lived TCP connections, static IPs, or TLS pass-through.

Once established, a WebSocket connection remains attached to the selected backend. It cannot be moved during scaling. Clients need reconnect logic, and multiple WebSocket servers need shared coordination through systems such as Redis Pub/Sub, Amazon ElastiCache, Kafka, or Amazon MSK.

### JWT authentication with Layer 4

JWT authentication still works with Layer 4, but the load balancer does not validate the token. The WebSocket server validates it.

Possible flow:

```text
Client -> WSS connection -> L4 load balancer -> WebSocket server
Client -> first message contains token
Server -> validates token before accepting application messages
```

Avoid placing long-lived tokens in query strings when possible because URLs can appear in logs. For browser WebSockets, an authenticated cookie, a short-lived connection ticket, or an immediate authentication message are common approaches.

## 10. Streaming and UDP

Do not assume all streaming uses Layer 4:

- HLS/DASH video delivery is normally HTTPS and uses CDNs plus Layer 7 infrastructure.
- Real-time media may use WebRTC, RTP, QUIC, UDP, or specialized protocols where Layer 4/network-level infrastructure is relevant.
- Multiplayer games and voice traffic commonly benefit from UDP support.

## 11. Rate Limiting

### Layer 4 rate limiting

Layer 4 can limit network behavior such as:

- New TCP connections per second per source IP
- Concurrent connections
- UDP packet rate

It cannot understand `/login`, API keys, JWT users, HTTP methods, or subscription plans.

### Layer 7 rate limiting

Layer 7 components can limit by:

- Client IP
- Host or path
- HTTP method
- Header, cookie, or API key
- Authenticated user or tenant, if identity is available

On AWS, an ALB does not itself provide a complete product-level rate-limiting engine. Common designs are:

```text
CloudFront / ALB
       |
AWS WAF rate-based rules       <- edge and abuse protection
       |
Application / Redis limiter    <- user, tenant, plan, business quotas
```

Use AWS WAF for approximate protection-oriented rules such as excessive requests per IP or attacks against `/login`. Use API Gateway usage plans or application logic backed by Redis for precise customer quotas and business limits.

Example layered policy:

```text
AWS WAF:     block abusive IP rate
Application: 60 requests/minute per user
Application: 3 OTP requests/hour per phone number
```

## 12. Connection Draining and Deployments

Before removing a backend:

1. Mark it as draining.
2. Stop sending it new requests or connections.
3. Allow active work to finish within a deregistration timeout.
4. Terminate the backend.

Connection draining is important during:

- Auto Scaling scale-in
- Rolling deployment
- Instance replacement
- Availability-zone maintenance

Long-lived WebSockets and jobs may require explicit shutdown messages, reconnection, checkpointing, or a maximum connection lifetime.

## 13. High Availability and Failure Modes

A load balancer can itself become a bottleneck or single point of failure unless the platform provides redundant nodes.

Design considerations:

- Deploy backends across multiple availability zones.
- Use managed load balancers or redundant self-managed proxies.
- Configure cross-zone behavior intentionally.
- Make health checks independent enough to avoid false mass failure.
- Set connection and idle timeouts according to the workload.
- Protect against retry storms when targets fail.
- Monitor rejected connections, target errors, latency, and unhealthy-host count.
- Ensure subnet IP capacity and service quotas can support growth.

Common failure modes:

- Load balancer sends traffic before an application is ready.
- All targets fail health checks because a shared dependency fails.
- Sticky sessions create a hot backend.
- A target is terminated before requests are drained.
- Timeouts between client, load balancer, and backend are inconsistent.
- A Layer 7 proxy buffers large uploads and consumes excessive memory.
- WebSocket idle timeout closes healthy but quiet connections.
- DNS caching delays failover to a new endpoint.

## 14. Types by Placement

### Public vs internal

- **Public load balancer:** Accepts internet traffic.
- **Internal load balancer:** Has private addresses and routes service-to-service or internal traffic.

### Global vs regional

- **Regional load balancing:** Distributes traffic within one cloud region.
- **Global traffic management:** Directs users among regions, usually using DNS, anycast, or an edge network.

AWS examples:

- Route 53: DNS and health-based/global routing
- Global Accelerator: Anycast network entry and regional endpoint routing
- CloudFront: Edge caching and HTTP delivery
- ALB/NLB: Regional load balancing

### Client-side load balancing

The client or service library obtains a list of instances from service discovery and selects one directly. This is common inside distributed systems but increases client complexity.

AWS Cloud Map can provide service discovery; service meshes and Kubernetes Services can also hide instance selection from application code.

## 15. AWS Service Mapping

| Requirement | Common AWS service |
|---|---|
| HTTP/HTTPS host/path routing | Application Load Balancer |
| TCP/UDP/TLS connection balancing | Network Load Balancer |
| DNS-based regional/global routing | Route 53 |
| Static anycast entry and regional failover | Global Accelerator |
| CDN and edge HTTP caching | CloudFront |
| HTTP attack protection and coarse rate limiting | AWS WAF |
| API authentication, throttling, and usage plans | API Gateway |
| Container targets | ALB/NLB with ECS or EKS |
| Service discovery | AWS Cloud Map |

Classic Load Balancer is a previous-generation AWS offering. For new designs, ALB or NLB is normally preferred according to protocol and routing requirements.

### AWS load-balancer object model

Understanding these objects makes ALB and NLB configurations easier to explain:

```text
Load Balancer
   |
Listener: protocol + port
   |
Listener rule: match condition + action
   |
Target group
   |
Targets: EC2 instances, IP addresses, containers, or supported AWS targets
```

- **Load balancer:** The regional entry point deployed into selected subnets.
- **Listener:** Accepts traffic on a protocol and port, such as HTTPS `443`.
- **Listener rule:** For ALB, evaluates host/path/header conditions in priority order.
- **Target group:** A logical backend pool with protocol, port, and health-check settings.
- **Target:** The actual instance, container IP, or other supported destination.

Example:

```text
ALB listener HTTPS :443
   |-- host=api.example.com, path=/orders/* -> orders target group
   |-- host=api.example.com, path=/users/*  -> users target group
   `-- default                              -> 404/fixed response
```

Operational settings worth remembering:

- **Deregistration delay:** Time allowed for in-flight work when removing a target.
- **Idle timeout:** How long an inactive connection remains open.
- **Slow start:** Gradually increases traffic to a newly healthy target when supported.
- **Cross-zone load balancing:** Controls distribution across targets in enabled zones.
- **Target type:** Determines whether targets are registered by instance, IP, or another supported type.
- **Access logs:** Useful for request analysis, security, and troubleshooting.

## 16. Interview Design Approach

When selecting a load balancer in an interview, explain the decision in this order:

1. **Protocol:** HTTP/HTTPS, TCP, UDP, WebSocket, or custom protocol?
2. **Routing requirement:** IP/port only, or host/path/header routing?
3. **Connection behavior:** Short HTTP requests or long-lived connections?
4. **State:** Are backends stateless? Is affinity required?
5. **Availability:** Multi-AZ targets, health checks, and draining?
6. **Security:** TLS termination, WAF, authentication, rate limiting?
7. **Scaling:** How are new targets registered and old targets removed?
8. **Observability:** What metrics, logs, and alerts are required?

Example interview answer:

> I would place an ALB across multiple availability zones in front of stateless application instances. It terminates TLS and routes `/users` and `/orders` to separate target groups. The target groups use health checks and connection draining. EC2 Auto Scaling registers new instances automatically. Sessions are stored in Redis, so sticky sessions are unnecessary. AWS WAF protects public endpoints from common attacks and abusive IP rates.

For a real-time game:

> I would use an NLB because clients communicate using UDP and no HTTP path routing is required. Game servers are distributed across availability zones. New flows are balanced across healthy servers, while room ownership is maintained through a shared directory or consistent-hashing layer. Clients must reconnect if a server is drained or fails.

## 17. Quick Revision

- Layer 4 understands connections: IP, port, TCP, and UDP.
- Layer 7 understands HTTP: host, path, method, headers, and cookies.
- ALB is the common AWS Layer 7 choice; NLB is the common Layer 4 choice.
- Layer 4 cannot perform ordinary HTTP host/path routing.
- Round robin suits simple stateless workloads.
- Least connections suits long-lived connections.
- Consistent hashing suits stable key ownership.
- Health checks, draining, and multi-AZ placement are essential.
- Prefer stateless servers and shared session storage over stickiness.
- WebSockets work with both Layer 4 and Layer 7.
- JWT validation can happen at the backend even behind Layer 4.
- AWS WAF handles edge abuse protection; application logic handles business-aware quotas.

## 18. Useful AWS References

- [Elastic Load Balancing documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [Application Load Balancer documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [Network Load Balancer documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/)
- [AWS WAF rate-based rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
