# Problem 01: Encryption at Rest Design

## Problem Statement

You are designing the encryption-at-rest strategy for a SaaS platform that stores customer data across multiple AWS services: RDS PostgreSQL, S3, DynamoDB, and ElastiCache Redis. Different customers have different compliance requirements -- some require customer-managed keys, while others accept provider-managed encryption. Design a comprehensive encryption-at-rest architecture.

---

## Worked Solution

### Step 1: Define the Key Hierarchy

```
AWS KMS
├── Platform Master Key (AWS-managed)
│   ├── System data (logs, metrics, configs)
│   └── Default encryption for non-sensitive data
├── Customer Data Key (Customer-managed CMK per tenant)
│   ├── Tenant A data (all services)
│   ├── Tenant B data (all services)
│   └── Tenant C data (all services)
└── Compliance Key (Customer-provided key material - BYOK)
    └── Regulated tenant data (HIPAA/PCI customers)
```

### Step 2: Encryption Configuration per Service

**RDS PostgreSQL:**
- Enable encryption at rest using KMS (cannot be enabled after creation)
- Use customer-managed CMK for each tenant's database
- Enable SSL/TLS for connections (rds.force_ssl parameter)
- Application-level field encryption for highly sensitive fields (SSN, credit card) using envelope encryption

**S3:**
- Default bucket encryption with SSE-KMS
- Bucket policy denying unencrypted uploads
- Per-tenant prefix with separate KMS keys via S3 bucket keys
- Enable versioning for recovery from accidental deletion

**DynamoDB:**
- Enable encryption at rest with customer-managed CMK
- Use client-side encryption (AWS Database Encryption SDK) for field-level encryption of sensitive attributes

**ElastiCache Redis:**
- Enable at-rest encryption (uses service-managed keys)
- Enable in-transit encryption (TLS)
- Note: ElastiCache does not support customer-managed KMS keys for at-rest encryption -- document this as a residual risk for compliance-sensitive tenants

### Step 3: Envelope Encryption for Application-Level Encryption

```python
import boto3
import json
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

kms = boto3.client('kms')

def encrypt_sensitive_field(plaintext, tenant_key_id):
    # Generate data key from tenant's CMK
    response = kms.generate_data_key(
        KeyId=tenant_key_id,
        KeySpec='AES_256'
    )
    data_key = response['Plaintext']
    encrypted_key = response['CiphertextBlob']
    
    # Encrypt field with data key
    aesgcm = AESGCM(data_key)
    nonce = os.urandom(12)
    ciphertext = aesgcm.encrypt(nonce, plaintext.encode(), None)
    
    # Store encrypted key + nonce + ciphertext
    return {
        'encrypted_key': base64.b64encode(encrypted_key).decode(),
        'nonce': base64.b64encode(nonce).decode(),
        'ciphertext': base64.b64encode(ciphertext).decode()
    }
```

### Step 4: Key Management Policies

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "KeyAdministration",
            "Effect": "Allow",
            "Principal": {"AWS": "arn:aws:iam::role/SecurityTeamKeyAdmin"},
            "Action": ["kms:Create*", "kms:Describe*", "kms:Enable*", "kms:List*",
                       "kms:Put*", "kms:Update*", "kms:Revoke*", "kms:Disable*",
                       "kms:Get*", "kms:Delete*", "kms:ScheduleKeyDeletion"],
            "Resource": "*"
        },
        {
            "Sid": "KeyUsage",
            "Effect": "Allow",
            "Principal": {"AWS": "arn:aws:iam::role/ApplicationServiceRole"},
            "Action": ["kms:Decrypt", "kms:GenerateDataKey", "kms:DescribeKey"],
            "Resource": "*"
        }
    ]
}
```

### Step 5: Key Rotation Strategy

| Key Type | Rotation Period | Method |
|---|---|---|
| AWS-managed CMK | Annual | Automatic (AWS manages) |
| Customer-managed CMK | Annual | Enable automatic rotation in KMS |
| BYOK (imported key material) | Custom | Customer re-imports new key material |
| Application-level DEKs | Per-operation | New DEK generated for each encryption |

### Step 6: Monitoring and Auditing

- CloudTrail logs all KMS API calls (Encrypt, Decrypt, GenerateDataKey)
- Alert on: key deletion scheduled, key policy changes, unusual decryption volume, access from unexpected roles
- Monthly audit of key usage patterns per tenant
- Compliance report generation showing encryption coverage across all services
