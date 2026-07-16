# High-Level System Design Interview Preparation Course

A complete, progressive course for learning high-level system design from first principles and preparing for backend, distributed-systems, and system-design interviews.

The material starts with client-server fundamentals and gradually introduces networking, databases, distributed systems, caching, messaging, reliability, security, observability, infrastructure, and architectural patterns. It ends with nineteen realistic system-design interviews.

The central learning model is:

~~~text
simple solution
    -> identify the bottleneck or failure
    -> introduce the next design concept
    -> understand its trade-offs
    -> handle the new problems it creates
~~~

AWS services are used only as concrete examples. The architecture principles are cloud-neutral.

## Course at a Glance

| Item | Coverage |
|---|---:|
| Structured learning modules | 16 |
| Lesson and deep-dive documents | 220 |
| Complete practice systems | 19 |
| Interview questions with answer guidance | 2,400+ |
| Mermaid architecture and flow diagrams | 136 |
| Additional long-form deep dives | 9 |

## Who This Course Is For

This repository is useful for:

- Backend engineers preparing for system-design interviews
- Developers moving from implementation work into architecture
- Engineers preparing for product companies and multinational companies
- Candidates building a foundation before advanced FAANG-level preparation
- Interviewers looking for structured questions and expected answer points
- Teams sharing a common system-design learning resource

No prior distributed-systems expertise is required. Basic knowledge of APIs, databases, and backend development is helpful.

## What You Will Learn

By completing the course, you should be able to:

- Convert a product problem into functional and non-functional requirements
- Estimate QPS, bandwidth, storage, connections, fanout, and peak load
- Design APIs, data models, read paths, and write paths
- Choose between SQL, NoSQL, cache, queue, stream, and object storage
- Explain replication, partitioning, sharding, consistency, and consensus
- Recognize hot keys, cache stampedes, backpressure, and retry hazards
- Design for failure, disaster recovery, overload, and regional outages
- Apply security, observability, and performance engineering to an HLD
- Explain architectural decisions and trade-offs clearly in an interview
- Design realistic systems from a URL shortener to payments and collaborative editing

## Course Map

| # | Module | Lessons | Main Topics |
|---:|---|---:|---|
| 1 | [Core Fundamentals](./1.%20Core%20Fundamentals/README.md) | 11 | Client-server, HTTP, REST, gRPC, WebSocket, latency, scalability, state |
| 2 | [Networking](./2.%20Networking/README.md) | 9 | DNS, CDN, TCP/UDP, HTTP versions, TLS, proxies, service discovery |
| 3 | [Databases](./3.%20Databases/README.md) | 19 | SQL, NoSQL, indexes, transactions, replication, partitioning, data models |
| 4 | [Distributed Systems](./4.%20Distributed%20Systems/README.md) | 14 | CAP, PACELC, consistency, quorum, consensus, locks, clocks, idempotency |
| 5 | [Caching](./5.%20Caching/README.md) | 13 | Cache layers, write strategies, invalidation, stampede, hot keys, eviction |
| 6 | [Messaging](./6.%20Messaging/README.md) | 13 | Queues, Pub/Sub, streams, Kafka, RabbitMQ, ordering, DLQ, outbox, saga |
| 7 | [Storage](./7.%20Storage/README.md) | 11 | Block, file, object storage, S3, EBS, EFS, multipart upload, data lakes |
| 8 | [Reliability](./8.%20Reliability/README.md) | 15 | Failover, backup, DR, RTO/RPO, multi-region, retries, bulkheads, shedding |
| 9 | [Security](./9.%20Security/README.md) | 19 | Authentication, authorization, JWT, OAuth, RBAC, encryption, web attacks |
| 10 | [Observability](./10.%20Observability/README.md) | 12 | Logs, metrics, traces, OpenTelemetry, SLOs, alerts, health checks |
| 11 | [Performance](./11.%20Performance/README.md) | 10 | Percentiles, tail latency, throughput, testing, capacity, profiling |
| 12 | [API and Backend Design](./12.%20API%20and%20Backend%20Design/README.md) | 11 | Versioning, pagination, idempotency, validation, webhooks, async APIs |
| 13 | [Microservices](./13.%20Microservices/README.md) | 11 | Boundaries, database ownership, communication, discovery, tracing |
| 14 | [Deployment and Infrastructure](./14.%20Deployment%20and%20Infrastructure/README.md) | 12 | Docker, Kubernetes, deployment strategies, CI/CD, IaC, autoscaling |
| 15 | [System Design Patterns](./15.%20System%20Design%20Patterns/README.md) | 12 | CQRS, event sourcing, saga, outbox, circuit breaker, fanout, read models |
| 16 | [Specialized Systems to Practice](./16.%20Specialized%20Systems%20To%20Practice/README.md) | 19 | Complete, realistic system-design interviews |

