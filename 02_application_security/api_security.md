# API Security

APIs are the backbone of modern applications and are increasingly targeted by attackers. Securing APIs requires understanding authentication, authorization, rate limiting, input validation, and architectural patterns specific to API-first designs.

---

### Q1. What are the key differences between securing a traditional web application and securing an API?

**Answer:**

While many security principles overlap, APIs present distinct challenges:

**No browser security controls.** Traditional web applications benefit from browser-enforced security features like same-origin policy, cookie attributes (HttpOnly, SameSite), and CSRF tokens. APIs consumed by mobile apps, CLIs, or other services do not have these protections.

**Machine-to-machine authentication.** APIs must handle both user-delegated access (OAuth tokens) and service-to-service authentication (API keys, mTLS, client credentials). Each pattern has different threat models.

**Structured data exposure.** APIs return structured data (JSON, XML) rather than rendered HTML. Developers may inadvertently expose more data than intended because APIs tend to return entire objects rather than curated views. An endpoint that returns a user object may include internal fields (password hashes, internal IDs, permission flags) alongside the intended response data.

**Discoverability.** APIs often expose documentation (Swagger/OpenAPI specs) that provides attackers with a complete map of available endpoints, parameters, and data models. While security through obscurity is not a control, unnecessary exposure of API documentation to unauthenticated users increases attack surface.

**Rate and resource consumption.** API endpoints that accept complex queries (GraphQL, search, analytics) can be abused to consume excessive resources. Traditional web applications have fewer opportunities for resource-based attacks.

**Versioning and backward compatibility.** API versioning can lead to older, less secure versions remaining accessible. Deprecated API versions may lack security controls present in newer versions.

These differences mean that API security requires explicit attention to authentication token management, per-endpoint authorization, response filtering, rate limiting, and resource consumption controls.

---

### Q2. How should API authentication be implemented? Compare API keys, OAuth 2.0, and mTLS.

**Answer:**

**API Keys** are simple shared secrets included in requests (typically as a header or query parameter). They identify the calling application but do not authenticate a specific user.

- Pros: Simple to implement and use, low overhead
- Cons: No user context, difficult to scope permissions, must be rotated manually, vulnerable to leakage (logs, code repositories, browser history if in URL)
- Best for: Public APIs with rate limiting, identifying applications rather than users

**OAuth 2.0** provides delegated authorization with token-based access. Access tokens (typically JWTs) carry claims about the authenticated user and their permissions.

- Pros: Fine-grained scopes, user context, time-limited tokens, industry standard, supports delegation
- Cons: Complex to implement correctly, requires token management infrastructure
- Best for: User-facing APIs, third-party integrations, mobile and web applications

**Mutual TLS (mTLS)** authenticates both the client and server using X.509 certificates during the TLS handshake.

- Pros: Strong cryptographic authentication, no tokens to steal, resistant to credential theft
- Cons: Complex certificate management, requires PKI infrastructure, not practical for browser-based clients
- Best for: Service-to-service communication, zero trust architectures, high-security environments

| Criteria | API Keys | OAuth 2.0 | mTLS |
|---|---|---|---|
| User identity | No | Yes | No (service identity) |
| Granular permissions | Limited | Yes (scopes/claims) | Limited |
| Token expiration | Manual rotation | Built-in | Certificate expiry |
| Complexity | Low | Medium-High | High |
| Phishing resistance | No | Partial | Yes |

In practice, many architectures combine approaches: mTLS between services for transport-level authentication, OAuth 2.0 tokens for user-level authorization, and API keys for rate limiting and application identification.

---

### Q3. How do you design and implement API rate limiting?

**Answer:**

Rate limiting controls the number of requests a client can make within a given time window. It protects against denial of service, brute force attacks, resource abuse, and scraping.

**Rate limiting strategies:**

- **Fixed window:** Count requests per client per time window (e.g., 100 requests per minute). Simple but allows burst at window boundaries (up to 200 requests in 2 seconds spanning two windows).
- **Sliding window:** Count requests in a rolling time window. More accurate than fixed window but slightly more complex.
- **Token bucket:** Clients accumulate tokens at a fixed rate. Each request consumes a token. Allows short bursts while enforcing long-term average rate.
- **Leaky bucket:** Requests are processed at a fixed rate. Excess requests queue and are processed later (or rejected if the queue is full).

**Implementation considerations:**

