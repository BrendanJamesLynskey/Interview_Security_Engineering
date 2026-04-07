# Security Principles

Core security principles form the bedrock of every security engineering interview. Mastering these concepts demonstrates that you can reason about security from first principles rather than relying solely on tool-specific knowledge.

---

### Q1. What is the CIA triad and why is it the foundation of information security?

**Answer:**

The CIA triad stands for Confidentiality, Integrity, and Availability -- the three pillars upon which all information security programs are built. Confidentiality ensures that data is accessible only to authorized individuals and systems. This is achieved through mechanisms such as encryption, access controls, and data classification. A breach of confidentiality might involve an attacker exfiltrating a database of customer records.

Integrity guarantees that data has not been altered in an unauthorized or undetected manner. Hash functions, digital signatures, checksums, and version control systems all serve to protect integrity. An integrity violation could occur if an attacker modifies financial transaction records without detection.

Availability ensures that systems and data are accessible to authorized users when needed. Redundancy, failover mechanisms, load balancing, and DDoS protection all support availability. A ransomware attack that encrypts production databases is a direct attack on availability.

In practice, security engineers must balance these three properties. Maximizing confidentiality (e.g., encrypting everything with the strongest ciphers) can impair availability and performance. The goal is to apply controls proportionate to the risk and business requirements. During interviews, demonstrating that you evaluate threats through the lens of which CIA property is at stake shows structured thinking.

---

### Q2. Explain the principle of least privilege. How do you implement it in practice?

**Answer:**

The principle of least privilege (PoLP) states that every user, process, and system component should operate with the minimum set of permissions necessary to perform its intended function -- and nothing more. This limits the blast radius of compromised accounts, reduces the attack surface, and minimizes the potential for accidental damage.

In practice, implementing least privilege involves several strategies. For human users, you assign roles that map tightly to job functions. A developer needs access to source code repositories and development environments, not production databases. For service accounts, you scope permissions to specific resources and actions. An application that reads from an S3 bucket should have `s3:GetObject` on that specific bucket ARN, not `s3:*` on `*`.

Implementation patterns include:

- **Role-Based Access Control (RBAC):** Define roles with specific permission sets, assign users to roles rather than granting ad-hoc permissions.
- **Just-In-Time (JIT) access:** Grant elevated permissions only when needed, with automatic expiration. Tools like AWS IAM Access Analyzer, HashiCorp Vault, and CyberArk support this.
- **Service mesh policies:** In microservice architectures, enforce that Service A can only call Service B on specific endpoints.
- **Infrastructure as Code (IaC):** Define permissions in version-controlled templates so deviations from least privilege are reviewable.

A common interview follow-up asks about the tension between least privilege and developer productivity. The answer is that you invest in self-service tooling -- developers can request scoped, time-limited access through automated workflows rather than having standing broad permissions.

---

### Q3. What is defense in depth and how do you apply it to a modern web application?

**Answer:**

Defense in depth is a layered security strategy that assumes any single control can fail. By deploying multiple overlapping controls at different layers of the technology stack, you ensure that an attacker who bypasses one control encounters additional barriers.

For a modern web application, defense in depth might look like this:

| Layer | Controls |
|---|---|
| Network perimeter | WAF, DDoS protection, rate limiting |
| Network | VPC segmentation, security groups, NACLs |
| Application | Input validation, output encoding, CSRF tokens |
| Authentication | MFA, account lockout, session management |
| Data | Encryption at rest and in transit, tokenization |
| Monitoring | SIEM, intrusion detection, application logging |
| Endpoint | Host-based firewalls, EDR agents |

The key insight is that no single layer is considered sufficient. Even if an attacker bypasses the WAF with an obfuscated payload, input validation at the application layer should catch malicious input. Even if input validation fails, parameterized queries prevent SQL injection at the database layer. Even if data is exfiltrated, encryption at rest means the attacker obtains ciphertext rather than plaintext.

In interviews, frame defense in depth as a risk management strategy. You allocate security investment across layers based on the threat model, ensuring that the most likely and most impactful attack paths face the greatest number of controls.

---

### Q4. What is the zero trust security model and how does it differ from perimeter-based security?

**Answer:**

Zero trust is a security model built on the principle "never trust, always verify." Unlike perimeter-based (castle-and-moat) security, which assumes that entities inside the network boundary are trusted, zero trust treats every access request as potentially hostile regardless of its origin.

The core tenets of zero trust include:

