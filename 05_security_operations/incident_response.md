# Incident Response

Incident response is the organized approach to addressing and managing security incidents. Security engineers must understand IR frameworks, processes, and practical response procedures to demonstrate operational readiness in interviews.

---

### Q1. What are the phases of incident response according to NIST SP 800-61?

**Answer:**

NIST SP 800-61 defines four phases of incident response:

**1. Preparation:** Establishing the incident response capability before incidents occur. This includes forming an incident response team, developing IR plans and playbooks, deploying detection tools (SIEM, EDR, IDS), conducting training and tabletop exercises, establishing communication channels, and defining escalation procedures. Preparation is the most important phase because it determines the effectiveness of all subsequent phases.

**2. Detection and Analysis:** Identifying that a security incident has occurred and understanding its scope, impact, and nature. Detection sources include SIEM alerts, IDS/IPS alerts, user reports, threat intelligence feeds, and automated anomaly detection. Analysis involves triaging alerts, correlating events across data sources, determining the attack vector, identifying affected systems, and classifying the incident severity. This phase is often the most challenging because distinguishing true incidents from false positives requires skilled analysts and good tooling.

**3. Containment, Eradication, and Recovery:** Containing the incident to prevent further damage, removing the attacker's access and artifacts, and restoring systems to normal operation. Containment has two sub-phases: short-term containment (immediate actions like isolating affected systems) and long-term containment (implementing temporary fixes while preparing for eradication). Eradication removes the root cause (patching vulnerabilities, removing malware, resetting compromised credentials). Recovery restores systems from clean backups, validates system integrity, and monitors for recurrence.

**4. Post-Incident Activity:** Conducting a lessons-learned review, documenting the incident timeline and response actions, identifying improvements to detection and response capabilities, updating playbooks based on findings, and sharing threat intelligence with relevant parties. This phase is critical for continuous improvement but is frequently skipped under operational pressure.

---

### Q2. How do you classify incident severity and why does it matter?

**Answer:**

Incident severity classification determines the urgency and scope of the response, the resources allocated, the communication channels activated, and the escalation path followed.

A typical severity classification:

| Severity | Description | Response Time | Examples |
|---|---|---|---|
| SEV-1 (Critical) | Active breach, data exfiltration, widespread service outage | Immediate (15 min) | Ransomware, active attacker in production, large-scale data breach |
| SEV-2 (High) | Significant security risk, limited breach, targeted attack | 1 hour | Compromised admin account, malware on critical server, targeted phishing success |
| SEV-3 (Medium) | Moderate risk, no active exploitation confirmed | 4 hours | Vulnerability in production, suspicious but unconfirmed activity |
| SEV-4 (Low) | Minor risk, informational | 24 hours | Failed brute force attempt, policy violation, phishing email reported |

Classification criteria:
- **Data impact:** Was sensitive data accessed, modified, or exfiltrated? How many records?
- **System impact:** Which systems are affected? Are they customer-facing or internal?
- **Business impact:** Is revenue, reputation, or regulatory compliance affected?
- **Threat actor capability:** Is this opportunistic or targeted?
- **Containment status:** Is the incident ongoing or contained?

Severity classification matters because it drives the response tempo. A SEV-1 incident activates the full incident response team, initiates a war room, triggers executive notification, and may require external communication (customers, regulators, law enforcement). A SEV-4 incident is handled during normal business hours by the security operations team.

---

### Q3. What is an incident response playbook and what should it contain?

**Answer:**

An incident response playbook is a documented, step-by-step procedure for responding to a specific type of security incident. Playbooks reduce response time by eliminating decision-making during high-stress situations and ensuring consistent, thorough responses regardless of which analyst handles the incident.

A playbook should contain:

**Trigger criteria:** What conditions activate this playbook? Specific alert types, SIEM correlation rules, or reported symptoms.

**Initial assessment:** Steps to confirm the incident, determine scope, and classify severity. What questions to ask, what data to gather, and what tools to use.

**Containment actions:** Immediate steps to limit damage. For a compromised account: disable the account, revoke active sessions, block the source IP. For malware: isolate the host, block C2 domains, quarantine the file.