## Recommended Learning Path

~~~mermaid
flowchart TD
    A["1. Core Fundamentals"] --> B["2. Networking"]
    B --> C["3. Databases"]
    C --> D["4. Distributed Systems"]
    D --> E["5. Caching"]
    D --> F["6. Messaging"]
    E --> G["7. Storage"]
    F --> G
    G --> H["8. Reliability"]
    H --> I["9. Security and 10. Observability"]
    I --> J["11. Performance and 12. API Design"]
    J --> K["13. Microservices"]
    K --> L["14. Deployment and Infrastructure"]
    L --> M["15. System Design Patterns"]
    M --> N["16. Specialized System Practice"]
~~~

The numbered order is recommended for beginners. Experienced engineers can use each module independently as a reference.

## Suggested Eight-Week Plan

| Week | Study |
|---:|---|
| 1 | Core Fundamentals and Networking |
| 2 | Databases |
| 3 | Distributed Systems, Caching, and Messaging |
| 4 | Storage, Reliability, and Security |
| 5 | Observability, Performance, and API Design |
| 6 | Microservices, Deployment, and System Design Patterns |
| 7 | Compact and content-heavy practice systems |
| 8 | Transactional, marketplace, real-time, and data-intensive systems |

For limited interview-preparation time, prioritize:

1. Core Fundamentals
2. Databases
3. Distributed Systems
4. Caching and Messaging
5. Reliability
6. Performance and API Design
7. System Design Patterns
8. URL Shortener, Rate Limiter, Chat, News Feed, E-Commerce, Payments, Ticket Booking, and Inventory

## How to Study Each Topic

Do not study system design through passive reading alone.

1. Read the problem that motivated the concept.
2. Draw the simple design before reading the scaled design.
3. Explain what fails as load, data, or dependencies grow.
4. Introduce the next solution and state exactly what it improves.
5. Write down the new cost, failure mode, or consistency issue.
6. Recreate the architecture diagram without looking.
7. Answer the interview questions aloud.
8. Revisit the topic after two days and again after one week.

A useful self-check is:

~~~text
Can I explain:

1. What problem does this solve?
2. Why was the previous solution insufficient?
3. How does the new solution work?
4. What are its advantages and disadvantages?
5. What new failure modes does it introduce?
6. When should I not use it?
7. How would I observe and recover it?
~~~

## System Design Interview Framework

Use this sequence during a 40-60 minute interview.

### 1. Clarify the Problem

Identify users, primary operations, scope, exclusions, geography, and the most important user journey.

### 2. Define Requirements

Separate:

- Functional requirements: what users and systems must do
- Non-functional requirements: latency, availability, durability, consistency, security, and cost

### 3. Estimate Scale

Estimate only values that influence architecture:

~~~text
average and peak requests/second
read-to-write ratio
storage growth and retention
request and object size
bandwidth
concurrent connections
fanout or write amplification
hot-key and tenant skew
~~~

### 4. Define APIs and Core Data

Show the most important commands and reads. Include idempotency keys, pagination cursors, versions, and state transitions where correctness requires them.

### 5. Start with a Simple Design

