![Security Engineering](https://img.shields.io/badge/topic-security%20engineering-blue)

# Interview Preparation: Security Engineering

A comprehensive collection of questions, answers, worked problems, and quizzes for security engineering interview preparation. Covers foundational security principles, application security, network and cloud infrastructure, cryptography, security operations, and compliance.

---

## Table of Contents

### 01 - Foundations
Core security concepts that underpin all security engineering work.

- [Security Principles](01_foundations/security_principles.md) -- CIA triad, defense in depth, least privilege, zero trust, fail-safe defaults, attack surface
- [Threat Modeling](01_foundations/threat_modeling.md) -- STRIDE, DREAD, MITRE ATT&CK, attack trees, data flow diagrams
- [Authentication and Authorization](01_foundations/authentication_and_authorization.md) -- OAuth 2.0, OIDC, SAML, JWT, MFA, RBAC, ABAC, passwordless

**Worked Problems:**
- [Problem 01: Threat Model a Web Application](01_foundations/worked_problems/problem_01_threat_model_web_app.md)
- [Problem 02: Access Control Design](01_foundations/worked_problems/problem_02_access_control_design.md)
- [Problem 03: Security Architecture Review](01_foundations/worked_problems/problem_03_security_architecture_review.md)

### 02 - Application Security
Securing web applications, APIs, and code from common vulnerabilities.

- [OWASP Top Ten](02_application_security/owasp_top_ten.md) -- Broken access control, injection, XSS, CSRF, SSRF, security misconfiguration
- [Secure Coding Practices](02_application_security/secure_coding_practices.md) -- Input validation, output encoding, parameterized queries, CSP, session management
- [API Security](02_application_security/api_security.md) -- Rate limiting, authentication methods, GraphQL security, API gateways, OWASP API Top 10

**Worked Problems:**
- [Problem 01: Vulnerability Assessment](02_application_security/worked_problems/problem_01_vulnerability_assessment.md)
- [Problem 02: Secure API Design](02_application_security/worked_problems/problem_02_secure_api_design.md)
- [Problem 03: Code Review for Security](02_application_security/worked_problems/problem_03_code_review_for_security.md)

### 03 - Network and Infrastructure Security
Securing networks, cloud environments, and containerized workloads.

- [Network Security Fundamentals](03_network_and_infrastructure_security/network_security_fundamentals.md) -- Firewalls, IDS/IPS, VPN, DNS security, DDoS protection, 802.1X
- [Cloud Security](03_network_and_infrastructure_security/cloud_security.md) -- AWS IAM, S3 security, CloudTrail, GuardDuty, VPC design, KMS, serverless security
- [Container and Kubernetes Security](03_network_and_infrastructure_security/container_and_kubernetes_security.md) -- Image scanning, pod security, RBAC, network policies, service mesh, runtime security

**Worked Problems:**
- [Problem 01: Network Segmentation Design](03_network_and_infrastructure_security/worked_problems/problem_01_network_segmentation_design.md)
- [Problem 02: Cloud Security Architecture](03_network_and_infrastructure_security/worked_problems/problem_02_cloud_security_architecture.md)
- [Problem 03: Zero Trust Implementation](03_network_and_infrastructure_security/worked_problems/problem_03_zero_trust_implementation.md)

### 04 - Cryptography
Encryption, hashing, digital signatures, and PKI for security engineers.

- [Symmetric and Asymmetric Encryption](04_cryptography/symmetric_and_asymmetric_encryption.md) -- AES, RSA, ECC, Diffie-Hellman, envelope encryption, forward secrecy, post-quantum
- [Hashing and Digital Signatures](04_cryptography/hashing_and_digital_signatures.md) -- SHA-256, HMAC, bcrypt, Argon2, code signing, Merkle trees
- [TLS and PKI](04_cryptography/tls_and_pki.md) -- Certificate chains, OCSP, Let's Encrypt, mTLS, certificate pinning, TLS configuration

**Worked Problems:**
- [Problem 01: Encryption at Rest Design](04_cryptography/worked_problems/problem_01_encryption_at_rest_design.md)
- [Problem 02: Certificate Management](04_cryptography/worked_problems/problem_02_certificate_management.md)
- [Problem 03: Key Rotation Strategy](04_cryptography/worked_problems/problem_03_key_rotation_strategy.md)

### 05 - Security Operations
Incident response, monitoring, and vulnerability management in practice.

- [Incident Response](05_security_operations/incident_response.md) -- NIST IR phases, severity classification, playbooks, evidence preservation, ransomware response
- [SIEM and Log Analysis](05_security_operations/siem_and_log_analysis.md) -- Detection rules, log correlation, threat hunting, SOC operations, SOAR
- [Vulnerability Management](05_security_operations/vulnerability_management.md) -- CVSS, prioritization, scanning, patching, risk acceptance, zero-day response

**Worked Problems:**
- [Problem 01: Incident Response Plan](05_security_operations/worked_problems/problem_01_incident_response_plan.md)
- [Problem 02: SIEM Rule Design](05_security_operations/worked_problems/problem_02_siem_rule_design.md)
- [Problem 03: Vulnerability Prioritization](05_security_operations/worked_problems/problem_03_vulnerability_prioritization.md)

### 06 - Compliance and Governance
Security frameworks, privacy regulations, and security program management.

- [Security Frameworks](06_compliance_and_governance/security_frameworks.md) -- NIST CSF, SOC 2, ISO 27001, PCI DSS, NIST RMF
- [Data Privacy and Regulations](06_compliance_and_governance/data_privacy_and_regulations.md) -- GDPR, HIPAA, CCPA/CPRA, data classification, DLP, cross-border transfers
- [Security Program Management](06_compliance_and_governance/security_program_management.md) -- Building programs, metrics, executive communication, vendor risk, security champions

**Worked Problems:**
- [Problem 01: Compliance Roadmap](06_compliance_and_governance/worked_problems/problem_01_compliance_roadmap.md)
- [Problem 02: Data Classification Scheme](06_compliance_and_governance/worked_problems/problem_02_data_classification_scheme.md)
- [Problem 03: Security Metrics Dashboard](06_compliance_and_governance/worked_problems/problem_03_security_metrics_dashboard.md)

### 07 - Quizzes
Multiple-choice quizzes to test your knowledge across all domains.

- [Quiz: Security Foundations](07_quizzes/quiz_foundations.md) -- 16 questions on principles, threat modeling, and identity
- [Quiz: Application Security](07_quizzes/quiz_appsec.md) -- 16 questions on web vulnerabilities, secure coding, and APIs
- [Quiz: Network and Infrastructure Security](07_quizzes/quiz_infrastructure.md) -- 16 questions on network, cloud, and container security
- [Quiz: Security Operations](07_quizzes/quiz_operations.md) -- 16 questions on IR, SIEM, vulnerability management, and compliance

---

## How to Use

1. **Sequential study:** Work through sections 01-06 in order for a comprehensive review.
2. **Targeted review:** Jump to specific topics where you need preparation.
3. **Active practice:** Attempt worked problems before reading the solutions.
4. **Self-assessment:** Take quizzes after studying each section to identify gaps.
5. **Interview simulation:** Have someone quiz you on Q&A sections verbally.

Each concept file contains 8-12 questions with detailed answers (100-500 words). Worked problems provide realistic interview scenarios with step-by-step solutions. Quizzes include 12-16 multiple-choice questions with answer keys.

---

## Contributing

Contributions are welcome. Please follow the existing format:
- Questions formatted as `### Q1. Question text?` followed by `**Answer:**`
- No emoji in headings or content
- Code blocks with language specifiers
- Cross-references between related files using relative links

---

## Related Repositories

- [Interview Preparation Resources](https://github.com/BrendanJamesLynskey)

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

Last updated: 2026-04-07
