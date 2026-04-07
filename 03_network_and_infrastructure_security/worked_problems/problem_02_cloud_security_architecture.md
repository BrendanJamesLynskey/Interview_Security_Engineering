# Problem 02: Cloud Security Architecture

## Problem Statement

A healthcare startup is building a HIPAA-compliant telemedicine platform on AWS. The platform includes video consultations, electronic health records (EHR), prescription management, and patient messaging. Design the cloud security architecture covering data protection, access control, monitoring, and compliance controls.

---

## Worked Solution

### Step 1: Architecture Overview

```
[Patient App] --> [CloudFront + WAF] --> [ALB] --> [ECS Fargate (Private)]
                                                        |
[Provider App] --> [API Gateway] --> [Lambda Functions] -+
                                                        |
                        +-------------------------------+
                        |               |               |
                   [RDS Aurora]   [S3 (PHI)]     [DynamoDB]
                   (Encrypted)    (Encrypted)    (Encrypted)
                        |
                   [ElastiCache]
```

### Step 2: Data Protection

**Encryption at rest:**
- RDS Aurora: Encrypted with customer-managed KMS key
- S3 buckets: SSE-KMS with bucket policies requiring encryption
- DynamoDB: Encrypted with customer-managed KMS key
- EBS volumes: Encrypted by default
- ElastiCache: In-transit and at-rest encryption enabled

**Encryption in transit:**
- TLS 1.2+ for all external and internal communications
- ACM certificates on ALB and API Gateway
- mTLS between services via App Mesh or service-to-service certificates

**Data classification:**

| Data Type | Classification | Storage | Encryption | Access |
|---|---|---|---|---|
| Patient demographics | PHI | Aurora | KMS | Provider, Patient (own) |
| Medical records | PHI | Aurora + S3 | KMS | Provider (assigned), Patient (own) |
| Video recordings | PHI | S3 (separate bucket) | KMS | Provider (assigned), Patient (own) |
| Prescriptions | PHI | Aurora | KMS | Provider (prescribing), Pharmacy |
| Messages | PHI | DynamoDB | KMS | Provider + Patient (conversation participants) |
| Audit logs | Sensitive | S3 (immutable) | KMS | Security team only |

### Step 3: Identity and Access Management

```yaml
iam_architecture:
  user_authentication:
    service: Amazon Cognito
    mfa: required_for_providers
    password_policy:
      min_length: 12
      require_uppercase: true
      require_number: true
      require_symbol: true
    session:
      access_token_ttl: 15m
      refresh_token_ttl: 8h

  service_roles:
    ehr_service:
      permissions:
        - rds:read_write (patient_records table)
        - s3:GetObject (medical-records bucket)
        - kms:Decrypt (ehr-data-key)
      restrictions:
        - condition: VPC source only
    
    video_service:
      permissions:
        - s3:PutObject (video-recordings bucket)
        - dynamodb:PutItem (sessions table)
      restrictions:
        - condition: VPC source only

    prescription_service:
      permissions:
        - rds:read_write (prescriptions table)
        - sns:Publish (pharmacy-notifications topic)
```

### Step 4: HIPAA Compliance Controls

**Access controls (164.312(a)):**
- Unique user identification via Cognito
- Emergency access procedure (break-the-glass with enhanced logging)
- Automatic logoff after 15 minutes idle
- Encryption and decryption of PHI with KMS

**Audit controls (164.312(b)):**
- CloudTrail: all management and data events
- Application audit logs: every PHI access recorded
- VPC Flow Logs: network-level visibility
- All logs immutable (S3 Object Lock, separate security account)
- Retention: minimum 6 years

**Integrity controls (164.312(c)):**
- S3 versioning and Object Lock for medical records
- Database change data capture for audit trail
- Checksums on all file uploads

**Transmission security (164.312(e)):**
- TLS 1.2+ enforced everywhere
- HSTS headers with long max-age
- Certificate pinning for mobile applications

### Step 5: Monitoring and Incident Response

```yaml
monitoring:
  guardduty:
    enabled: all_regions
    threat_intel: enabled
    
  securityhub:
    standards:
      - aws_foundational_security
      - hipaa

  cloudwatch_alarms:
    - unauthorized_api_calls
    - root_account_usage
    - iam_policy_changes
    - cloudtrail_configuration_changes
    - s3_bucket_policy_changes
    - security_group_changes

  custom_alerts:
    - bulk_phi_access (>100 records in 1 hour)
    - access_outside_business_hours
    - failed_login_threshold (>5 in 10 minutes)
    - break_the_glass_activation
```

**Incident response automation:**

```python
# Auto-isolate compromised instance
def handle_guardduty_finding(event):
    finding_type = event['detail']['type']
    
    if 'CryptoCurrency' in finding_type or 'Backdoor' in finding_type:
        instance_id = extract_instance_id(event)
        # Replace security group with isolation SG (no inbound/outbound)
        ec2.modify_instance_attribute(
            InstanceId=instance_id,
            Groups=['sg-isolation']
        )
        # Snapshot for forensics
        create_forensic_snapshot(instance_id)
        # Alert security team
        notify_security_team(event)
```

### Step 6: Business Associate Agreement (BAA)

AWS services used must be covered under the AWS BAA:
- Covered: EC2, RDS, S3, Lambda, ECS, CloudTrail, KMS, Cognito, API Gateway
- Verify coverage for each service before use
- Do not store PHI in services not covered by the BAA

### Step 7: Disaster Recovery and Backup

- Aurora: automated backups with 35-day retention, cross-region read replicas
- S3: cross-region replication for medical records
- DynamoDB: point-in-time recovery enabled, global tables for DR
- RPO: 1 hour, RTO: 4 hours
- Quarterly DR testing documented for HIPAA compliance
