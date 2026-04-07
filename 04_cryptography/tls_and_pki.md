# TLS and PKI

Transport Layer Security and Public Key Infrastructure are the backbone of secure communication on the internet. Understanding TLS handshakes, certificate management, and PKI trust models is essential for security engineering interviews.

---

### Q1. How does a TLS certificate chain of trust work?

**Answer:**

TLS certificates form a chain of trust from the server's certificate back to a trusted root Certificate Authority (CA). The chain typically has three levels:

1. **Root CA certificate:** Self-signed, stored in the client's trust store (browser or OS). Root CAs are trusted implicitly.
2. **Intermediate CA certificate:** Signed by the root CA. Intermediate CAs issue end-entity certificates. Using intermediates protects the root key -- if an intermediate is compromised, only it needs to be revoked, not the root.
3. **End-entity (leaf) certificate:** The server's certificate, signed by the intermediate CA. Contains the server's public key and identity information.

Verification process: the client receives the server's certificate and any intermediate certificates during the TLS handshake. It verifies each signature in the chain: the leaf certificate's signature is verified with the intermediate's public key, and the intermediate's signature is verified with the root's public key. If the root is in the client's trust store, the chain is valid.

```
[Root CA (self-signed, in trust store)]
         |
         | signs
         v
[Intermediate CA]
         |
         | signs
         v
[Server Certificate (leaf)]
```

Certificate fields validated during verification:
- Signature validity (cryptographic verification)
- Validity period (not before, not after)
- Subject/SAN matching (does the certificate match the requested domain?)
- Revocation status (OCSP or CRL check)
- Key usage and extended key usage (is it authorized for TLS server auth?)
- Basic constraints (is the CA flag set appropriately for each level?)

---

### Q2. What is certificate pinning and when should it be used?

**Answer:**

Certificate pinning is a technique where an application hardcodes or pre-configures the expected certificate (or public key) for a specific server. Instead of trusting any certificate signed by any CA in the trust store, the application only trusts a specific certificate or key for a specific domain.

Pinning types:

- **Certificate pinning:** Pin the exact leaf certificate. Most restrictive but requires application updates when certificates are rotated.
- **Public key pinning:** Pin the server's public key. Survives certificate renewal as long as the same key pair is used.
- **CA pinning:** Pin the intermediate or root CA. Less restrictive -- any certificate from that CA is accepted.

When to use pinning:
- Mobile applications communicating with their own backend API
- High-security applications (banking, healthcare) where the risk of CA compromise is unacceptable
- IoT devices communicating with a specific backend

When NOT to use pinning:
- Browsers (HTTP Public Key Pinning was deprecated because misconfiguration caused sites to become permanently inaccessible)
- Applications that connect to many different servers
- When you cannot reliably update the application to change pins

Implementation risks:
- **Bricking:** If the pinned certificate expires or is rotated without updating the pin, the application cannot connect. Always pin backup keys.
- **CA migration:** Changing CAs requires an application update before the new CA is used.

```python
# Python example with requests library
import requests

response = requests.get(
    'https://api.example.com/data',
    verify='/path/to/pinned-ca-bundle.pem'
)
```

For mobile apps, consider Certificate Transparency monitoring as an alternative to pinning -- monitor CT logs for unauthorized certificates issued for your domain and respond to incidents rather than preventing connections.

---

### Q3. How do OCSP and CRL work for certificate revocation?

**Answer:**

Certificate revocation is the process of invalidating a certificate before its expiration date. This is necessary when a private key is compromised, a certificate was mis-issued, or the certificate holder's identity has changed.

**Certificate Revocation List (CRL):** A signed list of revoked certificate serial numbers published by the CA. Clients download the CRL periodically and check whether the server's certificate serial number appears on it.

Drawbacks: CRLs can be large (hundreds of megabytes for major CAs), slow to download, and have latency between revocation and CRL publication. Browsers often fail-open (accept the certificate) if the CRL cannot be downloaded.

**Online Certificate Status Protocol (OCSP):** A real-time protocol where the client sends the certificate serial number to an OCSP responder (operated by the CA), which returns the certificate's status (good, revoked, or unknown).

