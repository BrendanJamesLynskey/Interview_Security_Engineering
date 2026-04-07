# Threat Modeling

Threat modeling is a structured approach to identifying, quantifying, and addressing security threats to a system. It is one of the most commonly assessed skills in security engineering interviews because it demonstrates the ability to think like an attacker while designing defenses.

---

### Q1. What is threat modeling and why is it important in the software development lifecycle?

**Answer:**

Threat modeling is a systematic process for identifying potential security threats to a system, determining the likelihood and impact of each threat, and defining countermeasures to mitigate them. It is a proactive exercise performed during the design phase of the SDLC, though it should be revisited whenever the system architecture changes significantly.

The importance of threat modeling lies in its ability to surface security risks before code is written. A threat identified during design can be addressed with an architectural change that costs hours. The same threat discovered in production may require weeks of remediation, a security incident response, and customer notification.

Threat modeling produces several artifacts: a system model (usually a data flow diagram), a list of identified threats, a risk ranking of those threats, and a set of mitigations mapped to each threat. These artifacts serve as living documentation that the security and development teams reference throughout the project.

The process typically follows four questions, as articulated by Adam Shostack: What are we building? What can go wrong? What are we going to do about it? Did we do a good enough job? These questions map to system decomposition, threat identification, mitigation planning, and validation, respectively.

In interviews, demonstrate that you view threat modeling not as a one-time checkbox but as an ongoing practice integrated into agile sprints, architecture reviews, and change management processes.

---

### Q2. Explain the STRIDE threat model. Provide an example of each category.

**Answer:**

STRIDE is a threat classification framework developed at Microsoft that categorizes threats into six types, each representing a violation of a specific security property:

| Threat | Security Property Violated | Example |
|---|---|---|
| **S**poofing | Authentication | An attacker forges a JWT token to impersonate an admin user |
| **T**ampering | Integrity | An attacker modifies a price field in a request body before it reaches the server |
| **R**epudiation | Non-repudiation | A user performs a destructive action and later denies it because no audit log exists |
| **I**nformation Disclosure | Confidentiality | An API endpoint returns full user records including password hashes in error messages |
| **D**enial of Service | Availability | An attacker sends millions of requests to a login endpoint, exhausting server resources |
| **E**levation of Privilege | Authorization | A regular user manipulates a URL parameter to access an admin dashboard |

To apply STRIDE, you create a data flow diagram (DFD) of the system, identify trust boundaries, and then systematically evaluate each element (process, data store, data flow, external entity) against each STRIDE category. Not every category applies to every element -- for example, data stores are typically evaluated for tampering, information disclosure, and denial of service, but not for spoofing.

STRIDE is particularly effective for interview whiteboarding sessions because it provides a structured framework. Rather than brainstorming threats randomly, you can methodically walk through each DFD element and each STRIDE category, ensuring comprehensive coverage.

---

### Q3. What is DREAD and how is it used to prioritize threats?

**Answer:**

DREAD is a risk assessment model used to quantify and prioritize threats identified during threat modeling. Each threat is scored across five dimensions on a scale (typically 1-10):

- **Damage potential:** How severe is the impact if the threat is realized? A full database breach scores higher than a single user session hijack.
- **Reproducibility:** How easy is it to reproduce the attack? A threat that can be triggered with a single crafted HTTP request scores higher than one requiring specific race conditions.
- **Exploitability:** How much skill, access, and tooling does the attacker need? A publicly known exploit with available tools scores higher than a theoretical attack requiring custom research.
- **Affected users:** How many users or systems are impacted? A threat affecting all users scores higher than one affecting a single tenant.
- **Discoverability:** How easy is the vulnerability to find? A flaw visible in client-side source code scores higher than one buried in server-side logic.

The total DREAD score (sum or average of the five dimensions) provides a ranking to prioritize remediation. High-scoring threats are addressed first.

DREAD has been criticized for subjectivity -- different assessors may assign different scores to the same threat. To mitigate this, teams should establish scoring rubrics with concrete criteria for each level. Some organizations have moved to simpler models like a likelihood-impact matrix, but DREAD remains a useful framework for interviews because it demonstrates structured risk thinking.

In practice, DREAD scores are used alongside business context. A medium-DREAD threat affecting a revenue-critical system may be prioritized over a high-DREAD threat affecting an internal tool.

---

### Q4. Describe MITRE ATT&CK and how security engineers use it.

**Answer:**

MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a globally accessible knowledge base of adversary tactics and techniques based on real-world observations. It is organized as a matrix where columns represent tactical goals (what the adversary is trying to achieve) and rows represent specific techniques (how the adversary achieves that goal).

The major tactical categories include Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, and Impact.

Security engineers use ATT&CK in several ways:

1. **Threat modeling:** Map likely adversary techniques to your environment. If you run a cloud-native application, focus on cloud-specific techniques like "Cloud Instance Metadata API" for credential access.
2. **Detection engineering:** For each relevant technique, define detection rules in your SIEM. ATT&CK provides data source recommendations for each technique.
3. **Gap analysis:** Overlay your existing controls on the ATT&CK matrix to identify where you lack detection or prevention capabilities.
4. **Red team planning:** Structure adversary simulations around ATT&CK techniques to validate that defenses work against realistic attack chains.
5. **Incident response:** During an investigation, map observed adversary behavior to ATT&CK techniques to understand the attack lifecycle and predict the adversary's next moves.

In interviews, referencing ATT&CK demonstrates awareness of real-world adversary behavior rather than theoretical threats. You might say: "For this web application, I would evaluate Initial Access techniques like T1190 (Exploit Public-Facing Application) and T1078 (Valid Accounts) as the most relevant entry points."

---

### Q5. Walk through how you would create a threat model for a new microservices application.

**Answer:**

Creating a threat model for a microservices application follows a structured process:

**Step 1: Define the scope and objectives.** Identify the system's business purpose, the sensitivity of data it handles, regulatory requirements, and the threat actors relevant to the organization (script kiddies, organized crime, nation-states, insiders).

**Step 2: Decompose the system.** Create a data flow diagram showing all microservices, data stores, external dependencies, and communication channels. For each component, document the technology stack, authentication mechanisms, and data classification of information handled. Identify trust boundaries -- for example, between the API gateway and internal services, between services and databases, and between the system and third-party APIs.

**Step 3: Identify threats using STRIDE.** For each element and data flow crossing a trust boundary, systematically evaluate STRIDE categories:

- Can Service A's identity be spoofed when calling Service B? (Is mTLS in place?)
- Can messages in the message queue be tampered with? (Are messages signed?)
- Can administrative actions be repudiated? (Is there an immutable audit log?)
- Can sensitive data leak through service logs or error messages?
- Can a single service be overwhelmed, causing cascading failures?
- Can a compromised service escalate privileges to access other services' data?

**Step 4: Prioritize threats.** Use DREAD or a likelihood-impact matrix to rank identified threats.

**Step 5: Define mitigations.** For each high-priority threat, specify a control: mTLS between services, input validation at each service boundary, rate limiting, circuit breakers, centralized logging with tamper-evident storage, and least-privilege IAM policies.

**Step 6: Validate and iterate.** Review the threat model with development and operations teams. Update it as the architecture evolves.

---

### Q6. What are attack trees and when would you use them instead of STRIDE?

**Answer:**

Attack trees are a hierarchical, goal-oriented threat modeling technique where the root node represents the attacker's goal (e.g., "steal customer credit card data") and child nodes represent the various ways to achieve that goal. Each level decomposes an attack into sub-goals, and leaf nodes represent atomic attack steps.

For example, the root goal "Access production database" might decompose into: (1) Exploit SQL injection in web application, (2) Steal database credentials from configuration files, (3) Compromise a developer's workstation with database access, or (4) Exploit an unpatched database vulnerability. Each of these can be further decomposed. "Steal database credentials" might branch into "Access source code repository" or "Intercept credentials in transit."

Attack trees are particularly useful when:

- You want to analyze a specific high-value asset or attack scenario in depth, rather than broadly surveying all threats.
- You need to communicate attack paths to non-technical stakeholders -- the visual tree format is intuitive.
- You want to perform cost-benefit analysis by annotating nodes with attack cost, required skill level, and detection probability.
- You are designing defenses for a specific crown jewel (e.g., a payment processing system).

STRIDE is better for broad, systematic coverage of an entire system. Attack trees are better for deep analysis of specific attack goals. In practice, many security engineers use both: STRIDE for initial comprehensive threat identification, then attack trees for deep-dive analysis of the highest-risk threats identified by STRIDE.

You can annotate attack tree nodes with boolean operators: AND nodes require all child conditions to be met, while OR nodes require only one. This helps model realistic attack chains where some steps are prerequisites for others.

---

### Q7. How do you handle threat model maintenance as a system evolves?

**Answer:**

A threat model is a living document that must evolve with the system it describes. Stale threat models provide a false sense of security and miss new attack vectors introduced by architecture changes.

Effective threat model maintenance involves:

**Triggering updates on changes:** Define criteria for when a threat model review is required. Common triggers include adding a new service, changing authentication mechanisms, introducing a new data store, integrating with a third-party API, changing deployment topology, or modifying data flows.

**Integrating with development workflows:** Embed threat model reviews into architecture decision records (ADRs) and design review processes. When a team proposes a significant architecture change, the design document should include a threat model update section.

**Incremental updates:** Rather than re-modeling the entire system, focus on the delta -- the new components, changed data flows, and modified trust boundaries. This keeps the effort proportional to the change.

**Version control:** Store threat models in the same repository as the code (or a linked documentation repository) so that changes are tracked, reviewable, and associated with the code changes that prompted them.

**Regular cadence reviews:** Even without specific triggers, review the threat model quarterly or semi-annually to account for changes in the threat landscape (new CVEs, emerging attack techniques, changes in adversary capabilities).

