# Hashing and Digital Signatures

Hashing and digital signatures provide integrity and authentication guarantees that are essential to modern security systems. Understanding their properties, appropriate use cases, and common pitfalls is critical for security engineering interviews.

---

### Q1. What are the properties of a cryptographic hash function?

**Answer:**

A cryptographic hash function maps arbitrary-length input to a fixed-length output (the hash or digest) with the following properties:

**Deterministic:** The same input always produces the same output.

**Pre-image resistance:** Given a hash value h, it is computationally infeasible to find any input m such that hash(m) = h. You cannot reverse the hash to find the original input.

**Second pre-image resistance:** Given an input m1, it is computationally infeasible to find a different input m2 such that hash(m1) = hash(m2). You cannot find another input that produces the same hash.

**Collision resistance:** It is computationally infeasible to find any two distinct inputs m1 and m2 such that hash(m1) = hash(m2). This is a stronger property than second pre-image resistance.

**Avalanche effect:** A small change in the input produces a drastically different output. Changing a single bit should change approximately half the output bits.

Common cryptographic hash functions:

| Algorithm | Output Size | Status |
|---|---|---|
| MD5 | 128 bits | Broken (collisions found). Do not use for security. |
| SHA-1 | 160 bits | Broken (collisions demonstrated). Deprecated. |
| SHA-256 | 256 bits | Secure. Widely used. |
| SHA-384 | 384 bits | Secure. Used where 256-bit security is desired. |
| SHA-512 | 512 bits | Secure. Faster than SHA-256 on 64-bit systems. |
| SHA-3 (Keccak) | Variable | Secure. Different internal design from SHA-2. |
| BLAKE2 | Variable | Secure. Faster than SHA-256 in software. |
| BLAKE3 | 256 bits | Secure. Extremely fast, parallelizable. |

For new applications, use SHA-256 (broadest compatibility) or BLAKE2/BLAKE3 (best performance).

---

### Q2. How should passwords be stored securely?

**Answer:**

Passwords must be stored using a dedicated password hashing function -- not a general-purpose hash like SHA-256. Password hashing functions are intentionally slow to resist brute-force attacks.

**Why not SHA-256?** SHA-256 is designed to be fast. A modern GPU can compute billions of SHA-256 hashes per second, making it trivial to brute-force common passwords. Password hashing functions are deliberately slow, requiring significant computation per hash.

Recommended password hashing functions:

**bcrypt:** Time-tested, widely supported. Uses a cost factor to control computation time. Truncates passwords at 72 bytes.

```python
import bcrypt

# Hash a password
salt = bcrypt.gensalt(rounds=12)  # Cost factor 12
hashed = bcrypt.hashpw(password.encode(), salt)

# Verify a password
if bcrypt.checkpw(password.encode(), hashed):
    print("Password matches")
```

**Argon2:** Winner of the Password Hashing Competition (2015). Configurable memory usage, time cost, and parallelism. Resists both GPU and ASIC attacks by requiring significant memory.

```python
from argon2 import PasswordHasher

ph = PasswordHasher(
    time_cost=3,        # Number of iterations
    memory_cost=65536,  # Memory in KiB (64 MB)
    parallelism=4       # Number of threads
)

hashed = ph.hash(password)
ph.verify(hashed, password)
```

**scrypt:** Designed to be memory-hard, making it expensive to parallelize on GPUs.

**Additional protections:**

- **Salt:** All modern password hashing functions include a unique random salt per password, preventing rainbow table attacks and ensuring identical passwords produce different hashes.
- **Pepper:** A secret value added to the password before hashing, stored separately from the database (e.g., in a HSM or environment variable). Even if the database is breached, the attacker cannot crack passwords without the pepper.
- **Rate limiting:** Limit login attempts to prevent online brute-force attacks regardless of hash strength.

---

### Q3. What is an HMAC and how does it differ from a simple hash?

**Answer:**

HMAC (Hash-based Message Authentication Code) is a mechanism for computing a message authentication code using a cryptographic hash function combined with a secret key. It provides both integrity and authentication -- verifying that a message has not been modified and that it was created by someone who possesses the secret key.

A simple hash (e.g., SHA-256(message)) provides integrity verification -- you can detect if the message was modified. However, it does not provide authentication because anyone can compute the hash. An attacker who modifies the message can simply compute a new hash.