Drawbacks: OCSP adds latency to the TLS handshake (an additional round trip), creates a privacy concern (the CA knows which sites the client visits), and has availability concerns (if the OCSP responder is down, clients may fail-open).

**OCSP Stapling:** The server queries the OCSP responder, caches the signed response, and presents it to clients during the TLS handshake. This eliminates the client's need to contact the OCSP responder, improving both latency and privacy.

```nginx
# Nginx OCSP stapling configuration
ssl_stapling on;
ssl_stapling_verify on;
ssl_trusted_certificate /etc/nginx/chain.pem;
resolver 8.8.8.8;
```

**Certificate Transparency (CT):** While not a revocation mechanism, CT logs provide a public, append-only record of all certificates issued by participating CAs. Domain owners can monitor CT logs to detect unauthorized certificate issuance. Modern browsers require certificates to include Signed Certificate Timestamps (SCTs) from CT logs.

In practice, revocation checking is inconsistent. Many browsers use CRLSets (curated subsets of CRLs) or proprietary mechanisms rather than real-time OCSP. The most reliable revocation approach is short-lived certificates (e.g., Let's Encrypt with 90-day certificates and automated renewal).

---

### Q4. What is Let's Encrypt and how has it changed PKI?

**Answer:**

Let's Encrypt is a free, automated, and open Certificate Authority that issues domain-validated (DV) TLS certificates. It uses the ACME (Automated Certificate Management Environment) protocol for automated certificate issuance and renewal.

How ACME works:

1. The client (certbot or another ACME client) generates a key pair and sends a certificate signing request (CSR) to Let's Encrypt
2. Let's Encrypt challenges the client to prove domain ownership:
   - **HTTP-01:** Place a specific file at `http://<domain>/.well-known/acme-challenge/<token>`
   - **DNS-01:** Create a specific TXT record at `_acme-challenge.<domain>`
   - **TLS-ALPN-01:** Respond on the TLS port with a self-signed certificate containing the challenge
3. Let's Encrypt verifies the challenge and issues the certificate
4. The client configures the web server with the new certificate

```bash
# Certbot automatic certificate management
certbot certonly --webroot -w /var/www/html -d example.com -d www.example.com
```

Impact on PKI:

- **Encryption everywhere:** Let's Encrypt has issued billions of certificates, dramatically increasing HTTPS adoption. Before Let's Encrypt, the cost and complexity of obtaining certificates was a barrier.
- **Short-lived certificates:** 90-day validity encourages automation and reduces the impact of compromised certificates (less time for exploitation).
- **Automated renewal:** Eliminates certificate expiration outages caused by manual renewal processes.
- **Domain validation only:** Let's Encrypt issues DV certificates (verifying domain control, not organizational identity). For organizational validation (OV) or extended validation (EV), traditional CAs are still needed.

Security considerations: Let's Encrypt's accessibility means attackers can also obtain valid certificates for phishing domains. A valid TLS certificate only proves domain ownership, not trustworthiness. Users should not trust a site solely because it has HTTPS.

---

### Q5. What are the differences between DV, OV, and EV certificates?

**Answer:**

| Feature | Domain Validated (DV) | Organization Validated (OV) | Extended Validation (EV) |
|---|---|---|---|
| Verification | Domain ownership only | Domain + organization identity | Domain + extensive organization verification |
| Issuance time | Minutes (automated) | Days | Weeks |
| Cost | Free to low | Moderate | High |
| Trust indicator | Padlock icon | Padlock icon | Padlock icon (previously green bar) |
| Use case | Blogs, personal sites, APIs | Business websites, internal services | Financial institutions, high-value e-commerce |
| Automation | Full (ACME) | Partial | Minimal |

DV certificates verify only that the requester controls the domain (via HTTP, DNS, or TLS challenge). They provide encryption and server authentication but no assurance about who operates the domain.

OV certificates additionally verify the organization's identity through business registration documents and phone verification. The organization name appears in the certificate's Subject field.

EV certificates require the most extensive verification: legal existence, operational existence, physical address, and explicit authorization from the organization. Historically, browsers displayed the organization name in a green address bar, but this has been removed by most browsers.

In practice, the security distinction between DV, OV, and EV is diminishing. Browsers no longer visually differentiate certificate types, and the encryption strength is identical. The primary value of OV/EV certificates is compliance requirements and organizational trust signals for high-value transactions.

---

### Q6. How do you configure TLS securely for a web server?

**Answer:**

A secure TLS configuration requires attention to protocol versions, cipher suites, certificate settings, and security headers.

```nginx
# Nginx secure TLS configuration
server {
    listen 443 ssl http2;
    server_name example.com;

    # Certificate and key
    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    # Protocol versions - TLS 1.2 and 1.3 only
    ssl_protocols TLSv1.2 TLSv1.3;

    # Cipher suites (TLS 1.2)
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers on;

    # DH parameters (TLS 1.2 DHE cipher suites)
    ssl_dhparam /etc/nginx/dhparam.pem;  # Generated with: openssl dhparam -out dhparam.pem 4096

    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/nginx/certs/chain.pem;

    # Session configuration
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;  # Disable for forward secrecy

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

Key decisions:

- **Disable TLS 1.0 and 1.1:** These versions have known vulnerabilities (POODLE, BEAST). TLS 1.2 is the minimum acceptable version.
- **Prefer ECDHE cipher suites:** Provide forward secrecy. Avoid RSA key exchange.
- **Disable CBC cipher suites (TLS 1.2):** Prefer GCM or ChaCha20-Poly1305. CBC ciphers are vulnerable to padding oracle attacks.
- **Disable session tickets:** Session tickets can undermine forward secrecy if the ticket key is compromised. If enabled, rotate ticket keys frequently.
- **HSTS preload:** Submit the domain to the HSTS preload list so browsers always use HTTPS, even on first visit.

Test your configuration with SSL Labs (ssllabs.com/ssltest) and aim for an A+ rating.

---

### Q7. What is mTLS (mutual TLS) and when is it used?

**Answer:**

Mutual TLS (mTLS) is a TLS configuration where both the client and server present certificates and verify each other's identity. In standard TLS, only the server presents a certificate; the client is authenticated through other means (passwords, tokens). In mTLS, both sides are cryptographically authenticated.

mTLS flow:

1. Client connects to server; server presents its certificate (standard TLS)
2. Server requests the client's certificate (CertificateRequest message)
3. Client presents its certificate
4. Server verifies the client's certificate against a trusted CA
5. Both sides are authenticated; encrypted channel established

Use cases:

- **Service-to-service communication:** In microservices architectures, mTLS ensures that only authorized services can communicate. Service meshes (Istio, Linkerd) implement mTLS automatically.
- **Zero trust architectures:** mTLS replaces network-based trust with cryptographic identity verification.
- **API authentication:** High-security APIs use client certificates instead of or in addition to API keys/tokens.
- **IoT device authentication:** Devices authenticate to the backend using device certificates provisioned during manufacturing.

```yaml
# Istio mTLS configuration
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT  # Require mTLS for all service communication
```

Challenges:
- Certificate lifecycle management at scale (provisioning, rotation, revocation for potentially thousands of services/devices)
- Certificate Authority infrastructure (internal CA needed for service certificates)
- Debugging connectivity issues (certificate errors can be opaque)
- Client certificate provisioning for diverse client types

---

### Q8. What are the common TLS attacks and how are they mitigated?

**Answer:**

**BEAST (Browser Exploit Against SSL/TLS):** Exploits a vulnerability in CBC mode cipher suites in TLS 1.0. Mitigation: use TLS 1.2+ with GCM cipher suites.

**POODLE (Padding Oracle On Downgraded Legacy Encryption):** Exploits CBC padding in SSL 3.0 and TLS 1.0. Mitigation: disable SSL 3.0 and TLS 1.0.

**CRIME/BREACH:** Exploits TLS compression to extract secrets from encrypted traffic by observing response sizes. Mitigation: disable TLS compression (default in TLS 1.3), use CSRF tokens, and add random padding to responses.

**Heartbleed:** A buffer over-read vulnerability in OpenSSL's heartbeat extension that leaked server memory contents (including private keys). Mitigation: patch OpenSSL, rotate certificates and keys.

**Logjam:** Exploits weak Diffie-Hellman parameters (512-bit or 1024-bit). Mitigation: use 2048-bit+ DH parameters or ECDHE.

**ROBOT (Return Of Bleichenbacher's Oracle Threat):** Exploits RSA key exchange with PKCS#1 v1.5 padding. Mitigation: disable RSA key exchange (use ECDHE only). TLS 1.3 removes RSA key exchange entirely.

**Downgrade attacks:** An attacker manipulates the handshake to force the use of weaker protocol versions or cipher suites. Mitigation: TLS 1.3 includes a downgrade sentinel in the ServerHello random value that allows clients to detect forced downgrades.

**Certificate impersonation:** An attacker obtains a certificate for a domain they do not control (through CA compromise, social engineering, or domain validation bypass). Mitigation: Certificate Transparency, CAA DNS records (restrict which CAs can issue certificates for your domain), and certificate pinning.

---

### Q9. What are CAA records and how do they improve certificate security?

**Answer:**

Certificate Authority Authorization (CAA) DNS records allow domain owners to specify which Certificate Authorities are authorized to issue certificates for their domain. CAs are required to check CAA records before issuing a certificate and must refuse to issue if the CAA record does not authorize them.

```
example.com.  CAA  0 issue "letsencrypt.org"
example.com.  CAA  0 issuewild "letsencrypt.org"
example.com.  CAA  0 iodef "mailto:security@example.com"
```

- `issue`: Authorizes the specified CA to issue non-wildcard certificates
- `issuewild`: Authorizes the specified CA to issue wildcard certificates
- `iodef`: Specifies where to send violation reports

CAA records provide defense against unauthorized certificate issuance. If an attacker compromises a CA that is not in your CAA record, that CA cannot issue a certificate for your domain. However, CAA only provides protection if the CA correctly checks and respects CAA records -- compliance is required by the CA/Browser Forum Baseline Requirements.

Limitations: CAA records are checked at issuance time, not at connection time. A certificate issued before CAA records were set, or by a non-compliant CA, will still be trusted by clients.

---

### Q10. How do you manage TLS certificates at scale in a cloud-native environment?

**Answer:**

Managing TLS certificates at scale requires automation for provisioning, renewal, distribution, and monitoring.

**Certificate provisioning:**
- Use ACME protocol with automated challenges for public-facing certificates
- Use internal CA (Vault PKI, AWS Private CA, step-ca) for internal service certificates
- Use cert-manager in Kubernetes for automated certificate lifecycle management

```yaml
# cert-manager Certificate resource
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
  namespace: production
spec:
  secretName: api-tls-secret
  duration: 90d
  renewBefore: 30d
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - api.example.com
    - api-internal.example.com
```

**Certificate renewal:**
- Automate renewal at least 30 days before expiration
- Use short-lived certificates (90 days or less) to limit exposure
- Test renewal process regularly in non-production environments

**Certificate monitoring:**
- Monitor certificate expiration dates across all environments
- Alert 30, 14, and 7 days before expiration
- Monitor Certificate Transparency logs for unauthorized issuance
- Track certificate inventory in a configuration management database

**Certificate distribution:**
- In Kubernetes, cert-manager stores certificates as Secrets and automatically updates them
- For non-Kubernetes workloads, use Vault PKI with agent-based distribution
- Use AWS ACM for certificates on ALBs, CloudFront, and API Gateway (fully managed lifecycle)

**Revocation handling:**
- Implement OCSP stapling on all web servers
- Maintain incident response procedures for certificate compromise (revocation, re-issuance, key rotation)
- Short-lived certificates reduce the need for revocation -- a 24-hour certificate expires before most revocation mechanisms would take effect

See also: [Symmetric and Asymmetric Encryption](symmetric_and_asymmetric_encryption.md) for the cryptographic foundations of TLS.
