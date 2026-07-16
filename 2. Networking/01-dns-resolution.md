# DNS Resolution

## 1. Why DNS Resolution Exists

Applications usually refer to services by names such as:

```text
www.example.com
api.example.com
inventory.internal
```

Networks route traffic using IP addresses. **DNS resolution** is the process of finding the DNS data associated with a name, most commonly an IPv4 or IPv6 address.

```text
api.example.com -> 203.0.113.20
```

DNS creates a layer of indirection. Clients use a stable name while servers, load balancers, CDNs, or regions behind that name can change.

## 2. The Problem Before DNS

A small network can store mappings in a local hosts file:

```text
203.0.113.20 api.example.com
```

This approach fails at global scale:

- Every client needs an updated copy.
- Changes must be distributed manually.
- Names can conflict.
- One file becomes too large.
- There is no scalable ownership delegation.
- Failover and regional routing are difficult.

DNS solves this with a hierarchical namespace, distributed authority, caching, and delegation.

## 3. DNS Is a Distributed Hierarchy

Consider `api.shop.example.com`:

```text
.                    DNS root
com                  Top-level domain (TLD)
example.com          Registered domain
shop.example.com     Subdomain
api.shop.example.com Hostname
```

The root does not store the final address of every internet host. It delegates `.com` to TLD name servers. The `.com` servers delegate `example.com` to its authoritative servers. The owner of `example.com` controls records within that zone.

This hierarchy distributes both data and administrative responsibility.

## 4. Components in a DNS Lookup

### Application

A browser, mobile app, command-line tool, or service needs an endpoint for a hostname.

### Stub resolver

The operating system's DNS client receives the application's lookup request. It may check local configuration and cache before contacting a recursive resolver.

### Recursive resolver

The recursive resolver finds the answer on behalf of the client and caches it. It may be operated by an ISP, enterprise, public DNS provider, or cloud environment.

### Root name server

Directs the resolver toward the correct TLD servers.

### TLD name server

Directs the resolver toward the authoritative servers for the registered domain.

### Authoritative name server

Returns official records for DNS zones it serves.

## 5. Lookup Order on a Client

The exact behavior depends on operating-system configuration, but a lookup commonly considers:

1. Application or browser DNS cache
2. Operating-system DNS cache
3. Local hosts file or local naming rules
4. Configured recursive resolver
5. Resolver cache
6. DNS hierarchy on a resolver cache miss

This explains why two users may temporarily receive different answers after a DNS change: their caches can contain records obtained at different times.

## 6. Complete Resolution Flow

Suppose no relevant cache contains `api.example.com`.

```mermaid
sequenceDiagram
    participant App as Application
    participant Stub as OS stub resolver
    participant Rec as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative server

    App->>Stub: Resolve api.example.com
    Stub->>Rec: Recursive query
    Rec->>Root: Query api.example.com
    Root-->>Rec: Referral to .com servers
    Rec->>TLD: Query api.example.com
    TLD-->>Rec: Referral to example.com servers
    Rec->>Auth: Query api.example.com
    Auth-->>Rec: A 203.0.113.20, TTL 300
    Rec-->>Stub: 203.0.113.20
    Stub-->>App: 203.0.113.20
```

The application then establishes a transport connection to the returned endpoint. DNS resolution locates the endpoint; it does not create the application connection.

## 7. Recursive vs Iterative Queries

### Recursive query

The requester expects the server to return a final answer or an error. A client normally asks its recursive resolver this way.

### Iterative query

The DNS server returns the best information it has, often a referral to another server. Recursive resolvers commonly follow iterative referrals through root, TLD, and authoritative servers.

```text
Client -> recursive resolver: Find the final answer for me.
Resolver -> hierarchy: Tell me the next authoritative place to ask.
```

## 8. Common DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| `A` | Hostname to IPv4 address | `api.example.com -> 203.0.113.20` |
| `AAAA` | Hostname to IPv6 address | `api.example.com -> 2001:db8::20` |
| `CNAME` | Alias one hostname to another | `www.example.com -> edge.provider.net` |
| `NS` | Authoritative servers for a zone | `example.com -> ns1.provider.net` |
| `MX` | Mail servers for a domain | `example.com -> mail.example.com` |
| `TXT` | Verification and policy text | Ownership or email policy records |
| `SOA` | Zone administration and timing data | Serial number and primary server |
| `SRV` | Service location including port and priority | Service discovery records |
| `PTR` | Reverse IP-to-name mapping | Address -> hostname |
| `CAA` | Which certificate authorities may issue certificates | Domain certificate policy |

