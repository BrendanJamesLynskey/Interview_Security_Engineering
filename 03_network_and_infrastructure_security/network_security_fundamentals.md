# Network Security Fundamentals

Network security is a core domain for security engineers. Understanding how network attacks work and how to defend against them at each layer of the network stack is essential for interviews.

---

### Q1. Explain the concept of network segmentation and why it is important for security.

**Answer:**

Network segmentation divides a network into smaller, isolated segments (subnets, VLANs, or microsegments), each with its own security controls. The primary purpose is to limit lateral movement: if an attacker compromises one system, segmentation prevents them from freely accessing other systems on the network.

In a flat (unsegmented) network, any compromised device can communicate with every other device. An attacker who gains access to a developer workstation can directly reach production databases, domain controllers, and sensitive file shares. Segmentation creates barriers that require the attacker to bypass additional controls at each boundary.

Common segmentation approaches:

- **VLAN-based segmentation:** Network switches assign ports to VLANs. Traffic between VLANs must pass through a router or firewall where access policies are enforced.
- **Subnet-based segmentation:** Different IP subnets with routing and firewall rules controlling inter-subnet traffic. Common in cloud environments (VPC subnets).
- **Microsegmentation:** Host-level or workload-level policies that control communication between individual workloads, regardless of network location. Implemented via software-defined networking (SDN) or host-based firewalls.

A typical segmentation design:

| Segment | Purpose | Access Policy |
|---|---|---|
| DMZ | Public-facing servers | Internet inbound (limited ports), backend services outbound |
| Application tier | Application servers | DMZ inbound, database tier outbound only |
| Database tier | Databases | Application tier inbound only, no internet access |
| Management | Admin access, monitoring | Restricted to authorized admin workstations |
| Corporate | Employee workstations | Internet outbound, limited access to production |

The critical interview point is that segmentation must be combined with monitoring. Segmentation prevents lateral movement, but you must also detect when an attacker attempts to cross segment boundaries (failed connection attempts, port scans).

---

### Q2. What is the difference between a firewall, an IDS, and an IPS?

**Answer:**

**Firewall:** A network device or software that enforces access control policies based on packet characteristics (source/destination IP, port, protocol) and connection state. Firewalls operate primarily at layers 3-4 (network/transport) and make allow/deny decisions. Next-generation firewalls (NGFWs) add layer 7 (application) awareness, inspecting traffic content and understanding application protocols.

Firewalls are preventive controls. They block unauthorized traffic based on predefined rules. A firewall rule might allow TCP traffic from the web tier to the database tier on port 5432 (PostgreSQL) and deny everything else.

**Intrusion Detection System (IDS):** A monitoring system that analyzes network traffic or system logs for signs of malicious activity or policy violations. An IDS generates alerts but does not take automatic action to block traffic. It operates in a passive, monitoring mode.

IDS detection methods:
- Signature-based: Matches traffic against known attack patterns (similar to antivirus signatures)
- Anomaly-based: Establishes a baseline of normal behavior and alerts on deviations
- Heuristic/behavioral: Identifies suspicious patterns that may indicate novel attacks

**Intrusion Prevention System (IPS):** An IPS has the same detection capabilities as an IDS but is deployed inline (traffic passes through it) and can automatically block or drop malicious traffic in real-time. An IPS is both a detection and a prevention control.

| Feature | Firewall | IDS | IPS |
|---|---|---|---|
| Deployment | Inline | Passive (tap/mirror) | Inline |
| Primary function | Access control | Detection and alerting | Detection and blocking |
| Decision basis | Rules (IP, port, protocol) | Signatures, anomalies | Signatures, anomalies |
| Latency impact | Minimal | None | Some |
| False positive risk | N/A | Alerts only | Can block legitimate traffic |

In practice, these functions are often combined. NGFWs include IPS capabilities, and cloud environments (AWS, Azure, GCP) provide managed equivalents through security groups, Network Firewall, GuardDuty (IDS-like), and WAF (application-layer IPS).

---

### Q3. How does a VPN work and what are the different types?

**Answer:**

A Virtual Private Network (VPN) creates an encrypted tunnel between two endpoints, allowing secure communication over an untrusted network (typically the internet). VPN traffic is encrypted and encapsulated, making it unreadable to anyone intercepting it in transit.

**Site-to-site VPN:** Connects two networks (e.g., two office locations or an office to a cloud VPC). Implemented using IPsec tunnels between gateway devices. All traffic between the two networks is encrypted transparently to end users.

**Remote access VPN:** Connects an individual device to a corporate network. The user runs a VPN client that establishes an encrypted tunnel to a VPN concentrator. Traditional remote access VPNs route all traffic through the corporate network (full tunnel) or only corporate-destined traffic (split tunnel).

