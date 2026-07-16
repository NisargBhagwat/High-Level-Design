# Domain Name System (DNS)

## 1. Why DNS Exists

Computers communicate using network addresses such as IP addresses, while people prefer stable names such as `api.example.com`.

Without DNS, users and applications would need to remember IP addresses. Moving a service to another server would require changing that address in every client.

The **Domain Name System (DNS)** is a distributed naming system that translates domain names into information clients need, most commonly IP addresses.

```text
api.example.com -> 203.0.113.20
```

DNS provides a layer of indirection: clients use a stable name while infrastructure behind that name can change.

## 2. The Problem Before DNS

Early networks could use a shared hosts file containing name-to-address mappings. This approach fails at internet scale:

- Every machine needs an updated copy.
- Name conflicts are difficult to prevent.
- Updates do not propagate efficiently.
- One organization cannot safely manage every name.
- The file grows too large.
- There is no scalable delegation model.

DNS solves this by using a hierarchical namespace, delegated authority, distributed servers, and caching.

## 3. DNS Naming Hierarchy

Consider `api.shop.example.com`:

```text
.                    Root
com                  Top-level domain (TLD)
example.com          Registered domain
shop.example.com     Subdomain
api.shop.example.com Hostname
```

Authority is delegated down the hierarchy. Root servers know where to find `.com` servers. `.com` servers know the authoritative name servers for `example.com`. The owner of `example.com` controls records inside that domain.

This prevents one central database from managing every hostname directly.

## 4. Main DNS Components

### Stub resolver

The DNS client built into the operating system. An application typically asks it to resolve a hostname.

### Recursive resolver

The resolver performs the lookup on the client's behalf and caches results. It may be operated by an ISP, company, public DNS provider, or cloud platform.

### Root name server

It directs the resolver to the appropriate top-level domain server.

### TLD name server

It directs the resolver to the authoritative name server for the registered domain.

### Authoritative name server

It stores the official DNS records for a domain and provides the final answer.

## 5. DNS Resolution Flow

Suppose a client needs `api.example.com` and no relevant cache entry exists.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant A as Authoritative server

    C->>R: Resolve api.example.com
    R->>Root: Where is api.example.com?
    Root-->>R: Ask the .com TLD servers
    R->>TLD: Where is example.com?
    TLD-->>R: Ask these authoritative servers
    R->>A: Address for api.example.com?
    A-->>R: 203.0.113.20, TTL 300
    R-->>C: 203.0.113.20
```

The resolver caches the answer. Later requests can avoid some or all of these steps until the cached result expires.

## 6. Recursive vs Iterative Queries

In a **recursive query**, the requester expects the resolver to return the final answer or an error.

In an **iterative query**, a DNS server returns the best information it has, often a referral to another server.

The client generally sends a recursive request to its recursive resolver. The resolver then performs iterative queries through the DNS hierarchy.

## 7. Common DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| `A` | Maps a name to an IPv4 address | `api.example.com -> 203.0.113.20` |
| `AAAA` | Maps a name to an IPv6 address | `api.example.com -> 2001:db8::20` |
| `CNAME` | Makes one name an alias of another | `www.example.com -> web.example.net` |
| `NS` | Specifies authoritative name servers | `example.com -> ns1.provider.net` |
| `MX` | Identifies mail servers | `example.com -> mail.example.com` |
| `TXT` | Stores text used for verification and policies | SPF or domain ownership data |
| `SOA` | Describes the DNS zone and administrative values | Primary server and serial number |
| `SRV` | Locates a service and port | Service discovery for some protocols |
| `PTR` | Reverse lookup from IP address to name | `203.0.113.20 -> api.example.com` |

A `CNAME` is an alias, not an HTTP redirect. DNS tells the client where to connect; it does not instruct a browser to navigate to a different URL.

## 8. TTL and Caching

Every DNS record has a **Time to Live (TTL)**. TTL tells resolvers how long they may cache the result.

### High TTL

Advantages:

- Fewer queries reach authoritative servers.
- Lower lookup latency for cached answers.
- Better resilience to a brief authoritative DNS outage.

Disadvantages:

- Changes and failovers take longer to reach clients.
- Old addresses may remain in caches.

### Low TTL

Advantages:

- Faster infrastructure changes.
- Faster DNS-based traffic shifting in many cases.

Disadvantages:

- More DNS queries and cost.
- Greater dependency on resolver availability.
- Clients or intermediaries may not respect very low TTLs exactly.

TTL is a trade-off between cache efficiency and change responsiveness.

## 9. DNS in a Scaled Architecture

DNS can map one hostname to:

- A load balancer
- A CDN
- Several IP addresses
- A geographically appropriate endpoint
- An active region, with another region reserved for failover

```mermaid
flowchart LR
    U["Global users"] --> DNS["DNS"]
    DNS --> CDN["CDN or global entry point"]
    CDN --> LB["Regional load balancer"]
    LB --> S1["Server 1"]
    LB --> S2["Server 2"]