```yaml
# Rate limit configuration example
rate_limits:
  default:
    requests_per_minute: 60
    burst: 10
  authentication:
    requests_per_minute: 10  # Stricter for auth endpoints
    burst: 3
  search:
    requests_per_minute: 30
    burst: 5
  admin:
    requests_per_minute: 120  # Higher limits for admin APIs
```

**Identification:** Rate limits should be applied per API key, per user, per IP, or a combination. Using only IP-based limiting affects all users behind a shared NAT. Using only API-key-based limiting allows an attacker to generate multiple keys.

**Response headers:** Communicate rate limit status to clients:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1680892800
Retry-After: 30
```

**Response code:** Return `429 Too Many Requests` when the limit is exceeded.

**Distributed rate limiting:** In a multi-instance deployment, use a centralized counter (Redis) or a distributed algorithm to ensure consistent rate limiting across all instances. Without this, an attacker can send requests to different instances to bypass per-instance limits.

**Tiered limiting:** Apply different limits to different API tiers (free, standard, enterprise) and to different endpoints (authentication endpoints should have much stricter limits than read endpoints).

---

### Q4. What is the OWASP API Security Top 10 and how does it differ from the web application Top 10?

**Answer:**

The OWASP API Security Top 10 (2023) addresses security risks specific to APIs. While there is overlap with the web application Top 10, the API list focuses on risks unique to API architectures.

The 2023 API Security Top 10:

1. **API1: Broken Object Level Authorization (BOLA)** - The most common API vulnerability. APIs expose endpoints that handle object identifiers, and attackers manipulate these IDs to access other users' data. Equivalent to IDOR.

2. **API2: Broken Authentication** - Weak authentication mechanisms, missing token validation, or excessive token lifetimes.

3. **API3: Broken Object Property Level Authorization** - APIs expose all object properties when only some should be accessible. Includes excessive data exposure and mass assignment vulnerabilities.

4. **API4: Unrestricted Resource Consumption** - APIs do not limit the resources that can be consumed per request (complex queries, large response payloads, file uploads).

5. **API5: Broken Function Level Authorization** - Users can access administrative API functions by simply changing the HTTP method or endpoint path.

6. **API6: Unrestricted Access to Sensitive Business Flows** - APIs expose business flows (purchasing, commenting, booking) that can be automated and abused at scale.

7. **API7: Server Side Request Forgery** - The API fetches a remote resource without validating the user-supplied URL.

8. **API8: Security Misconfiguration** - Missing security headers, permissive CORS, verbose errors, unnecessary HTTP methods.

9. **API9: Improper Inventory Management** - Old, unpatched API versions remain accessible. Debugging endpoints are exposed in production.

10. **API10: Unsafe Consumption of APIs** - The application trusts data from third-party APIs without validation, treating external data as trusted.

The key difference from the web Top 10 is the emphasis on object-level authorization, resource consumption, and business logic abuse. APIs are more susceptible to these risks because they expose data and operations more directly than web applications.

---

### Q5. How do you secure a GraphQL API?

**Answer:**

GraphQL introduces unique security challenges because clients have significant control over the query structure and can request deeply nested or resource-intensive data.

**Query depth limiting:** GraphQL's nested query capability can be exploited to create extremely deep queries that consume server resources. Implement a maximum query depth.

```graphql
# Potentially malicious deep query
{
  user(id: 1) {
    friends {
      friends {
        friends {
          friends {
            name
          }
        }
      }
    }
  }
}
```

**Query complexity analysis:** Assign a cost to each field and resolver. Reject queries that exceed a maximum total cost. This prevents queries that request many expensive fields simultaneously.

**Rate limiting by query cost:** Instead of limiting by request count, limit by total query cost. A simple query costs 1 unit; a complex query with multiple joins costs 50 units. This prevents an attacker from exhausting resources with a few expensive queries.

**Disable introspection in production:** GraphQL's introspection feature allows clients to discover the entire schema. While useful in development, it should be disabled in production to reduce information exposure.

```javascript
const server = new ApolloServer({
  schema,
  introspection: process.env.NODE_ENV !== 'production',
});
```

**Field-level authorization:** Implement authorization at the resolver level, not just at the query level. A user may be authorized to query `User` objects but not the `email` or `salary` fields.

**Input validation:** Validate all query arguments with type checking, length limits, and format validation.

**Batch query limits:** Limit the number of queries that can be sent in a single HTTP request (query batching). Without this, an attacker can send thousands of queries in a single request, bypassing per-request rate limiting.

**Persisted queries:** In production, only allow pre-registered queries (persisted queries). Clients reference queries by hash rather than sending arbitrary query strings. This prevents ad-hoc queries and reduces the attack surface significantly.

---

### Q6. What is the difference between authentication and authorization in API gateways?

**Answer:**

API gateways serve as the entry point for API traffic and can handle both authentication and authorization, though they serve different purposes at this layer.

**Authentication at the gateway** verifies that the request comes from a known identity. The gateway validates API keys, verifies JWT signatures, checks OAuth token validity (via introspection or local validation), or terminates mTLS connections and extracts client certificate information. Authentication at the gateway eliminates the need for each backend service to implement its own authentication logic.

```yaml
# Kong API gateway authentication plugin
plugins:
  - name: jwt
    config:
      claims_to_verify:
        - exp
      key_claim_name: iss
      secret_is_base64: false
