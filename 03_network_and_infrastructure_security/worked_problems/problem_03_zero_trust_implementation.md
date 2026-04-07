# Problem 03: Zero Trust Implementation

## Problem Statement

A company with 2,000 employees across 5 offices and a significant remote workforce wants to transition from a VPN-based perimeter security model to a zero trust architecture. Currently, employees connect via VPN to access internal applications (intranet, HR system, CRM, engineering tools, production infrastructure). Design a phased zero trust implementation plan.

---

## Worked Solution

### Step 1: Assess Current State

**Current architecture:**
- Cisco AnyConnect VPN for all remote access
- All internal applications accessible once on the VPN (flat access)
- AD/LDAP for authentication with password-only (no MFA)
- Network-based access: if you are on the corporate network, you are trusted
- No device posture assessment
- Limited logging of application access

**Problems with current state:**
- VPN is a single point of failure and a high-value attack target
- Once on VPN, users can access everything (no segmentation)
- Compromised VPN credentials give full network access
- No visibility into who is accessing what
- No device trust verification
- Remote workers have same access as office workers on different risk profiles

### Step 2: Define Zero Trust Principles

1. Verify identity explicitly for every access request
2. Evaluate device trust and health before granting access
3. Grant least-privilege access to specific applications, not networks
4. Continuously monitor and adapt access decisions
5. Assume breach -- minimize blast radius through segmentation

### Step 3: Phased Implementation

**Phase 1: Identity Foundation (Months 1-3)**

Deploy a modern identity provider as the central control plane.

- Migrate from AD/LDAP authentication to a cloud IdP (Okta, Azure AD, or Google Workspace)
- Enforce MFA for all users (FIDO2 security keys for high-privilege users, authenticator apps for others)
- Implement SSO for all web applications using OIDC/SAML
- Enable risk-based authentication (challenge suspicious logins)
- Deploy conditional access policies based on user risk level

```yaml
conditional_access_policies:
  - name: require_mfa_always
    conditions:
      users: all
    controls:
      require_mfa: true

  - name: block_legacy_auth
    conditions:
      client_apps: [exchange_activesync, other_clients]
    controls:
      block: true

  - name: require_compliant_device_for_sensitive_apps
    conditions:
      applications: [hr_system, crm, production_tools]
      device_compliance: non_compliant
    controls:
      block: true
```

**Phase 2: Device Trust (Months 3-6)**

Establish device posture verification.

- Deploy MDM/UEM (Intune, Jamf, or Google Endpoint Verification) to all corporate devices
- Define device compliance requirements:
  - OS patched within 30 days of release
  - Disk encryption enabled
  - Screen lock configured
  - EDR agent installed and active
  - No jailbreak/root detection
- Integrate device posture with IdP conditional access
- Allow BYOD with limited access (web apps only, no sensitive data download)

| Device Status | Access Level |
|---|---|
| Corporate managed + compliant | Full access to all authorized applications |
| Corporate managed + non-compliant | Access to remediation portal only |
| BYOD + registered | Web access to low-sensitivity apps only |
| Unknown device | No access |

**Phase 3: Application-Level Access (Months 6-9)**

Replace VPN with an identity-aware proxy.

- Deploy a zero trust network access (ZTNA) solution (Zscaler Private Access, Cloudflare Access, or Google BeyondCorp Enterprise)
- Each application is published through the ZTNA proxy rather than being accessible on the network
- Access policies are per-application, per-user, considering identity, device posture, and context

```yaml
application_policies:
  - application: engineering_tools
    url: tools.internal.example.com
    allowed_groups: [engineering]
    required_device: corporate_managed_compliant
    required_auth_level: mfa
    allowed_locations: [us, eu]

  - application: hr_system
    url: hr.internal.example.com
    allowed_groups: [all_employees]
    required_device: any_registered
    required_auth_level: mfa
    session_duration: 8h

  - application: production_infrastructure
    url: prod.internal.example.com
    allowed_groups: [sre_team, security_team]
    required_device: corporate_managed_compliant
    required_auth_level: phishing_resistant_mfa
    required_justification: true
    session_duration: 4h
    allowed_time: business_hours_only
```

**Phase 4: Microsegmentation and Continuous Verification (Months 9-12)**

- Implement microsegmentation for server-to-server communication
- Deploy continuous trust evaluation (re-assess device posture and user risk throughout the session)
- Implement session recording for privileged access
- Decommission VPN (maintain as emergency backup for 3 months)
- Implement data loss prevention (DLP) policies integrated with the ZTNA solution

### Step 4: Monitoring and Analytics

```yaml
continuous_monitoring:
  signals:
    - user_behavior_analytics (unusual access patterns, time, volume)
    - device_posture_changes (EDR alerts, compliance drift)
    - authentication_events (impossible travel, credential stuffing)
    - network_anomalies (unusual data volumes, new connections)

  automated_responses:
    high_risk_user_detected:
      - require_step_up_authentication
      - restrict_to_read_only_access
      - alert_security_team

    compromised_device_detected:
      - revoke_all_sessions
      - quarantine_device
      - require_re_enrollment

    anomalous_data_access:
      - block_data_download
      - alert_data_protection_team
```

### Step 5: Success Metrics

| Metric | Before Zero Trust | Target |
|---|---|---|
| VPN-related support tickets/month | 150 | 0 (VPN decommissioned) |
| Mean time to detect compromised accounts | 30 days | 4 hours |
| Users with MFA | 15% | 100% |
| Applications behind identity-aware proxy | 0 | 100% |
| Device compliance rate | Unknown | 95%+ |
| Access decisions with device posture check | 0% | 100% |

### Step 6: Migration Risks and Mitigations

| Risk | Mitigation |
|---|---|
| User productivity disruption during migration | Parallel running of VPN and ZTNA during transition |
| Legacy applications that cannot integrate with OIDC | Use ZTNA agent-based access as a bridge |
| Resistance from users accustomed to VPN | Executive sponsorship, clear communication of benefits |
| Device enrollment gaps | Allow grace period with reduced access for unenrolled devices |
| Single IdP dependency | Configure IdP high availability, maintain break-glass access procedures |
