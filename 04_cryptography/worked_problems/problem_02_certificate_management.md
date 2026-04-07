# Problem 02: Certificate Management

## Problem Statement

Your organization runs 200+ microservices across multiple Kubernetes clusters in AWS. Currently, certificates are managed manually, leading to frequent outages from expired certificates and inconsistent TLS configurations. Design an automated certificate management system.

---

## Worked Solution

### Step 1: Certificate Inventory and Classification

| Certificate Type | Count | Current Process | Target Process |
|---|---|---|---|
| Public TLS (customer-facing) | 15 | Manual, Let's Encrypt | ACM + cert-manager |
| Internal service mTLS | 200+ | Manual, self-signed | Internal CA + auto-rotation |
| Database TLS | 10 | Manual, RDS-managed | RDS-managed (automated) |
| Client certificates (partners) | 8 | Manual | Vault PKI |

### Step 2: Architecture

```
[cert-manager] --> [Let's Encrypt] (public certs)
      |
      +--> [AWS Private CA] (internal service certs)
      |
      +--> [HashiCorp Vault PKI] (mTLS, client certs)
      
[ACM] --> [ALB/CloudFront] (AWS-managed public certs)
```

### Step 3: Public Certificate Automation

For Kubernetes ingress (public-facing):

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: security@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
    - dns01:
        route53:
          region: us-east-1
          hostedZoneID: Z1234567890
```

For AWS-managed services (ALB, CloudFront, API Gateway):
- Use ACM with automatic DNS validation and renewal
- No manual intervention required

### Step 4: Internal mTLS Certificate Automation

Deploy Vault PKI as the internal CA:

```bash
# Configure Vault PKI
vault secrets enable pki
vault secrets tune -max-lease-ttl=87600h pki
vault write pki/root/generate/internal \
    common_name="Internal Root CA" ttl=87600h

# Configure intermediate CA
vault secrets enable -path=pki_int pki
vault write pki_int/intermediate/generate/internal \
    common_name="Internal Intermediate CA"

# Configure role for service certificates
vault write pki_int/roles/service-cert \
    allowed_domains="svc.cluster.local,internal.example.com" \
    allow_subdomains=true \
    max_ttl=72h  # Short-lived certificates
```

Integrate with Kubernetes via Vault Agent Injector or cert-manager Vault issuer:

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: vault-issuer
  namespace: production
spec:
  vault:
    server: https://vault.internal.example.com
    path: pki_int/sign/service-cert
    auth:
      kubernetes:
        role: cert-manager
        mountPath: /v1/auth/kubernetes
```

### Step 5: Certificate Lifecycle Policies

| Policy | Value | Rationale |
|---|---|---|
| Public cert validity | 90 days | Let's Encrypt default, limits exposure |
| Internal service cert validity | 72 hours | Short-lived reduces revocation need |
| Renewal threshold | 2/3 of validity | Renew at 60 days for public, 48 hours for internal |
| Root CA validity | 10 years | Long-lived, stored offline |
| Intermediate CA validity | 3 years | Medium-lived, rotated with overlap |

### Step 6: Monitoring and Alerting

```yaml
monitoring:
  prometheus_rules:
    - alert: CertificateExpiringSoon
      expr: certmanager_certificate_expiration_timestamp_seconds - time() < 7 * 24 * 3600
      labels:
        severity: warning

    - alert: CertificateExpiryCritical
      expr: certmanager_certificate_expiration_timestamp_seconds - time() < 24 * 3600
      labels:
        severity: critical

    - alert: CertificateRenewalFailed
      expr: certmanager_certificate_ready_status == 0
      for: 1h
      labels:
        severity: critical

  ct_monitoring:
    tool: certspotter
    domains: ["example.com", "*.example.com"]
    alert_on: unauthorized_issuance
```

### Step 7: Incident Response for Certificate Compromise

1. Identify the scope (which certificate, which services)
2. Revoke the compromised certificate via the issuing CA
3. Generate and deploy a new certificate with a new key pair
4. Update OCSP stapling configuration
5. Investigate the root cause of the compromise
6. Audit all services that used the compromised certificate
7. Post-incident review and remediation