**VPN protocols:**

- **IPsec:** The most common protocol for site-to-site VPNs. Operates at layer 3, providing encryption (ESP) and authentication (AH). Uses IKE (Internet Key Exchange) for key negotiation.
- **OpenVPN:** Open-source VPN solution using SSL/TLS for encryption. Operates over UDP or TCP. Flexible and widely supported.
- **WireGuard:** Modern VPN protocol with a minimal codebase, strong cryptography (ChaCha20, Curve25519), and high performance. Increasingly adopted for both remote access and site-to-site use cases.
- **SSL/TLS VPN:** Browser-based VPN that provides access to specific applications through a web portal. No client software required.

**Security considerations for VPNs:**

- VPNs protect data in transit but do not authenticate or authorize the user's actions after connection. A compromised VPN credential gives the attacker network-level access.
- Split tunneling reduces bandwidth on the corporate network but means corporate security controls do not inspect the user's internet traffic.
- VPN concentrators are high-value targets. Vulnerabilities in VPN appliances (e.g., CVEs in Pulse Secure, Fortinet, Citrix) have been exploited in major breaches.
- Zero trust architectures aim to replace VPNs with identity-aware proxies that provide application-level access rather than network-level access.

---

### Q4. What is DNS security and what are common DNS-based attacks?

**Answer:**

DNS is a critical infrastructure service that translates domain names to IP addresses. Because nearly all internet communication depends on DNS, it is both a high-value target and a common attack vector.

**DNS spoofing/cache poisoning:** An attacker inserts forged DNS records into a resolver's cache, causing the resolver to return a malicious IP address for a legitimate domain. Users attempting to visit `bank.com` are directed to the attacker's server. Mitigation: DNSSEC (DNS Security Extensions) provides cryptographic signing of DNS records, allowing resolvers to verify authenticity.

**DNS tunneling:** An attacker encodes data in DNS queries and responses to exfiltrate data or establish command-and-control channels through the DNS protocol. Because DNS traffic is often allowed through firewalls, it can bypass network security controls. Mitigation: monitor DNS query patterns for anomalies (long queries, high volume, unusual record types), use DNS firewalls.

**DNS amplification DDoS:** The attacker sends DNS queries with the victim's spoofed source IP to open DNS resolvers. The resolvers send large responses to the victim, amplifying the traffic volume. A small query can generate a response 50-100 times larger. Mitigation: disable open recursive resolvers, implement BCP38 (ingress filtering) to prevent IP spoofing.

**Domain hijacking:** An attacker gains control of a domain's DNS records by compromising the domain registrar account, exploiting weak authentication on DNS management interfaces, or social engineering the registrar's support staff. Mitigation: enable MFA on registrar accounts, use registry locks, monitor DNS records for unauthorized changes.

**DNS rebinding:** An attacker controls a domain's DNS and alternates between returning a public IP and a private IP (e.g., 127.0.0.1 or 192.168.1.1). This tricks the victim's browser into making requests to internal resources while believing it is communicating with the attacker's domain (bypassing same-origin policy). Mitigation: validate the Host header on internal services, block private IP addresses in DNS responses at the resolver level.

---

### Q5. Explain the concept of a DMZ (Demilitarized Zone) in network architecture.

**Answer:**

A DMZ is a network segment that sits between an organization's internal network and the internet. It hosts services that need to be accessible from the internet (web servers, mail servers, DNS servers, VPN concentrators) while isolating them from the internal network.

The DMZ architecture uses two firewall boundaries:

```
[Internet] --> [External Firewall] --> [DMZ] --> [Internal Firewall] --> [Internal Network]
```

The external firewall allows specific inbound traffic from the internet to DMZ services (e.g., HTTP/HTTPS to web servers). The internal firewall allows specific traffic from the DMZ to internal services (e.g., the web server can connect to an internal application server on a specific port).

Key DMZ design principles:

- DMZ servers should never initiate connections to the internal network. If the web server needs data from an internal database, use an application-tier proxy in the DMZ or allow only specific outbound connections from the DMZ.
- The internal firewall rules should be stricter than the external firewall rules. Even if a DMZ server is compromised, the attacker faces additional barriers to reach the internal network.
- DMZ servers should be hardened: minimal services, regular patching, no unnecessary software, limited administrative access.
- Monitor DMZ traffic in both directions. Outbound traffic from the DMZ to the internet may indicate compromise (data exfiltration, C2 communication).

