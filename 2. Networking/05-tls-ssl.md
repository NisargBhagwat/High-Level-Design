# TLS and SSL

## 1. What TLS Is

**TLS (Transport Layer Security)** protects data exchanged between network endpoints.

TLS provides three core properties:

- **Confidentiality:** observers cannot read protected application data.
- **Integrity:** undetected modification is prevented.
- **Authentication:** the client can verify the identity represented by the server certificate; mutual TLS can authenticate both sides.

HTTPS is HTTP carried through TLS.

## 2. SSL vs TLS

SSL was the predecessor to TLS. SSL versions are obsolete and insecure.

People still informally say:

- SSL certificate
- SSL termination
- SSL handshake

Modern secure systems use TLS, even when product names retain the term SSL.

In an interview, say: "SSL is the historical predecessor; production systems should use supported TLS versions and configurations."

## 3. The Problem with Plaintext Communication

Without transport security, an attacker able to observe or alter the network path may:

- Read credentials, messages, and personal data
- Modify requests or responses
- Inject malicious content
- Impersonate a server
- Steal session tokens
- Redirect transactions

```mermaid
flowchart LR
    C["Client"] -->|Plaintext request| N["Untrusted network"]
    N --> S["Server"]
    A["Attacker on path"] -. reads or changes .-> N
```

TLS creates an authenticated encrypted channel over an untrusted network.

## 4. Cryptographic Building Blocks

TLS combines several techniques rather than using one kind of encryption for everything.

### Symmetric encryption

The same secret key encrypts and decrypts data.

Advantages:

- Fast for large amounts of traffic

Challenge:

- Both sides need to establish the shared secret securely.

TLS uses symmetric session keys for bulk application data.

### Asymmetric cryptography

A public and private key are mathematically related. The private key remains secret; the public key can be shared.

TLS uses asymmetric techniques for identity signatures and secure key-establishment processes, depending on the negotiated design.

### Hash function

A one-way function produces a fixed-size digest. Cryptographic hashes support integrity constructions, signatures, and transcript verification.

### Digital signature

The holder of a private key signs data. Others verify the signature using the public key, proving control of the private key and detecting modification.

## 5. Why TLS Uses Symmetric Session Keys

Public-key operations are computationally more expensive than symmetric encryption. TLS therefore uses asymmetric mechanisms to authenticate and establish shared secrets, then efficient symmetric keys to protect application traffic.

```text
Certificate/private key -> prove identity
Key exchange -> derive shared session secrets
Symmetric keys -> protect HTTP or other application data
```

The exact cryptographic operations depend on the TLS version and cipher suite.

## 6. Certificates

A server certificate binds a public key to an identity, commonly one or more DNS names.

A certificate includes information such as:

- Subject names
- Public key
- Issuer
- Validity period
- Signature by the issuer
- Usage constraints
- Serial number

The certificate does not contain the server's private key. The private key must remain protected on the server or termination component.

## 7. Certificate Authorities and Trust Chain

Browsers and operating systems maintain trusted root certificate authorities (CAs).

A typical chain is:

```text
Trusted root CA
  signs -> Intermediate CA
    signs -> Server certificate for api.example.com
```

The server usually presents its leaf certificate and required intermediate certificates. The client validates the chain to a trusted root already in its trust store.

Using intermediates limits how often highly protected root keys need to be used and allows scoped issuance and revocation practices.

## 8. What a Client Validates

During server authentication, a client checks:

- The certificate is valid for the requested hostname.
- The current time is within the certificate validity period.
- Signatures form a valid chain to a trusted root.
- The certificate is allowed for server authentication.
- The chain and key parameters meet policy.
- Revocation information may be considered according to client behavior.

If hostname validation is disabled, encryption can occur with the wrong or malicious server. Encryption without verified identity does not prevent man-in-the-middle attacks.

## 9. TLS Handshake at a High Level

A simplified modern handshake:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Supported versions, algorithms, key share, server name, protocols
    S-->>C: Selected parameters, key share, certificate, proof
    C->>C: Validate certificate and proof
    C->>S: Finished proof
    Note over C,S: Shared traffic keys established
    C->>S: Encrypted application request
    S-->>C: Encrypted application response
```

The handshake:

1. Negotiates compatible security parameters.
2. Authenticates the server.
3. Establishes shared secrets.
4. Verifies the handshake transcript was not modified.
5. Derives directional traffic keys.

This description is intentionally architectural. Implement TLS through trusted libraries, not custom cryptographic code.

## 10. Server Name Indication (SNI)

Many domains share one IP address or load balancer. The client communicates the intended server name early in TLS setup using SNI so the endpoint can select the correct certificate and configuration.

```text
One edge IP
  -> certificate/config for api.example.com
  -> certificate/config for shop.example.net
