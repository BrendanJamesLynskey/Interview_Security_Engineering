# Symmetric and Asymmetric Encryption

Cryptography is fundamental to security engineering. Understanding when and how to apply different encryption schemes is essential for designing secure systems and for interview success.

---

### Q1. What is the difference between symmetric and asymmetric encryption?

**Answer:**

Symmetric encryption uses the same key for both encryption and decryption. Both the sender and receiver must possess the shared secret key. Examples include AES, ChaCha20, and 3DES. Symmetric encryption is fast and efficient, making it suitable for encrypting large volumes of data. The primary challenge is key distribution -- how do you securely share the key with the other party?

Asymmetric encryption uses a mathematically related key pair: a public key (shared openly) and a private key (kept secret). Data encrypted with the public key can only be decrypted with the corresponding private key, and vice versa. Examples include RSA, ECC (Elliptic Curve Cryptography), and Diffie-Hellman. Asymmetric encryption solves the key distribution problem but is significantly slower than symmetric encryption (often 1000x slower).

| Property | Symmetric | Asymmetric |
|---|---|---|
| Keys | Single shared key | Key pair (public + private) |
| Speed | Fast | Slow |
| Key distribution | Challenging | Easy (public key is shared) |
| Use case | Bulk data encryption | Key exchange, digital signatures, authentication |
| Key size for 128-bit security | 128 bits (AES-128) | 3072 bits (RSA) or 256 bits (ECC) |
| Examples | AES-256-GCM, ChaCha20-Poly1305 | RSA-2048, ECDSA P-256, X25519 |

In practice, modern systems use both: asymmetric encryption to establish a shared session key (key exchange), then symmetric encryption for the actual data transfer. This is how TLS works -- the handshake uses asymmetric cryptography (ECDHE) to negotiate a shared key, then the data transfer uses symmetric encryption (AES-GCM).

---

### Q2. Explain AES and its modes of operation. Which mode should be used and why?

**Answer:**

AES (Advanced Encryption Standard) is the most widely used symmetric encryption algorithm. It is a block cipher that encrypts data in 128-bit blocks using key sizes of 128, 192, or 256 bits. AES itself only encrypts a single 128-bit block. To encrypt larger data, a mode of operation defines how multiple blocks are processed.

**ECB (Electronic Codebook):** Each block is encrypted independently. Identical plaintext blocks produce identical ciphertext blocks, leaking patterns. Never use ECB for anything beyond single-block encryption.

**CBC (Cipher Block Chaining):** Each plaintext block is XORed with the previous ciphertext block before encryption. Requires an initialization vector (IV). Vulnerable to padding oracle attacks if error messages reveal padding validity. Largely replaced by authenticated modes.

**CTR (Counter):** Converts AES into a stream cipher by encrypting sequential counter values and XORing the result with plaintext. Parallelizable and does not require padding. Does not provide integrity protection on its own.

**GCM (Galois/Counter Mode):** Combines CTR mode encryption with GMAC authentication. Provides both confidentiality and integrity (authenticated encryption with associated data -- AEAD). This is the recommended mode for most applications.

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

# Encryption with AES-256-GCM
key = AESGCM.generate_key(bit_length=256)
nonce = os.urandom(12)  # 96-bit nonce for GCM
aad = b"associated data"  # Authenticated but not encrypted

