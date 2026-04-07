# Problem 02: Access Control Design

## Problem Statement

You are designing the access control system for a multi-tenant SaaS healthcare platform. The platform has the following requirements:

- **Tenants** are hospitals, each with their own patient data that must be strictly isolated.
- **User roles** within a tenant: Administrator, Doctor, Nurse, Lab Technician, Billing Staff, Patient (portal access).
- **Regulatory requirements:** HIPAA requires audit logging of all access to protected health information (PHI), minimum necessary access, and break-the-glass emergency access.
- **Cross-tenant scenarios:** A doctor may have privileges at multiple hospitals. A patient may be referred from one hospital to another, requiring limited data sharing.
- **Sensitive operations:** Prescribing medications, viewing psychiatric records, accessing VIP patient records, and exporting data require elevated controls.

Design an access control model that satisfies these requirements. Specify the authorization architecture, policy structure, and audit mechanisms.

---

## Worked Solution

### Step 1: Choose the Authorization Model

A pure RBAC model will not suffice due to the contextual requirements (multi-tenancy, cross-tenant scenarios, sensitivity-based access). We need a hybrid approach:

- **RBAC** for coarse-grained role assignment within each tenant
- **ABAC** for fine-grained, context-aware policy evaluation
- **PBAC** (centralized policy engine) for consistent policy enforcement across services

The recommended architecture uses Open Policy Agent (OPA) as the policy decision point, with each microservice acting as a policy enforcement point.

### Step 2: Define the Tenant Isolation Model

Tenant isolation is the foundational constraint. Every data access must be scoped to a tenant unless an explicit cross-tenant sharing policy exists.

```yaml
# Tenant isolation policy (Rego pseudocode)
default allow = false

allow {
    input.user.tenant_id == input.resource.tenant_id
    role_has_permission
}

# Cross-tenant exception
allow {
    input.user.tenant_id != input.resource.tenant_id
    cross_tenant_sharing_active
    input.resource.sharing_consent == true
}
```

Implementation: every database query includes a tenant ID filter. At the infrastructure level, use row-level security in PostgreSQL to enforce tenant isolation even if application logic has a bug.

```sql
CREATE POLICY tenant_isolation ON patient_records
    USING (tenant_id = current_setting('app.current_tenant')::uuid);
```

### Step 3: Define Roles and Permissions

| Role | Permissions | Restrictions |
|---|---|---|
| Administrator | Manage users, configure tenant settings, view audit logs | Cannot access patient clinical data |
| Doctor | Read/write patient records, prescribe medications, order tests | Scoped to assigned patients or department |
| Nurse | Read patient records, update vitals, administer medications | Cannot prescribe, limited to assigned unit |
| Lab Technician | Read lab orders, write lab results | Cannot access non-lab clinical data |
| Billing Staff | Read billing-relevant data, generate claims | Cannot access clinical notes or psychiatric records |
| Patient | Read own records, message providers, schedule appointments | Own data only |

### Step 4: Implement ABAC Policies for Sensitive Scenarios

**Minimum Necessary Access (HIPAA requirement):**

Doctors should only access records of patients in their care. Implement relationship-based access: a doctor can access a patient's records if there is an active care relationship (appointment, admission, or referral).

```json
{
  "policy": "doctor_patient_access",
  "conditions": {
    "subject.role": "doctor",
    "relationship.exists": true,
    "relationship.type": ["attending", "consulting", "referred"],
    "relationship.status": "active"
  },
  "effect": "allow"
}
```

**VIP/Psychiatric Record Protection:**

Records flagged as VIP or psychiatric require additional authorization. Only providers with explicit assignment and an additional role attribute can access these records.

```json
{
  "policy": "sensitive_record_access",
  "conditions": {
    "resource.sensitivity": ["vip", "psychiatric"],
    "subject.clearance": "sensitive_data_approved",
    "relationship.explicit_assignment": true
  },
  "effect": "allow",
  "obligations": ["alert_privacy_officer", "enhanced_audit_log"]
}
```

**Break-the-Glass (Emergency Access):**

In emergencies, a provider must be able to access any patient's records, overriding normal access controls. This is a HIPAA requirement. Implementation:

1. Provider selects "emergency access" and provides a reason
2. Access is granted immediately but with maximum audit visibility
3. A notification is sent to the Privacy Officer for review
4. The emergency access window expires after a configurable period (e.g., 4 hours)
5. All access during the emergency window is flagged for retrospective audit

```json
{
  "policy": "break_the_glass",
  "conditions": {
    "subject.role": ["doctor", "nurse"],
    "action.emergency_declared": true,
    "action.reason_provided": true
  },
  "effect": "allow",
  "obligations": [
    "notify_privacy_officer",
    "create_enhanced_audit_trail",
    "set_access_expiration_4h",
    "queue_retrospective_review"
  ]
}
```

### Step 5: Cross-Tenant Data Sharing

When a patient is referred from Hospital A to Hospital B:

1. Hospital A creates a sharing consent record signed by the patient
2. The consent specifies which data categories are shared (e.g., lab results and imaging, but not psychiatric notes)
3. Hospital B's providers can access the specified data through the cross-tenant sharing policy
4. The consent has an expiration date and can be revoked by the patient
5. All cross-tenant access is audit-logged with both tenant IDs

### Step 6: Step-Up Authentication for Sensitive Operations

Certain operations require step-up authentication:

| Operation | Required Auth Level | Step-Up Method |
|---|---|---|
| View patient records | Standard (password + MFA) | None |
| Prescribe controlled substances | High | Re-authenticate with MFA |
| Export patient data | High | Re-authenticate + manager approval |
| Break-the-glass access | High | Re-authenticate + provide reason |
| Admin: modify access policies | High | Re-authenticate + dual approval |

### Step 7: Audit Logging Architecture

Every access to PHI generates an immutable audit record:

```json
{
  "timestamp": "2026-04-07T14:30:00Z",
  "actor": {"user_id": "dr-smith", "role": "doctor", "tenant_id": "hospital-a"},
  "action": "read",
  "resource": {"type": "patient_record", "patient_id": "p-12345", "tenant_id": "hospital-a"},
  "context": {"ip": "10.0.1.50", "device_id": "workstation-42", "location": "emergency_dept"},
  "policy_decision": "allow",
  "policy_matched": "doctor_patient_access",
  "emergency_access": false
}
```

Audit logs are written to an append-only data store (e.g., AWS CloudWatch Logs with resource policies preventing deletion) and retained for a minimum of six years per HIPAA requirements.

### Step 8: Summary Architecture

```
[User Request] --> [API Gateway (AuthN)] --> [Service (PEP)]
                                                   |
                                              [OPA (PDP)] <-- [Policy Store (Git)]
                                                   |
                                             [Allow/Deny]
                                                   |
                                          [Audit Log (Immutable)]
```

The policy store is version-controlled in Git, with changes requiring security team review. OPA policies are deployed as sidecars alongside each service, ensuring low-latency policy evaluation.