In cloud environments, the DMZ concept maps to public subnets (with internet gateway access) and private subnets (no direct internet access). A load balancer in the public subnet forwards traffic to application instances in private subnets.

---

### Q6. What is ARP spoofing and how can it be prevented?

**Answer:**

ARP (Address Resolution Protocol) spoofing is a layer 2 attack where an attacker sends forged ARP messages on a local network, associating their MAC address with the IP address of another host (typically the default gateway). This causes traffic destined for the gateway to be sent to the attacker instead, enabling man-in-the-middle attacks.

The attack works because ARP has no authentication -- any device on the network can claim to own any IP address, and other devices will update their ARP tables accordingly.

Attack scenario:
1. Attacker sends gratuitous ARP replies claiming that the gateway IP (192.168.1.1) maps to the attacker's MAC address
2. Victim devices update their ARP cache with the attacker's MAC for the gateway IP
3. All traffic from victims intended for the gateway is sent to the attacker
4. The attacker forwards the traffic to the real gateway (remaining invisible) while inspecting or modifying it

Prevention:

- **Dynamic ARP Inspection (DAI):** A switch feature that validates ARP packets against the DHCP snooping binding table. Only ARP messages matching known IP-to-MAC bindings are forwarded.
- **Static ARP entries:** For critical systems (gateways, servers), configure static ARP entries that cannot be overwritten by spoofed ARP messages. Not scalable for large networks.
- **802.1X port authentication:** Authenticate devices before granting network access, reducing the likelihood of an attacker connecting to the network.
- **Encryption:** Use TLS/HTTPS for all communications. Even if ARP spoofing succeeds, the attacker cannot read or modify encrypted traffic (they can see metadata but not content).
- **VPN:** In untrusted network environments (public Wi-Fi), use a VPN so that all traffic is encrypted regardless of ARP table integrity.

---

### Q7. What is TLS and how does the TLS 1.3 handshake work?

**Answer:**

Transport Layer Security (TLS) is a cryptographic protocol that provides confidentiality, integrity, and authentication for network communications. It is the foundation of HTTPS and secures most modern internet traffic.

TLS 1.3 (RFC 8446) significantly simplified and improved the handshake compared to TLS 1.2:

**TLS 1.3 Handshake (1-RTT):**

1. **Client Hello:** The client sends supported cipher suites, key shares (Diffie-Hellman public values), and supported TLS versions. In TLS 1.3, the client speculatively includes key shares in the first message.

2. **Server Hello + Encrypted Extensions:** The server selects the cipher suite and key share, completes the key exchange, and sends its certificate and a certificate verify message (signature proving ownership of the private key). From this point, all communication is encrypted.

3. **Client Finished:** The client verifies the server's certificate and signature, sends a Finished message confirming the handshake. The client can begin sending application data.

Key improvements in TLS 1.3 over 1.2:

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake round trips | 2-RTT | 1-RTT (0-RTT with PSK) |
| Key exchange | RSA or DHE | DHE or ECDHE only |
| Cipher suites | Many (including weak) | Only 5 strong suites |
| Forward secrecy | Optional (DHE/ECDHE only) | Mandatory |
| RSA key transport | Supported | Removed |
| Compression | Supported | Removed (CRIME mitigation) |
| Renegotiation | Supported | Removed |

TLS 1.3 mandatory cipher suites use only AEAD (Authenticated Encryption with Associated Data) algorithms: AES-128-GCM, AES-256-GCM, and ChaCha20-Poly1305.

**0-RTT (Zero Round Trip Time):** TLS 1.3 supports 0-RTT resumption where clients can send data in the first message using a pre-shared key from a previous session. This reduces latency but introduces replay risk -- 0-RTT data can be replayed by an attacker. Therefore, 0-RTT should only be used for idempotent requests (GET, not POST).

---

### Q8. What are the key considerations for wireless network security?

**Answer:**

Wireless networks present unique security challenges because the medium (radio waves) cannot be physically contained. Anyone within range can potentially intercept or inject traffic.

**Encryption protocols:**

- **WEP (Wired Equivalent Privacy):** Completely broken. Uses RC4 with short IVs. Can be cracked in minutes. Never use.
- **WPA (Wi-Fi Protected Access):** Interim improvement using TKIP. Also considered insecure.
- **WPA2:** Uses AES-CCMP encryption. Secure when using strong passwords, but vulnerable to KRACK attacks (Key Reinstallation Attacks) -- patched in most implementations.
- **WPA3:** Current standard. Uses SAE (Simultaneous Authentication of Equals) for key exchange, providing forward secrecy and resistance to offline dictionary attacks. Mandatory for Wi-Fi 6 certification.

**Enterprise wireless security:**

