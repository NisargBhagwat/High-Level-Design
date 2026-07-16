# Hashing

## 1. Definition

A cryptographic hash function maps arbitrary input to a fixed-size digest:

```text
digest = H(message)
```

It is deterministic and designed to make preimage, second-preimage, and collision attacks computationally difficult.

## 2. Hashing vs Encryption

- Encryption is reversible with a key and protects confidentiality.
- Hashing is one-way and produces a fingerprint; it does not hide low-entropy input from guessing.

You compare hashes; you do not decrypt them.

## 3. Security Properties

- **Preimage resistance:** given digest, hard to find an input
- **Second-preimage resistance:** given input, hard to find another with same digest
- **Collision resistance:** hard to find any two different inputs with same digest
- **Avalanche effect:** small input change changes digest unpredictably

Algorithm choice depends on which properties/protocol are needed.

## 4. Common Uses

- File/download integrity
- Content addressing/deduplication
- Digital-signature preprocessing
- HMAC message authentication
- Cache/partition keys (sometimes noncryptographic hash)
- Immutable event/block linking
- Password hashing through specialized slow functions

Do not use a bare fast hash as password storage.

## 5. Integrity Check Limitation

If attacker can modify both file and its published hash, a bare digest proves nothing about authenticity.

Use a trusted authenticated channel, digital signature, or HMAC with a secret key.

## 6. HMAC

HMAC combines a cryptographic hash with a secret key:

```text
tag = HMAC(secret, message)
```

It provides integrity and authenticity between parties sharing the secret. It does not encrypt message content.

## 7. Digital Signature vs HMAC

- HMAC: every verifier has shared secret and can generate valid tags.
- Digital signature: signer has private key, verifiers have public key and cannot mint signatures.

Use signatures when many untrusted verifiers or nonrepudiation-like separation is required.

## 8. Salts

A salt is a unique nonsecret random value combined with input before password hashing. It prevents same passwords producing same stored verifier and defeats precomputed tables.

Salt does not add secrecy and can be stored with the hash.

## 9. Pepper

A pepper is a secret server-side value used as defense in depth, stored separately in a secrets manager/HSM.

Unlike salt, compromise requires rotation and may require users to reset passwords if old hashes cannot be recomputed without plaintext.

## 10. Fast Hash vs Password Hash

General hashes are intentionally fast, useful for files/HMAC/signatures. Password hashing must be deliberately slow and preferably memory-hard to make each offline guess expensive.

Use Argon2id/scrypt/bcrypt/PBKDF2 according to current guidance and constraints, not SHA-256 alone.

## 11. Collision Example

All finite digests have theoretical collisions. Security relies on collisions being infeasible to find at chosen digest size/algorithm.

Birthday effects mean collision resistance for an `n`-bit digest is roughly related to `2^(n/2)` effort, not `2^n`.

## 12. Algorithm Selection

Avoid broken/obsolete cryptographic hashes such as MD5 and SHA-1 for collision-sensitive security use. Use currently approved algorithms/libraries, for example SHA-256/SHA-3 family depending on protocol.

Do not replace standardized protocol algorithm casually; interoperability and construction matter.

## 13. Canonicalization

Signing/HMACing structured data requires every party to hash identical bytes. Differences in whitespace, field order, Unicode, query encoding, or headers break verification or enable ambiguity.

Use established canonicalization/protocol libraries. Do not design ad hoc signed-request formats casually.

## 14. Timing-Safe Comparison

Compare MACs/tokens using constant-time primitives after verifying equal expected length. Ordinary early-exit string comparison may leak matching-prefix timing in some environments.

Network noise does not justify ignoring library support.

## 15. Hashing API Keys

High-entropy API/session tokens can be stored as digest/HMAC and verified on presentation. Because values are random and unguessable, a fast keyed hash can be appropriate.

This differs from human passwords, which need adaptive expensive hashing.

## 16. Content Addressing

Object ID can be its content hash. Benefits: integrity, deduplication, immutable caching. New problems: mutable updates create new IDs, hash algorithm migration, and existence/privacy leakage when input is guessable.

## 17. Hashing and Partitioning

Distributed systems use hashes to spread keys across partitions. Cryptographic strength may be unnecessary; uniformity, speed, stability, and collision handling matter.

