# Problem 03: Security Architecture Review

## Problem Statement

You are conducting a security architecture review for a startup that has built a financial data aggregation platform. The platform connects to users' bank accounts via Plaid, stores financial transaction data, and provides analytics dashboards. The current architecture is:

- **Frontend:** React app deployed on Vercel
- **Backend:** Node.js monolith on a single AWS EC2 instance (t3.xlarge)
- **Database:** MongoDB on the same EC2 instance, no authentication enabled
- **Authentication:** Custom JWT implementation using HS256 with a hardcoded secret in source code
- **API:** All endpoints on a single Express server, CORS set to `*`
- **Secrets:** API keys for Plaid stored in environment variables on the EC2 instance
- **Networking:** EC2 instance has a public IP with security group allowing inbound on ports 22, 80, 443, and 27017
- **Logging:** Console.log statements, no centralized logging
- **Backups:** Manual MongoDB dumps stored in an S3 bucket with default settings
- **Deployment:** Developer SSHs into the instance and runs `git pull && npm restart`

Identify all security issues, prioritize them, and provide a remediation roadmap.

---

## Worked Solution

### Step 1: Identify Security Issues

**Critical Issues (Immediate remediation required):**

1. **MongoDB without authentication exposed to the internet.** Port 27017 is open in the security group, and MongoDB has no authentication. Anyone on the internet can connect, read, modify, or delete all financial data. This is an active, exploitable vulnerability.

2. **Hardcoded JWT secret in source code.** The HS256 signing key is in the repository, meaning anyone with repository access (current and former employees, CI/CD systems, anyone who compromises the repo) can forge authentication tokens for any user. If the repository is public or is leaked, all user sessions are compromised.

3. **Plaid API keys as environment variables without rotation.** If the EC2 instance is compromised, the attacker gains access to Plaid credentials and can access all connected bank accounts.

**High Issues:**

4. **Single EC2 instance with no separation of concerns.** The application and database run on the same instance. A vulnerability in the application gives direct access to the database. No network segmentation exists.

5. **CORS set to wildcard (`*`).** Any website can make authenticated requests to the API, enabling cross-origin attacks. For a financial platform, CORS should be restricted to the exact frontend origin.

6. **SSH access open to the internet (port 22).** Combined with the deployment method (SSH + git pull), this creates a large attack surface. Brute-force SSH attempts and credential theft are risks.

7. **No centralized logging or monitoring.** Console.log output is ephemeral and not searchable. There is no ability to detect, investigate, or respond to security incidents. For a financial platform, this also fails regulatory expectations.

8. **S3 backup bucket with default settings.** Default S3 settings may not include encryption at rest, versioning, or access logging. The bucket may be publicly accessible depending on account-level settings.

**Medium Issues:**

9. **Manual deployment process.** SSH-based deployment is error-prone, not auditable, and creates a dependency on developer access to production. It also means the developer's SSH key is a high-value target.

10. **No HTTPS enforcement.** Port 80 is open, suggesting unencrypted HTTP traffic may be served. Financial data must be encrypted in transit.

11. **Custom JWT implementation.** Custom cryptographic implementations are prone to subtle bugs (algorithm confusion, timing attacks, improper validation). Use a well-tested library.

12. **No input validation architecture.** A monolithic Express app without mentioned validation middleware likely has inconsistent input validation across endpoints.

### Step 2: Prioritize Remediation

**Phase 1: Stop the Bleeding (Week 1)**

| Action | Issue | Effort |
|---|---|---|
| Close port 27017 in security group | #1 | 5 minutes |
| Enable MongoDB authentication | #1 | 1 hour |
| Rotate JWT secret, move to environment variable | #2 | 2 hours |
| Restrict CORS to frontend origin | #5 | 30 minutes |
| Close port 80, enforce HTTPS redirect | #10 | 1 hour |
| Restrict SSH to VPN/office IP range | #6 | 30 minutes |

**Phase 2: Foundation (Weeks 2-4)**

| Action | Issue | Effort |
|---|---|---|
| Move MongoDB to a private subnet (RDS or Atlas) | #1, #4 | 1 week |
| Implement AWS Secrets Manager for all secrets | #2, #3 | 3 days |
| Switch JWT to RS256 with key rotation | #2, #11 | 3 days |
| Enable S3 bucket encryption, versioning, block public access | #8 | 2 hours |
| Deploy CloudWatch agent for centralized logging | #7 | 2 days |
| Implement basic alerting (failed logins, error spikes) | #7 | 2 days |

**Phase 3: Hardening (Weeks 5-8)**

| Action | Issue | Effort |
|---|---|---|
| Set up CI/CD pipeline (GitHub Actions) replacing SSH deploy | #9 | 1 week |
| Separate application into private subnet with ALB in public subnet | #4 | 1 week |
| Implement WAF on ALB | #12 | 2 days |
| Add input validation middleware (joi/zod) | #12 | 1 week |
| Implement database encryption at rest | #1 | 1 day |
| Set up AWS GuardDuty and Security Hub | #7 | 2 days |

**Phase 4: Maturity (Weeks 9-12)**

| Action | Issue | Effort |
|---|---|---|
| Containerize application (ECS/Fargate) | #4, #9 | 2 weeks |
| Implement IaC (Terraform) for all infrastructure | All | 2 weeks |
| Conduct penetration test | All | 1 week |
| Establish vulnerability management program | Ongoing | 1 week |
| Implement SIEM for security event correlation | #7 | 1 week |

### Step 3: Architecture Target State

```
[Browser] --(HTTPS)--> [CloudFront + WAF]
                              |
                       [Application Load Balancer]
                              |
                    [ECS Fargate (Private Subnet)]
                         |          |
              [RDS PostgreSQL]    [Secrets Manager]
              (Private Subnet)         |
                    |              [Plaid API]
              [S3 Encrypted Backups]
                    |
           [CloudWatch Logs --> SIEM]
```

Key architectural improvements:
- Database in private subnet with no public access
- Application in private subnet, only accessible via ALB
- WAF protecting against common web attacks
- All secrets in Secrets Manager with automatic rotation
- Centralized, immutable logging
- Infrastructure as Code for reproducibility and auditability
- CI/CD pipeline eliminating direct production access

### Step 4: Regulatory Considerations

For a financial data platform:
- **SOC 2 Type II** will likely be required by enterprise customers. The remediation roadmap above addresses many SOC 2 controls.
- **PCI DSS** may apply if credit card data is processed (evaluate scope).
- **State privacy laws** (CCPA, etc.) require data handling controls.
- Plaid's security requirements for partners should be reviewed and addressed.

### Step 5: Quick Wins Summary

If the startup has extremely limited resources, the absolute minimum actions are:

1. Close MongoDB port (5 minutes, prevents imminent breach)
2. Enable MongoDB auth (1 hour)
3. Rotate and externalize JWT secret (2 hours)
4. Restrict CORS (30 minutes)
5. Restrict SSH access (30 minutes)

These five actions, achievable in half a day, eliminate the most critical risks while the team plans the longer-term remediation.
