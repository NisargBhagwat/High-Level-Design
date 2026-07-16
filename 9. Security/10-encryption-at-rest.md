# Encryption at Rest

## 1. Definition

Encryption at rest protects stored data by converting plaintext to ciphertext using cryptographic keys. It can be applied at disk, filesystem, database, object, field, backup, or application layer.

It primarily reduces exposure when storage media, snapshots, backups, or lower-level storage access are compromised.

## 2. Start With Threat Model

Ask who must be prevented from reading data:

- Person who steals a disk/snapshot
- Cloud/storage administrator
- Database administrator
- Attacker with read-only database dump
- Compromised application server
- Another tenant/account

Disk encryption does not protect against an attacker using the running application's authorized decryption path.

## 3. Minimize Data First

The safest sensitive data is data not stored. Apply collection limitation, tokenization, retention, and deletion before encryption.

Encryption reduces risk; it does not remove compliance, access-control, backup, and breach responsibilities.

## 4. Encryption Layers

### Disk/volume encryption

Protects physical media/snapshot boundary; transparent to app.

### Filesystem/storage-service encryption

Protects objects/files with service-managed keys and access controls.

### Database transparent encryption

Protects files/backups at database storage layer; normal SQL users see plaintext.

### Column/field/application encryption

Encrypts selected values before storage, protecting against some database-layer access.

### Client-side/end-to-end encryption

Only client/intended endpoint owns decrypt key; strongest provider blindness but difficult search/recovery/sharing.

## 5. Encryption Does Not Replace Authorization

If the application can decrypt every row and exposes an insecure endpoint, encryption at rest does not stop data leakage.

Use least-privilege data access, tenant isolation, query controls, audit, and application authorization.

## 6. Authenticated Encryption

Use authenticated encryption (AEAD), which protects confidentiality and detects tampering, such as AES-GCM or another maintained platform-approved scheme.

Encryption without integrity can permit ciphertext modification attacks. Never invent a custom cipher/mode/composition.

## 7. Nonces and IVs

Many modes require a nonce/IV with strict uniqueness/randomness rules. Reusing a nonce with the same key can catastrophically break security.

Use a mature library/KMS/encryption SDK that handles nonce generation and metadata correctly.

## 8. Envelope Encryption

```mermaid
flowchart LR
    K["KMS master/key-encryption key"] -->|"generate/protect"| D["Data key"]
    D -->|"encrypt"| P["Plaintext data"]
    P --> C["Ciphertext"]
    D --> E["Encrypted data key stored with ciphertext"]
```

- Data encryption key encrypts data locally.
- Key-encryption key in KMS/HSM encrypts the data key.
- Store ciphertext plus encrypted data key/algorithm/version/nonce.
- KMS decrypts data key only for authorized context.

This scales without sending every data byte through KMS.

## 9. Key Separation

Store keys separately from encrypted data and separate duties for:

- Key administrators
- Key users/decryptors
- Data administrators
- Backup/recovery operators

One identity with unrestricted data and key access defeats the intended boundary.

## 10. Key Hierarchy and Scope

Use different keys/scopes where it meaningfully limits blast radius:

- Environment/account
- Tenant (for high isolation requirements)
- Data class/domain
- Region

Too many keys create cost/operational burden; one global key creates huge blast radius. Choose from threat/compliance model.

## 11. Encryption Context/AAD

Authenticated additional data can bind ciphertext to nonsecret context such as tenant, record type, or purpose.

The exact same context is required to decrypt, helping prevent ciphertext substitution. Context is usually not secret and may be logged; never place sensitive values there casually.

## 12. Key Rotation

Rotation can mean:

- New key version for future writes
- Rewrapping encrypted data keys under a new master key
- Re-encrypting all data with new data keys

These have different cost and threat response. Keep old key versions available for old ciphertext until migrated/expired, and test rollback/recovery.

## 13. Key Deletion

Deleting a key can make all dependent data and backups permanently unreadable (crypto-shredding). Use waiting periods, dependency inventory, dual approval, and tested recovery.

Key backup/DR must align with data RTO/RPO.

## 14. Search and Indexing

Randomized encryption prevents normal equality/range/full-text queries. Options:

- Keep nonsensitive searchable metadata
- Deterministic encryption/token for equality (leaks equality/frequency)
- Blind keyed index with defined leakage
- Decrypt in trusted application after narrowed query
- Specialized cryptographic systems

Every searchable-encryption technique leaks something; document it.

## 15. Backups and Replicas

Encrypt backups, snapshots, exports, logs, replicas, temporary files, and data lakes. Verify recovery site has authorized keys without placing data and unrestricted keys in the same failure domain.

Test restore and decryption before an incident.

## 16. Multi-Tenant Systems

At minimum enforce tenant-aware access and encryption context. Per-tenant keys improve revocation/isolation but make key lifecycle, query, backup, and migration more complex.

Encryption does not fix missing tenant filters.

## 17. Secrets vs Data Encryption Keys

Keys are high-value secrets. Store/manage them in KMS/HSM/key vault, not source, database beside ciphertext, or plain environment files.

