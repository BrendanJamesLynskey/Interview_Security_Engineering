# Problem 01: Network Segmentation Design

## Problem Statement

A mid-size financial services company is migrating from a flat on-premises network to AWS. The environment includes a customer-facing web application, internal APIs, a data analytics platform, corporate IT systems, and a PCI DSS-scoped payment processing system. Design the network segmentation strategy for the AWS environment.

---

## Worked Solution

### Step 1: Identify Security Zones and Data Classification

| Zone | Systems | Data Classification | Compliance Scope |
|---|---|---|---|
| Public | Load balancers, CDN, WAF | None (static assets) | N/A |
| Web tier | Web application servers | Session data | SOC 2 |
| Application tier | API servers, business logic | Customer PII, financial data | SOC 2, GDPR |
| Payment zone | Payment processing services | Cardholder data | PCI DSS |
| Data tier | Databases, caches | All classifications | SOC 2, PCI DSS, GDPR |
| Analytics | Data warehouse, ETL jobs | Anonymized/aggregated | SOC 2 |
| Management | Bastion hosts, monitoring, CI/CD | Infrastructure credentials | SOC 2 |
| Corporate | VPN access, internal tools | Employee data | Internal |

### Step 2: AWS VPC Architecture

```
AWS Organization
├── Production Account
│   └── VPC: 10.1.0.0/16
│       ├── Public Subnets (10.1.0.0/22) - AZ a,b,c
│       │   └── ALB, NAT Gateways
│       ├── Web Subnets (10.1.4.0/22) - AZ a,b,c
│       │   └── Web application ECS tasks
│       ├── App Subnets (10.1.8.0/22) - AZ a,b,c
│       │   └── API ECS tasks
│       ├── Data Subnets (10.1.12.0/22) - AZ a,b,c
│       │   └── RDS, ElastiCache
│       └── Payment Subnets (10.1.16.0/22) - AZ a,b,c
│           └── Payment processing (isolated)
├── Analytics Account
│   └── VPC: 10.2.0.0/16
├── Management Account
│   └── VPC: 10.3.0.0/16
└── Corporate Account
    └── VPC: 10.4.0.0/16
```

### Step 3: Security Group Rules

```yaml
# ALB Security Group
alb_sg:
  inbound:
    - tcp/443 from 0.0.0.0/0  # HTTPS from internet
  outbound:
    - tcp/8080 to web_sg       # To web servers only

# Web Tier Security Group
web_sg:
  inbound:
    - tcp/8080 from alb_sg     # From ALB only
  outbound:
    - tcp/8081 to app_sg       # To app servers
    - tcp/443 to 0.0.0.0/0    # External API calls via NAT

# Application Tier Security Group
app_sg:
  inbound:
    - tcp/8081 from web_sg     # From web tier only
  outbound:
    - tcp/5432 to data_sg      # To database
    - tcp/6379 to cache_sg     # To cache
    - tcp/8443 to payment_sg   # To payment service

# Payment Zone Security Group (PCI DSS scope)
payment_sg:
  inbound:
    - tcp/8443 from app_sg     # From app tier only
  outbound:
    - tcp/443 to stripe_endpoint  # To Stripe via VPC endpoint
    - tcp/5432 to payment_db_sg   # To payment database

# Database Security Group
data_sg:
  inbound:
    - tcp/5432 from app_sg     # From app tier only
  outbound: []                 # No outbound
```

### Step 4: Cross-Account Connectivity

Use AWS Transit Gateway for controlled cross-account communication:

- Analytics account can READ from production databases via VPC peering with specific CIDR restrictions
- Management account connects to all VPCs for monitoring and administration
- Corporate account connects via VPN to management account only
- No direct connectivity between corporate and production

### Step 5: PCI DSS Segmentation

The payment zone requires additional isolation per PCI DSS:

1. Payment subnets are in a dedicated set of subnets with their own route tables
2. Network ACLs provide an additional stateless firewall layer
3. VPC Flow Logs are enabled and shipped to the security account
4. AWS Network Firewall inspects traffic entering and leaving the payment zone
5. Payment services use dedicated ECS clusters with restricted IAM roles
6. Payment database is a separate RDS instance with its own encryption key

### Step 6: Monitoring and Validation

- VPC Flow Logs enabled in all VPCs, shipped to centralized SIEM
- AWS Config rules verify security group configurations
- Quarterly network penetration testing validates segmentation effectiveness
- Automated alerts for any security group changes in PCI-scoped subnets
- Regular access reviews of cross-account connectivity

### Step 7: Network Diagram Summary

```
[Internet]
    |
[CloudFront + WAF]
    |
[ALB (Public Subnet)]
    |
[Web Tier (Private)] --> [App Tier (Private)] --> [Data Tier (Private)]
                              |
                         [Payment Zone (Isolated)] --> [Stripe via VPC Endpoint]
                              |
                         [Payment DB (Isolated)]

Cross-account via Transit Gateway:
[Management] --> [All VPCs (restricted)]
[Analytics] --> [Production Data (read-only)]
[Corporate] --> [Management only (VPN)]
```

This design achieves defense in depth through multiple isolation boundaries: AWS accounts, VPCs, subnets, security groups, NACLs, and application-level access controls.
