# Cloud Security

Cloud security is one of the most in-demand skill areas for security engineers. Understanding the shared responsibility model, cloud-native security services, and common cloud misconfigurations is essential for interviews.

---

### Q1. Explain the shared responsibility model in cloud security.

**Answer:**

The shared responsibility model defines the division of security responsibilities between the cloud provider and the customer. The provider secures the infrastructure "of" the cloud, while the customer secures what they put "in" the cloud.

For AWS (and similarly for Azure and GCP):

| Responsibility | IaaS (EC2) | PaaS (RDS, Lambda) | SaaS (S3, DynamoDB) |
|---|---|---|---|
| Physical security | Provider | Provider | Provider |
| Network infrastructure | Provider | Provider | Provider |
| Hypervisor | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Network configuration | Customer | Shared | Provider |
| Application | Customer | Customer | Provider |
| Data encryption | Customer | Customer | Customer |
| Identity and access | Customer | Customer | Customer |
| Data classification | Customer | Customer | Customer |

The critical insight is that the customer is always responsible for their data, identity configuration, and access management, regardless of the service model. A managed database service (RDS) handles OS patching and backups, but the customer must still configure security groups, enable encryption, manage database user permissions, and protect credentials.

Common misunderstandings:

- "The cloud provider handles security" -- they handle security OF the infrastructure, not OF your application and data.
- "My data is encrypted because it is in the cloud" -- encryption at rest and in transit must be explicitly enabled and configured.
- "I do not need to patch because I use managed services" -- you still need to patch your application code, dependencies, and container images.

In interviews, use the shared responsibility model to structure your answer when asked about cloud security. Start by identifying who is responsible for each layer, then focus on the customer's responsibilities.

---

### Q2. What are the key IAM security best practices in AWS?

**Answer:**

AWS Identity and Access Management (IAM) is the most critical security service because it controls who can do what in your AWS environment. IAM misconfigurations are the root cause of most cloud breaches.

Best practices:

**Root account protection:** Enable MFA on the root account, do not create access keys for root, and use it only for tasks that require root (billing, account-level settings). Set up alerts for root account usage.

