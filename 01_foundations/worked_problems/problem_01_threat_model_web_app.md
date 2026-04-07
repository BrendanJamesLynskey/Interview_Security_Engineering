# Problem 01: Threat Model a Web Application

## Problem Statement

You are a security engineer at an e-commerce company. The development team is building a new customer-facing web application with the following architecture:

- **Frontend:** React single-page application served from a CDN
- **API Gateway:** AWS API Gateway with rate limiting
- **Backend:** Three microservices (User Service, Product Service, Order Service) running on AWS ECS
- **Database:** PostgreSQL RDS for user and order data, DynamoDB for product catalog
- **Authentication:** OIDC via Auth0 with JWT access tokens
- **Payment:** Integration with Stripe API for payment processing
- **Storage:** S3 for product images and user-uploaded content

Create a threat model for this application using STRIDE. Identify the top five threats and propose mitigations.

---

## Worked Solution

### Step 1: Draw the Data Flow Diagram

Identify components, data flows, data stores, and trust boundaries:

```
[Browser] --(HTTPS)--> [CDN] --(HTTPS)--> [API Gateway]
                                               |
                        [Auth0 IdP] <----------+
                                               |
                 +-----------------------------+------------------------------+
                 |                             |                              |
          [User Service]              [Product Service]              [Order Service]
                 |                             |                              |
          [PostgreSQL RDS]              [DynamoDB]                   [PostgreSQL RDS]
                                               |                              |
                                          [S3 Bucket]                  [Stripe API]
```

Trust boundaries:
- TB1: Internet to CDN/API Gateway (untrusted to semi-trusted)
- TB2: API Gateway to backend services (semi-trusted to trusted)
- TB3: Backend services to databases (trusted to data tier)
- TB4: Order Service to Stripe API (trusted to external)
- TB5: Browser to Auth0 (untrusted to external IdP)

### Step 2: Apply STRIDE to Each Component and Data Flow

**Spoofing:**
- An attacker forges or steals JWT tokens to impersonate users
- An attacker spoofs the Stripe webhook callback to inject fake payment confirmations
- An attacker registers with a disposable email to create fraudulent accounts

**Tampering:**
- An attacker modifies order data in transit between the frontend and API Gateway (e.g., changing the price of an item)
- An attacker tampers with product images uploaded to S3 to inject malicious content
- SQL injection against PostgreSQL to modify order records

**Repudiation:**
- A user places an order and later claims they did not, with insufficient audit logging to prove otherwise
- An administrator modifies user data without audit trail

**Information Disclosure:**
- API responses include excessive data (e.g., returning internal user IDs, other users' data)
- Error messages expose stack traces, database schema, or internal service details
- S3 bucket misconfiguration allows public access to user-uploaded content
- JWT tokens stored in localStorage are accessible via XSS

**Denial of Service:**
- An attacker overwhelms the API Gateway with requests, exhausting rate limits and affecting legitimate users
- A large file upload to S3 consumes bandwidth and storage
- An attacker creates thousands of pending orders to exhaust database connections

**Elevation of Privilege:**
- An attacker modifies the JWT claims (e.g., changing `role: user` to `role: admin`) due to insufficient signature verification
- IDOR (Insecure Direct Object Reference) allows a user to access another user's orders by changing the order ID in the URL
- An attacker exploits a vulnerability in one microservice to pivot to others in the same VPC

### Step 3: Prioritize Using DREAD

| Threat | D | R | E | A | D | Total | Priority |
|---|---|---|---|---|---|---|---|
| JWT token theft via XSS | 8 | 7 | 6 | 9 | 7 | 37 | Critical |
| IDOR on order data | 7 | 9 | 8 | 8 | 8 | 40 | Critical |
| Stripe webhook spoofing | 9 | 6 | 5 | 7 | 4 | 31 | High |
| S3 bucket misconfiguration | 8 | 9 | 9 | 9 | 7 | 42 | Critical |
| SQL injection on order service | 9 | 6 | 5 | 9 | 5 | 34 | High |

### Step 4: Define Mitigations for Top Five Threats

**1. S3 Bucket Misconfiguration (Score: 42)**
- Enable S3 Block Public Access at the account level
- Use pre-signed URLs with short expiration for user-uploaded content
- Implement S3 bucket policies that explicitly deny public access
- Enable AWS Config rules to detect and remediate public bucket configurations
- Separate product image buckets (public-read) from user upload buckets (private)

**2. IDOR on Order Data (Score: 40)**
- Implement authorization checks at the service layer: verify that the authenticated user owns the requested order
- Use UUIDs instead of sequential IDs to make enumeration harder (defense in depth, not primary control)
- Add integration tests that verify cross-user access is denied
- Implement object-level authorization middleware that applies consistently across all endpoints

**3. JWT Token Theft via XSS (Score: 37)**
- Store tokens in HTTP-only, Secure, SameSite=Strict cookies instead of localStorage
- Implement Content Security Policy (CSP) headers to prevent XSS
- Use short-lived access tokens (5 minutes) with refresh token rotation
- Sanitize all user-generated content before rendering

**4. SQL Injection on Order Service (Score: 34)**
- Use parameterized queries or an ORM for all database operations
- Implement input validation at the API Gateway and service layers
- Run the database with a least-privilege service account
- Enable database activity monitoring and alerting on anomalous queries

**5. Stripe Webhook Spoofing (Score: 31)**
- Verify Stripe webhook signatures using the signing secret
- Validate that the event data matches internal state (e.g., the order exists and the amount matches)
- Restrict webhook endpoint to Stripe's IP ranges as an additional control
- Implement idempotency to prevent replay attacks

### Step 5: Document Residual Risks

- Auth0 as a third-party IdP is a single point of failure; an Auth0 outage prevents all authentication
- Stripe integration introduces dependency on an external service for payment confirmation
- DDoS attacks at the CDN/API Gateway layer may require AWS Shield Advanced for adequate protection
