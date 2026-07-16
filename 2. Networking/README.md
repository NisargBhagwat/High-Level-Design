# Networking

This folder explains how clients locate services, establish secure connections, move traffic efficiently, cross network intermediaries, and discover dynamic backend instances.

The documents are ordered from endpoint discovery and transport fundamentals to higher-level routing infrastructure.

## Recommended Study Order

1. [DNS Resolution](./01-dns-resolution.md)
2. [Content Delivery Network (CDN)](./02-cdn.md)
3. [TCP vs UDP](./03-tcp-vs-udp.md)
4. [HTTP/1.1 vs HTTP/2 vs HTTP/3](./04-http-1.1-vs-http-2-vs-http-3.md)
5. [TLS and SSL](./05-tls-ssl.md)
6. [API Gateway](./06-api-gateway.md)
7. [Reverse Proxy](./07-reverse-proxy.md)
8. [Forward Proxy](./08-forward-proxy.md)
9. [Service Discovery](./09-service-discovery.md)

## What Each Document Answers

| Topic | Central question |
|---|---|
| DNS resolution | How does a hostname become a reachable endpoint, and how do caching and failover affect it? |
| CDN | How can content and traffic handling move closer to globally distributed users? |
| TCP vs UDP | Which transport guarantees does an interaction require? |
| HTTP versions | How did HTTP connection framing evolve to improve concurrency and loss behavior? |
| TLS/SSL | How are identity, confidentiality, and integrity established over untrusted networks? |
| API gateway | How should external API traffic be governed and routed to internal services? |
| Reverse proxy | How does a server-side intermediary protect and distribute traffic across backends? |
| Forward proxy | How does a client-side intermediary control outbound traffic? |
| Service discovery | How do callers find healthy instances when service addresses constantly change? |

## End-to-End Request Path

```mermaid
flowchart LR
    C["Client"] --> DNS["DNS resolution"]
    DNS --> CDN["CDN/edge"]
    CDN --> G["API gateway or reverse proxy"]
    G --> SD["Service discovery/routing"]
    SD --> S["Backend service"]

    C -. "TCP+TLS, or QUIC" .-> CDN
```

This is a conceptual path, not a requirement to deploy every component. A small system may need only DNS, HTTPS, and one application endpoint. Additional intermediaries should be introduced only when they solve measured latency, scale, security, routing, or operational problems.

## Suggested Learning Method

For each topic:

1. Identify the problem in the previous architecture.
2. Draw the request or packet flow.
3. State what guarantee the new component provides.
4. State what it does not provide.
5. Explain the new failure modes and trade-offs.
6. Compare it with the nearest alternative.
7. Answer the interview questions without reading the expected points.

In interviews, always describe networking together with timeouts, retries, security, health, observability, and failure behavior. A line between two boxes is a failure-prone network operation, not a free function call.
