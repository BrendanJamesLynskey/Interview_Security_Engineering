# Quiz: Network and Infrastructure Security

Test your knowledge of network security, cloud security, and container security. Choose the best answer for each question.

---

### Q1. What is the purpose of network segmentation?
- A) Increasing network bandwidth
- B) Limiting lateral movement after a compromise
- C) Simplifying network management
- D) Reducing hardware costs

### Q2. In AWS, what is the difference between a Security Group and a Network ACL?
- A) Security Groups are stateless; NACLs are stateful
- B) Security Groups are stateful; NACLs are stateless
- C) Security Groups operate at the VPC level; NACLs at the subnet level
- D) There is no functional difference

### Q3. What is the shared responsibility model in cloud security?
- A) The cloud provider is responsible for all security
- B) The customer is responsible for all security
- C) Security responsibilities are divided between the provider and customer
- D) Security is shared equally between all cloud tenants

### Q4. Which AWS service provides threat detection by analyzing CloudTrail, VPC Flow Logs, and DNS logs?
- A) AWS WAF
- B) AWS GuardDuty
- C) AWS Inspector
- D) AWS Shield

### Q5. What is the primary security concern with running containers as root?
- A) Root containers use more memory
- B) Container escape vulnerabilities have greater impact
- C) Root containers cannot be scanned
- D) Root containers do not support TLS

### Q6. In Kubernetes, what resource controls pod-to-pod network communication?
- A) ServiceAccount
- B) ResourceQuota
- C) NetworkPolicy
- D) PodSecurityPolicy

### Q7. What is IMDSv2 and why is it important for cloud security?
- A) A database encryption protocol that prevents SQL injection
- B) A token-based instance metadata service that mitigates SSRF attacks
- C) A VPN protocol for cloud-to-on-premises connectivity
- D) An IAM policy evaluation engine

### Q8. What is the purpose of a VPC endpoint in AWS?
- A) Exposing services to the internet
- B) Accessing AWS services without traversing the internet
- C) Load balancing between instances
- D) DNS resolution for VPC resources

### Q9. Which TLS version removes RSA key exchange entirely?
- A) TLS 1.0
- B) TLS 1.1
- C) TLS 1.2
- D) TLS 1.3

### Q10. What is microsegmentation?
- A) Dividing a database into smaller tables
- B) Workload-level network policies controlling individual service communication
- C) Splitting a monolith into microservices
- D) Encrypting network segments individually

### Q11. What Kubernetes security practice prevents deployment of unscanned container images?
- A) Resource quotas
- B) Admission controllers with image verification
- C) Horizontal pod autoscaling
- D) Service mesh

### Q12. What is the purpose of AWS CloudTrail?
- A) Load balancing across regions
- B) Recording API calls for auditing and security monitoring
- C) Automating infrastructure deployment
- D) Managing DNS records

### Q13. Which is the most common cause of cloud security breaches?
- A) Provider infrastructure vulnerabilities
- B) Zero-day exploits
- C) Customer misconfiguration
- D) Physical security failures

### Q14. In a service mesh, what is the primary security benefit of mTLS?
- A) Faster network communication
- B) Mutual authentication and encryption between services
- C) Automatic load balancing
- D) Service discovery

### Q15. What is the recommended approach for SSH access to cloud instances?
- A) Direct SSH with password authentication
- B) SSH with static key pairs stored on developer laptops
- C) Session Manager or short-lived SSH certificates
- D) Telnet with VPN

### Q16. What is a DDoS amplification attack?
- A) An attack that increases the volume of traffic by exploiting services that respond with larger payloads
- B) An attack that amplifies the damage of a SQL injection
- C) An attack that increases the number of compromised systems
- D) An attack that amplifies error messages

---

## Answer Key

1. **B** - Network segmentation limits lateral movement by isolating network zones.
2. **B** - Security Groups are stateful (return traffic auto-allowed); NACLs are stateless.
3. **C** - The shared responsibility model divides security between provider and customer.
4. **B** - GuardDuty is a managed threat detection service analyzing multiple data sources.
5. **B** - Root containers increase the impact of container escape vulnerabilities.
6. **C** - NetworkPolicy resources control pod-to-pod and pod-to-external traffic.
7. **B** - IMDSv2 requires a token for metadata access, mitigating SSRF-based credential theft.
8. **B** - VPC endpoints allow private access to AWS services without internet routing.
9. **D** - TLS 1.3 mandates forward secrecy (ECDHE only), removing RSA key exchange.
10. **B** - Microsegmentation applies network policies at the individual workload level.
11. **B** - Admission controllers can enforce image scanning and signature verification.
12. **B** - CloudTrail records AWS API calls for security auditing and investigation.
13. **C** - Misconfiguration (public buckets, excessive permissions) is the leading cause.
14. **B** - mTLS provides both encryption and mutual authentication between services.
15. **C** - Session Manager or short-lived certificates eliminate static key management risk.
16. **A** - Amplification attacks use services that respond with much larger payloads.