aesgcm = AESGCM(key)
ciphertext = aesgcm.encrypt(nonce, plaintext, aad)
decrypted = aesgcm.decrypt(nonce, ciphertext, aad)
```

**Use AES-256-GCM** for most applications. It provides encryption and authentication in a single operation, is hardware-accelerated on modern CPUs (AES-NI), and is the standard in TLS 1.3. The critical requirement is never reusing a nonce with the same key -- nonce reuse in GCM completely breaks both confidentiality and authenticity.

---

### Q3. What is RSA and what are its security considerations?

**Answer:**

RSA (Rivest-Shamir-Adleman) is an asymmetric encryption algorithm based on the mathematical difficulty of factoring the product of two large prime numbers. It supports both encryption (confidentiality) and digital signatures (authentication and integrity).

RSA operations: the public key (n, e) encrypts data; the private key (n, d) decrypts it. For signatures, the private key signs (creates signature); the public key verifies.

Security considerations:

**Key size:** RSA security depends on key length. Current recommendations are a minimum of 2048 bits, with 3072 or 4096 bits for long-term security. NIST recommends transitioning away from 2048-bit RSA by 2030.

**Padding scheme:** Raw RSA (textbook RSA) is insecure. Always use a proper padding scheme:
- **OAEP (Optimal Asymmetric Encryption Padding)** for encryption
- **PSS (Probabilistic Signature Scheme)** for signatures
- Never use PKCS#1 v1.5 padding for new applications (vulnerable to Bleichenbacher's attack)

**No forward secrecy with RSA key exchange:** If RSA is used for key transport in TLS (the client encrypts the session key with the server's RSA public key), compromise of the server's private key allows decryption of all past sessions. This is why TLS 1.3 removed RSA key exchange in favor of Diffie-Hellman, which provides forward secrecy.

**Performance:** RSA is slow. RSA-2048 encryption/decryption is roughly 1000x slower than AES-256. RSA should be used for key exchange and signatures, not for encrypting bulk data.

**Quantum computing threat:** RSA is vulnerable to Shor's algorithm on a sufficiently powerful quantum computer. Post-quantum cryptography algorithms (e.g., CRYSTALS-Kyber, CRYSTALS-Dilithium) are being standardized as replacements.

---

### Q4. What is Elliptic Curve Cryptography (ECC) and why is it preferred over RSA?

**Answer:**

Elliptic Curve Cryptography (ECC) is an approach to asymmetric cryptography based on the algebraic structure of elliptic curves over finite fields. The security relies on the difficulty of the Elliptic Curve Discrete Logarithm Problem (ECDLP).

ECC is preferred over RSA for several reasons:

**Smaller key sizes for equivalent security:** A 256-bit ECC key provides comparable security to a 3072-bit RSA key. This results in faster operations, smaller certificates, and lower bandwidth usage.

| Security Level | RSA Key Size | ECC Key Size |
|---|---|---|
| 128-bit | 3072 bits | 256 bits |
| 192-bit | 7680 bits | 384 bits |
| 256-bit | 15360 bits | 512 bits |

**Better performance:** ECC operations are faster than RSA at equivalent security levels, particularly for key generation and signing. This matters for resource-constrained environments (mobile devices, IoT) and high-throughput servers.

**Standard curves and algorithms:**
- **NIST P-256 (secp256r1):** The most widely used curve. Supported by all major platforms.
- **Curve25519/X25519:** Designed by Daniel J. Bernstein for Diffie-Hellman key exchange. Used in TLS 1.3, Signal Protocol, and WireGuard. Preferred for its simplicity and resistance to implementation errors.
- **Ed25519:** Edwards-curve variant for digital signatures. Fast, deterministic, and resistant to side-channel attacks.
- **ECDSA:** Elliptic Curve Digital Signature Algorithm. Used for code signing, TLS certificates, and blockchain transactions.

```python
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives import hashes, serialization

# Generate ECC key pair
private_key = ec.generate_private_key(ec.SECP256R1())
public_key = private_key.public_key()

# Sign data
signature = private_key.sign(data, ec.ECDSA(hashes.SHA256()))

# Verify signature
public_key.verify(signature, data, ec.ECDSA(hashes.SHA256()))
```

Like RSA, ECC is vulnerable to quantum computing (Shor's algorithm adapted for ECDLP). Post-quantum alternatives are being standardized.

---

### Q5. What is envelope encryption and why is it used?

**Answer:**

Envelope encryption is a key management pattern where data is encrypted with a data encryption key (DEK), and the DEK itself is encrypted with a key encryption key (KEK), also called a master key. The encrypted data and the encrypted DEK are stored together, while the KEK is stored separately in a key management system.

```
Plaintext --> [Encrypt with DEK] --> Ciphertext + Encrypted DEK
                                           |
DEK --> [Encrypt with KEK] --> Encrypted DEK
                                     |
