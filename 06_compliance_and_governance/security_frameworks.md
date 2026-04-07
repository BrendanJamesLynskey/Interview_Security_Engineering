# Security Frameworks

Security frameworks provide structured approaches to implementing and managing security programs. Understanding frameworks demonstrates strategic thinking and is critical for security engineering interviews, especially at senior levels.

---

### Q1. What is NIST Cybersecurity Framework (CSF) and how is it structured?

**Answer:**

The NIST CSF is a voluntary framework that provides a structured approach to managing cybersecurity risk. Originally developed for critical infrastructure, it has become widely adopted across industries. NIST CSF 2.0 (2024) organizes cybersecurity activities into six core functions:

**Govern:** Establish and monitor the organization's cybersecurity risk management strategy, expectations, and policy. This function was added in CSF 2.0 to emphasize the importance of governance.

**Identify:** Develop organizational understanding of cybersecurity risk to systems, assets, data, and capabilities. Activities include asset management, risk assessment, and supply chain risk management.

**Protect:** Implement safeguards to ensure delivery of critical services. Activities include access control, security awareness training, data security, and protective technology.

**Detect:** Develop and implement activities to identify cybersecurity events. Activities include continuous monitoring, detection processes, and anomaly detection.

**Respond:** Develop and implement activities to take action regarding a detected cybersecurity incident. Activities include response planning, communications, analysis, mitigation, and improvements.

**Recover:** Develop and implement activities to maintain resilience and restore services after a cybersecurity incident. Activities include recovery planning, improvements, and communications.

Each function contains categories and subcategories that map to specific security outcomes. Organizations use implementation tiers (Partial, Risk Informed, Repeatable, Adaptive) to describe their current state and target state, then create profiles and action plans to close gaps.

---

### Q2. Compare SOC 2 Type I and Type II. Why do customers care?

**Answer:**

SOC 2 (System and Organization Controls 2) is an auditing standard developed by the AICPA that evaluates an organization's controls relevant to the Trust Services Criteria: Security, Availability, Processing Integrity, Confidentiality, and Privacy.

**SOC 2 Type I** evaluates the design of controls at a specific point in time. The auditor assesses whether the controls are suitably designed to meet the trust services criteria. It is a snapshot -- "do you have the right controls in place today?"

**SOC 2 Type II** evaluates the design AND operating effectiveness of controls over a period of time (typically 6-12 months). The auditor tests whether controls operated effectively throughout the audit period. It provides assurance that controls are not just designed but consistently applied.

| Aspect | Type I | Type II |
|---|---|---|
| Time frame | Point in time | Period of time (6-12 months) |
| Evaluates | Control design | Control design + operating effectiveness |
| Evidence | Policy documentation, configuration screenshots | Logs, audit trails, sample testing over the period |
| Duration to obtain | 2-3 months | 6-12 months (after Type I) |
| Customer confidence | Moderate | High |

Customers care about SOC 2 because it provides independent assurance that a vendor protects their data. Enterprise customers increasingly require SOC 2 Type II as a condition of vendor contracts. The report provides specific details about the controls in place, any exceptions or failures, and the auditor's opinion.

---

### Q3. What is ISO 27001 and how does it differ from SOC 2?

**Answer:**

ISO 27001 is an international standard for information security management systems (ISMS). It specifies requirements for establishing, implementing, maintaining, and continually improving an ISMS within the context of the organization's overall business risks.

ISO 27001 is a certification -- an accredited auditor certifies that the organization's ISMS meets the standard. The certification is valid for three years with annual surveillance audits. ISO 27001 includes Annex A, which lists 93 security controls across four domains: organizational, people, physical, and technological controls.

Key differences from SOC 2:

| Aspect | ISO 27001 | SOC 2 |
|---|---|---|
| Origin | International (ISO) | US (AICPA) |
| Type | Certification | Attestation report |
| Scope | Entire ISMS | Specific system/service |
| Standard | Prescriptive controls (Annex A) | Flexible criteria-based |
| Validity | 3 years (annual surveillance) | Annual report |
| Global recognition | Strong (especially EU, Asia) | Strong (especially US) |
| Focus | Management system and governance | Control effectiveness |

Many organizations pursue both. ISO 27001 demonstrates a mature security management system, while SOC 2 provides detailed assurance about specific service controls. In practice, there is significant overlap -- approximately 80% of the work for one standard supports the other.

---

### Q4. Explain PCI DSS and its key requirements.

**Answer:**