**Least privilege policies:** Start with zero permissions and add only what is needed. Use the IAM Access Analyzer to identify unused permissions and tighten policies.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/reports/*"
    }
  ]
}
```

**Use roles instead of long-term credentials:** EC2 instances, Lambda functions, and ECS tasks should use IAM roles (temporary credentials via STS) rather than hardcoded access keys. Roles automatically rotate credentials.

**Enforce MFA:** Require MFA for console access and for sensitive API operations. Use IAM policies with MFA conditions:

```json
{
  "Condition": {
    "BoolIfExists": {
      "aws:MultiFactorAuthPresent": "true"
    }
  }
}
```

**Permission boundaries:** Use permission boundaries to limit the maximum permissions that IAM entities can have, even if their policies grant more. This prevents privilege escalation through policy modification.

**Service Control Policies (SCPs):** In AWS Organizations, use SCPs to restrict what actions member accounts can perform, regardless of their IAM policies. Common SCPs: prevent disabling CloudTrail, prevent leaving the organization, restrict regions.

**Regular access reviews:** Use IAM Access Analyzer, credential reports, and CloudTrail to identify unused credentials, overly permissive policies, and anomalous access patterns. Automate the removal of unused credentials.

**Cross-account access:** Use IAM roles with external IDs for cross-account access rather than sharing credentials. Define trust policies that specify exactly which accounts and conditions can assume the role.

---

### Q3. How do you secure an S3 bucket and what are common misconfigurations?

**Answer:**

S3 is one of the most commonly misconfigured AWS services and has been the source of numerous high-profile data breaches. Securing S3 requires attention to access policies, encryption, logging, and configuration controls.

**Common misconfigurations:**

- Public access enabled (bucket policy or ACL grants public read/write)
- Overly permissive bucket policies (wildcard principals, wildcard actions)
- Server-side encryption not enabled
- Access logging not enabled
- Versioning not enabled (allowing permanent deletion)
- No lifecycle policies (data retained indefinitely)

**Security controls:**

**Block Public Access:** Enable S3 Block Public Access at the account level. This overrides any bucket policy or ACL that would grant public access.

```bash
aws s3api put-public-access-block --bucket my-bucket \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

**Bucket policies:** Use explicit deny statements for sensitive buckets. Require encryption for all uploads:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireEncryption",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

**Encryption:** Enable default encryption using SSE-S3 (AWS-managed keys) or SSE-KMS (customer-managed keys). SSE-KMS provides additional access control through KMS key policies and audit logging through CloudTrail.

**Access logging:** Enable server access logging to record all requests to the bucket. Send logs to a separate bucket with restricted access.

**Versioning and Object Lock:** Enable versioning to prevent accidental or malicious deletion. Use Object Lock (WORM - Write Once Read Many) for compliance requirements.

**VPC endpoints:** Use VPC endpoints to access S3 from within a VPC without traversing the internet. Combine with bucket policies that restrict access to the VPC endpoint.

---

### Q4. What is AWS CloudTrail and how do security engineers use it?

**Answer:**

AWS CloudTrail records API calls made in your AWS account, providing an audit trail of who did what, when, and from where. It is the foundational service for cloud security monitoring, incident investigation, and compliance.

CloudTrail captures:

- API calls from the AWS Console, CLI, SDKs, and other AWS services
- The identity of the caller (IAM user, role, service)
- The time of the call
- The source IP address
- The request parameters
- The response

Security use cases:

**Incident investigation:** When a security incident occurs, CloudTrail provides the timeline of actions. "Who created this IAM user? When was this security group modified? Who accessed this S3 bucket?"

**Anomaly detection:** Integrate CloudTrail with GuardDuty or a SIEM to detect suspicious patterns: API calls from unusual IP addresses, console logins without MFA, access key usage from unexpected regions, or calls to rarely used services (e.g., a developer calling `iam:CreateUser`).

**Compliance auditing:** CloudTrail provides evidence of access controls and configuration management for SOC 2, ISO 27001, HIPAA, and other compliance frameworks.

**Configuration drift detection:** Monitor CloudTrail for infrastructure changes that deviate from the expected state (security group modifications, IAM policy changes, encryption settings changes).

Best practices:

```yaml
cloudtrail_configuration:
  multi_region: true           # Capture events in all regions
  organization_trail: true     # Capture events across all accounts
  log_file_validation: true    # Detect log tampering
  encryption: aws:kms          # Encrypt log files
  s3_bucket: centralized-logs  # Separate, locked-down bucket
  cloudwatch_logs: enabled     # Real-time alerting
  data_events:
    s3: true                   # Log S3 object-level operations
    lambda: true               # Log Lambda invocations
  insight_events: true         # Detect unusual API activity
```

**Protect CloudTrail logs:** Use an SCP to prevent member accounts from disabling or modifying CloudTrail. Store logs in a centralized security account with restricted access. Enable log file validation to detect tampering. Use S3 Object Lock to prevent deletion.

---

### Q5. What is AWS GuardDuty and how does it fit into a cloud security strategy?

**Answer:**

AWS GuardDuty is a managed threat detection service that continuously monitors AWS accounts, workloads, and data for malicious activity. It analyzes CloudTrail management events, VPC Flow Logs, DNS logs, S3 data events, EKS audit logs, and runtime activity to identify threats.

GuardDuty uses machine learning, anomaly detection, and threat intelligence to generate findings across several categories:

- **Reconnaissance:** Port scanning, unusual API calls from known malicious IPs
- **Instance compromise:** Cryptocurrency mining, communication with command-and-control servers, unusual outbound traffic
- **Account compromise:** API calls from anomalous locations, console login without MFA, credential exfiltration
- **S3 compromise:** Unusual access patterns, access from known malicious IPs, disabled logging
- **Kubernetes threats:** Anomalous container images, privileged container launches, suspicious API server calls

Example findings:

```
UnauthorizedAccess:IAMUser/ConsoleLoginSuccess.B
- An IAM user logged in from an unusual location without MFA

CryptoCurrency:EC2/BitcoinTool.B
- An EC2 instance is communicating with a Bitcoin mining pool

Exfiltration:S3/MaliciousIPCaller
- An S3 bucket was accessed from a known malicious IP address
```

GuardDuty fits into the security strategy as a detective control that complements preventive controls (IAM, security groups, encryption). The recommended architecture:

1. Enable GuardDuty in all regions and all accounts
2. Delegate GuardDuty administration to a security account
3. Aggregate findings in the security account
4. Route findings to SecurityHub for centralized management
5. Automate responses for high-confidence findings (e.g., isolate a compromised instance via Lambda)
6. Integrate with SIEM for correlation with other data sources

---

### Q6. How do you implement network security in a VPC?

**Answer:**

A Virtual Private Cloud (VPC) provides network isolation in the cloud. Security engineers must configure multiple layers of network controls within the VPC.

**Subnets:** Divide the VPC into public subnets (with internet gateway routes) and private subnets (no direct internet access). Place public-facing resources (load balancers) in public subnets and everything else (application servers, databases) in private subnets.

**Security Groups:** Stateful firewalls attached to ENIs (network interfaces). Rules specify allowed inbound and outbound traffic by protocol, port, and source/destination (IP range or another security group).

```yaml
# Web server security group
web_sg:
  inbound:
    - protocol: tcp, port: 443, source: 0.0.0.0/0  # HTTPS from anywhere
  outbound:
    - protocol: tcp, port: 8080, destination: app_sg  # To app servers only

# Application server security group
app_sg:
  inbound:
    - protocol: tcp, port: 8080, source: web_sg  # From web servers only
  outbound:
    - protocol: tcp, port: 5432, destination: db_sg  # To database only

# Database security group
db_sg:
  inbound:
    - protocol: tcp, port: 5432, source: app_sg  # From app servers only
  outbound: []  # No outbound (or DNS only)
```

**Network ACLs (NACLs):** Stateless firewall rules at the subnet level. Use NACLs as an additional layer for broad deny rules (e.g., blocking known malicious IP ranges).

**NAT Gateway:** Allow private subnet instances to access the internet (for updates, API calls) without being directly accessible from the internet.

**VPC endpoints:** Access AWS services (S3, DynamoDB, KMS) from within the VPC without internet traversal. Gateway endpoints for S3 and DynamoDB; Interface endpoints (PrivateLink) for other services.

**VPC Flow Logs:** Capture metadata about network traffic (source, destination, port, protocol, action). Send to CloudWatch Logs or S3 for analysis. Essential for detecting port scans, unusual traffic patterns, and data exfiltration.

**AWS Network Firewall:** Managed firewall service for deep packet inspection, intrusion prevention, and URL filtering at the VPC level.

---

### Q7. What is the principle of least privilege in cloud IAM and how do you enforce it at scale?

**Answer:**

Least privilege in cloud IAM means granting identities (users, roles, services) only the specific permissions they need, on only the specific resources they need, for only the time they need them. In cloud environments, this is particularly challenging because of the breadth of available permissions (AWS alone has over 15,000 distinct actions).

Enforcement strategies at scale:

**Start with deny-all, add incrementally.** New IAM policies should start with zero permissions. Use access logs to determine what permissions are actually needed, then grant those specifically.

**Use IAM Access Analyzer.** This service analyzes CloudTrail logs to identify permissions that have been granted but never used. It can generate least-privilege policies based on actual access patterns.

```bash
# Generate a policy based on 90 days of CloudTrail activity
aws accessanalyzer generate-access-preview \
  --analyzer-arn <arn> \
  --access-preview-type POLICY_GENERATION
```

**Implement Service Control Policies (SCPs).** In AWS Organizations, SCPs set guardrails that apply to all accounts. Even if an administrator in a member account creates a permissive IAM policy, the SCP limits what actions are possible.

**Use permission boundaries.** Attach permission boundaries to IAM entities to define the maximum possible permissions. This allows delegated administration (teams can create their own IAM roles) while maintaining guardrails.

**Temporary credentials and JIT access.** Use AWS SSO with time-limited role sessions. Implement just-in-time access systems where elevated permissions are granted for a specific duration and automatically revoked.

**Infrastructure as Code policy reviews.** Define IAM policies in Terraform or CloudFormation. Use policy-as-code tools (IAM Policy Simulator, parliament, cfn-nag) to validate policies in CI/CD before deployment.

**Automated remediation.** Use AWS Config rules or custom Lambda functions to detect and remediate overly permissive policies automatically. For example, automatically remove `*` resource permissions from non-admin roles.

---

### Q8. What are the security considerations for serverless architectures?

**Answer:**

Serverless computing (AWS Lambda, Azure Functions, Google Cloud Functions) shifts infrastructure management to the cloud provider but introduces new security considerations.

**Reduced attack surface:** No servers to patch, no OS to harden, no long-running processes to compromise. The provider manages the runtime environment. However, you are still responsible for application code security and function configuration.

**IAM permissions:** Each Lambda function should have its own IAM role with minimum required permissions. Avoid sharing roles across functions. A common mistake is granting Lambda functions broad permissions (e.g., `s3:*`, `dynamodb:*`) for development convenience.

**Input validation:** Lambda functions are triggered by various event sources (API Gateway, S3, SQS, SNS, CloudWatch Events). Each event source has a different input format. Validate and sanitize input from all event sources -- events from S3 or SQS are not inherently trusted.

**Dependency vulnerabilities:** Lambda deployment packages include third-party libraries that may contain vulnerabilities. Scan dependencies as part of the CI/CD pipeline. Use Lambda Layers to share and centrally manage common dependencies.

**Secrets management:** Store secrets in AWS Secrets Manager or SSM Parameter Store, not in environment variables (which are visible in the Lambda console and CloudTrail). Use IAM permissions to restrict which functions can access which secrets.

**Cold start and timeout security:** Functions have configurable timeouts. Ensure timeouts are appropriate to prevent resource exhaustion attacks. Be aware that cold starts may affect latency-sensitive security operations (e.g., token validation).

**Event injection:** If function input is used in database queries, OS commands, or template rendering, injection attacks apply just as they do in traditional applications. Serverless does not eliminate application-layer vulnerabilities.

**Logging and monitoring:** Enable CloudWatch logging for all functions. Include structured logging with correlation IDs. Use X-Ray for distributed tracing to understand function execution paths and identify anomalies.

---

### Q9. What is AWS KMS and how do you design an encryption key management strategy?

**Answer:**

AWS Key Management Service (KMS) is a managed service for creating, managing, and controlling cryptographic keys. It integrates with most AWS services that support encryption and provides centralized key management with auditing.

Key concepts:

- **Customer Master Keys (CMKs):** The primary KMS resource. Can be AWS-managed (created and managed by AWS for specific services), customer-managed (created by you with full control over key policy and rotation), or custom key stores (backed by CloudHSM).
- **Data keys:** Keys generated by KMS to encrypt data. KMS generates a data key and returns both the plaintext key (for immediate use) and an encrypted copy (for storage alongside the encrypted data). This is envelope encryption.
- **Key policies:** Resource-based policies that define who can use and manage the key. The key policy is the primary access control mechanism for KMS keys.

Encryption key management strategy:

```yaml
key_hierarchy:
  production:
    data_at_rest:
      s3: customer_managed_cmk, auto_rotation_annual
      rds: customer_managed_cmk, auto_rotation_annual
      ebs: customer_managed_cmk, auto_rotation_annual
    data_in_transit:
      tls: acm_certificates, auto_renewal
    application_secrets:
      secrets_manager: customer_managed_cmk
    sensitive_workloads:
      custom_key_store: cloudhsm_backed

  key_policies:
    separation_of_duties: true
    key_admins: security_team  # Can manage keys but not use them
    key_users: application_roles  # Can use keys but not manage them
    
  monitoring:
    cloudtrail_logging: all_kms_operations
    alerts:
      - key_deletion_scheduled
      - key_policy_modified
      - unusual_decryption_volume
```

Design principles:

1. **Use separate keys for separate data classifications.** Do not use the same key for PII and system logs.
2. **Enable automatic key rotation.** Customer-managed CMKs support annual automatic rotation. Old key material is retained for decryption.
3. **Implement key policies with least privilege.** Separate key administration (create, rotate, disable) from key usage (encrypt, decrypt).
4. **Monitor key usage.** CloudTrail logs all KMS API calls. Alert on unusual decryption patterns, key policy changes, and key deletion scheduling.
5. **Plan for key compromise.** If a key is compromised, you must re-encrypt all data encrypted with that key. Design systems to support key rotation without downtime.

---

### Q10. How do you implement security monitoring and alerting in a multi-account AWS environment?

**Answer:**

Multi-account AWS environments (common in enterprises using AWS Organizations) require centralized security monitoring to maintain visibility across all accounts.

Architecture:

```
[Account 1] --CloudTrail/GuardDuty/Config--> [Security Account] --> [SIEM]
[Account 2] --CloudTrail/GuardDuty/Config-->       |
[Account 3] --CloudTrail/GuardDuty/Config-->  [SecurityHub]
                                                    |
                                              [Alerting/Response]
```

**Centralized logging:** Configure organization-level CloudTrail that logs events from all member accounts to a centralized S3 bucket in the security account. Protect this bucket with SCPs that prevent member accounts from modifying or deleting logs.

**AWS SecurityHub:** Aggregates findings from GuardDuty, Inspector, Macie, Firewall Manager, IAM Access Analyzer, and third-party tools. Provides a single-pane-of-glass view of security posture across all accounts. Supports compliance standards (CIS AWS Benchmarks, PCI DSS, AWS Foundational Security Best Practices).

**Automated alerting:**

```python
# Lambda function triggered by SecurityHub findings
import json
import boto3

def lambda_handler(event, context):
    finding = event['detail']['findings'][0]
    severity = finding['Severity']['Label']
    title = finding['Title']
    account = finding['AwsAccountId']
    
    if severity in ['CRITICAL', 'HIGH']:
        # Send to PagerDuty for immediate response
        send_pagerduty_alert(severity, title, account)
    
    # All findings go to SIEM
    send_to_siem(finding)
    
    # Critical findings trigger automated remediation
    if finding['Type'] == 'Software and Configuration Checks/AWS Security Best Practices':
        trigger_auto_remediation(finding)
```

**AWS Config:** Continuously monitors and records AWS resource configurations. Define Config Rules to detect non-compliant resources (e.g., unencrypted S3 buckets, security groups allowing 0.0.0.0/0). Config can trigger automatic remediation via SSM Automation.

**Key alerting rules:**

| Event | Source | Severity |
|---|---|---|
| Root account usage | CloudTrail | Critical |
| Security group allows 0.0.0.0/0 on sensitive ports | Config | High |
| CloudTrail disabled in any account | Config/SCP | Critical |
| GuardDuty: Instance communicating with C2 | GuardDuty | Critical |
| IAM policy with * permissions created | CloudTrail | High |
| S3 bucket made public | Config | Critical |
| KMS key deletion scheduled | CloudTrail | High |

See also: [SIEM and Log Analysis](../05_security_operations/siem_and_log_analysis.md) for SIEM integration patterns.