KEK stored in KMS (never leaves KMS)
```

To decrypt: retrieve the encrypted DEK, send it to the KMS to be decrypted with the KEK, then use the plaintext DEK to decrypt the data.

Why envelope encryption is used:

1. **Performance:** Encrypting large datasets with a KMS would require sending all data to the KMS over the network. With envelope encryption, only the small DEK is sent to the KMS. The bulk data encryption happens locally with the fast DEK.

2. **Key rotation:** Rotating the KEK does not require re-encrypting all data. You decrypt each DEK with the old KEK and re-encrypt it with the new KEK. The data itself is untouched.

3. **Key hierarchy:** Different data sets can use different DEKs while sharing the same KEK. This allows fine-grained access control -- revoking a specific DEK invalidates access to that specific data set.

4. **KMS limitations:** Cloud KMS services have request size limits (typically 4KB for AWS KMS). Envelope encryption allows encrypting arbitrarily large data.

AWS KMS uses envelope encryption by default. When you call `kms:GenerateDataKey`, KMS returns both a plaintext DEK and an encrypted copy. You use the plaintext DEK to encrypt your data, then discard the plaintext DEK and store the encrypted copy alongside the ciphertext.

---

### Q6. What is forward secrecy and why does it matter?

**Answer:**

Forward secrecy (also called perfect forward secrecy or PFS) is a property of key exchange protocols that ensures that session keys cannot be compromised even if the server's long-term private key is compromised in the future. Each session uses a unique, ephemeral key pair that is discarded after the session ends.

Without forward secrecy (RSA key exchange): the client encrypts the session key with the server's RSA public key. If an attacker records the encrypted traffic and later obtains the server's RSA private key (through compromise, legal compulsion, or future cryptanalysis), they can decrypt the session key and then decrypt all recorded traffic.

With forward secrecy (Diffie-Hellman key exchange): each session generates ephemeral DH key pairs. Even if the server's long-term key is compromised, the attacker cannot derive the session keys from past sessions because the ephemeral keys were discarded.

TLS 1.3 mandates forward secrecy by requiring ECDHE (Elliptic Curve Diffie-Hellman Ephemeral) for key exchange and removing RSA key transport.

Forward secrecy matters because:

- Long-term keys are valuable targets and may eventually be compromised
- Encrypted traffic can be recorded now and decrypted later ("harvest now, decrypt later")
- Regulatory requirements and data protection laws increasingly require forward secrecy
- Nation-state adversaries have the resources to store encrypted traffic for future decryption

---

### Q7. What is ChaCha20-Poly1305 and when would you choose it over AES-GCM?

**Answer:**

ChaCha20-Poly1305 is an AEAD (Authenticated Encryption with Associated Data) construction that combines the ChaCha20 stream cipher with the Poly1305 message authentication code. It was designed by Daniel J. Bernstein and is used in TLS 1.3, WireGuard, Signal Protocol, and many other applications.

You would choose ChaCha20-Poly1305 over AES-GCM when:

**No hardware AES acceleration:** On devices without AES-NI instructions (older ARM processors, IoT devices), ChaCha20 is significantly faster than AES-GCM in software. AES-GCM without hardware acceleration is both slow and vulnerable to timing side-channel attacks.

**Constant-time implementation:** ChaCha20-Poly1305 is naturally constant-time (resistant to timing attacks) in software. AES implementations without AES-NI can leak information through cache timing.

**Nonce misuse tolerance:** While neither algorithm is fully nonce-misuse resistant, ChaCha20-Poly1305 degrades more gracefully than AES-GCM when nonces are reused. AES-GCM nonce reuse completely breaks both confidentiality and authenticity. (For critical applications, use AES-GCM-SIV or XChaCha20-Poly1305 which are explicitly nonce-misuse resistant.)

In practice, TLS 1.3 supports both AES-256-GCM and ChaCha20-Poly1305. The server typically selects AES-GCM when AES-NI is available and ChaCha20-Poly1305 otherwise. Both are considered equally secure.

---

### Q8. Explain the Diffie-Hellman key exchange. What makes it secure?

**Answer:**

Diffie-Hellman (DH) is a key exchange protocol that allows two parties to establish a shared secret over an insecure channel without ever transmitting the secret. It is the foundation of key exchange in TLS, SSH, and IPsec.

The protocol:

1. Alice and Bob agree on public parameters: a large prime p and a generator g
2. Alice generates a random private value a, computes A = g^a mod p, and sends A to Bob
3. Bob generates a random private value b, computes B = g^b mod p, and sends B to Alice
4. Alice computes the shared secret: s = B^a mod p = g^(ba) mod p
5. Bob computes the shared secret: s = A^b mod p = g^(ab) mod p
6. Both arrive at the same value s because g^(ab) = g^(ba)

An eavesdropper sees g, p, A, and B but cannot compute s without knowing a or b. This is the Discrete Logarithm Problem -- given g, p, and g^a mod p, it is computationally infeasible to determine a for sufficiently large parameters.

**Elliptic Curve Diffie-Hellman (ECDH):** The same concept applied to elliptic curves. Instead of modular exponentiation, it uses scalar multiplication on an elliptic curve. ECDH with Curve25519 (X25519) is the standard key exchange in TLS 1.3.

**Security considerations:**

- Use ephemeral DH (DHE or ECDHE) for forward secrecy. Generate new key pairs for each session.
- DH is vulnerable to man-in-the-middle attacks without authentication. In TLS, the server signs the DH parameters with its certificate to prove authenticity.
- Use well-known, vetted parameters. Custom DH parameters may be weak (Logjam attack).
- ECDH with Curve25519 is preferred for performance and implementation safety.

---

### Q9. What are the practical considerations for key management in a production system?

**Answer:**

Key management is often the weakest link in a cryptographic system. The algorithm may be unbreakable, but if keys are poorly managed, the system is vulnerable.

**Key generation:** Use cryptographically secure random number generators (CSPRNGs). Never use `Math.random()`, `random.random()`, or other non-cryptographic PRNGs for key material.

```python
# Wrong
import random
key = random.randbytes(32)  # Not cryptographically secure

