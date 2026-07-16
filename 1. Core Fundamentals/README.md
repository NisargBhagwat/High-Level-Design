# Core Fundamentals

This folder establishes the vocabulary and request-flow knowledge required before studying databases, caching, messaging, distributed systems, reliability, and microservices.

The documents are ordered so that each topic builds on earlier concepts.

## Recommended Study Order

1. [Client-Server Architecture](./01-client-server-architecture.md)
2. [Domain Name System (DNS)](./02-dns.md)
3. [HTTP and HTTPS](./03-http-https.md)
4. [REST APIs](./04-rest-apis.md)
5. [gRPC](./05-grpc.md)
6. [WebSocket](./06-websocket.md)
7. [Polling vs Long Polling vs SSE vs WebSocket](./07-polling-long-polling-sse-websocket.md)
8. [Latency vs Throughput](./08-latency-vs-throughput.md)
9. [Availability, Reliability, and Scalability](./09-availability-reliability-scalability.md)
10. [Vertical vs Horizontal Scaling](./10-vertical-vs-horizontal-scaling.md)
11. [Stateless vs Stateful Services](./11-stateless-vs-stateful-services.md)

## What Each Document Answers

| Topic | Central question |
|---|---|
| Client-server architecture | How do requesters and service providers divide responsibilities? |
| DNS | How does a stable service name resolve to a changing network endpoint? |
| HTTP/HTTPS | How do clients and servers exchange secure requests and responses? |
| REST APIs | How should resource-oriented HTTP interfaces be designed? |
| gRPC | When do strongly typed RPC and streaming help service communication? |
| WebSocket | How do clients and servers maintain low-latency two-way communication? |
| Update mechanisms | When should a design use polling, long polling, SSE, or WebSocket? |
| Latency and throughput | How do we measure response speed and useful processing capacity? |
| Availability, reliability, scalability | How do we distinguish uptime, correctness, and growth capability? |
| Vertical and horizontal scaling | When should a system use larger machines or more machines? |
| Stateless and stateful services | Where should state live, and how does that affect scaling and recovery? |

## Suggested Learning Method

For each document:

1. Understand the original problem before memorizing the solution.
2. Draw the architecture and request flow without looking at the diagram.
3. Explain the solution's trade-offs aloud.
4. Identify the new problem introduced by the solution.
5. Answer the interview questions in your own words.
6. Apply the concept to one familiar system such as e-commerce, chat, or payments.

The objective is not to select the most advanced technology. A strong system-design answer chooses the simplest architecture that satisfies stated requirements and explains how it evolves when those requirements change.
