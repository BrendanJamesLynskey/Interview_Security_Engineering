# Problem 03: Security Metrics Dashboard

## Problem Statement

The CISO has asked you to design a security metrics dashboard for the monthly executive report. The dashboard should provide a clear picture of the organization's security posture, highlight areas of concern, and track improvement over time. Design the dashboard with specific metrics, data sources, and visualization recommendations.

---

## Worked Solution

### Step 1: Dashboard Structure

The dashboard is organized into four sections: Risk Overview, Operational Metrics, Compliance Status, and Program Maturity.

### Step 2: Risk Overview Section

**Overall Risk Score:** A composite score (1-100) based on weighted risk factors.

| Risk Factor | Weight | Current Score | Trend |
|---|---|---|---|
| Vulnerability exposure | 25% | 72/100 | Improving |
| Incident frequency | 20% | 85/100 | Stable |
| Compliance gaps | 20% | 68/100 | Improving |
| Third-party risk | 15% | 60/100 | Declining |
| Security coverage | 20% | 78/100 | Improving |
| **Weighted Total** | | **73/100** | **Improving** |

**Top 5 Risks:** Narrative descriptions of the organization's top risks, each with likelihood, impact, and current mitigation status.

### Step 3: Operational Metrics Section

**Vulnerability Management:**
- Open critical/high vulnerabilities: 23 (target: <10)
- Average age of critical vulnerabilities: 8 days (SLA: 2 days)
- SLA compliance: Critical 85%, High 78%, Medium 65%
- Trend chart: monthly open vulnerability count (12-month view)
- Data source: Vulnerability scanner, Jira

**Incident Response:**
- Incidents this month: 3 (SEV-2: 1, SEV-3: 2)
- Mean time to detect: 2.3 hours (target: <1 hour)
- Mean time to respond: 4.1 hours (target: <4 hours)
- Trend chart: monthly incident count by severity (12-month view)
- Data source: SIEM, incident management system

**Security Operations:**
- Alert volume: 12,400 alerts (3,200 after dedup/correlation)
- False positive rate: 34% (target: <25%)
- Alerts investigated within SLA: 89%
- Threat hunting campaigns completed: 2
- Data source: SIEM, SOAR

**Patching:**
- Systems patched within SLA: 92%
- Systems with critical patches pending: 8
- Average time to patch (critical): 3.2 days
- Data source: Patch management, vulnerability scanner

### Step 4: Compliance Status Section

| Framework | Status | Next Audit | Findings |
|---|---|---|---|
| SOC 2 Type II | Compliant | October 2026 | 2 observations (resolved) |
| ISO 27001 | Certified | March 2027 | 0 non-conformities |
| GDPR | Compliant | Ongoing | DPIA backlog: 3 |
| PCI DSS | SAQ-A Compliant | December 2026 | 0 findings |
| HIPAA | Compliant | Ongoing | Risk assessment due Q3 |

**Control effectiveness heatmap:** Visual grid showing each control domain (access management, encryption, logging, etc.) colored by effectiveness (green/yellow/red).

### Step 5: Program Maturity Section

Security program maturity scores by domain (scale 1-5):

| Domain | Current | Target (12 months) |
|---|---|---|
| Identity and Access Management | 3.5 | 4.0 |
| Vulnerability Management | 3.0 | 3.5 |
| Incident Response | 3.0 | 4.0 |
| Data Protection | 2.5 | 3.5 |
| Cloud Security | 3.5 | 4.0 |
| Application Security | 2.5 | 3.0 |
| Security Awareness | 3.0 | 3.5 |
| Third-Party Risk | 2.0 | 3.0 |

### Step 6: Executive Summary

The dashboard opens with a one-paragraph executive summary:

"This month's security posture score is 73/100, an improvement from 68 last month. Key achievements include closing 45 critical vulnerabilities (53% reduction) and completing our ISO 27001 surveillance audit with zero non-conformities. Areas requiring attention: third-party risk management maturity is below target due to delayed vendor assessments, and our MTTD of 2.3 hours exceeds our 1-hour target. Recommended investments: SOAR platform ($50K) to automate alert triage and reduce MTTD, and additional headcount for vendor risk management."

### Step 7: Data Sources and Automation

| Metric | Data Source | Collection Method |
|---|---|---|
| Vulnerabilities | Tenable, Snyk | API pull, daily |
| Incidents | Jira, PagerDuty | API pull, real-time |
| Alerts | Elastic SIEM | API pull, daily |
| Patching | AWS SSM, SCCM | API pull, weekly |
| Compliance | Drata | API pull, continuous |
| Training | KnowBe4 | API pull, monthly |

Automate dashboard generation using a BI tool (Grafana, Tableau, or Google Data Studio) that pulls from these sources via API. Manual data entry should be minimized to reduce effort and ensure accuracy.