A `CNAME` is a DNS alias, not an HTTP redirect. The browser URL does not change merely because the resolved record follows a CNAME.

## 9. CNAME Resolution

An alias can create an additional lookup chain:

```text
www.example.com
  CNAME -> customer.cdn-provider.net
  A     -> 203.0.113.50
```

The resolver follows the alias until it obtains an address or another final record.

Long CNAME chains increase lookup work, latency, and failure dependence. Avoid unnecessary chains and loops.

At the zone apex, such as `example.com`, DNS rules and provider capabilities affect aliasing. Managed DNS providers often offer an alias-like record that returns the target service's address while preserving valid apex behavior.

## 10. TTL and Positive Caching

Each record carries a **Time to Live (TTL)**. A resolver may reuse the answer until that TTL expires.

### Higher TTL

Advantages:

- Fewer authoritative queries
- Faster cached lookups
- Lower DNS cost and load
- Cached access during a brief authoritative outage

Disadvantages:

- Slower traffic migration and failover
- Stale addresses persist longer

### Lower TTL

Advantages:

- Changes are observed sooner by compliant caches
- Faster DNS-based traffic movement

Disadvantages:

- Higher query volume
- More dependence on resolver and authoritative availability
- Does not guarantee immediate client behavior

TTL is an architecture trade-off between cache efficiency and change responsiveness.

## 11. Negative Caching

Resolvers may cache negative answers, such as "name does not exist." This prevents repeated queries for missing names.

Negative caching creates a common deployment surprise:

1. A client queries a hostname before its record exists.
2. The resolver caches the negative answer.
3. The record is created.
4. The client still receives the cached failure until negative caching expires.

Plan hostname creation before clients begin querying it.

## 12. What DNS Propagation Really Means

DNS changes are not pushed to every resolver at once. "Propagation" usually describes old cached records expiring at different times.

A safe planned migration is:

1. Lower the TTL well before the migration.
2. Wait at least the previous TTL period.
3. Deploy and verify the new endpoint.
4. Change the DNS record.
5. Keep the old endpoint working during the transition.
6. Monitor both endpoints.
7. Raise TTL later when the system is stable.

Lowering TTL at the same moment as the endpoint change is too late for caches holding the previous high TTL.

## 13. DNS Transport: UDP and TCP

Traditional DNS queries commonly use UDP because it avoids connection setup and has low overhead.

TCP is used when:

- A response is too large or marked truncated and must be retried over TCP.
- Reliable transfer is needed for operations such as zone transfer.
- A resolver or policy chooses TCP.

Modern DNS can use extension mechanisms that allow larger UDP messages, but oversized fragmented packets can be unreliable across networks. A robust DNS implementation must support both UDP and TCP appropriately.

DNS commonly uses port 53. Encrypted DNS uses different transport arrangements, discussed later.

## 14. DNS over HTTPS and DNS over TLS

Ordinary DNS can expose queried names to network observers between the client and recursive resolver.

- **DNS over HTTPS (DoH):** carries DNS queries over HTTPS.
- **DNS over TLS (DoT):** carries DNS queries over a dedicated TLS connection.

These protect the client-to-resolver path from casual observation and modification. They do not:

- Replace HTTPS between the application and server
- Guarantee that the resolver itself is trustworthy
- Hide the destination IP address from the network
- Provide authoritative DNS record authenticity by themselves

## 15. DNSSEC

**DNS Security Extensions (DNSSEC)** allow a validating resolver to verify a chain of signed DNS data.

DNSSEC provides:

- Origin authentication of DNS data
- Integrity protection against modification
- Authenticated denial of existence

DNSSEC does not encrypt DNS queries. It is complementary to DoH or DoT.

DNSSEC deployment requires correct key and delegation management. Misconfiguration can cause validating resolvers to reject otherwise reachable records.

## 16. DNS-Based Traffic Routing

Authoritative DNS services can choose among endpoints using policies such as:

- Weighted routing
- Geographic routing
- Latency-based routing
- Primary-secondary failover
- Multi-value answers

```mermaid
flowchart TD
    U["User"] --> DNS["Authoritative DNS routing"]
    DNS --> R1["Region A entry point"]
    DNS --> R2["Region B entry point"]
    R1 --> LB1["Regional load balancer"]
    R2 --> LB2["Regional load balancer"]
```

Amazon Route 53 is one managed implementation example. The HLD concept is provider-independent.

