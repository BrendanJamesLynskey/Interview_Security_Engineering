# Secure Coding Practices

Secure coding is the practice of writing software that is resistant to security vulnerabilities. Security engineers must understand secure coding principles to review code, guide development teams, and design secure systems.

---

### Q1. What is input validation and what are the key principles for implementing it?

**Answer:**

Input validation is the process of ensuring that data received from external sources (users, APIs, files, databases) conforms to expected formats, types, lengths, and ranges before it is processed by the application. It is the first line of defense against injection attacks, buffer overflows, and logic bugs.

Key principles:

**Validate on the server side.** Client-side validation is a UX convenience, not a security control. Attackers can bypass client-side validation by sending requests directly to the API.

**Use allowlists over denylists.** Define what is acceptable rather than trying to enumerate everything that is dangerous. An allowlist for a username might permit `[a-zA-Z0-9_-]{3,30}`. A denylist approach (blocking `<`, `>`, `'`, etc.) will inevitably miss edge cases.

**Validate at every trust boundary.** Even if Service A validates input before sending it to Service B, Service B should validate it again. Service B cannot assume that all callers will validate correctly.

**Validate all input properties:** type (string, integer, boolean), length (minimum and maximum), format (regex pattern, date format), range (numeric bounds), and business logic constraints (a quantity cannot be negative).

```python
from pydantic import BaseModel, Field, validator
import re

class CreateUserRequest(BaseModel):
    username: str = Field(min_length=3, max_length=30)
    email: str = Field(max_length=254)
    age: int = Field(ge=13, le=150)

    @validator('username')
    def username_alphanumeric(cls, v):
        if not re.match(r'^[a-zA-Z0-9_-]+$', v):
            raise ValueError('Username must be alphanumeric')
        return v

    @validator('email')
    def email_format(cls, v):
        if not re.match(r'^[^@]+@[^@]+\.[^@]+$', v):
            raise ValueError('Invalid email format')
        return v
```

**Canonicalize before validation.** Convert input to a standard form before validating. For file paths, resolve `..` and symbolic links before checking against an allowlist. For Unicode strings, normalize to NFC form before comparing.

---

### Q2. What is output encoding and how does it differ from input validation?

**Answer:**

Output encoding is the process of converting data into a safe format for the context where it will be used (HTML, JavaScript, URL, SQL, CSS, XML). While input validation restricts what data enters the system, output encoding ensures that data leaving the system does not trigger unintended behavior in the output context.

The two controls are complementary, not interchangeable. Input validation cannot handle all cases because some applications legitimately need to accept characters that are special in certain contexts (e.g., a blog platform must allow `<` and `>` in article content). Output encoding makes these characters safe when rendering them.

Context-specific encoding:

| Output Context | Encoding Required | Example |
|---|---|---|
| HTML body | HTML entity encoding | `<` becomes `&lt;` |
| HTML attribute | HTML attribute encoding | `"` becomes `&quot;` |
| JavaScript | JavaScript encoding | `'` becomes `\x27` |
| URL parameter | URL encoding | `&` becomes `%26` |
| CSS | CSS encoding | `(` becomes `\28` |
| SQL | Parameterized queries (not encoding) | Use bind variables |

Modern frameworks handle most output encoding automatically. React auto-escapes content rendered via JSX. Django auto-escapes template variables. However, these protections can be bypassed if developers use unsafe APIs:

```javascript
// React - safe (auto-escaped)
return <div>{userInput}</div>;

// React - UNSAFE (bypasses encoding)
return <div dangerouslySetInnerHTML={{__html: userInput}} />;
```

The key interview insight is that encoding must match the output context. HTML-encoding data that will be placed in a JavaScript context does not prevent JavaScript injection. Each context requires its own encoding scheme.

---

### Q3. What are parameterized queries and why are they the primary defense against SQL injection?

**Answer:**

Parameterized queries (also called prepared statements) separate the SQL query structure from the data values. The query is defined with placeholders for data values, and the database driver sends the query structure and data separately to the database. The database compiles the query structure first and then applies the data values, ensuring that data can never be interpreted as SQL code.

```python
# Vulnerable - string concatenation
query = f"SELECT * FROM users WHERE id = {user_id} AND status = '{status}'"

# Secure - parameterized query
cursor.execute(
    "SELECT * FROM users WHERE id = %s AND status = %s",
    (user_id, status)
)
```

Why parameterized queries are the primary defense:

1. **They address the root cause.** SQL injection occurs because data and code are mixed in the same string. Parameterized queries eliminate this mixing by design.
2. **They are comprehensive.** Unlike input validation or WAF rules, which can be bypassed with creative encoding or obfuscation, parameterized queries prevent injection regardless of the payload content.
3. **They are simple to use.** Every major database driver and ORM supports them. The code is often shorter than vulnerable string concatenation.
4. **They handle edge cases.** They correctly handle data types, NULL values, and special characters without the developer needing to consider each case.

Limitations and caveats:

- Table names, column names, and SQL keywords cannot be parameterized. If dynamic table/column names are needed, use a strict allowlist.
- Some ORMs allow raw queries -- developers must be trained to always use parameterized interfaces.
- Stored procedures that build dynamic SQL internally can still be vulnerable.

```python
# ORM example (SQLAlchemy) - inherently parameterized
user = session.query(User).filter(User.id == user_id).first()

# ORM raw query - STILL must be parameterized
result = session.execute(
    text("SELECT * FROM users WHERE id = :id"),
    {"id": user_id}
)
```

---

### Q4. How do you prevent sensitive data exposure in application code?

**Answer:**

Sensitive data exposure occurs when applications fail to adequately protect information such as credentials, personal data, financial information, or health records. Prevention requires controls at multiple layers.

**Secrets management:** Never hardcode secrets (API keys, database passwords, encryption keys) in source code or configuration files. Use a secrets manager (AWS Secrets Manager, HashiCorp Vault, Azure Key Vault) that provides encrypted storage, access control, audit logging, and automatic rotation.

```python
# Wrong - hardcoded secret
API_KEY = "sk_live_abc123def456"

# Right - loaded from secrets manager at runtime
import boto3
client = boto3.client('secretsmanager')
API_KEY = client.get_secret_value(SecretId='prod/api-key')['SecretString']
```

**Data minimization:** Only collect and store data that is necessary for the business function. If you do not need a user's date of birth, do not collect it. Less data stored means less data that can be exposed.

**Encryption at rest:** Encrypt sensitive data in databases, file systems, and backups. Use envelope encryption (data key encrypts the data, master key encrypts the data key) for efficient key management.

**Encryption in transit:** Enforce TLS for all communications. Use TLS 1.2+ with strong cipher suites. Implement HSTS to prevent protocol downgrade attacks.

**Secure logging:** Ensure that sensitive data is not written to log files. Mask or redact PII, credentials, and tokens before logging. Use structured logging with explicit field selection rather than logging entire request/response objects.

```python
# Wrong - logs entire request including sensitive fields
logger.info(f"User registration: {request.json}")

# Right - log only non-sensitive fields
logger.info(f"User registration: username={request.json['username']}, email=REDACTED")
```

**Memory handling:** In languages with manual memory management, clear sensitive data from memory after use. Avoid storing secrets in strings (which may be interned or garbage-collected slowly) -- use byte arrays that can be explicitly zeroed.

---

### Q5. What is Content Security Policy (CSP) and how do you implement it effectively?

**Answer:**

Content Security Policy (CSP) is a browser security mechanism delivered via HTTP response header that controls which resources the browser is allowed to load for a given page. It is the most effective mitigation against XSS attacks because it can prevent the execution of injected scripts even when an XSS vulnerability exists.

A CSP header specifies approved sources for each type of resource:

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' https://cdn.example.com;
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https://images.example.com;
  connect-src 'self' https://api.example.com;
  font-src 'self' https://fonts.googleapis.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
  report-uri /csp-report;
```

Key directives:

- `default-src`: Fallback for any directive not explicitly set
- `script-src`: Controls which scripts can execute (most important for XSS prevention)
- `style-src`: Controls stylesheet sources
- `connect-src`: Controls which URLs the application can contact via XHR/Fetch
- `frame-ancestors`: Prevents clickjacking (replacement for X-Frame-Options)
- `report-uri` / `report-to`: Where the browser sends violation reports

Effective implementation strategy:

1. **Start with report-only mode:** Use `Content-Security-Policy-Report-Only` header to monitor violations without breaking functionality. Collect reports for several weeks.
2. **Eliminate inline scripts:** Move inline JavaScript to external files. Replace inline event handlers (`onclick`) with `addEventListener`. This is the hardest but most important step.
3. **Use nonces or hashes for necessary inline scripts:** If inline scripts cannot be eliminated, use CSP nonces (`script-src 'nonce-<random>'`) that change with each response.
4. **Progressively tighten:** Start with a permissive policy, identify all legitimate sources, and then restrict to only those sources.
5. **Monitor violations:** Continuously collect and analyze CSP violation reports to detect both policy gaps and potential attack attempts.

Common mistakes: using `'unsafe-inline'` and `'unsafe-eval'` in `script-src` defeats the purpose of CSP. Using wildcard sources (`*`) provides no meaningful protection.

---

### Q6. How do you handle file upload security?

**Answer:**

File upload functionality is a high-risk feature because it allows users to introduce arbitrary content into the application environment. Improperly handled file uploads can lead to remote code execution, XSS, denial of service, and data breaches.

Security controls for file uploads:

**File type validation:** Validate the file type using the file's magic bytes (file signature), not the file extension or MIME type header (both are attacker-controlled). Use a library that parses the file header to determine the actual type.

```python
import magic