1. **Verify explicitly:** Authenticate and authorize every request based on all available data points -- identity, device health, location, resource sensitivity, and anomaly signals.
2. **Use least privilege access:** Limit access with just-in-time and just-enough-access policies, risk-based adaptive policies, and data protection.
3. **Assume breach:** Minimize blast radius by segmenting access, verifying end-to-end encryption, and using analytics to detect and respond to anomalies.

In practice, zero trust architectures use identity providers (IdPs) as the control plane, device trust evaluation (via MDM or endpoint agents), microsegmentation at the network and application layers, and continuous authentication rather than one-time login events. Google's BeyondCorp is a well-known implementation: employees access internal applications through an identity-aware proxy rather than a VPN, and access decisions consider device posture, user identity, and contextual signals.

The transition from perimeter-based to zero trust is gradual. Most organizations operate in a hybrid model, starting with identity-based controls for high-value assets and progressively expanding. Interviews often ask about the challenges of zero trust adoption, which include legacy system integration, performance overhead of continuous verification, and organizational resistance to removing VPN-based access.

---

### Q5. Explain the concept of separation of duties and give a real-world security example.

**Answer:**

Separation of duties (SoD) is a control principle that requires more than one person to complete a critical task, preventing any single individual from having enough access to commit fraud or cause significant harm undetected. The principle originates in financial controls but is foundational in security engineering.

A classic security example is the code deployment pipeline. In a well-designed system, the developer who writes the code cannot approve the merge request (that requires a peer reviewer), and neither the developer nor the reviewer can deploy to production without a separate deployment approval. This three-party separation ensures that malicious code insertion requires collusion between multiple individuals.

In cloud infrastructure, SoD manifests as:

- The team that manages IAM policies should not be the same team that provisions production infrastructure.
- Database administrators who can access production data should not also control the audit logs that record their access.
- The security team that defines encryption policies should not also hold the encryption keys.

Technical implementations include multi-party approval workflows in CI/CD pipelines, dual-control key management (where two key custodians are needed to reconstruct a master key), and AWS Organizations service control policies that prevent even root accounts in member accounts from disabling CloudTrail.

SoD does create operational overhead. In interviews, acknowledge this trade-off and describe how automation (approval workflows, policy-as-code) can maintain SoD without crippling velocity.

---

### Q6. What is the difference between authentication and authorization? Why is the distinction important?

**Answer:**

Authentication (AuthN) is the process of verifying that an entity is who it claims to be. Authorization (AuthZ) is the process of determining what an authenticated entity is permitted to do. Authentication answers "who are you?" while authorization answers "what can you do?"

The distinction matters because conflating the two leads to security vulnerabilities. A system might authenticate a user correctly (verify their password and MFA token) but then fail to properly authorize their actions, allowing a regular user to access admin endpoints. Conversely, a system might have excellent role-based authorization but weak authentication, allowing an attacker to impersonate a privileged user.

Authentication mechanisms include passwords, multi-factor authentication (something you know, have, and are), certificates, biometrics, and federated identity (OAuth 2.0, SAML, OIDC). Authorization mechanisms include RBAC, ABAC, ACLs, capability tokens, and policy engines like Open Policy Agent (OPA).

In modern architectures, these concerns are often handled by separate systems. An identity provider handles authentication and issues tokens (e.g., JWTs containing claims). A policy decision point evaluates those claims against authorization policies. This separation allows you to change authorization rules without modifying the authentication flow, and vice versa.

A common interview scenario: "A user authenticates successfully but should not be able to access a resource." This tests whether you understand that successful authentication does not imply authorization. The correct approach is to evaluate the user's claims, roles, and contextual attributes against the resource's access policy at every request -- not just at login time.

---

### Q7. What is the principle of fail-safe defaults and how does it apply to security engineering?

**Answer:**

Fail-safe defaults (also called fail-closed or secure by default) is the principle that when a system encounters an error or unexpected condition, it should default to a secure state rather than an open one. Access decisions should be based on permission rather than exclusion -- the default should be to deny access unless it is explicitly granted.

In security engineering, this principle manifests in several ways:

- **Firewall rules:** A properly configured firewall has a default-deny policy. Only traffic that matches an explicit allow rule is permitted. If the rule set fails to load, all traffic is blocked rather than allowed.
- **API authorization:** If the authorization service is unavailable, requests should be denied rather than allowed. An API gateway that fails open becomes a complete bypass for access control.
- **Account creation:** New accounts should have no permissions by default. Permissions are added explicitly based on role assignment.
- **Cryptographic configurations:** Default to the strongest cipher suites. Weaker options should only be enabled through explicit, documented configuration.

The opposite -- fail-open -- is sometimes used for availability-critical systems (e.g., a physical door in a fire escape must fail-open for life safety). In these cases, compensating controls must be in place.