HMAC uses a secret key: HMAC(key, message) = hash((key XOR opad) || hash((key XOR ipad) || message)). Only parties who possess the key can compute or verify the HMAC.

```python
import hmac
import hashlib

# Create HMAC
key = b'secret-key'
message = b'important data'
mac = hmac.new(key, message, hashlib.sha256).hexdigest()

# Verify HMAC (constant-time comparison)
expected_mac = hmac.new(key, message, hashlib.sha256).hexdigest()
if hmac.compare_digest(mac, expected_mac):
    print("Message is authentic and unmodified")
```

Common HMAC use cases:

- **API authentication:** The client computes an HMAC of the request using a shared secret. The server verifies the HMAC to authenticate the request (used by AWS Signature v4).
- **JWT signatures:** HS256 JWTs use HMAC-SHA256 to sign the token.
- **Webhook verification:** Services like Stripe and GitHub sign webhook payloads with HMAC so recipients can verify authenticity.
- **Cookie integrity:** Sign cookies with HMAC to prevent tampering.

Critical implementation detail: always use constant-time comparison (`hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node.js) when verifying HMACs. Character-by-character string comparison leaks timing information that an attacker can exploit to forge valid HMACs.

---

### Q4. How do digital signatures work and what guarantees do they provide?

**Answer:**

A digital signature is a cryptographic mechanism that provides three guarantees:

- **Authentication:** The signature proves the identity of the signer (only the holder of the private key could have created the signature).
- **Integrity:** Any modification to the signed data invalidates the signature.
- **Non-repudiation:** The signer cannot deny having signed the data, because only they possess the private key.

The process:

1. **Signing:** The signer computes a hash of the message, then encrypts (signs) the hash with their private key. The result is the digital signature.
2. **Verification:** The verifier computes a hash of the received message, then decrypts (verifies) the signature using the signer's public key. If the decrypted hash matches the computed hash, the signature is valid.

Common signature algorithms:

**RSA-PSS:** RSA with Probabilistic Signature Scheme padding. Widely supported. Use key sizes of 2048+ bits.

**ECDSA:** Elliptic Curve Digital Signature Algorithm. Smaller signatures and faster operations than RSA at equivalent security levels. Requires high-quality randomness for each signature -- if the random nonce is predictable or reused, the private key can be recovered.

**Ed25519:** Edwards-curve Digital Signature Algorithm using Curve25519. Deterministic (no random nonce required, eliminating a class of implementation bugs). Fast and with small signatures (64 bytes). Recommended for new applications.

```python
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

# Generate key pair
private_key = Ed25519PrivateKey.generate()
public_key = private_key.public_key()

# Sign
signature = private_key.sign(b"message to sign")

# Verify
public_key.verify(signature, b"message to sign")  # Raises exception if invalid
```

Use cases: code signing, software update verification, TLS certificate validation, document signing, blockchain transactions, and JWT signing (RS256, ES256).

---

### Q5. What is a Merkle tree and where is it used in security?

**Answer:**

A Merkle tree (hash tree) is a binary tree where every leaf node contains the hash of a data block, and every non-leaf node contains the hash of its children's concatenated hashes. The root hash (Merkle root) provides a single fixed-size fingerprint that verifies the integrity of all data in the tree.

```
        Root Hash
       /         \
    Hash(AB)    Hash(CD)
    /    \      /    \
  H(A)  H(B) H(C)  H(D)
   |     |    |     |
  [A]   [B]  [C]   [D]
```

Key property: you can verify that a specific data block is part of the tree by providing a Merkle proof -- a small set of intermediate hashes (O(log n) in tree size) rather than the entire dataset.

Security applications:

- **Certificate Transparency (CT):** Uses Merkle trees to maintain an append-only log of TLS certificates. Enables detection of fraudulently issued certificates.
- **Blockchain:** Bitcoin and Ethereum use Merkle trees to efficiently verify that a transaction is included in a block without downloading the entire block.
- **Git:** Uses Merkle trees (technically a DAG) to verify the integrity of the entire repository history.
- **Software distribution:** Package managers can verify that a package is part of a signed repository using Merkle proofs.
- **Tamper-evident logging:** Append-only log systems use Merkle trees to detect log tampering. Any modification to a historical log entry changes the root hash.

---

### Q6. What are the security implications of hash collisions?

**Answer:**

A hash collision occurs when two different inputs produce the same hash output. Due to the pigeonhole principle, collisions must exist for any hash function (infinite inputs, finite outputs). The security question is whether collisions can be found efficiently.

**Birthday attack:** Finding any collision (two inputs with the same hash) requires approximately 2^(n/2) operations for an n-bit hash. For SHA-256, this is 2^128 operations -- computationally infeasible. For MD5 (128-bit output), this is 2^64 -- feasible with modern hardware.

**Real-world collision impacts:**

- **MD5 collision in certificates:** Researchers demonstrated that MD5 collisions could be used to create a rogue CA certificate that appeared to be signed by a legitimate CA. This led to the deprecation of MD5 in certificate signing.
- **SHA-1 collision (SHAttered, 2017):** Google and CWI Amsterdam produced two different PDF files with the same SHA-1 hash. This accelerated the deprecation of SHA-1 in certificates, code signing, and Git.
- **Git (historically SHA-1):** Git used SHA-1 for object identification. The SHAttered collision demonstrated a theoretical attack on Git integrity. Git has been transitioning to SHA-256.

**When collisions matter most:**

1. Digital signatures: if an attacker finds a collision, they can substitute a benign document with a malicious one that has the same hash, and the signature remains valid.
2. Certificate signing: collision attacks can create rogue certificates.
3. Content-addressable storage: systems that identify content by hash (Git, IPFS) can be confused by collisions.

**When collisions matter less:**

1. Password hashing: pre-image resistance matters more than collision resistance. Finding a collision does not help crack a specific password hash.
2. HMAC: HMAC-MD5 remains secure even though MD5 collisions are easy to find, because the HMAC construction provides additional security properties.

---

### Q7. What is key stretching and when should it be applied?

**Answer:**

Key stretching is the process of converting a weak key (like a human-chosen password) into a stronger cryptographic key by applying a computationally expensive function. It increases the time and resources required for brute-force attacks.

Key stretching is applied when deriving cryptographic keys from passwords, which typically have low entropy (40-80 bits compared to the 256 bits expected by encryption algorithms).

**PBKDF2 (Password-Based Key Derivation Function 2):** Applies a pseudorandom function (HMAC-SHA256) iteratively. The iteration count determines computational cost. Minimum recommended: 600,000 iterations (OWASP 2023 recommendation for HMAC-SHA256).

```python
import hashlib

key = hashlib.pbkdf2_hmac(
    'sha256',
    password.encode(),
    salt,
    iterations=600000,
    dklen=32  # 256-bit derived key
)
```

**Argon2:** Memory-hard key derivation that resists GPU/ASIC acceleration. Preferred over PBKDF2 for new applications.

**scrypt:** Memory-hard alternative to PBKDF2. Good when Argon2 is not available.

Key stretching is essential for:
- Encrypting files with user-supplied passwords (e.g., encrypted ZIP, dm-crypt/LUKS)
- Deriving encryption keys from passphrases in end-to-end encryption systems
- Password storage (password hashing functions incorporate key stretching)

---

### Q8. Explain the difference between encryption, hashing, and encoding.

**Answer:**

These three operations are fundamentally different in purpose and reversibility, yet they are frequently confused.

**Encoding** transforms data into a different format for compatibility or transport. It is NOT a security mechanism. Encoding is freely reversible without any secret -- anyone who knows the encoding scheme can decode the data.

Examples: Base64, URL encoding, UTF-8, ASCII, hex encoding.

```python
import base64
encoded = base64.b64encode(b"secret data")   # c2VjcmV0IGRhdGE=
decoded = base64.b64decode(encoded)           # b"secret data"
```

A common mistake: treating Base64-encoded data as encrypted. JWT payloads are Base64URL-encoded, not encrypted. Anyone can decode and read them.

**Hashing** produces a fixed-size fingerprint of data. It is a one-way function -- you cannot recover the original data from the hash. Hashing does not use a key (except for HMAC). The same input always produces the same output.

Use cases: integrity verification, password storage, data deduplication, digital signatures.

**Encryption** transforms data into ciphertext that can only be reversed (decrypted) with the correct key. Encryption is reversible by design but only by authorized parties who possess the key.

Use cases: protecting data confidentiality at rest and in transit.

| Property | Encoding | Hashing | Encryption |
|---|---|---|---|
| Purpose | Format conversion | Integrity / fingerprint | Confidentiality |
| Reversible | Yes, by anyone | No | Yes, with key |
| Uses a key | No | No (HMAC uses key) | Yes |
| Security function | None | Integrity, authentication | Confidentiality |

---

### Q9. What is a message authentication code and how does it relate to authenticated encryption?

**Answer:**

A Message Authentication Code (MAC) is a short piece of information used to authenticate a message -- confirming both its integrity (not modified) and its authenticity (from the expected sender). A MAC requires a shared secret key and provides the same guarantees as a digital signature but uses symmetric rather than asymmetric cryptography.

Common MAC constructions:
- **HMAC:** Based on hash functions (HMAC-SHA256)
- **CMAC:** Based on block ciphers (AES-CMAC)
- **GMAC:** Based on Galois field multiplication (used in AES-GCM)
- **Poly1305:** Used with ChaCha20 in ChaCha20-Poly1305

**Authenticated encryption** combines encryption (confidentiality) with a MAC (integrity and authenticity) in a single operation. AEAD (Authenticated Encryption with Associated Data) extends this to also authenticate unencrypted metadata (the "associated data").

Why authenticated encryption matters: encryption without authentication is vulnerable to ciphertext manipulation. An attacker who modifies the ciphertext cannot predict the resulting plaintext, but in many protocols, unpredictable modifications can cause exploitable behavior (padding oracle attacks, format confusion).

AEAD algorithms:
- **AES-GCM:** AES in Counter mode + GMAC
- **ChaCha20-Poly1305:** ChaCha20 stream cipher + Poly1305 MAC
- **AES-GCM-SIV:** Nonce-misuse resistant variant of AES-GCM

```python
# AES-GCM provides authenticated encryption
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)
aesgcm = AESGCM(key)
nonce = os.urandom(12)