Do not confuse consistent hashing placement with cryptographic protection.

## 18. Node.js Examples

File fingerprint:

```js
const crypto = require("node:crypto");
const digest = crypto.createHash("sha256").update(bytes).digest("hex");
```

HMAC:

```js
const tag = crypto.createHmac("sha256", secretKey)
  .update(canonicalMessageBytes)
  .digest();

const valid = tag.length === suppliedTag.length &&
  crypto.timingSafeEqual(tag, suppliedTag);
```

Keep HMAC key in a secrets manager and use a defined canonical message.

## 19. Key Rotation for HMAC

Include a key version/ID, sign new data with current key, verify old data with active old keys for a bounded period, then retire. Never let attacker choose arbitrary key location through the key ID.

## 20. Observability and Testing

Inventory algorithms/uses and monitor verification failures/key versions. Test modified input/tag, canonicalization differences, old key rotation, length/timing comparison paths, large input streaming, and algorithm migration.

Do not log secret keys or sensitive unhashed input. Hashing personal identifiers may still be reversible by guessing and remains sensitive.

## 21. Advantages

- Compact deterministic fingerprint
- Efficient integrity and content addressing
- Foundation for HMAC/signatures and password KDFs
- Does not require reversible plaintext storage

## 22. Limitations and New Problems

- Bare hash gives no authenticity
- Guessable inputs can be brute-forced
- Collisions exist and old algorithms weaken
- Canonicalization and migration complexity
- Hashing data does not necessarily anonymize it

## 23. Common Mistakes

- Calling hashing encryption
- SHA-256 for passwords
- MD5/SHA-1 for security integrity
- Bare hash where attacker controls digest
- Fixed/global salt or salt treated secret
- HMAC key in code
- Nonconstant secret/MAC comparison
- "Hashed email" assumed anonymous

## 24. Design Checklist

- Is the goal fingerprint, integrity, authenticity, password verification, or placement?
- Is a cryptographic hash required?
- Does authenticity require HMAC/signature?
- Is the input low entropy and guessable?
- Which current algorithm/protocol/library applies?
- How are bytes canonicalized?
- Are keys versioned, protected, and rotated?
- Is comparison timing-safe?
- How will algorithm migration work?

## 25. Interview Summary

Hashing creates a fixed one-way digest but does not encrypt or automatically authenticate. Use a current cryptographic hash for fingerprints, HMAC for shared-secret authenticity, and digital signatures for asymmetric verification. Salts are unique/nonsecret; peppers are secret defense in depth. General fast hashes are unsuitable for passwords. Define canonical bytes, use constant-time comparison, protect/rotate HMAC keys, and remember that hashing guessable personal data is not anonymization.

## 26. Popular Interview Questions

### 1. Hashing vs encryption?

Expected answer points:

- One-way fingerprint vs reversible keyed confidentiality.
- Low-entropy hashes can still be guessed.

### 2. What security properties should a hash have?

Expected answer points:

- Preimage, second-preimage, collision resistance.
- Required strength depends on use.

### 3. What is HMAC?

Expected answer points:

- Keyed hash construction for integrity/authenticity.
- Does not encrypt; all verifiers share ability to mint.

### 4. Hash vs HMAC?

Expected answer points:

- Bare hash detects accidental change only if digest trusted.
- HMAC proves party with shared secret generated tag.

### 5. What is a salt?

Expected answer points:

- Unique random nonsecret value for each password.
- Prevents identical hashes/precomputation; stored with verifier.

### 6. What is a pepper?

Expected answer points:

- Secret additional value stored separately.
- Defense in depth with difficult rotation/recovery trade-off.

### 7. Why not SHA-256 passwords?

Expected answer points:

- Too fast, allowing massive offline guessing.
- Use adaptive/memory-hard password KDF.

### 8. What is canonicalization?

Expected answer points:

- Deterministic byte representation before MAC/signature.
- Prevents whitespace/order/encoding mismatches/ambiguity.

### 9. Why timing-safe compare?

Expected answer points:

- Avoid prefix/timing leakage for secret tags/tokens.
- Use platform primitive with expected-length handling.

### 10. Does hashing anonymize email addresses?

Expected answer points:

- Usually no; domain is small/guessable and linkable.
- Treat digest as sensitive/pseudonymous data and use keyed controls if appropriate.
