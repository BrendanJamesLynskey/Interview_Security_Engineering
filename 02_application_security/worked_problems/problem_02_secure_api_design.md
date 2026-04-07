# Problem 02: Secure API Design

## Problem Statement

You are designing a REST API for a healthcare appointment scheduling system. The API will be consumed by a web application, a mobile app, and third-party integrations. The system handles patient data (PHI), appointment scheduling, and provider calendars.

Design the API with security as a primary concern. Address authentication, authorization, data protection, and API-specific security controls. Provide the API specification for the core endpoints.

---

## Worked Solution

### Step 1: Define Security Requirements

Based on the healthcare context and PHI handling:

- HIPAA compliance is mandatory (audit logging, minimum necessary access, encryption)
- Authentication must support multiple client types (web, mobile, third-party)
- Authorization must enforce patient-provider relationships
- All data in transit must be encrypted (TLS 1.2+)
- All access to PHI must be logged
- Rate limiting must prevent abuse without impacting legitimate use

### Step 2: Authentication Architecture

Use OAuth 2.0 with OIDC for user authentication and client credentials for service-to-service communication.

```yaml
authentication:
  user_flows:
    web_app: authorization_code_with_pkce
    mobile_app: authorization_code_with_pkce
    third_party: authorization_code  # with client secret
    service_to_service: client_credentials

  token_configuration:
    access_token:
      format: JWT (signed with RS256)
      lifetime: 15 minutes
      claims: [sub, iss, aud, exp, iat, scope, roles, tenant_id]
    refresh_token:
      format: opaque
      lifetime: 8 hours
      rotation: true  # new refresh token on each use
      reuse_detection: true  # detect stolen refresh tokens

  mfa_requirements:
    providers: required  # doctors, nurses
    patients: optional_but_encouraged
    administrators: required
    third_party: n/a  # uses client credentials
```

### Step 3: Authorization Model

Implement RBAC with relationship-based access control for PHI:

```yaml
roles:
  patient:
    - read:own_appointments
    - create:own_appointments
    - read:own_medical_record
    - update:own_profile
  provider:
    - read:assigned_patient_records
    - read:own_schedule
    - update:own_schedule
    - create:appointments_for_assigned_patients
    - read:patient_appointments (for assigned patients only)
  scheduler:
    - create:appointments
    - read:provider_availability
    - read:patient_contact_info (limited fields)
  admin:
    - manage:users
    - manage:providers
    - read:audit_logs
    - manage:system_configuration
```

### Step 4: API Endpoint Design with Security Controls

```yaml
# Base URL: https://api.healthsched.example.com/v1

# --- Appointments ---

POST /appointments:
  description: Create a new appointment
  authentication: Bearer token (OAuth 2.0)
  authorization:
    - patient: can create for self only
    - scheduler: can create for any patient-provider pair
    - provider: can create for assigned patients only
  rate_limit: 10/minute per user
  request_body:
    patient_id: uuid (required)
    provider_id: uuid (required)
    datetime: ISO 8601 (required)
    duration_minutes: integer (required, min=15, max=120)
    type: enum [consultation, follow_up, procedure] (required)
    notes: string (optional, max=500)
  validations:
    - patient_id must match authenticated user (if patient role)
    - provider must have availability at requested datetime
    - appointment must be in the future
    - no double-booking for patient or provider
  response: 201 Created with appointment object (filtered by role)
  audit_log: true

GET /appointments/{appointment_id}:
  authentication: Bearer token
  authorization:
    - patient: own appointments only
    - provider: appointments where they are the provider
    - scheduler: all appointments (limited fields)
  response_filtering:
    patient_view: [id, provider_name, datetime, duration, type, status]
    provider_view: [id, patient_name, patient_id, datetime, duration, type, status, notes]
    scheduler_view: [id, patient_name, provider_name, datetime, duration, status]
  audit_log: true (PHI access)

# --- Patients ---

GET /patients/{patient_id}/medical-record:
  authentication: Bearer token
  authorization:
    - patient: own record only
    - provider: assigned patients only (active care relationship required)
  additional_controls:
    - step_up_auth: required for providers (re-authenticate within last 5 minutes)
    - break_the_glass: supported with reason and notification
  response_filtering:
    patient_view: [full record]
    provider_view: [filtered by care context - exclude psychiatric notes unless authorized]
  audit_log: true (enhanced - includes data categories accessed)

# --- Provider Availability ---

GET /providers/{provider_id}/availability:
  authentication: Bearer token
  authorization: any authenticated user
  rate_limit: 30/minute per user
  query_params:
    date_from: ISO 8601 date (required)
    date_to: ISO 8601 date (required, max 30 days from date_from)
  response: available time slots (no PHI)
  audit_log: false (no PHI involved)
```

### Step 5: Security Headers and Transport Configuration

```yaml
transport:
  tls:
    minimum_version: "1.2"
    preferred_version: "1.3"
    cipher_suites:
      - TLS_AES_256_GCM_SHA384
      - TLS_CHACHA20_POLY1305_SHA256
    hsts:
      max_age: 31536000
      include_subdomains: true
      preload: true

response_headers:
  Content-Security-Policy: "default-src 'none'; frame-ancestors 'none'"
  X-Content-Type-Options: "nosniff"
  X-Frame-Options: "DENY"
  Cache-Control: "no-store"  # PHI must not be cached
  Pragma: "no-cache"

cors:
  allowed_origins:
    - "https://app.healthsched.example.com"
    - "https://mobile.healthsched.example.com"
  allowed_methods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
  allowed_headers: ["Authorization", "Content-Type", "X-Request-ID"]
  expose_headers: ["X-RateLimit-Remaining", "X-Request-ID"]
  max_age: 3600
  credentials: false  # tokens sent in Authorization header, not cookies
```

### Step 6: Error Handling

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to access this resource.",
    "request_id": "req_abc123def456"
  }
}
```

Rules:
- Never include PHI in error messages
- Never expose internal implementation details (stack traces, SQL errors)
- Use consistent error format across all endpoints
- Include request ID for correlation with server-side logs
- Use appropriate HTTP status codes (400, 401, 403, 404, 429, 500)
- Return 404 (not 403) for resources the user should not know exist

### Step 7: Audit Logging Specification

Every PHI access generates an immutable audit record:

```json
{
  "timestamp": "2026-04-07T14:30:00.000Z",
  "request_id": "req_abc123def456",
  "event_type": "phi_access",
  "actor": {
    "user_id": "usr_provider_789",
    "role": "provider",
    "client_type": "web_app",
    "ip_address": "203.0.113.50"
  },
  "resource": {
    "type": "medical_record",
    "patient_id": "usr_patient_123",
    "data_categories": ["demographics", "medications", "lab_results"]
  },
  "action": "read",
  "authorization": {
    "decision": "allow",
    "policy": "provider_assigned_patient",
    "relationship": "attending_physician"
  },
  "break_the_glass": false
}
```

### Step 8: Third-Party Integration Security

For third-party integrations (e.g., lab systems, pharmacy systems):

- Issue client credentials with scoped permissions (e.g., `read:lab_results` only)
- Require IP allowlisting for API access
- Implement webhook signatures for outbound notifications
- Provide a sandbox environment with synthetic data for testing
- Enforce a Business Associate Agreement (BAA) as required by HIPAA
- Monitor third-party API usage patterns and alert on anomalies