The Payment Card Industry Data Security Standard (PCI DSS) is a set of security standards designed to ensure that all companies that accept, process, store, or transmit credit card information maintain a secure environment. PCI DSS v4.0 defines 12 principal requirements organized into 6 goals:

**Build and Maintain a Secure Network and Systems:**
1. Install and maintain network security controls (firewalls, segmentation)
2. Apply secure configurations to all system components

**Protect Account Data:**
3. Protect stored account data (encryption, masking, hashing)
4. Protect cardholder data with strong cryptography during transmission

**Maintain a Vulnerability Management Program:**
5. Protect all systems and networks from malicious software
6. Develop and maintain secure systems and software

**Implement Strong Access Control Measures:**
7. Restrict access to system components by business need to know
8. Identify users and authenticate access to system components
9. Restrict physical access to cardholder data

**Regularly Monitor and Test Networks:**
10. Log and monitor all access to system components and cardholder data
11. Test security of systems and networks regularly

**Maintain an Information Security Policy:**
12. Support information security with organizational policies and programs

PCI DSS compliance is validated through self-assessment questionnaires (SAQs) for smaller merchants or external audits (Report on Compliance -- ROC) by a Qualified Security Assessor (QSA) for larger organizations.

The key security engineering consideration is scoping: minimizing the number of systems that handle cardholder data reduces the PCI DSS scope. Tokenization (replacing card numbers with non-sensitive tokens) and using third-party payment processors (Stripe, Braintree) can dramatically reduce scope.

---

### Q5. What is GDPR and how does it impact security engineering?

**Answer:**

The General Data Protection Regulation (GDPR) is a comprehensive data protection law governing the processing of personal data of EU/EEA residents. It impacts security engineering through specific technical and organizational requirements.

Key GDPR requirements affecting security engineers:

**Data protection by design and by default (Article 25):** Security must be built into systems from the design phase. Default settings must be the most privacy-protective. This means encryption by default, data minimization in application design, and privacy impact assessments for new systems.

**Security of processing (Article 32):** Implement appropriate technical and organizational measures including pseudonymization and encryption, the ability to ensure ongoing confidentiality, integrity, availability, and resilience, the ability to restore data availability after an incident, and regular testing and evaluation of security measures.

**Breach notification (Articles 33-34):** Notify the supervisory authority within 72 hours of becoming aware of a breach involving personal data. Notify affected individuals without undue delay if the breach poses high risk to their rights and freedoms.

**Data subject rights:** Implement technical capabilities to support the right to access (data export), right to erasure (data deletion), right to portability (data in machine-readable format), and right to rectification (data correction).

**Data Protection Impact Assessment (DPIA):** Required for processing that is likely to result in high risk to individuals. Security engineers contribute technical risk assessments to DPIAs.

**Records of processing activities:** Maintain an inventory of all data processing activities, including the categories of data, purposes, retention periods, and security measures. This requires collaboration between security, engineering, and privacy teams.

---

### Q6. What is HIPAA and what are its security requirements?

**Answer:**

The Health Insurance Portability and Accountability Act (HIPAA) establishes standards for protecting sensitive patient health information (PHI) in the US. The HIPAA Security Rule specifically addresses electronic PHI (ePHI) protection.

The Security Rule requires three types of safeguards:

**Administrative Safeguards:** Security management processes, assigned security responsibility, workforce security, information access management, security awareness training, security incident procedures, contingency planning, and evaluation.

**Physical Safeguards:** Facility access controls, workstation use and security policies, and device and media controls.

**Technical Safeguards:** Access controls (unique user identification, emergency access, automatic logoff, encryption), audit controls (hardware and software mechanisms to record and examine access), integrity controls (mechanisms to authenticate ePHI), person or entity authentication, and transmission security (encryption of ePHI in transit).

Key security engineering considerations:

- All access to ePHI must be logged and auditable (who accessed what, when, from where)
- Break-the-glass procedures must exist for emergency access to patient records
- Business Associate Agreements (BAAs) are required with any third party that handles ePHI
- Encryption of ePHI at rest and in transit (while not strictly required, encryption provides a safe harbor for breach notification)
- Minimum necessary standard: access to ePHI should be limited to the minimum necessary for the user's job function
- Risk analysis and risk management are required on an ongoing basis

---

### Q7. How do you implement a security compliance program?

**Answer:**

A security compliance program translates regulatory requirements and framework controls into operational practices that are consistently applied and auditable.

**Step 1: Scope and gap assessment.** Identify applicable regulations and frameworks based on industry, geography, and data types. Map current controls to framework requirements. Identify gaps between current state and requirements.