Applications should receive decrypt permission/short-lived identity rather than exportable master key when possible.

## 18. Application-Level Example

Store metadata with ciphertext:

```json
{
  "version": 2,
  "algorithm": "AES-256-GCM",
  "keyId": "customer-data-v3",
  "encryptedDataKey": "...",
  "nonce": "...",
  "ciphertext": "...",
  "authTag": "..."
}
```

Use a maintained encryption SDK rather than implementing cryptographic framing manually.

## 19. AWS-Oriented Example

AWS KMS manages key authorization and cryptographic operations. S3, EBS, RDS, and many services support at-rest encryption. Envelope encryption uses KMS-protected data keys; application/field encryption can add a stronger boundary where the threat model requires it.

Service-side encryption is not automatically application-level secrecy from every authorized service role.

## 20. Availability and Performance

Key service latency/outage can block reads/writes. Use envelope encryption, bounded data-key caching where safe, Multi-AZ managed key service, quotas, and a defined failure policy.

Failing open with plaintext is usually unacceptable. Monitor decrypt errors, throttling, cache, and key expiry/disable state.

## 21. Observability and Audit

Audit key creation, policy/grant changes, encrypt/decrypt anomalies, disable/deletion scheduling, rotation, and cross-account use. Never log plaintext data keys or sensitive plaintext.

Tie decryption to principal, purpose, resource context, and request correlation where possible.

## 22. Testing

Test unauthorized data/key identities, wrong context, modified ciphertext/tag, old/new key versions, key disable/rotation/deletion safeguards, KMS throttling/outage, backup restore, cross-Region recovery, and sensitive temporary/log paths.

## 23. Advantages

- Protects storage media/snapshot/dump boundaries
- Supports compliance and key-based access control
- Envelope encryption scales and limits master-key exposure
- Field encryption can reduce database-admin exposure

## 24. Limitations and New Problems

- Key lifecycle and availability become critical
- Running application may still decrypt/exfiltrate
- Search/indexing/analytics complexity
- Rotation/recovery/performance overhead
- Misplaced keys or broad decrypt permission defeat protection

## 25. Common Mistakes

- "Encrypted at rest" without threat model/layer
- Key beside ciphertext or in source
- Encryption without authenticated integrity
- Nonce reuse/custom cryptography
- Backups/logs/temp files omitted
- Key rotation confused with re-encryption
- No key recovery/deletion safeguards
- Assuming encryption replaces authorization

## 26. Design Checklist

- What data is sensitive and can it be avoided/tokenized?
- Which attacker/boundary must encryption stop?
- Which layer(s) need encryption?
- Which approved AEAD/library/service is used?
- How are data/master keys generated, scoped, separated, cached, rotated, revoked, recovered?
- What context binds ciphertext?
- What query/search leakage is acceptable?
- Are backups/logs/replicas/temp paths covered?
- What happens when key service fails?
- Are decrypt and key-admin actions audited?

## 27. Interview Summary

Encryption at rest protects storage boundaries, not insecure applications. Begin with data minimization and threat model, select disk/database/field/client-side layers accordingly, and use authenticated encryption through maintained libraries. Envelope encryption separates scalable data keys from KMS/HSM master keys. Design key scope, least-privilege decrypt access, context, rotation, deletion, backup recovery, query leakage, and key-service availability. Encryption complements authorization and audit.

## 28. Popular Interview Questions

### 1. What does at-rest encryption protect?

Expected answer points:

- Stolen media/snapshot/backup/lower storage access depending on layer.
- Not an attacker using authorized running app/decrypt path.

### 2. Disk vs field encryption?

Expected answer points:

- Disk transparent and protects media; DB/app sees plaintext.
- Field protects selected data from more lower layers but complicates queries/keys.

### 3. What is envelope encryption?

Expected answer points:

- Local data key encrypts data; KMS key encrypts data key.
- Store encrypted data key with ciphertext, not plaintext key.

### 4. Why authenticated encryption?

Expected answer points:

- Confidentiality plus tamper/integrity detection.
- Use approved AEAD/library; avoid custom composition.

### 5. Where store encryption keys?

Expected answer points:

- Separate KMS/HSM/key vault with least privilege/audit.
- Not source or beside ciphertext with same unrestricted access.

### 6. What is encryption context/AAD?

Expected answer points:

- Nonsecret metadata cryptographically bound to ciphertext.
- Prevents substitution and can constrain authorization/audit.

### 7. How does rotation work?

Expected answer points:

- New version for writes, rewrap data keys, or full re-encryption are different.
- Retain old decrypt ability until data migration/expiry.

### 8. Why does encryption make searching hard?

Expected answer points:

- Secure randomized ciphertext hides equality/order.
- Searchable/deterministic indexes leak patterns; document trade-off.

### 9. What happens if KMS is unavailable?

Expected answer points:

- New decrypt/encrypt can fail; use envelope/key caching within policy, resilience/quotas.
- Do not silently write plaintext.

### 10. Does encryption replace backups?

Expected answer points:

- No; protects confidentiality, not deletion/corruption.
- Encrypt backups and preserve/recover keys with tested restore.