def validate_file_type(file_content, allowed_types):
    mime = magic.from_buffer(file_content, mime=True)
    if mime not in allowed_types:
        raise ValueError(f"File type {mime} not allowed")
```

**File size limits:** Enforce maximum file size at the web server and application level to prevent denial of service.

**Filename sanitization:** Never use the original filename. Generate a random filename (UUID) and store the original name in metadata. This prevents path traversal attacks (`../../../etc/passwd`) and filename-based exploits.

**Storage isolation:** Store uploaded files outside the web root, on a separate domain, or in a cloud storage service (S3). Never store uploads in a directory served by the application server. Serve files through a proxy that sets appropriate headers:

```
Content-Disposition: attachment; filename="user_file.pdf"
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
```

**Antivirus scanning:** Scan uploaded files for malware using ClamAV or a cloud-based scanning service before making them available.

**Image processing:** For image uploads, re-encode the image using a server-side library. This strips any embedded scripts or EXIF data and ensures the file is a valid image.

**Access control:** Uploaded files should be subject to the same access control as any other resource. A file uploaded by User A should not be accessible to User B unless explicitly shared.

---

### Q7. What are the secure coding principles for error handling and exception management?

**Answer:**

Error handling is a frequently overlooked security concern. Improper error handling can leak sensitive information to attackers, create denial of service conditions, or leave the application in an insecure state.

**Never expose internal details in error responses.** Stack traces, database error messages, file paths, and framework versions help attackers understand the technology stack and identify potential attack vectors.

```python
# Insecure - leaks internal details
@app.errorhandler(500)
def handle_error(e):
    return {"error": str(e)}, 500
    # Returns: "error": "relation 'users' does not exist at character 15"

# Secure - generic message with correlation ID
@app.errorhandler(500)
def handle_error(e):
    error_id = generate_correlation_id()
    logger.error(f"Internal error {error_id}: {e}", exc_info=True)
    return {"error": "An internal error occurred", "error_id": error_id}, 500