```

**Authorization at the gateway** makes coarse-grained access decisions based on the authenticated identity. The gateway can check whether the user's role or OAuth scope permits access to the requested endpoint and HTTP method. For example, a read-only scope should not have access to POST/PUT/DELETE methods.

However, fine-grained authorization (can this user access this specific resource?) typically cannot be handled at the gateway because it requires business context. The gateway does not know whether User A owns Order 1234. This authorization must be performed by the backend service.

A recommended pattern:

| Layer | Responsibility |
|---|---|
| API Gateway | Token validation, coarse authZ (scope/role to endpoint mapping), rate limiting, request logging |
| Service mesh / sidecar | mTLS between services, service-to-service authZ |
| Application service | Fine-grained authZ (object-level access control), business logic validation |
| Policy engine (OPA) | Centralized policy evaluation, called by gateway or service |

This layered approach follows defense in depth: even if the gateway is misconfigured, the backend service still enforces authorization.

---

### Q7. How do you prevent mass assignment vulnerabilities in APIs?

**Answer:**

Mass assignment occurs when an API accepts more parameters than intended and automatically maps them to internal data models. An attacker adds extra fields to a request to modify properties they should not have access to.

Example: a user profile update endpoint accepts JSON and maps it to the User model. The attacker includes `"role": "admin"` in the update request:

```json
// Intended request
{ "name": "Alice", "email": "alice@example.com" }

// Malicious request
{ "name": "Alice", "email": "alice@example.com", "role": "admin", "verified": true }
```

If the backend blindly maps all request fields to the model, the attacker escalates privileges.

Prevention strategies:

**Use explicit allowlists (DTOs/schemas):** Define exactly which fields are accepted for each endpoint. Never pass raw request data directly to the database model.

```python
# Vulnerable - maps all request fields to model
user.update(**request.json)

# Secure - explicit allowlist via schema
class UserUpdateSchema(BaseModel):
    name: str
    email: str
    # role and verified are NOT in the schema

validated = UserUpdateSchema(**request.json)
user.update(name=validated.name, email=validated.email)
```

**Separate read and write models:** The model returned by GET (which may include `role`, `created_at`, etc.) should be different from the model accepted by PUT/PATCH. Do not reuse the read model as the write model.

**Framework-specific protections:**
- Rails: `strong_parameters` (require explicit parameter whitelisting)
- Django REST Framework: Serializer field definitions
- Spring: `@JsonIgnore` on sensitive fields or dedicated DTO classes

**API documentation alignment:** Ensure the OpenAPI specification documents only the fields that are accepted, and validate requests against this specification.

---

### Q8. What are the best practices for API versioning from a security perspective?

**Answer:**

API versioning is a security concern because older API versions may lack security controls, contain known vulnerabilities, or expose deprecated functionality that is no longer monitored.

**Deprecation and sunset policy:** Define a clear lifecycle for API versions. When a new version is released, set a sunset date for the old version. Communicate the sunset timeline to consumers and enforce it by disabling old versions after the sunset date.

```
Sunset: Sat, 01 Jan 2027 00:00:00 GMT
Deprecation: true
Link: <https://api.example.com/v3/>; rel="successor-version"
```

**Security parity across versions:** When a security fix is applied to the current version, backport it to all supported versions. If backporting is not feasible, accelerate the sunset of the affected version.

**Monitoring all versions:** Ensure that security monitoring, logging, and alerting cover all active API versions. Attackers often target older versions specifically because they are less monitored.

**Authentication consistency:** All API versions should use the same authentication mechanism. If v1 uses API keys and v2 uses OAuth, ensure v1 is migrated or sunset before the API key system is decommissioned.

**Version identification in logs:** Include the API version in all log entries to enable version-specific analysis and anomaly detection.

**Inventory management:** Maintain an inventory of all deployed API versions, their endpoints, and their security posture. This directly addresses OWASP API9 (Improper Inventory Management).

```yaml
api_inventory:
  - version: v1
    status: deprecated
    sunset_date: 2026-06-01
    security_review: 2025-01-15
    known_issues: ["missing rate limiting on search"]
  - version: v2
    status: current
    security_review: 2026-03-01
    known_issues: []