**Evidence preservation:** What to collect and how. Memory dumps, disk images, log exports, network captures. Chain of custody procedures.

**Eradication steps:** How to remove the threat. Patch the vulnerability, remove malware, reset credentials, revoke certificates.

**Recovery steps:** How to restore normal operations. Restore from backups, validate system integrity, gradually re-enable access.

**Communication templates:** Pre-drafted notifications for stakeholders, customers, regulators, and law enforcement. Customized per incident type.

**Escalation criteria:** When to escalate to management, legal, PR, or external incident response firms.

Example playbooks that every organization should have:
- Compromised user account
- Ransomware
- Data breach / data exfiltration
- Phishing campaign
- DDoS attack
- Insider threat
- Compromised cloud credentials
- Supply chain compromise

---

### Q4. How do you handle evidence preservation during an incident?

**Answer:**

Evidence preservation ensures that forensic artifacts are collected, stored, and documented in a manner that maintains their integrity and admissibility. Poor evidence handling can compromise legal proceedings and make root cause analysis impossible.

**Order of volatility:** Collect evidence in order of how quickly it will be lost:
1. CPU registers and cache
2. Memory (RAM) -- running processes, network connections, encryption keys
3. Network state -- active connections, ARP cache, routing tables
4. Disk -- file systems, logs, databases
5. Remote logging -- SIEM, centralized log storage
6. Physical evidence -- hardware, removable media

**Memory acquisition:** Capture a memory dump before shutting down or rebooting the system. Tools: LiME (Linux), WinPmem (Windows), or cloud-native memory acquisition (AWS EC2: create an EBS snapshot of the root volume).

**Disk imaging:** Create a bit-for-bit image of affected disks before any analysis. Use write-blockers or read-only mounts. In cloud environments, create EBS snapshots or disk snapshots.

**Log preservation:** Export relevant logs from SIEM, CloudTrail, application logs, and system logs. Ensure timestamps are preserved and in a consistent timezone (UTC).

**Chain of custody:** Document who collected each piece of evidence, when, how, and where it is stored. Every transfer of evidence must be logged. Use cryptographic hashes (SHA-256) to verify evidence integrity.

```bash
# Create forensic disk image with hash verification
sudo dd if=/dev/sda of=/evidence/disk_image.dd bs=4M status=progress
sha256sum /evidence/disk_image.dd > /evidence/disk_image.dd.sha256
```

**Cloud-specific considerations:**
- EBS snapshots capture disk state but not memory
- CloudTrail logs may have a delivery delay (typically 5-15 minutes)
- VPC Flow Logs capture network metadata, not packet contents
- Serverless (Lambda) has limited forensic artifacts -- logs are the primary evidence source

---

### Q5. What is the role of threat intelligence in incident response?

**Answer:**

Threat intelligence provides context that helps incident responders understand who is attacking, why, how, and what to look for. It transforms raw indicators into actionable information that accelerates detection, investigation, and response.

Threat intelligence types:

**Strategic:** High-level information about threat actor motivations, capabilities, and targets. Informs security program priorities. Example: "Nation-state actors are targeting healthcare organizations for intellectual property theft."

**Tactical:** Information about adversary tactics, techniques, and procedures (TTPs) mapped to frameworks like MITRE ATT&CK. Informs detection engineering. Example: "APT group X uses spear-phishing with macro-enabled Office documents for initial access, followed by PowerShell-based lateral movement."

**Operational:** Information about specific campaigns or attacks. Informs incident response. Example: "A new ransomware variant is actively targeting organizations using vulnerable VPN appliances."

**Technical (Indicators of Compromise -- IOCs):** Specific artifacts -- IP addresses, domain names, file hashes, URLs, email addresses. Used for detection and blocking. Example: "C2 server at 203.0.113.42, malware hash SHA256:abc123..."

During incident response, threat intelligence is used to:
- Identify the threat actor and predict their next moves
- Search for additional IOCs across the environment
- Understand the full attack chain to ensure complete eradication
- Determine if the incident is part of a broader campaign
- Share intelligence with industry peers and ISACs (Information Sharing and Analysis Centers)

