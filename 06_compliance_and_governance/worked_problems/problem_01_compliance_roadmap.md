# Problem 01: Compliance Roadmap

## Problem Statement

A B2B SaaS startup has been asked by three enterprise prospects to provide SOC 2 Type II certification before signing contracts worth $2M ARR combined. The company has 50 employees, runs on AWS, and has no formal compliance program. Create a roadmap to achieve SOC 2 Type II certification.

---

## Worked Solution

### Step 1: Timeline Overview

| Phase | Duration | Milestone |
|---|---|---|
| Readiness Assessment | Weeks 1-3 | Gap analysis complete |
| Control Implementation | Weeks 4-12 | Controls operational |
| Type I Audit | Week 13-14 | Type I report issued |
| Observation Period | Weeks 15-38 | Controls operating for 6 months |
| Type II Audit | Weeks 39-42 | Type II report issued |

Total: approximately 10-11 months from start to Type II report.

### Step 2: Scope Definition

Trust Services Criteria to include: Security (required), Availability (customer expectation for SaaS). Exclude Processing Integrity, Confidentiality, and Privacy unless customer contracts specifically require them.

System boundaries: the SaaS application, supporting AWS infrastructure, CI/CD pipeline, corporate IT environment, and relevant third-party services (IdP, monitoring, payment processing).

### Step 3: Gap Assessment Results (Typical Startup Gaps)

| Control Area | Current State | Gap | Priority |
|---|---|---|---|
| Access Management | No SSO, no MFA | Deploy SSO + MFA | Critical |
| Change Management | No formal process | Implement PR reviews, approval workflow | High |
| Vulnerability Management | No scanning | Deploy scanner, define SLAs | High |
| Incident Response | No plan | Create IR plan, assign roles | High |
| Logging and Monitoring | Basic CloudWatch | Deploy SIEM, define alerts | High |
| Encryption | Partial (some services) | Enable encryption on all data stores | Medium |
| Vendor Management | No process | Create vendor assessment program | Medium |
| Risk Assessment | Never performed | Conduct initial risk assessment | High |
| HR Security | No background checks | Implement for new hires | Medium |
| Security Policies | None documented | Write core policies | High |

### Step 4: Implementation Plan

**Weeks 4-6: Quick Wins**
- Deploy SSO (Okta/Google Workspace) with MFA for all employees
- Enable encryption at rest on all AWS services
- Enable CloudTrail, GuardDuty, and AWS Config
- Write and publish core security policies
- Implement branch protection and PR review requirements

**Weeks 7-9: Core Controls**
- Deploy vulnerability scanner, configure weekly scans
- Set up centralized logging (CloudWatch to SIEM)
- Create incident response plan and on-call rotation
- Implement quarterly access reviews
- Conduct initial risk assessment
- Deploy endpoint protection (EDR)

**Weeks 10-12: Maturity**
- Implement vendor security assessment process
- Deploy security awareness training platform
- Implement change management process
- Configure security monitoring alerts
- Document all procedures and evidence

### Step 5: Audit Preparation

- Select a SOC 2 auditor (CPA firm with SaaS audit experience)
- Deploy a compliance automation platform (Drata, Vanta, or Secureframe) to automate evidence collection
- Conduct an internal readiness assessment against SOC 2 criteria
- Prepare a system description document
- Gather evidence for all control activities over the observation period

### Step 6: Cost Estimate

| Item | Estimated Cost |
|---|---|
| Compliance automation platform | $15,000-25,000/year |
| SOC 2 Type I audit | $20,000-40,000 |
| SOC 2 Type II audit | $30,000-60,000 |
| SSO/IdP | $5,000-15,000/year |
| SIEM | $10,000-30,000/year |
| Vulnerability scanner | $5,000-15,000/year |
| Security awareness training | $3,000-8,000/year |
| Total first year | $88,000-193,000 |

This investment is justified by the $2M ARR in contracts requiring SOC 2 compliance.