```

Traditional SNI exposure can reveal the requested hostname to network observers even though later HTTP traffic is encrypted. Newer privacy mechanisms aim to protect more handshake metadata, but deployment support must be considered.

## 11. Application-Layer Protocol Negotiation (ALPN)

ALPN lets the endpoints select an application protocol during TLS setup.

Examples:

```text
h2       -> HTTP/2
http/1.1 -> HTTP/1.1
```

This avoids an additional application-level negotiation round trip and allows one secure port to support multiple HTTP versions.

## 12. Perfect Forward Secrecy

With ephemeral key exchange, compromise of a server's long-term certificate private key in the future should not allow an attacker to decrypt previously recorded sessions.

This property is commonly called forward secrecy.

It does not protect sessions if endpoint memory, active session keys, or application plaintext are compromised while in use.

## 13. TLS Record Protection

After the handshake, TLS divides application data into records and protects them with authenticated encryption.

Authenticated encryption provides:

- Confidentiality
- Integrity
- Authentication of the protected record under the session key

If protected bytes are modified, verification fails rather than silently delivering altered plaintext.

TLS protects data in transit. The application sees decrypted data at endpoints and must protect it in memory, logs, databases, caches, and backups according to sensitivity.

## 14. Session Resumption

Repeated full handshakes add latency and cryptographic work. Session resumption allows endpoints to reuse securely established session information to create a new connection more efficiently.

Benefits:

- Faster reconnects
- Lower server CPU
- Better mobile and short-connection performance

New concerns:

- Resumption secrets or tickets require protection and rotation.
- Multiple termination nodes need a compatible resumption design.
- Long ticket lifetimes increase exposure.
- Early data can have replay risk.

## 15. Zero-RTT Early Data

Some resumed sessions can send application data before the new handshake fully completes.

This reduces latency, but early data may be replayed. Suitable operations are limited to those that are safe and idempotent under the application's replay model.

Do not accept payment, inventory decrement, account change, or other non-idempotent actions through early data without robust replay prevention.

## 16. TLS Termination Architectures

### Terminate at the application

```text
Client --TLS--> Application server
```

Advantages:

- Encryption reaches the application process.
- Fewer trusted intermediaries see plaintext.

Disadvantages:

- Every application instance manages certificates and TLS work.
- Central routing has less access to HTTP details unless it also terminates or uses another mechanism.

### Terminate at a reverse proxy or load balancer

```mermaid
flowchart LR
    C["Client"] -->|TLS| LB["Load balancer/proxy"]
    LB -->|HTTP or new TLS| A["Application"]