# Right
import secrets
key = secrets.token_bytes(32)  # Cryptographically secure
```

**Key storage:** Never store keys in source code, configuration files, or environment variables. Use a dedicated key management system (AWS KMS, HashiCorp Vault, Azure Key Vault, Google Cloud KMS). For the highest security, use Hardware Security Modules (HSMs) that provide tamper-resistant key storage.

**Key rotation:** Rotate keys regularly to limit the exposure window. For data encryption keys, support rotation without re-encrypting existing data (envelope encryption). For signing keys, use key versioning (kid in JWTs) to support old and new keys during transition.

**Key revocation:** Have a plan for compromised keys. For TLS certificates, use OCSP or CRL. For API keys, maintain a revocation list. For encryption keys, identify all data encrypted with the compromised key and re-encrypt with a new key.

**Separation of duties:** The team that manages encryption keys should not be the same team that accesses the encrypted data. KMS key policies should separate key administration from key usage.

**Key backup and recovery:** Backup keys securely (encrypted, stored in separate locations). Define key recovery procedures for disaster scenarios. Test recovery procedures regularly.

**Cryptographic agility:** Design systems so that cryptographic algorithms and key sizes can be changed without major architectural changes. The algorithm will eventually be deprecated or broken.

---

### Q10. What is the impact of quantum computing on current encryption and what are post-quantum alternatives?

**Answer:**

Quantum computers using Shor's algorithm can efficiently solve the mathematical problems underlying current asymmetric cryptography (integer factorization for RSA, discrete logarithm for DH, elliptic curve discrete logarithm for ECC). A sufficiently powerful quantum computer would break RSA, DH, ECDH, ECDSA, and DSA.

Symmetric cryptography is less affected. Grover's algorithm provides a quadratic speedup for brute-force attacks, effectively halving the security level. AES-256 would provide 128-bit security against quantum attacks, which remains strong. AES-128 would provide only 64-bit security, which is insufficient.

| Algorithm | Quantum Impact | Mitigation |
|---|---|---|
| AES-256 | Reduced to 128-bit security | Still secure, use AES-256 |
| AES-128 | Reduced to 64-bit security | Upgrade to AES-256 |
| RSA-2048 | Broken by Shor's algorithm | Migrate to post-quantum |
| ECDSA P-256 | Broken by Shor's algorithm | Migrate to post-quantum |
| SHA-256 | Reduced to 128-bit security | Still secure |

NIST has standardized post-quantum cryptographic algorithms:

- **ML-KEM (CRYSTALS-Kyber):** Key encapsulation mechanism for key exchange. Based on lattice problems. Selected as the primary key exchange algorithm.
- **ML-DSA (CRYSTALS-Dilithium):** Digital signature algorithm based on lattice problems.
- **SLH-DSA (SPHINCS+):** Hash-based digital signature algorithm. Provides a conservative alternative based on well-understood hash function security.

The "harvest now, decrypt later" threat means organizations handling long-lived secrets (government, healthcare, financial) should begin planning the transition to post-quantum cryptography now. Data encrypted with RSA today could be stored by an adversary and decrypted when quantum computers become available.

Practical steps: inventory all cryptographic usage, identify systems using vulnerable algorithms, begin testing post-quantum algorithms in non-production environments, and implement cryptographic agility to enable future algorithm transitions.

See also: [TLS and PKI](tls_and_pki.md) for how encryption is applied in transport security.