```

DNS normally performs coarse-grained endpoint selection. A load balancer performs finer-grained distribution across healthy server instances.

## 10. DNS Routing Strategies

Managed authoritative DNS services commonly support routing policies such as:

- **Simple routing:** return one configured endpoint or set of addresses.
- **Weighted routing:** send an approximate percentage of traffic to each endpoint.
- **Latency-based routing:** direct users toward a region expected to have lower network latency.
- **Geolocation routing:** route based on the user's geographic location.
- **Failover routing:** prefer a primary endpoint and return a secondary when health checks indicate failure.
- **Multi-value responses:** return multiple healthy addresses.

For example, Amazon Route 53 can implement these policies. The architecture concept is not AWS-specific.

## 11. DNS-Based Load Distribution Limitations

Returning multiple addresses through DNS can distribute traffic, but DNS is not a complete replacement for a load balancer:

- Resolvers and clients cache answers.
- Traffic may not be evenly distributed.
- DNS does not see application server connection counts.
- Removing an unhealthy address does not remove cached copies immediately.
- Some clients keep connections open long after resolution.
- Fine-grained path or header routing is not available.

DNS is useful for selecting a region, CDN, or load-balancer endpoint. The selected endpoint can then perform real-time health-aware balancing.

## 12. Availability and Failure Scenarios

### Authoritative name server failure

Use multiple authoritative servers, ideally across independent failure domains. Cached records may continue working until TTL expiration.

### Stale records after a deployment

Lower the TTL before a planned migration, wait for the old TTL period, perform the change, and keep the old endpoint operational during propagation.

### DNS resolver failure

Clients may have alternate resolvers, but resolution can fail even when the application servers are healthy. DNS must be monitored as a production dependency.

### Region failure

Health-checked DNS can direct new resolutions to another region. Existing caches and connections mean failover is not instantaneous.

### DNS misconfiguration

A single incorrect record can make a healthy system unreachable. Use review, automation, staged changes, and rollback procedures.

## 13. DNS Security

### DNS spoofing and cache poisoning

An attacker attempts to make a resolver cache a false answer. Randomized query identifiers, source ports, and DNSSEC help reduce this risk.

### DNSSEC

DNS Security Extensions allow resolvers to verify that DNS data was signed by the authoritative zone and was not modified. DNSSEC provides authenticity and integrity of DNS answers; it does not encrypt DNS queries.

### Encrypted DNS

DNS over HTTPS and DNS over TLS protect DNS queries between a client and its resolver. They do not replace HTTPS between the client and the application.

### DDoS attacks

DNS infrastructure can be attacked directly or abused for amplification. Production systems use distributed, rate-limited, resilient authoritative DNS services.

## 14. DNS and Service Discovery

Public DNS helps users locate public services. Internal systems also need service discovery.

For example, an order service may resolve `inventory.internal` to healthy inventory instances. DNS-based service discovery is simple and widely supported, but fast-changing environments must account for TTLs, stale endpoints, and client connection reuse.

Some platforms combine DNS with a service registry or proxy that performs active health checking and more dynamic routing.

## 15. Advantages

- Human-readable, stable service names
- Decoupling of names from changing addresses
- Hierarchical delegation of ownership
- Distributed and highly scalable architecture
- Caching that reduces latency and authoritative load
- Support for regional routing and disaster recovery
- Foundation for public and internal service discovery

## 16. Disadvantages and New Problems

- Cached records make changes non-instantaneous.
- DNS failure can make healthy services unreachable.
- Misconfiguration has a large blast radius.
- DNS routing has limited real-time load information.
- The protocol has security threats such as spoofing and DDoS.
- Debugging is affected by multiple cache layers.

These issues are managed through redundant DNS providers or servers, sensible TTLs, health checks, change automation, DNSSEC, monitoring, and load balancers behind DNS.

## 17. Design Guidelines

- Use stable DNS names instead of embedding IP addresses in clients.
- Use multiple authoritative name servers across failure domains.
- Choose TTL based on expected change rate and failover goals.
- Lower TTL before planned migration, not at the moment of migration.
- Keep the previous endpoint alive until old cached records expire.
- Use DNS for coarse routing and a load balancer for instance-level routing.
- Monitor resolution from multiple networks and regions.
- Treat DNS configuration as reviewed, version-controlled infrastructure.
- Remember that DNS failover is not instantaneous.

## 18. Common Misconceptions

### "DNS creates the network connection"

DNS only helps locate an endpoint. The client establishes the TCP, QUIC, or other connection afterward.

### "A low TTL guarantees immediate failover"

Resolvers, applications, and open connections may continue using old information.

### "CNAME redirects a browser"

A CNAME aliases a DNS name. An HTTP redirect is a response from an HTTP server.

### "DNS round robin evenly distributes traffic"

Caching, client behavior, and different request volumes make distribution approximate.

### "DNSSEC encrypts DNS"

DNSSEC verifies authenticity and integrity. Encrypted DNS protocols provide transport confidentiality to the resolver.

## 19. Interview-Ready Summary

DNS is a hierarchical, distributed naming system that translates stable domain names into endpoint information. A client normally asks a recursive resolver, which uses caches or queries root, TLD, and authoritative servers. TTL controls the trade-off between caching efficiency and change speed. DNS can provide regional routing and failover, but caching makes failover approximate, so DNS usually points to a CDN or load balancer rather than individual application instances.

## 20. Popular Interview Questions

### 1. What happens after entering a URL in a browser?

Expected answer: Check local caches, resolve DNS through a resolver if needed, establish a network connection, perform TLS for HTTPS, send an HTTP request, receive the response, and render the content.

### 2. How does DNS resolution work?

Expected answer: The client asks a recursive resolver. On a cache miss, it follows referrals from root to TLD to the domain's authoritative server, returns the answer, and caches it according to TTL.

### 3. What is the difference between recursive and authoritative DNS?

Expected answer: A recursive resolver finds answers for clients and caches them. An authoritative server holds the official records for zones it manages.

### 4. What is TTL, and how do you select it?

Expected answer: TTL is the allowed cache lifetime. High TTL improves cache efficiency and resilience; low TTL allows faster changes but increases queries and still does not guarantee immediate propagation.

### 5. What is the difference between an A record and a CNAME?

Expected answer: An A record maps a name to an IPv4 address. A CNAME makes one hostname an alias of another hostname.

### 6. Can DNS be used as a load balancer?

Expected answer: It can perform coarse or approximate distribution, but caching and lack of real-time server information mean it is usually combined with a proper load balancer.

### 7. How does DNS-based failover work, and what are its limitations?

Expected answer: Health checks cause DNS to return a secondary endpoint, but cached answers and existing connections can continue using the failed endpoint until refreshed.

### 8. What is DNS propagation?

Expected answer: The informal term for the period during which old cached records expire and resolvers begin returning new records. There is no single global push operation.

### 9. What is DNSSEC?

Expected answer: A chain-of-trust mechanism that signs DNS data so validating resolvers can detect forged or modified answers. It does not encrypt the query.

### 10. How would you perform a low-risk endpoint migration?

Expected answer: Lower TTL in advance, wait for prior caches to expire, deploy and verify the new endpoint, update DNS gradually if possible, monitor, and keep the old endpoint available through the transition.

### 11. Why can a service be healthy but unreachable?

Expected answer: DNS can fail or be misconfigured independently of the application. Other possibilities include routing, firewall, TLS, load balancer, and client-side failures.

### 12. Where does DNS fit in a multi-region architecture?

Expected answer: It can choose a regional entry point based on latency, geography, weight, or health. A regional load balancer then distributes traffic among local instances.
