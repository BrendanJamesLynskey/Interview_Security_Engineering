# Problem 01: Incident Response Plan

## Problem Statement

You are the security lead at a 500-person SaaS company. The CEO has asked you to develop an incident response plan after a competitor suffered a publicized data breach. The company handles customer PII and payment data, operates entirely on AWS, and has no formal IR process. Create a comprehensive incident response plan.

---

## Worked Solution

### Step 1: Establish the IR Team

| Role | Primary | Backup | Responsibility |
|---|---|---|---|
| Incident Commander | VP Engineering | Security Lead | Overall coordination, decision authority |
| Security Lead | Security Engineer | Sr. DevOps Engineer | Technical investigation, forensics |
| Communications Lead | VP Marketing | PR Manager | External communications, media |
| Legal Counsel | General Counsel | External law firm | Legal obligations, regulatory notification |
| Executive Sponsor | CTO | CEO | Business decisions, resource allocation |
| Scribe | Operations Manager | Any available team member | Documentation, timeline |

### Step 2: Severity Classification

| Severity | Definition | Response | Notification |
|---|---|---|---|
| SEV-1 | Confirmed data breach, active intrusion, ransomware | Immediate, all-hands | CEO, Board, Legal, all IR team |
| SEV-2 | Compromised account with data access, targeted attack | 1 hour, core IR team | CTO, Security Lead, Legal |
| SEV-3 | Suspicious activity, potential compromise | 4 hours, security team | Security Lead, relevant system owner |
| SEV-4 | Minor policy violation, single phishing report | Next business day | Security team |

### Step 3: Detection and Triage Playbook

```
Alert Received (SIEM, GuardDuty, EDR, user report)
    |
    v
Triage (Security on-call, 15 min SLA)
    |-- Classify severity
    |-- Assign incident ID (IR-YYYY-NNN)
    |-- Create incident channel (#incident-IR-2026-001)
    |
    v
SEV-1 or SEV-2?
    |-- Yes --> Activate IR team, open war room
    |-- No  --> Handle per standard SOC procedures
```

### Step 4: Containment Procedures

**For compromised AWS credentials:**
1. Identify the compromised IAM user or role
2. Disable the access key or detach the compromised policy
3. Revoke all active sessions (inline deny policy)
4. Review CloudTrail for all actions taken by the compromised credential
5. Identify and remediate any changes made by the attacker

**For compromised application account:**
1. Disable the account
2. Revoke all active sessions and tokens
3. Review application audit logs for data accessed
4. Notify the affected user
5. Reset credentials for any connected integrations

**For malware/ransomware on EC2:**
1. Isolate the instance (modify security group to deny all traffic)
2. Create EBS snapshots for forensics
3. Do NOT terminate the instance (preserve evidence)
4. Block identified C2 IPs/domains at the network level
5. Scan other instances in the same security group for lateral movement

### Step 5: Communication Plan

**Internal communication:**
- SEV-1: Immediate Slack notification to #security-incidents, email to executive team
- SEV-2: Slack notification to #security-incidents within 1 hour
- Status updates every 2 hours during active incident

**External communication (data breach involving customer data):**
- Legal counsel determines notification obligations
- Draft customer notification within 24 hours of breach confirmation
- Notify affected customers within regulatory timelines (72 hours GDPR, state-specific deadlines)
- Prepare public statement if media attention is likely
- Engage external PR firm if breach affects >10,000 customers

**Regulatory notification:**
- GDPR: supervisory authority within 72 hours
- State breach notification laws: per state-specific timelines
- PCI DSS: payment card brands and acquiring bank immediately

### Step 6: Evidence Preservation

- CloudTrail logs: ensure organization trail is enabled, verify log integrity
- VPC Flow Logs: capture network metadata for affected VPCs
- Application logs: export from CloudWatch to S3 with versioning
- EBS snapshots: create forensic copies of affected instances
- Memory acquisition: if possible, capture memory dump before instance termination
- Document chain of custody for all collected evidence

### Step 7: Post-Incident Process

Within 5 business days of incident closure:
1. Conduct blameless post-incident review with all participants
2. Document complete timeline with evidence references
3. Identify root cause and contributing factors
4. Define remediation action items with owners and deadlines
5. Update detection rules, playbooks, and IR plan based on lessons learned
6. Share sanitized findings with engineering teams for awareness

### Step 8: Testing and Maintenance

- Quarterly tabletop exercises (rotate scenarios: data breach, ransomware, insider threat, DDoS)
- Annual full-scale simulation with external red team
- IR plan review and update every 6 months
- On-call rotation review monthly
- Contact list verification quarterly