Draw the client, service, database, and critical request path. A clear baseline makes later scaling decisions understandable.

### 6. Trace Critical Flows

Walk at least one write and one read step by step. State when the system acknowledges success and which state is authoritative.

### 7. Find the First Bottleneck

Discuss peak load, skew, database contention, hot partitions, network cost, fanout, slow dependencies, and failure boundaries.

### 8. Scale and Protect the System

Introduce only justified mechanisms such as:

- Stateless horizontal scaling and load balancing
- Caching and request coalescing
- Replication, partitioning, and sharding
- Queues, streams, backpressure, and load shedding
- Idempotency, deduplication, and reconciliation
- Regional ownership, failover, and disaster recovery

### 9. Define Consistency and Failure Behavior

Consistency is not one label for the whole system. State it for each important operation.

Walk through:

- Timeout before and after commit
- Duplicate request or event
- Process crash
- Cache or database outage
- Slow consumer or dependency
- Leader, zone, or regional failure
- Restore and reconciliation

### 10. Finish with Operational Readiness

Cover security, privacy, metrics, logs, traces, SLOs, alerts, capacity, cost, backups, and recovery. End by summarizing the most important trade-off.

The [practice module README](./16.%20Specialized%20Systems%20To%20Practice/README.md) contains a detailed minute-by-minute interview workflow, scoring rubric, and reusable checklists.

## Practice Systems

Each practice file is a complete mock interview with clarification dialogue, scale estimation, APIs, data model, diagrams, critical flows, bottlenecks, consistency, failure recovery, security, observability, AWS examples, a five-minute answer, and fifteen follow-up questions.

| # | System | Main Design Focus |
|---:|---|---|
| 1 | [URL Shortener](./16.%20Specialized%20Systems%20To%20Practice/01-url-shortener.md) | Unique IDs, redirects, cache, viral hot keys |
| 2 | [Distributed Rate Limiter](./16.%20Specialized%20Systems%20To%20Practice/02-rate-limiter.md) | Token bucket, atomic state, leases, bounded overshoot |
| 3 | [Notification System](./16.%20Specialized%20Systems%20To%20Practice/03-notification-system.md) | Durable intent, provider routing, retries, callbacks |
| 4 | [Chat System](./16.%20Specialized%20Systems%20To%20Practice/04-chat-system.md) | WebSockets, ordering, fanout, reconnect, presence |
| 5 | [News Feed](./16.%20Specialized%20Systems%20To%20Practice/05-news-feed.md) | Hybrid fanout, ranking, pagination, celebrity skew |
| 6 | [File Storage System](./16.%20Specialized%20Systems%20To%20Practice/06-file-storage-system.md) | Metadata, multipart upload, versioning, synchronization |
| 7 | [Video Streaming System](./16.%20Specialized%20Systems%20To%20Practice/07-video-streaming-system.md) | Transcoding, manifests, adaptive bitrate, CDN |
| 8 | [Search Autocomplete](./16.%20Specialized%20Systems%20To%20Practice/08-search-autocomplete.md) | Prefix indexes, top K, trends, privacy |
| 9 | [E-Commerce Platform](./16.%20Specialized%20Systems%20To%20Practice/09-e-commerce.md) | Checkout saga, pricing, inventory, order workflow |
| 10 | [Payment System](./16.%20Specialized%20Systems%20To%20Practice/10-payment-system.md) | Idempotency, unknown outcomes, ledger, reconciliation |
| 11 | [Food Delivery](./16.%20Specialized%20Systems%20To%20Practice/11-food-delivery.md) | Geo search, courier dispatch, ETA, live tracking |
| 12 | [Ride Sharing](./16.%20Specialized%20Systems%20To%20Practice/12-ride-sharing.md) | Moving supply, matching, assignment, surge |
| 13 | [Logging and Monitoring](./16.%20Specialized%20Systems%20To%20Practice/13-logging-monitoring-system.md) | Telemetry ingestion, cardinality, indexes, alerting |
| 14 | [Web Crawler](./16.%20Specialized%20Systems%20To%20Practice/14-web-crawler.md) | URL frontier, politeness, deduplication, traps |
| 15 | [Ticket Booking](./16.%20Specialized%20Systems%20To%20Practice/15-ticket-booking.md) | Waiting room, expiring holds, scarce-seat correctness |
| 16 | [Collaborative Document Editing](./16.%20Specialized%20Systems%20To%20Practice/16-collaborative-document-editing.md) | OT, CRDT, convergence, snapshots, presence |
| 17 | [Analytics Pipeline](./16.%20Specialized%20Systems%20To%20Practice/17-analytics-pipeline.md) | Event time, watermarks, replay, corrected facts |
| 18 | [Ad Click Tracking](./16.%20Specialized%20Systems%20To%20Practice/18-ad-click-tracking.md) | Attribution, deduplication, fraud, billing facts |
| 19 | [Inventory Management](./16.%20Specialized%20Systems%20To%20Practice/19-inventory-management.md) | Reservations, stock movements, hot SKUs, reconciliation |

