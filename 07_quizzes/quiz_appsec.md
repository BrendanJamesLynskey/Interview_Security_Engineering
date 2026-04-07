# Quiz: Application Security

Test your knowledge of web application vulnerabilities, secure coding, and API security. Choose the best answer for each question.

---

### Q1. What is the primary defense against SQL injection?
- A) Input validation
- B) Web application firewall
- C) Parameterized queries
- D) Output encoding

### Q2. Which type of XSS stores the malicious payload on the server?
- A) Reflected XSS
- B) Stored XSS
- C) DOM-based XSS
- D) Self-XSS

### Q3. What HTTP header prevents a page from being loaded in an iframe?
- A) Content-Security-Policy
- B) X-Frame-Options
- C) X-Content-Type-Options
- D) Strict-Transport-Security

### Q4. In the OWASP API Security Top 10, what is the most common API vulnerability?
- A) Injection
- B) Broken Object Level Authorization (BOLA)
- C) Security Misconfiguration
- D) Broken Authentication

### Q5. What is the purpose of the SameSite cookie attribute?
- A) Restricting which domains can read the cookie
- B) Preventing the cookie from being sent with cross-site requests
- C) Encrypting the cookie value
- D) Setting the cookie expiration

### Q6. Which Content Security Policy directive is most important for preventing XSS?
- A) img-src
- B) font-src
- C) script-src
- D) style-src

### Q7. What is a mass assignment vulnerability?
- A) Assigning too many users to a role
- B) An API accepting and processing more parameters than intended
- C) A DDoS attack with many source IPs
- D) Assigning multiple encryption keys to one resource

### Q8. What is the recommended approach for storing JWT tokens in a browser?
- A) localStorage
- B) sessionStorage
- C) HTTP-only Secure cookies
- D) URL parameters

### Q9. What is SSRF (Server-Side Request Forgery)?
- A) An attack where the server forges authentication tokens
- B) An attack where the attacker causes the server to make requests to arbitrary URLs
- C) An attack where the server's SSL certificate is forged
- D) An attack where server-side validation is bypassed

### Q10. Which file upload validation method is most reliable?
- A) Checking the file extension
- B) Checking the MIME type header
- C) Checking the file's magic bytes (file signature)
- D) Checking the filename length

### Q11. What is the purpose of rate limiting on authentication endpoints?
- A) To improve server performance
- B) To prevent brute force and credential stuffing attacks
- C) To ensure fair usage among users
- D) To comply with GDPR

### Q12. Which HTTP response code should be returned when a rate limit is exceeded?
- A) 401 Unauthorized
- B) 403 Forbidden
- C) 429 Too Many Requests
- D) 503 Service Unavailable

### Q13. What is the difference between SAST and DAST?
- A) SAST tests running applications; DAST analyzes source code
- B) SAST analyzes source code; DAST tests running applications
- C) SAST is for APIs; DAST is for web applications
- D) They are different names for the same technique

### Q14. Why should error messages in production be generic rather than detailed?
- A) To reduce log storage costs
- B) To prevent information disclosure to attackers
- C) To improve application performance
- D) To comply with accessibility standards

### Q15. What is the purpose of Subresource Integrity (SRI)?
- A) Verifying that CDN-hosted scripts have not been tampered with
- B) Encrypting scripts loaded from external sources
- C) Preventing scripts from accessing the DOM
- D) Validating API response integrity

### Q16. In a GraphQL API, what is the purpose of query depth limiting?
- A) Improving query performance
- B) Preventing denial of service through deeply nested queries
- C) Enforcing authorization
- D) Reducing response payload size

---

## Answer Key

1. **C** - Parameterized queries separate data from code, eliminating injection at the root cause.
2. **B** - Stored XSS persists the payload on the server, affecting all users who view it.
3. **B** - X-Frame-Options (DENY or SAMEORIGIN) prevents clickjacking via iframes.
4. **B** - BOLA (IDOR) is the most common API vulnerability per OWASP API Security Top 10.
5. **B** - SameSite prevents cookies from being sent with cross-site requests, mitigating CSRF.
6. **C** - script-src controls which scripts can execute, directly preventing XSS.
7. **B** - Mass assignment occurs when an API processes more fields than intended.
8. **C** - HTTP-only Secure cookies prevent XSS-based token theft.
9. **B** - SSRF causes the server to make requests to attacker-specified URLs.
10. **C** - Magic bytes (file signature) are harder to forge than extensions or MIME types.
11. **B** - Rate limiting prevents automated credential attacks.
12. **C** - 429 Too Many Requests is the standard rate limit exceeded response.
13. **B** - SAST analyzes source code statically; DAST tests running applications dynamically.
14. **B** - Detailed error messages leak internal information useful to attackers.
15. **A** - SRI uses hashes to verify that external scripts have not been modified.
16. **B** - Depth limiting prevents resource exhaustion from deeply nested GraphQL queries.