- Use WPA3-Enterprise or WPA2-Enterprise with 802.1X authentication (RADIUS server). Each user authenticates with their own credentials rather than a shared password.
- Implement certificate-based authentication (EAP-TLS) for the strongest security.
- Deploy a wireless intrusion detection system (WIDS) to detect rogue access points and deauthentication attacks.
- Segment wireless networks from wired networks. Guest Wi-Fi should be on a completely separate network with no access to internal resources.

**Common wireless attacks:**

- **Evil twin:** An attacker sets up a rogue access point with the same SSID as a legitimate network. Users connect to the attacker's AP, allowing MitM attacks.
- **Deauthentication attacks:** An attacker sends forged deauth frames to disconnect users from the legitimate AP, forcing them to reconnect (potentially to an evil twin).
- **WPA2 PSK cracking:** Capturing the 4-way handshake and performing offline dictionary attacks against the pre-shared key.

---

### Q9. What is DDoS protection and what are the main mitigation strategies?

**Answer:**

Distributed Denial of Service (DDoS) attacks overwhelm a target with traffic from many sources, making the service unavailable to legitimate users. DDoS attacks operate at multiple layers:

**Volumetric attacks (Layer 3/4):** Flood the target with massive traffic volumes (UDP floods, ICMP floods, DNS amplification). Measured in Gbps or Mpps (millions of packets per second). Mitigation: absorb traffic using scrubbing services (Cloudflare, AWS Shield, Akamai) that have network capacity exceeding the attack volume.

**Protocol attacks (Layer 3/4):** Exploit weaknesses in network protocols to exhaust server or infrastructure resources (SYN floods, Ping of Death, Smurf attacks). Mitigation: SYN cookies, connection rate limiting, stateful firewall rules.

**Application layer attacks (Layer 7):** Send legitimate-looking HTTP requests that are expensive for the server to process (slowloris, HTTP floods targeting search or login endpoints). These are harder to detect because each request appears normal. Mitigation: rate limiting per client, CAPTCHA challenges, behavioral analysis, WAF rules.

Mitigation architecture:

```
[Attacker traffic + Legitimate traffic]
          |
    [DDoS scrubbing service / CDN]
          |  (clean traffic only)
    [Origin infrastructure]
```

Key strategies:

1. **Anycast routing:** Distribute traffic across multiple Points of Presence (PoPs) globally. Each PoP absorbs a portion of the attack traffic.
2. **Rate limiting:** Limit requests per IP, per session, or per geographic region.
3. **Geo-blocking:** If the service only serves specific regions, block traffic from regions where attackers are located.
4. **Auto-scaling:** For application-layer attacks, auto-scale backend infrastructure to absorb traffic spikes (though this increases cost).
5. **Incident runbook:** Pre-define escalation procedures, including engaging the DDoS mitigation provider, enabling aggressive rate limiting, and communicating with stakeholders.

---

### Q10. What is network access control (NAC) and how does 802.1X work?

**Answer:**

Network Access Control (NAC) is a security approach that restricts network access based on the identity and security posture of the connecting device. NAC ensures that only authorized, compliant devices can access the network.

IEEE 802.1X is the standard for port-based network access control. It defines three roles:

- **Supplicant:** The client device seeking network access. Runs 802.1X client software.
- **Authenticator:** The network switch or wireless access point that controls physical access. Acts as a gatekeeper.
- **Authentication server:** A RADIUS server that verifies credentials and returns authorization decisions.

The 802.1X authentication flow:

1. Device connects to a switch port or wireless AP
2. The port is in an unauthorized state -- only EAP (Extensible Authentication Protocol) traffic is allowed
3. The device sends its credentials (certificate, username/password, token) via EAP
4. The authenticator forwards the credentials to the RADIUS server
5. The RADIUS server verifies the credentials and returns Accept or Reject
6. If accepted, the port transitions to an authorized state, and the device is placed on the appropriate VLAN based on its identity and role
7. If rejected, the device remains isolated or is placed on a quarantine VLAN

EAP methods:

| Method | Authentication | Strength |
|---|---|---|
| EAP-TLS | Client and server certificates | Strongest (mutual certificate authentication) |
| PEAP | Server certificate + client password | Strong (common in enterprise) |
| EAP-TTLS | Server certificate + various inner methods | Strong |
| EAP-MD5 | Password hash | Weak (no mutual auth, vulnerable to MitM) |

NAC can also assess device posture (OS patch level, antivirus status, disk encryption) and place non-compliant devices on a remediation VLAN where they can only access update servers.

See also: [Cloud Security](cloud_security.md) for network security in cloud environments.