**Step 2: Control implementation.** Prioritize gap remediation based on risk and audit timeline. Implement controls as code where possible (IaC, policy-as-code) for consistency and auditability. Use a control mapping matrix to track which controls satisfy which framework requirements -- many controls satisfy multiple frameworks.

**Step 3: Evidence collection and documentation.** Establish automated evidence collection for common control types: configuration screenshots from IaC, access review exports from IdP, vulnerability scan reports from scanners, training completion records from LMS. Store evidence in a GRC (Governance, Risk, Compliance) platform or structured repository.

**Step 4: Continuous monitoring.** Implement automated compliance monitoring using tools like AWS Config, Azure Policy, or custom checks. Alert on compliance drift (a control that was compliant and has become non-compliant). Track compliance posture dashboards for each framework.

**Step 5: Audit preparation.** Maintain audit-ready documentation throughout the year rather than scrambling before an audit. Conduct internal audits quarterly to identify and remediate issues before external auditors arrive. Prepare a request list template with pre-gathered evidence.

---

### Q8. What is the NIST Risk Management Framework (RMF)?

**Answer:**

The NIST Risk Management Framework (SP 800-37) provides a structured process for integrating security and risk management activities into the system development lifecycle. It is mandatory for US federal systems and widely adopted in the private sector.

The RMF consists of seven steps:

1. **Prepare:** Establish organizational context, determine risk tolerance, identify key stakeholders, and establish a risk management strategy.

2. **Categorize:** Determine the security categories of the information system and the information it processes based on potential impact (low, moderate, high) using FIPS 199 criteria.

3. **Select:** Choose appropriate security controls from NIST SP 800-53 based on the system's security categorization. Tailor controls to the specific system context.

4. **Implement:** Apply the selected controls to the system and document the implementation details.

5. **Assess:** Evaluate the controls to determine if they are correctly implemented, operating as intended, and producing the desired outcome.

6. **Authorize:** A senior official (Authorizing Official) reviews the risk assessment and makes a risk-based decision to authorize the system to operate.

7. **Monitor:** Continuously monitor control effectiveness, system changes, and the threat environment. Report security posture to stakeholders.

---

### Q9. How do you handle compliance across multiple frameworks efficiently?

**Answer:**

Most organizations face multiple compliance requirements simultaneously (SOC 2, ISO 27001, GDPR, HIPAA, PCI DSS, etc.). Implementing each in isolation creates massive duplication of effort. The solution is a unified compliance program with control mapping.

**Control mapping:** Create a matrix that maps each internal control to the requirements it satisfies across all applicable frameworks. For example, "encryption at rest for databases" satisfies SOC 2 CC6.1, ISO 27001 A.8.24, GDPR Article 32, HIPAA 164.312(a)(2)(iv), and PCI DSS Requirement 3.5.

**Common control baseline:** Define a single set of organizational controls that satisfies the union of all framework requirements. When implementing a control, implement it to the strictest standard among all applicable frameworks.

**GRC platform:** Use a governance, risk, and compliance tool (Drata, Vanta, Anecdotes, OneTrust) that supports multi-framework mapping and automated evidence collection.

**Audit coordination:** Schedule audits strategically so that evidence collected for one audit is reusable for others. A SOC 2 audit and ISO 27001 surveillance audit in the same quarter can share much of the same evidence.

---

### Q10. What is security program maturity and how do you assess it?

**Answer:**

Security program maturity describes how well-established, consistent, and effective an organization's security practices are. Maturity models provide a framework for assessing current state and planning improvements.

Common maturity levels (based on CMMI):

| Level | Description | Characteristics |
|---|---|---|
| 1 - Initial | Ad hoc, reactive | No formal processes, hero-dependent |
| 2 - Managed | Basic processes defined | Documented policies, some tools deployed |
| 3 - Defined | Standardized processes | Consistent practices, metrics tracked |
| 4 - Quantitatively Managed | Measured and controlled | Data-driven decisions, predictable outcomes |
| 5 - Optimizing | Continuous improvement | Proactive, automated, industry-leading |

Assessment approach: evaluate each security domain (access management, vulnerability management, incident response, etc.) against maturity criteria. Use a combination of documentation review, interviews, and technical testing.

In interviews, demonstrate that you understand maturity is a journey. A startup at Level 1 should not attempt to jump to Level 5. The priority is to establish Level 2-3 practices in the highest-risk domains first, then progressively mature across all domains.

See also: [Data Privacy and Regulations](data_privacy_and_regulations.md) for regulatory compliance details.
