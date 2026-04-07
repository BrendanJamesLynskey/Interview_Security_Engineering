# Problem 02: SIEM Rule Design

## Problem Statement

Your organization has deployed a SIEM (Elastic Security) and needs detection rules for the following scenarios: credential-based attacks, lateral movement, and data exfiltration. Design detection rules for each category with specific logic, tuning considerations, and response actions.

---

## Worked Solution

### Credential-Based Attack Detection

**Rule 1: Password Spraying Detection**

```yaml
name: Password Spraying Attack
description: Many accounts targeted with few password attempts each
data_source: authentication_logs
logic: |
  count(DISTINCT target_user) > 20
  WHERE event.action = "login_failed"
  AND source.ip = X
  WITHIN 30 minutes
  AND count(login_failed PER target_user) <= 3
severity: high
mitre: T1110.003
false_positive_sources:
  - Misconfigured service accounts
  - Automated testing tools
tuning:
  - Exclude known service account source IPs
  - Exclude internal vulnerability scanners
  - Adjust user threshold based on org size
response:
  - Block source IP at WAF/firewall
  - Check if any targeted accounts subsequently had successful logins
  - Reset passwords for any accounts with successful login from same source
```

**Rule 2: Credential Stuffing Detection**

```yaml
name: Credential Stuffing Attack
description: High volume of login failures with unique username-password pairs
logic: |
  count(login_failed) > 100
  WHERE source.ip = X
  AND count(DISTINCT target_user) > 50
  WITHIN 1 hour
  AND success_rate < 5%
severity: high
mitre: T1110.004
response:
  - Enable CAPTCHA on login endpoint
  - Block source IP range
  - Check compromised credential databases for affected accounts
```

### Lateral Movement Detection

**Rule 3: Unusual Internal Authentication Pattern**

```yaml
name: Lateral Movement via New Authentication
description: Account authenticates to systems never accessed before
logic: |
  authentication_success
  WHERE target_host NOT IN user_baseline_hosts(source_user, 90_days)
  AND count(new_host_auths PER source_user) >= 3
  WITHIN 1 hour
  AND source_user.role != "sysadmin"
severity: medium
mitre: T1021
tuning:
  - Build 90-day baseline of normal host access per user
  - Exclude IT support accounts during ticket-linked sessions
  - Adjust threshold for different user roles
response:
  - Enrich with user's recent activity (emails, VPN, endpoint alerts)
  - If user's endpoint has EDR alerts, escalate to high severity
  - Contact user to verify activity
```

**Rule 4: Pass-the-Hash / Pass-the-Ticket**

```yaml
name: Potential Pass-the-Hash Activity
description: NTLM authentication from unexpected source
logic: |
  authentication_success
  WHERE auth_protocol = "NTLM"
  AND source_host != user.registered_workstation
  AND target_host.role = "server"
severity: high
mitre: T1550.002
response:
  - Isolate source host
  - Reset user credentials
  - Check for mimikatz or similar tool artifacts on source host
```

### Data Exfiltration Detection

**Rule 5: Large Outbound Data Transfer**

```yaml
name: Anomalous Outbound Data Volume
description: Server sending unusual amount of data externally
logic: |
  sum(network.bytes_out) > 500MB
  WHERE source.ip IN asset_database(type="server")
  AND destination.ip NOT IN internal_ip_ranges
  AND destination.ip NOT IN approved_external_services
  WITHIN 1 hour
severity: high
mitre: T1041
tuning:
  - Build baseline of normal outbound volume per server
  - Whitelist known backup, CDN, and SaaS destinations
  - Alert at 3x baseline rather than fixed threshold
response:
  - Identify the process/service generating the traffic
  - Check destination IP reputation
  - If suspicious, block outbound traffic from the server
  - Preserve network capture for forensics
```

**Rule 6: DNS Tunneling Detection**

```yaml
name: Potential DNS Tunneling
description: Unusual DNS query patterns suggesting data exfiltration
logic: |
  dns_query
  WHERE length(query_name) > 50
  OR count(dns_queries PER source_host TO unique_subdomains) > 500
  WITHIN 1 hour
  OR query_type IN ("TXT", "NULL", "CNAME")
  AND entropy(query_name) > 3.5
severity: medium
mitre: T1071.004
tuning:
  - Exclude CDN domains with long query names
  - Baseline normal DNS volume per host
  - Focus on queries to newly registered domains
response:
  - Investigate the process making DNS queries
  - Check domain registration age and reputation
  - If confirmed, block the domain and isolate the host
```

### Rule Effectiveness Tracking

| Rule | Alerts/Week | True Positive Rate | MTTD | Status |
|---|---|---|---|---|
| Password Spraying | 5 | 60% | 5 min | Needs tuning (exclude test env) |
| Credential Stuffing | 2 | 90% | 2 min | Good |
| Lateral Movement | 15 | 30% | 15 min | Needs significant tuning |
| Pass-the-Hash | 1 | 80% | 10 min | Good |
| Large Outbound Transfer | 8 | 40% | 5 min | Add baseline comparison |
| DNS Tunneling | 3 | 70% | 10 min | Good |