## 17. DNS Is Not a Complete Load Balancer

DNS can return several addresses, but distribution is approximate:

- Resolvers cache answers for many users.
- Clients may select addresses differently.
- Request volume per client varies.
- DNS does not know current server connections or request cost.
- Cached unhealthy addresses remain until expiration.
- Existing connections can outlive DNS changes.

A common design uses DNS to select a CDN, global entry point, or regional load balancer. That component performs health-aware request or connection balancing.

## 18. DNS Failover Limitations

Health-checked DNS can stop returning a failed endpoint, but failover is not instantaneous because of:

- Resolver caches
- Operating-system and application caches
- Existing keep-alive or long-lived connections
- Health-check detection delay
- False health-check results
- Client retry behavior

The old endpoint should fail safely, and clients should use bounded connection and request timeouts. DNS failover is one layer in recovery, not the entire strategy.

## 19. Split-Horizon DNS

Split-horizon DNS returns different answers depending on where the query originates.

Example:

```text
api.example.com from public network  -> public load balancer
api.example.com from private network -> private service address
```

Benefits:

- Private routing for internal callers
- Same logical name in different network contexts
- Reduced public exposure

Problems:

- Debugging differs by network location.
- Incorrect resolver configuration produces unexpected answers.
- Certificates and service behavior must remain compatible.
- Developers may see a different endpoint from production clients.

## 20. DNS for Internal Service Discovery

Internal services can resolve names such as:

```text
inventory.service.internal
```

DNS-based discovery is simple and supported by most clients, but fast-changing service environments introduce:

- Stale cached addresses
- Delayed removal of unhealthy instances
- Uneven balancing with long-lived connections
- Limited metadata in basic address records

A service registry, proxy, or platform DNS layer may publish healthy endpoints. The caller still needs connection timeouts, retries, and failure handling.

## 21. Availability Architecture

DNS is a critical dependency. Production authoritative DNS should have:

- Multiple authoritative servers
- Independent network and failure placement
- Anycast or distributed serving where appropriate
- DDoS protection
- Monitored query success and latency
- Controlled, reviewed configuration changes
- Protected registrar and DNS-administration accounts
- Tested emergency access and rollback

Cached answers help during brief DNS outages but become unusable after TTL expiry or for uncached names.

## 22. Common Failure Scenarios

### Incorrect record

A healthy service becomes unreachable or traffic goes to the wrong system. Mitigate with infrastructure as code, review, validation, staged changes, and rollback.

### Expired domain registration

All services under the domain may become unreachable or hijackable. Use protected ownership, renewal controls, alerts, and restricted registrar access.

### Dangling DNS record

A record points to a deleted external resource that another party may claim. Remove records when deprovisioning resources and scan for dangling aliases.

### Resolver outage

Clients cannot discover endpoints even though servers are healthy. Configure resilient resolver infrastructure and monitor from actual client networks.

### DNS amplification attack

Attackers abuse open resolvers or spoofed UDP requests to generate large responses toward a victim. Avoid open recursion, rate-limit appropriately, and use resilient providers.

### Stale failover answer

Clients continue reaching a failed endpoint because of cache or open connections. Combine TTL planning with retries, connection timeouts, load balancers, and graceful old-endpoint behavior.

## 23. Troubleshooting Resolution

A systematic investigation asks:

1. Does the name exist from the affected network?
2. Which resolver answered?
3. Was the answer cached?
4. What record chain was followed?
5. Which authoritative servers own the zone?
6. Are TTL and negative-cache behavior expected?
7. Do UDP and TCP queries both work?
8. Is DNSSEC validation failing?
9. Does split-horizon DNS return a different answer?
10. Does the resolved endpoint accept the intended protocol?

Tools such as `dig` or `nslookup` expose records, TTLs, answer sources, and delegation paths. Endpoint reachability must be tested separately after resolution.

## 24. Advantages

- Stable names decouple clients from endpoint changes.
- Hierarchical delegation scales global ownership.
- Distributed authoritative servers provide resilience.
- Caching lowers latency and server load.
- Routing policies support regional selection and failover.
- The same mechanism supports public and internal naming.

## 25. Disadvantages and New Problems

- Caching makes changes and failover non-instantaneous.
- Misconfiguration can have a large blast radius.
- DNS adds another critical dependency.
- Resolver behavior varies.
- DNS routing lacks fine-grained real-time request information.
- Security requires registrar protection, DNSSEC consideration, and DDoS resilience.
- Split-horizon and alias chains complicate debugging.