---

### Q6. How do you conduct a post-incident review (lessons learned)?

**Answer:**

A post-incident review (also called a retrospective or after-action review) is conducted after every significant incident to identify what went well, what went poorly, and what improvements should be made. It is a blameless process focused on systemic improvements rather than individual accountability.

**Timing:** Conduct the review within 1-2 weeks of incident closure, while details are fresh.

**Participants:** All team members involved in the response, plus stakeholders who can implement recommended improvements (engineering leadership, product management).

**Agenda:**

1. **Timeline reconstruction:** Build a detailed timeline of the incident from detection through resolution. Include both attacker actions and defender actions.

2. **What went well:** Identify effective detection, response, and communication practices. Reinforce and document these.

3. **What could be improved:** Identify gaps in detection (why was the alert delayed?), response (what manual steps should be automated?), and communication (were the right people notified at the right time?).

4. **Root cause analysis:** Determine the underlying cause of the incident, not just the proximate cause. Use techniques like "5 Whys" to trace the root cause. If the root cause is a missing patch, ask why the patch was missing (no patch management program? insufficient testing capacity? untracked asset?).

5. **Action items:** Define specific, assignable, time-bound improvements. Examples: update detection rule to catch the initial indicator, automate the containment step that took 2 hours manually, add the attack vector to tabletop exercise scenarios.

**Documentation:** Publish the incident report to a repository accessible by the security and engineering teams. Include: executive summary, timeline, impact assessment, root cause, response evaluation, and action items with owners and due dates.

---

### Q7. What are the legal and regulatory considerations during incident response?

**Answer:**

Incident response operates within a legal and regulatory framework that varies by jurisdiction, industry, and data type. Failure to comply can result in fines, lawsuits, and reputational damage that exceeds the direct impact of the breach.

**Breach notification requirements:**
- **GDPR (EU):** Notify the supervisory authority within 72 hours of becoming aware of a breach involving personal data. Notify affected individuals without undue delay if the breach is likely to result in high risk.
- **HIPAA (US healthcare):** Notify HHS within 60 days for breaches affecting 500+ individuals. Notify affected individuals within 60 days. Notify media for breaches affecting 500+ individuals in a state.
- **PCI DSS:** Notify the payment card brands and acquiring bank immediately upon discovering a breach of cardholder data.
- **State laws (US):** Most US states have breach notification laws with varying timelines and definitions. California (CCPA/CPRA), New York (SHIELD Act), and others have specific requirements.

**Evidence preservation for legal proceedings:** If the incident may result in litigation or law enforcement involvement, preserve all evidence with chain of custody documentation. Engage legal counsel early to determine if legal hold is needed. Attorney-client privilege may apply to certain communications and forensic reports if directed by legal counsel.

**Law enforcement engagement:** Determine in advance when and how to engage law enforcement (FBI, Secret Service for US financial crimes, local law enforcement). Consider that law enforcement involvement may become public and may delay remediation while investigation is ongoing.

**Regulatory reporting:** Some industries require reporting to specific regulators (OCC for banking, SEC for publicly traded companies, state attorneys general). Know the reporting requirements before an incident occurs.

**Communication with legal counsel:** Involve legal counsel from the beginning of significant incidents. Legal can advise on notification obligations, evidence handling, liability concerns, and communications.

---

### Q8. How do you build and train an effective incident response team?

**Answer:**

An effective incident response team requires clear roles, regular training, and practical exercises that build muscle memory for high-stress situations.

**Core roles:**
- **Incident Commander (IC):** Leads the response, makes decisions, manages communication. Does not perform technical work.
- **Technical Lead:** Directs technical investigation and remediation. Coordinates analyst work.
- **Communications Lead:** Manages stakeholder notifications, customer communication, and media inquiries.
- **Scribe/Documenter:** Records the timeline, decisions, and actions during the incident.
- **Analysts/Responders:** Perform technical investigation, containment, and recovery actions.

**Training methods:**

**Tabletop exercises:** Scenario-based discussions where the team walks through an incident scenario without touching systems. Good for testing decision-making, communication, and playbook coverage. Conduct quarterly.

