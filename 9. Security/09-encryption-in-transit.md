# Encryption in Transit

## 1. Definition

Encryption in transit protects data while it moves between systems. TLS is the standard mechanism for HTTPS and many service/database connections.

Proper TLS provides confidentiality, integrity, and server authentication. Client authentication requires an additional mechanism such as client certificates/mTLS or application credentials.

## 2. The Problem Before TLS

Plaintext network traffic can be read or modified by anyone able to observe/control a network path. Attackers can steal passwords/tokens, alter responses, or impersonate a service.

"Internal network" is not a sufficient security boundary.

## 3. Basic TLS Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Supported versions/ciphers + key share
    S-->>C: Certificate + selected parameters + key share
    C->>C: Validate hostname, chain, validity, trust
    C->>S: Finished proof
    S-->>C: Finished proof
    Note over C,S: Encrypted authenticated application data
```

Modern TLS establishes ephemeral session keys and authenticates the endpoint using certificates.

## 4. Certificate Validation

Client must validate:

- Trusted certification chain
- Hostname/SAN match
- Validity period
- Signature/algorithm policy
- Revocation/status policy where applicable

Disabling certificate verification turns encryption into a connection with an unknown party and permits man-in-the-middle attacks.

## 5. TLS Termination

TLS may terminate at:

- CDN/edge
- Load balancer/API gateway
- Service instance
- Service mesh proxy

Map every plaintext boundary. If TLS ends at the load balancer and backend traffic is plaintext, the backend path is outside transit protection.

## 6. Re-Encryption and End-to-End Scope

Common pattern:

```text
client --TLS--> edge/load balancer --TLS--> service --TLS--> database
```

Each hop has its own trust, certificate, keys, and logs. Hop-by-hop TLS does not stop a trusted intermediary from seeing data.

## 7. Mutual TLS

mTLS validates certificates on both client and server. It is useful for workload/device authentication and high-trust integrations.

New concerns:

- Client certificate issuance/rotation/revocation
- Identity mapping and authorization
- Operational recovery
- Proxy termination preserving trusted identity

mTLS authenticates certificate identity; it does not decide business permission.

## 8. Workload Identity

Short-lived automatically rotated workload certificates are safer than long-lived shared certificates. Bind certificate identity to service/workload and authorize least privilege.

Avoid using one client certificate/private key across all services.

## 9. TLS Versions and Ciphers

Use currently supported secure TLS versions/configuration, normally TLS 1.2 or 1.3 according to platform/client requirements. Disable SSL and obsolete protocol/cipher options.

Prefer maintained platform defaults and automated scanners over hand-selecting cryptographic primitives without expertise.

## 10. Perfect Forward Secrecy

Ephemeral key exchange means future theft of a long-term server private key does not decrypt previously recorded sessions, assuming secure implementation/parameters.

It does not protect traffic captured after active key compromise or data exposed at endpoints.

## 11. HTTPS Redirect and HSTS

Redirect HTTP to HTTPS, but the first HTTP request can already be attacked. HTTP Strict Transport Security tells browsers to use HTTPS for future requests; preload can protect first visits where suitable.

Roll out HSTS carefully because long max-age/subdomain settings can make misconfigured HTTP-only hosts unreachable.

## 12. Cookies and Mixed Content

- Mark sensitive cookies `Secure`.
- Do not load active HTTP content from HTTPS pages.
- Avoid sensitive data in URLs because TLS does not prevent browser/history/application/proxy logging after termination.

TLS protects the wire, not every endpoint/log.

## 13. Service-to-Service TLS

Protect east-west traffic, especially across hosts, clusters, accounts, or untrusted networks. A service mesh can automate certificates/policy but adds control-plane, proxy, debugging, and expiry failure modes.

Application-layer identity/authorization is still required.

## 14. Database and Messaging Connections

Enable TLS and validate server identity for databases, caches, queues, and object stores. "Encryption enabled" may mean traffic encrypted without hostname verification; check client configuration explicitly.

Credentials sent to an unverified server are compromised.

## 15. Certificate Lifecycle

- Inventory every certificate/owner
- Automate issuance and renewal
- Rotate before expiry
- Protect private keys
- Monitor expiry and handshake failures
- Support revocation/emergency replacement
- Test renewal and clock-skew behavior

Expired certificates are a common availability incident.

## 16. Private-Key Protection

Restrict private-key access to the terminating workload/service. Use managed certificate services, KMS/HSM/secure keystore where appropriate, strict file permissions, and no source-control embedding.

Key compromise requires certificate replacement and incident response.

## 17. TLS and Proxies

At termination, proxies can log headers/bodies and inject forwarding identity. Trust forwarded headers only from known proxies and sanitize client-supplied copies.

Protect proxy-to-service connection and authenticate proxy identity.

## 18. TLS Does Not Prevent

- Compromised client/server endpoint
- XSS/SQL injection/authorization flaws
- Data leakage in logs after decryption
- Traffic analysis/metadata in all cases
- Replay at application level
- Malicious trusted intermediary

It is a transport control within defense in depth.

## 19. Performance

TLS adds handshake CPU/latency but connection reuse, session resumption, hardware acceleration, and TLS 1.3 reduce cost. Security should not be disabled as a performance optimization.

Monitor handshake rate, resumption, certificate validation, and connection churn.

## 20. AWS-Oriented Example

AWS Certificate Manager can provision certificates for supported edge/load-balancer services. An ALB can terminate client TLS and establish TLS to targets. Private CA/service-mesh mechanisms can issue internal certificates.

Define trust and validation on both hops; "inside VPC" is not the design answer.

## 21. Observability and Testing

Monitor protocol/cipher distribution, handshake errors, certificate expiry, hostname/chain failures, plaintext requests, mTLS denial, and backend TLS coverage.

Test untrusted/expired/wrong-host certificates, old protocols, HTTP downgrade, renewal, revoked workload identity, clock skew, proxy header spoofing, and backend interception.

## 22. Advantages

- Confidentiality and integrity on network path
- Server authentication; optional client authentication
- Broad standards/tooling support
- Protects credentials/tokens from passive interception

## 23. Limitations and New Problems

- Certificate/key lifecycle and expiry
- Termination creates plaintext/trust boundaries
- Endpoint compromise still exposes data
- mTLS operational complexity
- Misconfiguration can silently disable validation

## 24. Common Mistakes

- TLS only at public edge
- Certificate verification disabled
- Trusting internal network
- Shared long-lived workload key
- Sensitive values in URLs/logs
- No expiry/renewal monitoring
- mTLS treated as authorization
- Forwarded headers trusted from clients

## 25. Design Checklist

- Which hops carry sensitive/authenticated data?
- Where does TLS terminate and restart?
- How is hostname/trust validation enforced?
- Is client/workload authentication required?
- Which versions/configuration/platform policy apply?
- How are certificates/keys issued, rotated, revoked, and monitored?
- Are HTTP/HSTS/cookie/mixed-content controls correct?
- Are proxies/logs protected after decryption?
- Are database/cache/queue connections verified?

## 26. Interview Summary

Encryption in transit normally uses TLS to provide confidentiality, integrity, and server authentication. Map every hop and termination boundary, validate certificate trust and hostname, use current protocols, secure cookies/HSTS, and automate certificate/private-key lifecycle. mTLS can authenticate workloads but authorization remains separate. TLS protects network paths, not compromised endpoints, application vulnerabilities, or sensitive logging after decryption.

## 27. Popular Interview Questions

### 1. What does TLS provide?

Expected answer points:

- Confidentiality, integrity, server authentication.
- Client identity only with mTLS/application authentication.

### 2. Why validate certificates?

Expected answer points:

- Encryption to an untrusted attacker is insufficient.
- Validate chain, hostname, validity, and policy.

### 3. What is TLS termination?

Expected answer points:

- Endpoint decrypts traffic, such as LB/proxy/service.
- Backend hop must be separately protected and trusted.

### 4. What is mTLS?

Expected answer points:

- Both sides present/validate certificates.
- Workload identity with issuance/rotation/revocation; still needs authorization.

### 5. What is HSTS?

Expected answer points:

- Browser policy to use HTTPS and resist downgrade after/preload.
- Careful rollout due to duration/subdomains.

### 6. TLS 1.2 vs 1.3 at HLD level?

Expected answer points:

- Both modern supported choices; 1.3 simplifies/strengthens handshake and lowers latency.
- Use current platform guidance/client compatibility, disable obsolete SSL/TLS.

### 7. Does TLS protect sensitive URLs from logs?

Expected answer points:

- Wire is encrypted, but endpoint/browser/proxy logs/history can expose URL.
- Keep credentials/secrets out of URLs.

### 8. Why internal TLS?

Expected answer points:

- Networks/hosts/insiders/misrouting are not inherently trusted.
- Authenticates service and protects east-west data.

### 9. What causes certificate outages?

Expected answer points:

- Expiry, failed renewal/deployment, wrong chain/hostname, clock/trust issues.
- Automated rotation, inventory, monitoring, exercises.

### 10. What does TLS not solve?

Expected answer points:

- Endpoint compromise, authorization, injection/XSS, logging, application replay.
- Defense-in-depth context.