## 26. Design Guidelines

- Use stable names, not hard-coded IP addresses.
- Keep alias chains short.
- Choose TTL according to change frequency and failover goals.
- Lower TTL before planned migrations.
- Keep old endpoints alive through cache expiration.
- Use multiple authoritative servers across failure domains.
- Use DNS for coarse endpoint selection and load balancers for instance-level routing.
- Protect registrar and DNS administration with strong access controls.
- Treat DNS configuration as reviewed, versioned infrastructure.
- Monitor public and internal resolution from multiple locations.
- Test both record correctness and endpoint connectivity.

## 27. Common Misconceptions

### "DNS connects the client to the server"

DNS returns endpoint information. A separate transport connection follows.

### "Changing DNS updates every client immediately"

Old answers remain cached until expiry, and existing connections may remain open.

### "A CNAME redirects the browser"

It aliases names during resolution. HTTP redirects occur after connecting to an HTTP server.

### "DNS round robin evenly balances requests"

Caching and client behavior make distribution approximate.

### "DNSSEC encrypts queries"

DNSSEC verifies authenticity and integrity. DoH or DoT encrypts the client-to-resolver transport.

### "Low TTL has no downside"

It increases query volume and resolver dependence while still not guaranteeing instantaneous failover.

## 28. Interview-Ready Summary

DNS resolution translates a hostname into records through local caches, a recursive resolver, and the delegated root-TLD-authoritative hierarchy. TTL controls how long positive and negative answers may be cached, creating a trade-off between efficiency and change speed. DNS commonly uses UDP with TCP support for larger or special exchanges. DNSSEC authenticates records, while DoH and DoT encrypt the client-to-resolver path. DNS can select regions or failover endpoints, but caches and existing connections mean it should normally point to a CDN or load balancer rather than act as the only availability mechanism.

## 29. Popular Interview Questions

### 1. Explain DNS resolution step by step.

Expected answer: The application asks the OS resolver, which checks local sources and queries a recursive resolver. On a cache miss, the resolver follows root, TLD, and authoritative referrals, caches the answer by TTL, and returns it to the client.

### 2. What is the difference between recursive and authoritative DNS?

Expected answer: A recursive resolver finds and caches answers for clients. An authoritative server publishes official records for zones it owns.

### 3. What is the difference between recursive and iterative queries?

Expected answer: A recursive query requests a final result. An iterative query returns an answer or a referral to another DNS server.

### 4. Why does DNS usually use UDP, and when does it use TCP?

Expected answer: UDP has low setup overhead for small queries. TCP is used for truncated or large responses, zone transfers, and cases where reliable connection-oriented delivery is selected.

### 5. What is TTL?

Expected answer: The duration a resolver may cache a DNS record. High TTL improves efficiency; low TTL makes changes visible sooner at higher query cost.

### 6. What is negative DNS caching?

Expected answer: Caching a failure such as non-existent domain, preventing repeated useless queries but delaying visibility if the record is created soon afterward.

### 7. What happens when you change a DNS record?

Expected answer: Authoritative data changes immediately, but resolvers and clients can continue using previous cached answers until their TTLs expire.

### 8. Can DNS be used for load balancing?

Expected answer: It can perform coarse weighted, geographic, latency, or multi-value routing, but caching and lack of live per-request data make distribution approximate.

### 9. Why is DNS failover not instantaneous?

Expected answer: Health detection takes time, old answers are cached, applications may cache independently, and existing connections can outlive the DNS record.

### 10. What is the difference between DNSSEC and DoH?

Expected answer: DNSSEC authenticates DNS data through signatures. DoH encrypts DNS transport between client and resolver. They solve different problems.

### 11. What is split-horizon DNS?

Expected answer: Returning different DNS answers based on requester context, commonly public versus private networks.

### 12. What is a dangling DNS record?

Expected answer: A record points to a deprovisioned external resource that may be claimable, creating availability and takeover risk.

### 13. How would you perform a safe DNS migration?

Expected answer: Lower TTL in advance, wait for old TTL expiry, verify the new endpoint, change records, keep the old endpoint serving, monitor, and raise TTL after stabilization.

### 14. Why might two users resolve the same domain differently?

Expected answer: Different resolver caches, geography-based routing, split-horizon rules, IPv4/IPv6 selection, or staged weighted records.

### 15. Where does DNS fit in a multi-region system?

Expected answer: It chooses a regional or global entry point; regional load balancers then distribute traffic among healthy instances, while application and data recovery handle deeper failure concerns.
