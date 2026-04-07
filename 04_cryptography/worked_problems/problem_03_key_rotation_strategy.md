# Problem 03: Key Rotation Strategy

## Problem Statement

Your organization uses encryption extensively: database encryption, application-level field encryption, JWT signing keys, API authentication secrets, and SSH keys. Management has asked you to design a comprehensive key rotation strategy that minimizes operational disruption while maintaining security.

---

## Worked Solution

### Step 1: Inventory All Cryptographic Material

| Key Type | Current Rotation | Storage | Services Affected |
|---|---|---|---|
| KMS CMKs (data encryption) | Never | AWS KMS | RDS, S3, DynamoDB |
| Application DEKs | Never | Database (encrypted by CMK) | Application services |
| JWT signing keys (RS256) | Never | Environment variable | Auth service, all APIs |
| API keys (partner) | Annually, manual | Database | Partner integrations |
| Database passwords | Quarterly, manual | SSM Parameter Store | Application services |
| SSH keys | Never | Developer laptops | Bastion hosts |
| TLS certificates | Annually, manual | File system | Web servers |

### Step 2: Define Rotation Policies

| Key Type | Rotation Period | Method | Downtime |
|---|---|---|---|
| KMS CMKs | Annual | KMS automatic rotation | Zero (old key retained for decrypt) |
| Application DEKs | Per-operation | New DEK each encryption | Zero |
| JWT signing keys | 90 days | Dual-key with JWKS | Zero |
| API keys (partner) | 90 days | Overlap period, notify partner | Zero |
| Database passwords | 30 days | Secrets Manager auto-rotation | Zero |
| SSH keys | 90 days | Certificate-based SSH | Zero |
| TLS certificates | 90 days | cert-manager / ACM | Zero |

### Step 3: JWT Signing Key Rotation (Zero-Downtime)

This is the most complex rotation because all API services validate JWT signatures.

```python
# JWKS endpoint serves both old and new keys
# Key rotation process:
# 1. Generate new key pair, assign new kid
# 2. Add new public key to JWKS endpoint
# 3. Wait for all services to refresh JWKS cache (TTL + buffer)
# 4. Switch signing to new key (new tokens use new kid)
# 5. Wait for all old tokens to expire (access token TTL)
# 6. Remove old public key from JWKS endpoint

jwks = {
    "keys": [
        {
            "kid": "key-2026-Q2",     # New key (signing)
            "kty": "RSA",
            "use": "sig",
            "n": "...",
            "e": "AQAB"
        },
        {
            "kid": "key-2026-Q1",     # Old key (verification only)
            "kty": "RSA",
            "use": "sig",
            "n": "...",
            "e": "AQAB"
        }
    ]
}
```

### Step 4: Database Password Rotation with Secrets Manager

```python
# AWS Secrets Manager Lambda rotation function
def rotate_secret(event, context):
    step = event['Step']
    secret_id = event['SecretId']
    
    if step == 'createSecret':
        # Generate new password
        new_password = secrets.token_urlsafe(32)
        sm.put_secret_value(SecretId=secret_id, 
                           ClientRequestToken=token,
                           SecretString=json.dumps({'password': new_password}),
                           VersionStage='AWSPENDING')
    
    elif step == 'setSecret':
        # Update the database with new password
        pending = get_secret(secret_id, 'AWSPENDING')
        update_database_password(pending['password'])
    
    elif step == 'testSecret':
        # Verify new password works
        pending = get_secret(secret_id, 'AWSPENDING')
        test_database_connection(pending['password'])
    
    elif step == 'finishSecret':
        # Promote pending to current
        sm.update_secret_version_stage(
            SecretId=secret_id,
            VersionStage='AWSCURRENT',
            MoveToVersionId=token,
            RemoveFromVersionId=current_version
        )
```

### Step 5: SSH Key Rotation via Certificate-Based SSH

Replace static SSH keys with short-lived SSH certificates signed by a CA:

```bash
# Vault SSH CA signs a user's public key
vault write ssh-client-signer/sign/admin-role \
    public_key=@~/.ssh/id_ed25519.pub \
    valid_principals="ec2-user" \
    ttl=8h

# The resulting certificate expires in 8 hours
# No need for authorized_keys management
# Rotation is automatic -- request a new certificate each session
```

### Step 6: Emergency Key Rotation Procedure

For compromised keys, execute immediate rotation:

1. Identify the compromised key and all systems using it
2. Generate a replacement key immediately
3. Deploy the replacement to all dependent systems
4. Revoke the compromised key
5. Re-encrypt any data encrypted with the compromised key (for data encryption keys)
6. Invalidate all sessions/tokens signed with the compromised key (for signing keys)
7. Audit access logs for unauthorized usage during the compromise window
8. Conduct post-incident review

### Step 7: Automation and Monitoring

```yaml
monitoring:
  alerts:
    - key_age_exceeds_policy
    - rotation_failure
    - key_access_from_unexpected_principal
    - high_volume_decryption_requests
  
  dashboards:
    - key_inventory_with_ages
    - rotation_compliance_percentage
    - upcoming_rotations_calendar
    - failed_rotation_history
```

Target: 100% of keys rotated within policy period, zero manual rotation steps, automated alerting for any rotation failures.
