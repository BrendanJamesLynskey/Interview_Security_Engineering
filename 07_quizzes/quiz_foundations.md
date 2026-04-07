# Quiz: Security Foundations

Test your understanding of core security principles, threat modeling, and identity management. Choose the best answer for each question.

---

### Q1. Which principle states that systems should default to a secure state when they fail?
- A) Defense in depth
- B) Least privilege
- C) Fail-safe defaults
- D) Separation of duties

### Q2. In the CIA triad, which property does a ransomware attack primarily target?
- A) Confidentiality
- B) Integrity
- C) Availability
- D) Non-repudiation

### Q3. In STRIDE threat modeling, what security property does "Tampering" violate?
- A) Authentication
- B) Authorization
- C) Confidentiality
- D) Integrity

### Q4. What is the primary advantage of zero trust over perimeter-based security?
- A) Lower cost of implementation
- B) Simpler network architecture
- C) Access decisions do not depend on network location
- D) Eliminates the need for encryption

### Q5. Which OAuth 2.0 grant type is recommended for single-page applications?
- A) Implicit grant
- B) Client credentials
- C) Authorization code with PKCE
- D) Resource owner password

### Q6. What is the key difference between authentication and authorization?
- A) Authentication is for users; authorization is for machines
- B) Authentication verifies identity; authorization determines permissions
- C) Authentication uses passwords; authorization uses tokens
- D) They are different names for the same process

### Q7. Which MFA method is considered phishing-resistant?
- A) SMS OTP
- B) TOTP authenticator app
- C) Push notification
- D) FIDO2/WebAuthn

### Q8. In the DREAD model, what does the "R" stand for?
- A) Risk
- B) Reproducibility
- C) Resilience
- D) Response

### Q9. What is a trust boundary in threat modeling?
- A) The physical boundary of the data center
- B) A point where the level of trust changes between components
- C) The maximum number of users the system can handle
- D) The firewall between the internet and internal network

### Q10. Which authorization model uses policies evaluated at runtime based on attributes of the subject, resource, and environment?
- A) RBAC
- B) ACL
- C) ABAC
- D) MAC

### Q11. What is the purpose of session ID regeneration after authentication?
- A) To improve performance
- B) To prevent session fixation attacks
- C) To enable load balancing
- D) To comply with GDPR

### Q12. In a STRIDE analysis, which threat category relates to a user denying they performed an action?
- A) Spoofing
- B) Tampering
- C) Repudiation
- D) Elevation of privilege

### Q13. What does the principle of least privilege require?
- A) All users must have the same permissions
- B) Users should have only the minimum permissions needed for their role
- C) Administrator access should be granted to senior employees
- D) Permissions should be reviewed annually

### Q14. Which of the following is NOT a component of MITRE ATT&CK?
- A) Tactics
- B) Techniques
- C) Compliance requirements
- D) Sub-techniques

### Q15. What is an abuse case in security design?
- A) A legal case against an attacker
- B) A description of how an attacker might misuse system functionality
- C) A type of penetration test
- D) A bug report from a customer

### Q16. What is the primary risk of storing session tokens in localStorage?
- A) They expire too quickly
- B) They are accessible via XSS attacks
- C) They cannot be encrypted
- D) They are visible in the URL

---

## Answer Key

1. **C** - Fail-safe defaults. Systems should deny access by default when encountering errors.
2. **C** - Availability. Ransomware encrypts data, making it unavailable to authorized users.
3. **D** - Integrity. Tampering involves unauthorized modification of data.
4. **C** - Zero trust makes access decisions based on identity and context, not network location.
5. **C** - Authorization code with PKCE. The implicit grant is deprecated for security reasons.
6. **B** - Authentication verifies who you are; authorization determines what you can do.
7. **D** - FIDO2/WebAuthn uses cryptographic origin binding, preventing phishing.
8. **B** - Reproducibility. How easy is it to reproduce the attack?
9. **B** - A trust boundary is where the level of trust changes between system components.
10. **C** - ABAC evaluates attributes at runtime for access decisions.
11. **B** - Session ID regeneration prevents session fixation by invalidating pre-authentication session IDs.
12. **C** - Repudiation. The user can deny the action because there is no proof.
13. **B** - Users should have only the minimum permissions needed for their function.
14. **C** - MITRE ATT&CK covers tactics, techniques, and sub-techniques, not compliance.
15. **B** - An abuse case describes adversarial use of intended functionality.
16. **B** - localStorage is accessible via JavaScript, making tokens vulnerable to XSS.