```

---

### Q9. How do you protect APIs against business logic abuse?

**Answer:**

Business logic abuse exploits the intended functionality of an API in unintended ways. Unlike technical vulnerabilities (injection, XSS), business logic attacks use the API as designed but at a scale or in a sequence that causes harm.

Examples:

- **Inventory hoarding:** An attacker adds all items to their cart to prevent other customers from purchasing, without completing the purchase.
- **Coupon abuse:** An attacker applies a coupon code thousands of times using automation.
- **Review manipulation:** An attacker creates fake accounts to post positive or negative reviews.
- **Price manipulation:** An attacker exploits a race condition between pricing and order placement.
- **Credential stuffing:** Using lists of stolen credentials to attempt login at scale.

Protection strategies:

**Rate limiting by business operation:** Limit not just requests per second but business operations per time period (e.g., maximum 3 purchase attempts per minute, maximum 1 review per product per day).

**Behavioral analysis:** Monitor for automated behavior patterns (consistent request timing, missing mouse/keyboard events for web clients, sequential data access patterns).

**CAPTCHA and proof-of-work challenges:** For sensitive operations, require human verification or computational proof of work.

**Account age and reputation:** New accounts may have restricted access to certain operations (e.g., cannot post reviews until 7 days after account creation).

**Transaction velocity limits:** Limit the rate and volume of financial transactions. A user transferring to 50 different recipients in one hour is anomalous.

**Idempotency keys:** Require clients to submit unique idempotency keys for state-changing operations. This prevents accidental and malicious duplicate submissions.

```python
@app.route('/api/orders', methods=['POST'])
def create_order():
    idempotency_key = request.headers.get('Idempotency-Key')
    if not idempotency_key:
        return {"error": "Idempotency-Key header required"}, 400
    existing = db.orders.find_one({'idempotency_key': idempotency_key})
    if existing:
        return existing, 200  # Return the existing order
    # Process new order...
```

---

### Q10. What is API gateway security and what functions should the gateway handle?

**Answer:**

An API gateway is a reverse proxy that sits between clients and backend services, providing a centralized point for cross-cutting security concerns. It simplifies security management by consolidating controls that would otherwise be duplicated across every service.

Security functions the gateway should handle:

**Authentication and token validation:** Verify API keys, validate JWTs (signature, expiration, audience, issuer), and perform OAuth token introspection. This removes authentication logic from backend services.

**TLS termination:** Handle HTTPS connections from clients and optionally re-encrypt traffic to backend services. This centralizes certificate management.

**Rate limiting and throttling:** Enforce per-client, per-endpoint, and global rate limits. Protect backend services from traffic spikes and abuse.

**Request validation:** Validate request schema against the OpenAPI specification. Reject malformed requests before they reach backend services.

**IP allowlisting/denylisting:** Block requests from known malicious IPs or restrict access to trusted IP ranges.

**Request/response transformation:** Strip sensitive headers from responses, add security headers, redact sensitive fields from logs.

**WAF integration:** Apply web application firewall rules to detect and block common attack patterns (SQL injection, XSS, path traversal).

**Logging and observability:** Log all API requests with correlation IDs, client identity, and response codes for security monitoring.

```yaml
# Example API gateway security configuration (Kong)
services:
  - name: user-service
    url: http://user-service:8080
    routes:
      - paths: ["/api/v2/users"]
    plugins:
      - name: jwt
      - name: rate-limiting
        config:
          minute: 60
      - name: request-size-limiting
        config:
          allowed_payload_size: 1  # 1 MB
      - name: cors
        config:
          origins: ["https://app.example.com"]
          methods: ["GET", "POST", "PUT", "DELETE"]
          headers: ["Authorization", "Content-Type"]
      - name: ip-restriction
        config:
          deny: ["192.168.1.0/24"]
```

The gateway should NOT handle fine-grained authorization (which requires business context) or data-level access control. These must remain in the backend services.

See also: [Network Security Fundamentals](../03_network_and_infrastructure_security/network_security_fundamentals.md) for network-level API protection.