## Additional Deep Dives

These long-form documents provide another explanation path for frequently discussed topics:

| Topic | Document |
|---|---|
| Autoscaling | [Auto Scaling](./17.%20Addons/auto-scaling.md) |
| End-to-end caching | [Caching for Speed Optimization](./17.%20Addons/caching-for-speed-optimization.md) |
| CAP theorem | [CAP Theorem](./17.%20Addons/cap-theorem.md) |
| Load balancing | [Load Balancer](./17.%20Addons/load-balancer.md) |
| Messaging and queues | [Messaging and Queues](./17.%20Addons/messaging-and-queues.md) |
| Distributed storage | [Object Storage and Distributed File Systems](./17.%20Addons/object-storage-distributed-file-systems.md) |
| Database scaling | [SQL and NoSQL Scaling](./17.%20Addons/sql-nosql-scaling.md) |
| Database selection | [SQL vs NoSQL](./17.%20Addons/sql-vs-nosql.md) |
| System performance | [System Performance](./17.%20Addons/system-performance.md) |

## Repository Structure

~~~text
.
|-- 1. Core Fundamentals/
|-- 2. Networking/
|-- 3. Databases/
|-- 4. Distributed Systems/
|-- 5. Caching/
|-- 6. Messaging/
|-- 7. Storage/
|-- 8. Reliability/
|-- 9. Security/
|-- 10. Observability/
|-- 11. Performance/
|-- 12. API and Backend Design/
|-- 13. Microservices/
|-- 14. Deployment and Infrastructure/
|-- 15. System Design Patterns/
|-- 16. Specialized Systems To Practice/
|-- 17. Addons/
+-- README.md
~~~

Every structured module has its own README and numbered lesson files.

## Principles Used Throughout the Course

- Start simple and evolve from a measured problem.
- Separate authoritative state from caches, replicas, indexes, and views.
- Design for peak load and skew, not only average traffic.
- Define consistency per operation and business invariant.
- Assume networks can timeout, duplicate, delay, and reorder work.
- Make retried operations idempotent and reconcile external effects.
- Protect dependencies with bounded queues, timeouts, backpressure, and shedding.
- Treat security, observability, recovery, and cost as architecture requirements.
- Prefer explicit trade-offs over claims that one design is universally best.
- Use product requirements to select technology, not the reverse.

## Contributing

Corrections, clearer examples, additional failure cases, and new practice systems are welcome through issues and pull requests.

When adding material:

1. Explain the problem before introducing the solution.
2. Describe what the previous approach could not handle.
3. Include advantages, disadvantages, and new failure modes.
4. Add a realistic example or diagram when it improves understanding.
5. Finish with popular interview questions and expected answer points.

## Disclaimer

This is an independent educational repository. Product and cloud-service names are used as implementation examples. Always verify current service behavior, limits, pricing, and security guidance in official documentation before using a design in production.
