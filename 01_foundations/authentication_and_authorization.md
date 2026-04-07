# Authentication and Authorization

Authentication and authorization are among the most frequently discussed topics in security engineering interviews. Understanding the protocols, patterns, and pitfalls of identity and access management is essential.

---

### Q1. Explain OAuth 2.0. What problem does it solve and what are the main grant types?

**Answer:**

OAuth 2.0 is an authorization framework that enables a third-party application to obtain limited access to a web service on behalf of a resource owner without exposing the resource owner's credentials. It solves the password anti-pattern problem: before OAuth, users had to share their username and password with third-party apps to grant access to their data on another service.

The framework defines four roles: Resource Owner (the user), Client (the third-party application), Authorization Server (issues tokens), and Resource Server (hosts protected resources).

The main grant types are:

**Authorization Code Grant:** The most secure flow for server-side applications. The client redirects the user to the authorization server, the user authenticates and consents, the authorization server returns an authorization code to the client via redirect, and the client exchanges this code for an access token via a back-channel request. The access token never passes through the browser.

**Authorization Code with PKCE (Proof Key for Code Exchange):** An extension of the authorization code flow designed for public clients (mobile and single-page applications) that cannot securely store a client secret. The client generates a random code verifier, derives a code challenge, and the authorization server verifies the mapping during token exchange.

**Client Credentials Grant:** Used for machine-to-machine communication where no user is involved. The client authenticates directly with the authorization server using its client ID and secret, and receives an access token. Common in microservice-to-microservice authentication.

**Implicit Grant (deprecated):** Previously used for SPAs, this flow returned the access token directly in the URL fragment. It is now considered insecure because the token is exposed in the browser and should be replaced with Authorization Code with PKCE.

**Device Authorization Grant:** Used for devices with limited input capabilities (smart TVs, IoT). The device displays a code, the user enters it on a separate device, and the device polls for the token.

In interviews, emphasize that OAuth 2.0 is an authorization framework, not an authentication protocol. Authentication is handled by OpenID Connect, which is built on top of OAuth 2.0.

---

### Q2. What is OpenID Connect (OIDC) and how does it relate to OAuth 2.0?

**Answer:**

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0 that adds authentication capabilities. While OAuth 2.0 tells you what a user can access (authorization), OIDC tells you who the user is (authentication).

OIDC introduces the concept of an ID Token, which is a JWT containing claims about the authenticated user (such as subject identifier, name, email, and authentication time). The ID token is returned alongside the access token during the OAuth 2.0 authorization code flow.

Key OIDC concepts include:

- **ID Token:** A signed JWT containing user identity claims. The client validates the signature, issuer, audience, and expiration.
- **UserInfo Endpoint:** An OAuth 2.0 protected resource that returns claims about the authenticated user. Useful for obtaining additional profile information.
- **Discovery:** The `.well-known/openid-configuration` endpoint publishes the provider's configuration, including endpoints, supported scopes, and signing keys.
- **Standard Scopes:** `openid` (required), `profile`, `email`, `address`, `phone`.
- **Claims:** Pieces of information about the user (e.g., `sub`, `name`, `email`, `email_verified`).

The relationship between OIDC and OAuth 2.0 is that OIDC uses OAuth 2.0 flows for the transport mechanism but adds standardized identity semantics. When a client includes the `openid` scope in an authorization request, the authorization server returns an ID token in addition to the access token.

A common interview mistake is saying "we use OAuth for login." OAuth alone does not authenticate users -- it authorizes access. If you need to know who the user is, you need OIDC. Using a plain OAuth 2.0 access token as proof of identity is insecure because access tokens are opaque bearer tokens not intended for the client to interpret.

---

### Q3. How does SAML 2.0 work and when would you choose it over OIDC?

**Answer:**

Security Assertion Markup Language (SAML) 2.0 is an XML-based standard for exchanging authentication and authorization data between an Identity Provider (IdP) and a Service Provider (SP). It predates OAuth/OIDC and remains widely used in enterprise environments.

The SAML SSO flow (SP-Initiated):

1. A user attempts to access a Service Provider (e.g., a SaaS application).
2. The SP generates a SAML AuthnRequest and redirects the user's browser to the IdP.
3. The IdP authenticates the user (via its own login page).
4. The IdP generates a SAML Assertion (an XML document containing authentication statements and attribute statements), signs it with its private key, and sends it back to the SP via the user's browser (HTTP POST binding).
5. The SP validates the assertion's signature, checks conditions (audience, time validity), and creates a session for the user.