In interviews, discuss fail-safe defaults in the context of system design. When designing an authorization middleware, what happens when the policy engine times out? The secure answer is to return a 403 Forbidden and log the incident, not to allow the request through to avoid user-facing errors.

---

### Q8. Describe the concept of attack surface and how a security engineer works to minimize it.

**Answer:**

The attack surface is the totality of points where an unauthorized user can attempt to enter data into or extract data from a system. A larger attack surface means more potential entry points for attackers and a greater chance that a vulnerability exists in one of them.

Attack surface components include:

- **Network attack surface:** Open ports, exposed services, public-facing endpoints, DNS records.
- **Software attack surface:** Lines of code, third-party dependencies, APIs, input fields, file upload functionality.
- **Human attack surface:** Employees susceptible to phishing, social engineering, or insider threats.
- **Physical attack surface:** Data centers, office access, removable media ports.

Security engineers minimize attack surface through several strategies:

1. **Remove unnecessary services:** Disable unused ports, uninstall unnecessary software, remove default accounts and sample applications.
2. **Reduce code complexity:** Fewer lines of code mean fewer potential bugs. Use well-tested libraries rather than custom implementations for security-critical functions.
3. **Limit exposed APIs:** Only expose endpoints that are needed by consumers. Use API gateways to enforce this.
4. **Network segmentation:** Place systems in isolated network segments so that compromise of one system does not give access to others.
5. **Dependency management:** Regularly audit third-party libraries and remove unused dependencies. Each dependency adds code that you did not write and must trust.

In interviews, attack surface analysis is often part of threat modeling questions. Demonstrate that you systematically enumerate entry points, assess each for risk, and propose controls or elimination strategies.

---

### Q9. What is security by design and how does it relate to shifting security left?

**Answer:**

Security by design means incorporating security considerations from the earliest stages of system design rather than bolting them on after development. It treats security as a fundamental requirement alongside functionality, performance, and usability.

Shifting left refers to moving security activities earlier in the software development lifecycle (SDLC). Traditionally, security testing occurred late -- during QA or just before production deployment. Shifting left means conducting threat modeling during design, performing static analysis during development, and running security tests in CI/CD pipelines.

Practical implementations of security by design include:

- **Threat modeling during architecture reviews:** Before writing code, identify threats, rank them, and design mitigations into the architecture.
- **Secure defaults in frameworks:** Choose frameworks that provide secure defaults (e.g., automatic output encoding, CSRF protection, parameterized queries).
- **Security requirements alongside functional requirements:** Define security acceptance criteria in user stories. "As an admin, I can manage users" should include "and all admin actions are audit-logged."
- **Pre-commit hooks and IDE plugins:** Catch secrets in code and common vulnerabilities before code is even committed.
- **Infrastructure as Code security scanning:** Tools like Checkov, tfsec, and cfn-nag scan IaC templates for misconfigurations before deployment.

The economic argument for shifting left is compelling: fixing a vulnerability in design costs orders of magnitude less than fixing it in production. A missing authorization check identified during threat modeling is a design change. The same flaw found in production is an emergency patch, a potential breach, and a customer notification.

---

### Q10. Explain the concept of trust boundaries and their role in security architecture.

**Answer:**

A trust boundary is an imaginary line in a system architecture where the level of trust changes. Data or control flow crossing a trust boundary transitions from one trust zone to another, and this transition requires validation, authentication, or other security controls.

Common trust boundaries include:

- Between the internet and a web server (untrusted to semi-trusted)
- Between a web server and an application server (semi-trusted to trusted)
- Between an application and a third-party API (trusted to external)
- Between user input and application logic (untrusted to trusted)
- Between different microservices owned by different teams
- Between a mobile device and backend services

Trust boundaries are central to threat modeling, particularly in data flow diagrams (DFDs) used in STRIDE analysis. Every time data crosses a trust boundary, you must ask: Is this data validated? Is the source authenticated? Is the channel encrypted? Is authorization enforced?

In a microservices architecture, trust boundaries exist between every service. Even if services are within the same VPC, zero trust principles suggest that each service should authenticate requests from other services (using mTLS or JWT verification) and validate input regardless of the caller.

A practical example: a web application receives JSON from a browser. The data crosses a trust boundary from untrusted (browser/user) to the application. Every field in that JSON must be validated for type, length, format, and business logic constraints. Trusting this input because "our JavaScript validates it" is a classic mistake -- client-side validation is a UX feature, not a security control.

See also: [Threat Modeling](threat_modeling.md) for how trust boundaries are used in STRIDE analysis.