**Automation support:** Tools like OWASP Threat Dragon, Microsoft Threat Modeling Tool, and IriusRisk can help maintain and version threat models. Some teams integrate threat model validation into CI/CD -- for example, checking that all data flows in the architecture have corresponding threat mitigations documented.

---

### Q8. What is the difference between a vulnerability, a threat, and a risk?

**Answer:**

These three terms are related but distinct, and confusing them is a common interview pitfall:

A **vulnerability** is a weakness in a system that could be exploited. Examples include an unpatched server, a SQL injection flaw, a misconfigured S3 bucket, or a weak password policy. Vulnerabilities are properties of the system.

A **threat** is a potential event or actor that could exploit a vulnerability. Threats include external attackers, malicious insiders, natural disasters, and software bugs. Threats exist independently of your system -- an attacker attempting SQL injection is a threat whether or not your application is vulnerable to it.

A **risk** is the combination of the probability that a threat will exploit a vulnerability and the impact of that exploitation. Risk = Likelihood x Impact. A critical vulnerability with no known threat has low risk. A moderate vulnerability actively exploited by threat actors targeting your industry has high risk.

This distinction matters for prioritization. Security engineers often encounter situations where:

- A vulnerability scanner reports thousands of findings. Risk assessment determines which to fix first based on exploitability and business impact.
- A new threat emerges (e.g., a novel attack technique). You assess which of your existing vulnerabilities could be exploited by this threat.
- Executive leadership asks "how secure are we?" The answer is expressed in terms of risk, not raw vulnerability counts.

The formula Risk = Threat x Vulnerability x Impact (sometimes called the risk equation) is a useful mental model. Reducing any factor reduces risk. You can eliminate a vulnerability (patching), reduce the threat (network segmentation that limits attacker access), or reduce the impact (data encryption that limits the value of stolen data).

---

### Q9. How would you conduct a threat modeling session with a development team that has never done one before?

**Answer:**

Introducing threat modeling to a new team requires balancing thoroughness with accessibility. The goal is to make the session productive and to leave the team feeling empowered rather than overwhelmed.

**Before the session:** Ask the team to prepare an architecture diagram showing components, data flows, and external dependencies. It does not need to be formal -- even a whiteboard sketch works. Review the diagram beforehand to prepare targeted questions.

**During the session (typically 60-90 minutes):**

1. **Frame the purpose (5 minutes):** Explain that threat modeling helps find security issues early when they are cheap to fix. Emphasize that the goal is not to find everything -- it is to systematically think about what can go wrong.

2. **Walkthrough the architecture (15 minutes):** Have the team explain the system. Ask clarifying questions: Where does user input enter? Where is sensitive data stored? What trust boundaries exist? Draw a DFD together if one does not exist.

3. **Apply STRIDE (30-40 minutes):** Walk through each component and data flow. Use prompt questions: "What happens if someone impersonates this service?" (Spoofing), "Can this data be modified in transit?" (Tampering). The team's domain knowledge combined with your security expertise is the key combination.

4. **Prioritize and assign (10-15 minutes):** Quickly rank identified threats by severity. Assign the top threats as actionable work items with clear owners.

5. **Close and next steps (5 minutes):** Document findings. Schedule a follow-up to review mitigations. Establish that future architecture changes should trigger a lightweight threat model update.

Key success factors: avoid jargon, keep the session collaborative rather than adversarial, and celebrate the insights the team generates from their own domain knowledge.

See also: [Security Principles](security_principles.md) for the foundational concepts referenced in threat modeling.

---

### Q10. What is an abuse case and how does it complement traditional use cases in secure design?

**Answer:**

An abuse case (also called a misuse case) describes how an attacker or malicious user might interact with a system to achieve unauthorized objectives. While use cases describe intended functionality ("As a user, I can reset my password"), abuse cases describe adversarial scenarios ("As an attacker, I can enumerate valid email addresses through the password reset endpoint by observing different response messages").

Abuse cases complement traditional use cases by explicitly considering hostile interactions during requirements gathering and design. For each use case, you can derive one or more abuse cases by asking: "How could an attacker misuse this feature?"

Examples:

| Use Case | Abuse Case | Mitigation |
|---|---|---|
| User uploads a profile photo | Attacker uploads a malicious file (web shell, XSS payload) | File type validation, content scanning, serve from separate domain |
| User searches for products | Attacker injects SQL through search field | Parameterized queries, input validation |
| Admin exports user data | Insider exports all customer data for sale | Audit logging, data loss prevention, export limits |
| User receives email notifications | Attacker triggers mass emails to abuse the system as a spam relay | Rate limiting, recipient validation |

Abuse cases are particularly valuable because they bridge the gap between security and product teams. Product managers understand use cases, so framing security requirements as "for this use case, here is what an attacker could do" makes threats tangible and motivates mitigation investment.

In interviews, demonstrating that you think about abuse cases shows that you approach security from the attacker's perspective while maintaining alignment with the product development workflow.