You would choose SAML over OIDC when:

- Integrating with enterprise IdPs that only support SAML (many legacy enterprise IdPs).
- The SP is a traditional web application (not a SPA or mobile app) where XML processing is not a concern.
- The organization has existing SAML infrastructure and federation agreements.

You would choose OIDC over SAML when:

- Building modern applications, especially SPAs and mobile apps, where JSON and JWTs are more natural than XML.
- You need a lightweight protocol with better developer experience.
- You need to support native mobile applications (SAML's browser-redirect flow is awkward on mobile).

In practice, many enterprise environments support both. Identity providers like Okta, Azure AD, and Ping Identity support SAML and OIDC simultaneously, allowing you to choose the protocol that best fits each application.

---

### Q4. What are the security considerations for JWT (JSON Web Token) implementation?

**Answer:**

JWTs are widely used for carrying authentication and authorization claims in modern applications. However, their misuse is a common source of vulnerabilities.

Key security considerations:

**Algorithm confusion attacks:** The JWT header specifies the signing algorithm. If the server accepts the `none` algorithm, an attacker can forge tokens without a signature. If the server accepts both HMAC (symmetric) and RSA (asymmetric) algorithms, an attacker can sign a token with the RSA public key using HMAC, and the server may verify it successfully. Mitigation: explicitly whitelist allowed algorithms in the verification code and never trust the `alg` header without validation.

```python
# Vulnerable - accepts any algorithm
jwt.decode(token, key)

# Secure - explicitly specify allowed algorithms
jwt.decode(token, key, algorithms=["RS256"])
```

**Token expiration and revocation:** JWTs are stateless, which means they cannot be revoked before expiration without additional infrastructure. Use short-lived access tokens (5-15 minutes) and longer-lived refresh tokens. Implement a token blacklist or use token introspection for sensitive operations.

**Sensitive data in payload:** JWT payloads are Base64URL encoded, not encrypted. Never store secrets, passwords, or sensitive PII in JWT claims unless you use JWE (JSON Web Encryption). Anyone who intercepts the token can decode the payload.

**Token storage:** In browsers, store tokens in memory or secure HTTP-only cookies -- not localStorage (vulnerable to XSS). For mobile applications, use platform secure storage (Keychain on iOS, Keystore on Android).

**Signature verification:** Always verify the token's signature before trusting its claims. Verify the issuer (`iss`), audience (`aud`), and expiration (`exp`) claims. Check the token has not been issued in the future (`iat`, `nbf`).

**Key management:** Rotate signing keys periodically. Publish public keys via a JWKS (JSON Web Key Set) endpoint. Use kid (key ID) headers to support key rotation without downtime.

---

### Q5. Explain multi-factor authentication (MFA). What are the different factor types and their relative strengths?

**Answer:**

Multi-factor authentication requires users to provide evidence from two or more different categories of authentication factors. The three traditional categories are:

- **Something you know:** Passwords, PINs, security questions. Weakest factor because it can be phished, guessed, or stolen from breached databases.
- **Something you have:** Hardware security keys (YubiKey), mobile authenticator apps (TOTP), smart cards, SMS codes. Stronger because the attacker needs physical or remote access to the device.
- **Something you are:** Biometrics -- fingerprints, facial recognition, iris scans, voice recognition. Difficult to forge but raises privacy concerns and cannot be changed if compromised.

Relative strengths of common MFA methods:

| Method | Phishing Resistant | Replay Resistant | Convenience | Notes |
|---|---|---|---|---|
| SMS OTP | No | Partially | High | Vulnerable to SIM swapping, SS7 attacks |
| TOTP (authenticator app) | No | Yes | Medium | Time-based, phishing still possible |
| Push notification | Partially | Yes | High | Vulnerable to MFA fatigue attacks |
| FIDO2/WebAuthn | Yes | Yes | High | Hardware-bound, origin-checked |
| Smart card/PIV | Yes | Yes | Low | Requires card reader infrastructure |

FIDO2/WebAuthn is considered the gold standard for MFA because the protocol cryptographically binds the authentication to the origin (website URL), making phishing impossible. The private key never leaves the authenticator device, and the protocol includes a challenge-response that prevents replay attacks.

In interviews, when discussing MFA, address the trade-off between security and user friction. MFA fatigue attacks (repeatedly sending push notifications until the user approves one) are a modern concern. Mitigations include number matching (the user must enter a number displayed on the login screen) and context display (showing location and device information in the push notification).

---

### Q6. Compare RBAC, ABAC, and PBAC authorization models.

**Answer:**

**Role-Based Access Control (RBAC)** assigns permissions to roles, and users are assigned to roles. A user's effective permissions are the union of all permissions granted by their assigned roles. RBAC is simple to understand and audit. However, it suffers from role explosion in complex organizations -- you may end up with hundreds of fine-grained roles that are difficult to manage.

```yaml
roles:
  editor:
    permissions: [read, write, update]
    resources: [articles, images]
  viewer:
    permissions: [read]
    resources: [articles, images]
```

**Attribute-Based Access Control (ABAC)** makes access decisions based on attributes of the subject (user), resource, action, and environment. Policies evaluate combinations of attributes at runtime. ABAC is highly flexible and can express complex rules like "allow access to medical records only during business hours, from a corporate device, by a doctor in the same department as the patient."

```json
{
  "effect": "allow",
  "condition": {
    "subject.department": "equals(resource.department)",
    "subject.role": "doctor",
    "environment.time": "between(08:00, 18:00)",
    "subject.device_trust": "corporate_managed"
  }
}
```

**Policy-Based Access Control (PBAC)** uses a centralized policy engine to evaluate access decisions. Tools like Open Policy Agent (OPA) allow you to write authorization policies in a declarative language (Rego) that can be version-controlled, tested, and deployed independently of application code.

```rego
allow {
    input.method == "GET"
    input.path == ["api", "v1", "reports"]
    input.user.roles[_] == "analyst"
}
```

| Criteria | RBAC | ABAC | PBAC |
|---|---|---|---|
| Complexity | Low | High | Medium |
| Flexibility | Low | High | High |
| Auditability | High | Medium | High |
| Best for | Simple hierarchies | Complex, contextual decisions | Microservices, decoupled policies |

In practice, many organizations use a hybrid: RBAC for coarse-grained access (which application can the user access?) and ABAC/PBAC for fine-grained access (which records within the application can the user see?).

---

### Q7. What is passwordless authentication and what are the main approaches?

**Answer:**

Passwordless authentication eliminates passwords entirely, relying on authentication factors that are more secure and often more convenient. The motivation is clear: passwords are the root cause of the majority of breaches (credential stuffing, phishing, password reuse).

The main passwordless approaches are:

**FIDO2/WebAuthn:** The user authenticates using a hardware security key or platform authenticator (TouchID, Windows Hello). The authenticator holds a private key bound to the origin. Authentication is a challenge-response where the authenticator signs a challenge from the server. The server verifies the signature using the registered public key. This is phishing-resistant, replay-resistant, and user-friendly.

**Magic links:** The user enters their email address, receives a link with a single-use token, and clicking the link authenticates them. Simple to implement but depends on email security. If the user's email is compromised, so is their authentication. The link should expire quickly (5-10 minutes) and be single-use.

**One-time passcodes (OTP):** The user receives a numeric code via email, SMS, or an authenticator app. Similar security profile to magic links. SMS-based OTP is vulnerable to SIM swapping and interception.

**Certificate-based authentication:** The user's device holds a client certificate that is presented during TLS handshake (mTLS). Common in enterprise and government environments. Requires PKI infrastructure and device management.

**Passkeys:** The evolution of FIDO2 for consumer use. Passkeys are discoverable credentials that can be synced across devices via cloud platforms (iCloud Keychain, Google Password Manager). They combine the security of FIDO2 with the convenience of not requiring a physical security key.

When discussing passwordless in interviews, address the transition challenges: account recovery without passwords, migration path for existing users, and support for edge cases where the primary authenticator is unavailable.

---

### Q8. What are the common vulnerabilities in session management?

**Answer:**

Session management is the process of maintaining state between a user's authentication event and their subsequent requests. Vulnerabilities in session management can allow attackers to hijack authenticated sessions.

**Session fixation:** The attacker sets a known session ID in the victim's browser (via URL parameter or a cross-site scripting attack). After the victim authenticates, the attacker uses the same session ID to access the authenticated session. Mitigation: always regenerate the session ID after successful authentication.

**Session hijacking:** The attacker steals a valid session token through network sniffing (if not using HTTPS), cross-site scripting (XSS), or malware. Mitigation: use HTTPS everywhere, set cookies with `Secure`, `HttpOnly`, and `SameSite` attributes, and implement session token rotation.

**Insufficient session expiration:** Sessions that never expire or have excessively long lifetimes increase the window of opportunity for attackers. Mitigation: implement absolute timeouts (maximum session lifetime regardless of activity) and idle timeouts (expire session after period of inactivity).

**Insecure session storage:** Storing session tokens in URL parameters, localStorage (vulnerable to XSS), or unencrypted cookies. Mitigation: use HTTP-only, Secure cookies with SameSite attribute.

**Missing session invalidation on logout:** The server does not invalidate the session token when the user logs out, allowing the token to be reused. Mitigation: destroy the server-side session on logout and clear the client-side cookie.

**Concurrent session control:** Not limiting the number of active sessions per user allows an attacker who obtains credentials to maintain access even after the user changes their password. Mitigation: track active sessions, allow users to view and revoke sessions, and invalidate all sessions on password change.

```
Set-Cookie: session_id=<random_value>; Secure; HttpOnly; SameSite=Strict; Path=/; Max-Age=3600
```

---

### Q9. How does capability-based access control work and where is it used?

**Answer:**

Capability-based access control (CapBAC) grants access through unforgeable tokens (capabilities) that encode the permissions themselves. Instead of checking "does this user have permission to access this resource?" the system checks "does this request include a valid capability for this resource?"

A capability is essentially a reference to a resource combined with a set of permissions. Possessing the capability is sufficient to exercise the permissions -- there is no separate access control list to consult. Capabilities are typically implemented as cryptographically signed tokens, URLs with embedded credentials, or object references in capability-secure operating systems.

Examples in practice:

- **Pre-signed URLs in cloud storage:** An S3 pre-signed URL encodes permission to access a specific object for a limited time. Anyone with the URL can access the object without separate authentication. The URL itself is the capability.
- **Macaroons:** Developed at Google, macaroons are bearer credentials that support contextual caveats (restrictions). A macaroon can be attenuated -- you can add caveats (e.g., "valid only for the next 5 minutes," "valid only from IP range X") without contacting the issuer.
- **API tokens with embedded scopes:** A JWT-based API token that encodes specific resource access is a form of capability.

Advantages of capability-based access control include natural support for the principle of least privilege (you mint capabilities with exactly the needed permissions), easy delegation (you can pass a capability to another entity), and simpler access control logic (check the capability rather than querying a central policy store).

Disadvantages include difficulty in revoking capabilities (bearer tokens are hard to recall once distributed), auditing challenges (who has which capabilities?), and the need for careful capability management to prevent uncontrolled delegation.

---

### Q10. What is step-up authentication and when should it be applied?

**Answer:**

Step-up authentication is a security pattern where the system requires additional authentication assurance when a user attempts a sensitive action, even if they are already authenticated. The user "steps up" from a lower assurance level to a higher one.

For example, a user logs in with a password and browses their account. When they attempt to change their email address, transfer money, or download sensitive data, the system prompts for an additional factor (biometric, OTP, or hardware key) before allowing the action.

Step-up authentication should be applied to:

- Financial transactions above a threshold
- Changes to authentication settings (password change, MFA enrollment)
- Access to highly sensitive data (PII exports, cryptographic keys)
- Administrative actions (role assignment, user deletion)
- Actions that are difficult to reverse (data deletion, account closure)

Implementation considerations:

The system must track the authentication assurance level of the current session. After step-up, the elevated assurance should have a short time-to-live (e.g., 5 minutes for financial transactions) after which the user must step up again. The step-up mechanism should be contextual -- the additional factor required may vary based on the sensitivity of the action.

```json
{
  "session": {
    "user": "alice",
    "auth_level": "standard",
    "auth_methods": ["password"],
    "auth_time": "2026-04-07T10:00:00Z"
  },
  "required_for_transfer": {
    "auth_level": "high",
    "required_methods": ["password", "webauthn"],
    "max_age_seconds": 300
  }
}
```

Step-up authentication balances security and usability by requiring strong authentication only when the risk warrants it, rather than imposing maximum friction on every interaction.

See also: [Security Principles](security_principles.md) for the foundational concepts of authentication versus authorization.