```

**Use consistent error responses.** Different error messages for "user not found" vs. "wrong password" allow username enumeration. Authentication endpoints should return a generic "invalid credentials" message regardless of which field is wrong.

**Log errors with sufficient detail for investigation.** While error responses to the client should be generic, internal logs should capture the full stack trace, request context, and relevant variables. Use a correlation ID to link the client-facing error to the internal log entry.

**Handle all exceptions.** Unhandled exceptions may result in application crashes, resource leaks, or default error pages that expose framework details. Use global exception handlers and ensure every code path has appropriate error handling.

**Fail securely.** When an error occurs in a security-critical function (authentication, authorization, encryption), the application should deny access rather than fail open. If the authorization service is unreachable, the request should be denied, not allowed.

**Avoid catch-all exception handlers that silently swallow errors.** A bare `except: pass` in Python can hide security-relevant failures and make debugging impossible.

---

### Q8. How do you implement secure session management in a web application?

**Answer:**

Secure session management ensures that authenticated user sessions cannot be hijacked, forged, or abused. Sessions are a critical security boundary because they represent the transition from authentication to ongoing access.

**Session ID generation:** Use a cryptographically secure random number generator (CSPRNG) to generate session IDs. The session ID should be at least 128 bits of entropy. Never use predictable values (sequential IDs, timestamps, user IDs).

```python
import secrets
session_id = secrets.token_urlsafe(32)  # 256 bits of randomness
```

**Cookie security attributes:**

```
Set-Cookie: session=<id>; Secure; HttpOnly; SameSite=Strict; Path=/; Max-Age=3600; Domain=example.com
```

- `Secure`: Only sent over HTTPS
- `HttpOnly`: Not accessible via JavaScript (prevents XSS-based theft)
- `SameSite=Strict`: Not sent with cross-origin requests (CSRF prevention)
- `Path=/`: Scoped to the application path
- `Max-Age`: Defines cookie expiration

**Session lifecycle:**

1. Regenerate session ID after successful authentication (prevents session fixation)
2. Implement idle timeout (expire after 15-30 minutes of inactivity)
3. Implement absolute timeout (expire after 8-24 hours regardless of activity)
4. Invalidate session server-side on logout (do not just clear the cookie)
5. Invalidate all sessions on password change
6. Allow users to view and revoke active sessions

**Session storage:** Store session data server-side (in Redis, database, or memory cache). The session ID in the cookie is just a reference. Never store sensitive data in the cookie itself, even if encrypted.

**Concurrent session limits:** Consider limiting the number of active sessions per user. At minimum, alert users when a new session is created from an unusual location.

---

### Q9. What is the principle of secure defaults in application configuration?

**Answer:**

Secure defaults means that the default configuration of an application or framework should be secure without requiring the developer to take explicit action. Insecure features should require deliberate opt-in, while security features should be enabled by default.

Examples of secure defaults in frameworks:

- Django: CSRF protection is enabled by default. Templates auto-escape by default. The `SECRET_KEY` must be set before the application runs.
- React: JSX auto-escapes content by default. Using `dangerouslySetInnerHTML` is a deliberate opt-in with an explicit warning in the name.
- Spring Security: When added to a project, all endpoints require authentication by default. CSRF protection is enabled by default.
- PostgreSQL: Connections are rejected by default (require explicit `pg_hba.conf` entries).

When building applications and libraries, apply secure defaults:

```yaml
# Application configuration with secure defaults
server:
  tls:
    enabled: true                    # TLS on by default
    min_version: "1.2"               # Minimum TLS 1.2
    cipher_suites: ["strong_only"]   # No weak ciphers
  headers:
    hsts: true                       # HSTS on by default
    csp: "default-src 'self'"        # Restrictive CSP
    x_content_type_options: "nosniff"
  cors:
    allowed_origins: []              # No CORS by default (must be explicitly configured)
  rate_limiting:
    enabled: true                    # Rate limiting on by default
    requests_per_minute: 60
```

The principle extends to infrastructure. Cloud accounts should have security defaults enabled: encryption at rest, logging, private access. Tools like AWS Control Tower and Azure Blueprints establish secure default configurations for new accounts.

In interviews, discuss the tension between secure defaults and developer experience. The best approach is to make the secure path the easy path -- developers should have to work harder to be insecure than to be secure.

---

### Q10. How do you approach secure dependency management in a modern application?

**Answer:**

Modern applications rely on hundreds of third-party libraries, each of which can introduce vulnerabilities, licensing issues, or supply chain risks. Secure dependency management requires proactive practices throughout the development lifecycle.

**Lock files:** Always commit lock files (`package-lock.json`, `Pipfile.lock`, `go.sum`, `Cargo.lock`). Lock files pin exact dependency versions (including transitive dependencies) and include integrity hashes. This ensures reproducible builds and prevents dependency confusion attacks.

**Automated vulnerability scanning:** Integrate SCA tools into CI/CD:

```yaml
# GitHub Actions example
- name: Run Snyk security scan
  uses: snyk/actions/node@master
  with:
    args: --severity-threshold=high
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

**Dependency update policy:** Define a policy for how quickly security patches must be applied:

| Severity | Response Time | Process |
|---|---|---|
| Critical (CVSS 9.0+) | 24 hours | Emergency patch, out-of-band release |
| High (CVSS 7.0-8.9) | 1 week | Prioritized in current sprint |
| Medium (CVSS 4.0-6.9) | 1 month | Scheduled in next sprint |
| Low (CVSS 0.1-3.9) | 1 quarter | Included in regular update cycle |

**Private registry:** Use a private package registry (Artifactory, Verdaccio, AWS CodeArtifact) that proxies public registries. This provides caching, vulnerability scanning at ingestion, and protection against dependency confusion attacks (where an attacker publishes a malicious package with the same name as a private package).

**Minimal dependencies:** Before adding a dependency, evaluate whether the functionality justifies the ongoing security and maintenance burden. A small utility function may be better copied into the codebase (with attribution) than imported as a dependency with its own dependency tree.

**Review new dependencies:** Major new dependencies should go through a lightweight security review: check the maintainer reputation, review the dependency tree, look for known issues, and evaluate the project's security practices (vulnerability disclosure process, release signing).

See also: [OWASP Top Ten](owasp_top_ten.md) for A06: Vulnerable and Outdated Components.