```

Advantages:

- Central certificate management
- TLS offload from application instances
- Layer 7 routing, WAF, and observability
- Consistent security policy

New trust concern:

- The proxy sees plaintext and must be protected.
- Backend traffic needs an explicit security decision.

### TLS passthrough

The load balancer routes encrypted connections without decrypting them.

Advantages:

- End-to-end client-to-application TLS session
- Proxy cannot inspect application plaintext

Disadvantages:

- Limited HTTP-aware routing and security features
- Certificate management remains at applications
- Less centralized request observability

### TLS re-encryption

The edge terminates client TLS and creates a separate TLS connection to the backend.

This protects traffic on both network segments while enabling Layer 7 routing at the edge. The edge remains a trusted plaintext-processing component.

## 17. Mutual TLS (mTLS)

Normal public HTTPS authenticates the server to the client. **Mutual TLS** also requires the client to present a certificate.

Use cases:

- Service-to-service identity
- Enterprise device authentication
- Partner integrations
- High-trust administrative systems

Benefits:

- Strong cryptographic identity for both endpoints
- Credentials can be short-lived and scoped
- Useful in zero-trust network designs

New problems:

- Certificate issuance and rotation for every client or workload
- Revocation and trust-bundle distribution
- Identity-to-authorization mapping
- Debugging expiration and chain failures
- Protecting client private keys

mTLS proves an identity represented by a certificate. The application must still authorize the requested action.

## 18. Public Key Infrastructure (PKI)

PKI is the system of roles, policies, keys, certificates, issuance, distribution, renewal, and revocation that supports certificate trust.

For internal mTLS, a system needs:

- Trusted certificate authority hierarchy
- Workload identity enrollment
- Short-lived certificate issuance
- Automated renewal
- Trust-bundle rotation
- Revocation or rapid-expiry strategy
- Audit and incident response

The cryptographic handshake is only one part; lifecycle automation determines operational reliability.

## 19. Certificate Rotation

Certificates expire, private keys may be compromised, and trust policies change.

A safe rotation process:

1. Issue the replacement before expiry.
2. Deploy it to termination points.
3. Support overlapping trust where clients need it.
4. Verify from external and internal paths.
5. Remove old material after transition.
6. Monitor expiry continuously.

Automate renewal and alert well before expiration. A certificate outage can make a healthy application unavailable to every secure client.

## 20. TLS and Load Balancers

A load balancer can provide:

- Certificate selection using SNI
- TLS version and cipher policy
- ALPN negotiation
- Session resumption
- Client certificate validation
- Backend re-encryption
- Central handshake metrics

Amazon Application Load Balancer or a comparable managed Layer 7 balancer is one implementation example. The architectural decisions remain provider-neutral.

## 21. Performance Costs and Optimizations

TLS adds:

- Handshake round trips
- Public-key computation during setup
- Symmetric encryption/decryption CPU
- Certificate validation work
- Additional bytes

Optimizations include:

- Reuse connections.
- Use session resumption.
- Terminate near users through a CDN or edge.
- Use supported hardware acceleration where available.
- Keep certificate chains complete but not unnecessarily long.
- Prefer modern efficient cipher suites selected by maintained libraries.
- Avoid unnecessary service hops and repeated termination.

For most applications, disabling TLS for performance is not an acceptable optimization. Measure and optimize implementation or connection reuse instead.

## 22. What TLS Does Not Solve

TLS does not protect against:

- SQL injection
- Broken authorization
- Malicious authenticated users
- Compromised client or server endpoints
- Sensitive data written to logs
- Insecure database storage
- Application logic errors
- Traffic analysis based on addresses, timing, and sizes
- Secrets exposed before encryption or after decryption

TLS is necessary transport protection, not complete application security.

## 23. Common TLS Failures

### Expired certificate

Clients reject the connection. Prevent with automated issuance, renewal, and expiry monitoring.

### Hostname mismatch

The certificate does not cover the requested DNS name. Correct certificate selection and SNI configuration.

### Missing intermediate certificate

Some clients cannot build a trust chain. Serve the required chain correctly.

### Unsupported versions or algorithms

Client and server share no acceptable configuration. Maintain a compatibility policy without enabling obsolete security.

### Clock error

Incorrect client or server time makes certificates appear not-yet-valid or expired. Use reliable time synchronization.

### Untrusted internal CA

Clients do not possess the required trust root. Distribute and rotate trust bundles carefully.

### Backend verification disabled

A proxy encrypts to a backend but does not verify its identity, leaving room for internal interception. Validate backend certificates according to the trust model.

## 24. Security Configuration Principles

- Disable obsolete SSL and unsupported old TLS versions.
- Use maintained TLS libraries and safe defaults.
- Protect private keys with least privilege.
- Automate certificate issuance and rotation.
- Verify hostnames and certificate chains.
- Encrypt internal traffic where the threat model requires it.
- Use mTLS for workload identity only with lifecycle automation.
- Restrict early data to replay-safe operations.
- Monitor handshake failures and downgrade/fallback patterns.
- Never implement custom cryptography for ordinary application transport.

## 25. Observability

Useful metrics and logs include:

- Handshake latency
- Handshake success/failure rate
- Negotiated TLS version and cipher family
- Certificate expiry time
- Hostname and chain validation errors
- Session resumption rate
- Client-certificate failures
- Backend TLS failures
- Connection reuse
- CPU used by encryption and handshakes

Do not log private keys, session secrets, full credentials, or decrypted sensitive payloads merely for debugging.

## 26. Advantages

- Protects confidentiality in transit
- Detects modification
- Authenticates servers through certificates
- Can authenticate clients through mTLS
- Supports secure protocol negotiation
- Standardized and broadly implemented
- Enables secure use of untrusted networks

## 27. Disadvantages and New Problems

- Handshake latency and CPU cost
- Certificate and key lifecycle management
- Expiry can cause outages
- Termination points become trusted sensitive infrastructure
- mTLS creates identity-distribution complexity
- Encrypted traffic reduces passive network inspection
- Misconfiguration can remove security despite apparent encryption
- Session resumption and early data add security decisions

## 28. Real-World Example: Public API with Internal Services

```mermaid
flowchart LR
    C["Mobile client"] -->|HTTPS| G["API gateway"]
    G -->|mTLS| O["Order service"]
    O -->|mTLS| P["Payment service"]
    O -->|TLS| D[("Database")]