# associated_data is authenticated but NOT encrypted
ciphertext = aesgcm.encrypt(nonce, plaintext, associated_data)

# Decryption fails (raises InvalidTag) if ciphertext OR associated_data is modified
plaintext = aesgcm.decrypt(nonce, ciphertext, associated_data)
```

The rule: always use authenticated encryption. Never use encryption without authentication (e.g., bare AES-CBC). Modern best practice is to use an AEAD algorithm for all encryption.

---

### Q10. How are digital signatures used in code signing and software supply chain security?

**Answer:**

Code signing uses digital signatures to verify the authenticity and integrity of software. The developer signs the software with their private key, and users verify the signature with the developer's public key before running the software.

The code signing process:

1. Developer computes a hash of the software binary
2. Developer signs the hash with their private signing key
3. The signature is attached to the software or distributed alongside it
4. Users download the software and the signature
5. Users verify the signature using the developer's public key (obtained from a certificate or key server)
6. If valid, the user knows the software came from the developer and has not been modified

Code signing in practice:

- **Operating systems:** Windows (Authenticode), macOS (codesign), Linux (GPG signatures for packages)
- **Container images:** cosign (Sigstore) signs container images and stores signatures in OCI registries
- **Package managers:** npm, PyPI, and Maven support package signing
- **Git commits:** GPG or SSH signing of commits proves developer identity

```bash
# Sign a container image with cosign
cosign sign --key cosign.key myregistry.com/myapp:v1.0

# Verify a container image signature
cosign verify --key cosign.pub myregistry.com/myapp:v1.0
```

Supply chain security considerations:

- **Key protection:** Signing keys are high-value targets. Store them in HSMs or use keyless signing (Sigstore Fulcio) where short-lived certificates are issued based on OIDC identity.
- **Transparency logs:** Sigstore Rekor and Certificate Transparency provide tamper-evident logs of signing events, enabling detection of unauthorized signing.
- **Build provenance:** SLSA (Supply chain Levels for Software Artifacts) framework uses signing to attest to the build process -- not just what was built, but how it was built.
- **Verification enforcement:** Kubernetes admission controllers (e.g., Sigstore Policy Controller) can require valid signatures before allowing container images to deploy.

See also: [Symmetric and Asymmetric Encryption](symmetric_and_asymmetric_encryption.md) for the cryptographic primitives underlying digital signatures.