**Purple team exercises:** Red team simulates an attack; blue team detects and responds. Validates detection capabilities and response procedures against realistic attacks. Conduct semi-annually.

**Capture the Flag (CTF) and forensics challenges:** Develop technical skills in log analysis, malware analysis, and forensics. Good for individual skill development.

**Simulated incidents:** Inject realistic alerts into the production SIEM and evaluate the team's response without prior notice. Tests operational readiness. Conduct annually.

**Cross-training:** Ensure multiple team members can fill each role. Single points of failure in incident response are dangerous -- incidents do not wait for specific people to be available.

---

### Q9. What is the difference between an event, an alert, and an incident?

**Answer:**

These terms represent an escalation hierarchy in security operations:

An **event** is any observable occurrence in a system or network. Login attempts, file accesses, network connections, and configuration changes are all events. Most events are benign -- they represent normal system operation. Security teams may process millions of events per day.

An **alert** is an event or combination of events that matches a detection rule and warrants investigation. A SIEM correlation rule that fires when 10 failed login attempts occur within 5 minutes generates an alert. An IDS signature match generates an alert. Alerts require analyst review to determine if they represent genuine threats or false positives.

An **incident** is a confirmed or strongly suspected security event that violates security policy, threatens data confidentiality/integrity/availability, or indicates unauthorized access. An incident requires a formal response process -- activation of the incident response plan, assignment of an incident commander, and execution of containment and recovery procedures.

The flow: Events --> (detection rules) --> Alerts --> (analyst triage) --> Incidents

Key metrics related to this hierarchy:
- **Events per second (EPS):** Volume of raw data ingested by the SIEM
- **Alert volume:** Number of alerts generated per day. Too many alerts indicate noisy detection rules.
- **False positive rate:** Percentage of alerts that are not true incidents. A high FPR causes alert fatigue.
- **Mean time to detect (MTTD):** Time from event occurrence to alert generation
- **Mean time to respond (MTTR):** Time from alert to containment

---

### Q10. How do you handle a ransomware incident?

**Answer:**

Ransomware incidents require immediate, decisive action to contain the spread, preserve evidence, and restore operations.

**Immediate containment (first 30 minutes):**
1. Isolate affected systems from the network (disconnect network cables, disable Wi-Fi, modify security groups in cloud environments)
2. Do NOT power off systems -- memory may contain encryption keys or IOCs
3. Identify the ransomware variant (ransom note, file extensions, C2 communication)
4. Determine the scope: which systems are encrypted, which are still clean
5. Block known C2 domains/IPs at the firewall and DNS level

**Assessment (hours 1-4):**
1. Determine the initial access vector (phishing email, compromised RDP, vulnerable VPN)
2. Identify all compromised accounts and systems
3. Assess backup integrity -- are backups also encrypted or deleted?
4. Engage incident response retainer (if applicable) and legal counsel
5. Determine regulatory notification obligations

**Eradication and recovery:**
1. Rebuild affected systems from clean images (do not simply remove the ransomware)
2. Reset all credentials in the affected environment (assume all credentials are compromised)
3. Patch the vulnerability that allowed initial access
4. Restore data from validated, clean backups
5. Implement additional monitoring for the attacker's TTPs

**The ransom question:**
- Law enforcement generally advises against paying ransoms (funds criminal operations, no guarantee of decryption, may violate sanctions)
- Business reality sometimes requires payment consideration (no viable backups, critical operations)
- If payment is considered, engage a professional negotiator and verify the threat actor's decryption capability
- Check if a free decryption tool exists (No More Ransom project: nomoreransom.org)

**Post-incident hardening:**
- Implement offline/immutable backups (3-2-1 backup rule: 3 copies, 2 media types, 1 offsite)
- Deploy EDR with ransomware-specific detection
- Restrict lateral movement (network segmentation, least privilege, disable SMBv1)
- Implement email security controls (attachment sandboxing, link rewriting)

See also: [SIEM and Log Analysis](siem_and_log_analysis.md) for detection capabilities that enable early ransomware detection.