```

Design intent:

- Public certificate authenticates the API endpoint.
- Gateway authenticates the user's token and authorizes routes.
- Internal certificates authenticate service workloads.
- Application authorization still decides whether the user can access an order.
- Database TLS protects transport; database access controls protect operations.

TLS identity and application identity complement rather than replace each other.

## 29. Design Guidelines

- Use TLS for all public production traffic.
- Define whether TLS terminates, passes through, or re-encrypts at each hop.
- Keep termination points within the trusted security boundary.
- Automate certificate renewal and test rotation.
- Use short-lived workload certificates for mTLS where operationally feasible.
- Reuse secure connections to reduce setup overhead.
- Validate backend identity, not only encrypt bytes.
- Keep non-idempotent operations out of replayable early data.
- Monitor certificate expiry and handshake health from real client paths.
- Maintain a documented compatibility and deprecation policy.

## 30. Common Misconceptions

### "SSL and TLS are equally current options"

SSL is obsolete. The modern protocol is TLS.

### "TLS encrypts data everywhere"

It protects data between TLS endpoints. Data is plaintext inside trusted endpoint processes unless another protection applies.

### "A certificate encrypts all traffic directly"

The certificate helps authenticate identity and establish secrets; symmetric session keys protect bulk traffic.

### "HTTPS means the application is secure"

It does not fix authorization, injection, endpoint compromise, or insecure storage.

### "mTLS authorizes every request"

It establishes client or workload identity. Business authorization still decides allowed resources and actions.

### "Encryption without certificate validation is safe"

An attacker can terminate an encrypted connection using their own identity if the client does not verify the expected server.

## 31. Interview-Ready Summary

TLS creates an authenticated encrypted transport channel using certificates, asymmetric identity and key-establishment mechanisms, and efficient symmetric traffic keys. Clients validate hostname, validity, key usage, signatures, and a chain to a trusted root. TLS may terminate at the application, load balancer, proxy, or CDN; re-encryption protects backend hops, while passthrough preserves end-to-end termination. mTLS authenticates both endpoints but adds PKI lifecycle complexity. TLS protects data in transit, not application logic or stored data, and certificate automation is essential for availability.

## 32. Popular Interview Questions

### 1. What is the difference between SSL and TLS?

Expected answer: SSL is the obsolete predecessor. Modern secure deployments use supported TLS versions, though "SSL" remains in informal terminology.

### 2. What security properties does TLS provide?

Expected answer: Confidentiality, integrity, and endpoint authentication, normally server authentication and optionally mutual authentication.

### 3. Explain a TLS handshake at a high level.

Expected answer: The endpoints negotiate parameters, establish shared secrets, the server proves certificate identity, both verify the transcript, and derive symmetric traffic keys.

### 4. Why are both asymmetric and symmetric cryptography used?

Expected answer: Asymmetric techniques authenticate and establish secrets; symmetric encryption efficiently protects bulk application data.

### 5. How does certificate validation work?

Expected answer: Verify hostname, validity period, usage, signatures, and chain through intermediates to a trusted root, plus applicable policy and revocation behavior.

### 6. What is SNI?

Expected answer: The hostname indication sent during TLS setup so a shared endpoint can select the correct certificate and configuration.

### 7. What is ALPN?

Expected answer: TLS negotiation of the application protocol, such as HTTP/2 versus HTTP/1.1.

### 8. What is TLS termination?

Expected answer: The point where encrypted traffic is decrypted, such as a CDN, load balancer, reverse proxy, or application server.

### 9. TLS termination vs passthrough vs re-encryption?

Expected answer: Termination decrypts at the intermediary; passthrough leaves the client TLS session to the backend; re-encryption terminates then creates a separate protected backend connection.

### 10. What is mutual TLS?

Expected answer: Both server and client present certificate identities. It is useful for workload or device authentication but still requires authorization and PKI automation.

### 11. What is forward secrecy?

Expected answer: Future compromise of a long-term certificate private key should not decrypt previously recorded sessions established with ephemeral key exchange.

### 12. What is session resumption?

Expected answer: Reusing secure session information to reduce reconnect handshake latency and CPU while managing ticket lifetime and key rotation.

### 13. What is the risk of TLS 0-RTT data?

Expected answer: Early data can be replayed, so it must be restricted to operations safe under replay or protected with application-level controls.

### 14. Does HTTPS protect data at rest?

Expected answer: No. It protects transport between TLS endpoints. Databases, files, logs, backups, and endpoint memory need separate controls.

### 15. How do you prevent certificate-expiry outages?

Expected answer: Automated issuance and renewal, sufficient validity overlap, external monitoring, tested rotation, protected CA access, and alerts well before expiry.

### 16. Why encrypt traffic between internal services?

Expected answer: Internal networks are not automatically trusted; encryption limits observation and modification, and mTLS can establish workload identity according to a zero-trust model.
