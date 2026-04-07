# Container and Kubernetes Security

Container and Kubernetes security is a rapidly growing area of focus in security engineering. Understanding the attack surface of containerized workloads and orchestration platforms is essential for modern security roles.

---

### Q1. What are the primary security concerns with containers?

**Answer:**

Containers introduce a unique attack surface that differs from traditional virtual machines. The primary concerns are:

**Shared kernel:** Containers share the host operating system kernel. A kernel vulnerability can allow a container to escape its isolation and access the host or other containers. Unlike VMs, which have separate kernels managed by a hypervisor, containers rely on kernel namespaces and cgroups for isolation -- a thinner boundary.

**Image security:** Container images may contain vulnerabilities in base OS packages, application dependencies, or hardcoded secrets. Images pulled from public registries (Docker Hub) may be malicious or unmaintained. A vulnerable base image propagates to every container built on it.

**Runtime security:** A running container may be compromised through application vulnerabilities. Without runtime monitoring, attackers can execute commands, establish reverse shells, or modify files within the container -- and potentially escape to the host.

**Supply chain risks:** The container build pipeline (Dockerfile, base images, build tools, registries) introduces supply chain attack vectors. A compromised base image or build tool can inject malicious code into production containers.

**Secrets management:** Containers need access to secrets (database credentials, API keys, certificates). Baking secrets into images, passing them as environment variables, or mounting them as volumes each have security trade-offs.

**Network exposure:** By default, containers on the same Docker network can communicate freely. Without network policies, a compromised container can reach any other container in the cluster.

---

### Q2. How do you secure container images?

**Answer:**

Container image security is a supply chain concern -- the security of your running containers depends on the security of the images they are built from.

**Use minimal base images:** Start from the smallest possible base image. Alpine Linux, distroless images (Google), or scratch (for statically compiled binaries) minimize the attack surface by reducing the number of packages that could contain vulnerabilities.

```dockerfile
# Instead of
FROM ubuntu:22.04

# Use
FROM python:3.11-slim
# Or for Go applications
FROM gcr.io/distroless/static-debian12
```

**Scan images for vulnerabilities:** Integrate image scanning into the CI/CD pipeline. Tools like Trivy, Grype, Snyk Container, and Amazon ECR scanning identify known CVEs in image layers.

```bash
# Scan with Trivy
trivy image --severity HIGH,CRITICAL myapp:latest
```

**Do not run as root:** Set a non-root user in the Dockerfile. Running as root inside a container increases the impact of container escape vulnerabilities.

```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

**No secrets in images:** Never include secrets in Dockerfiles or image layers. Even if you delete a file in a later layer, it remains in the image history. Use multi-stage builds and mount secrets at runtime.

```dockerfile
# Wrong - secret persists in image layers
COPY .env /app/.env
RUN source /app/.env && npm install
RUN rm /app/.env  # Still in layer history!

# Right - use build secrets (BuildKit)
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm install
```

**Sign images:** Use Docker Content Trust (Notary) or Sigstore/cosign to sign images and verify signatures before deployment. This prevents tampered images from being deployed.

**Use a private registry:** Host images in a private registry (ECR, GCR, Harbor) with access controls and vulnerability scanning. Avoid pulling images directly from Docker Hub in production.

**Pin image versions:** Use specific image digests rather than mutable tags. The `latest` tag can be overwritten with a different (potentially malicious) image.

```yaml
# Instead of
image: nginx:latest

# Use
image: nginx@sha256:abc123def456...
```

---

### Q3. What are Kubernetes Pod Security Standards and how do you enforce them?

**Answer:**

Pod Security Standards (PSS) define three security profiles for pods, ranging from permissive to restrictive:

**Privileged:** No restrictions. Used only for system-level workloads (kube-system namespace). Allows all capabilities, host namespaces, and privileged containers.

**Baseline:** Prevents known privilege escalation vectors. Restricts host namespaces, privileged containers, and dangerous capabilities. Allows most standard workloads to run.

**Restricted:** Heavily restricted. Requires running as non-root, dropping all capabilities, read-only root filesystem, and seccomp profiles. This is the target for most application workloads.

Enforcement mechanisms:

**Pod Security Admission (built-in since K8s 1.25):** A built-in admission controller that enforces PSS at the namespace level.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

**Example of a restricted pod spec:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: myapp@sha256:abc123...
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    resources:
      limits:
        cpu: "500m"
        memory: "256Mi"
      requests:
        cpu: "100m"
        memory: "128Mi"
```

**OPA Gatekeeper / Kyverno:** For more granular policies beyond PSS (e.g., requiring specific labels, restricting image registries, enforcing resource limits), use policy engines:

```yaml
# Kyverno policy: require images from private registry
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-private-registry
spec:
  validationFailureAction: Enforce
  rules:
  - name: validate-image-source
    match:
      any:
      - resources:
          kinds: ["Pod"]
    validate:
      message: "Images must come from the private registry"
      pattern:
        spec:
          containers:
          - image: "registry.internal.example.com/*"
```

---

### Q4. How do you implement network policies in Kubernetes?

**Answer:**

Kubernetes NetworkPolicies control pod-to-pod and pod-to-external traffic at the network layer. By default, all pods in a cluster can communicate with all other pods -- network policies implement microsegmentation.

**Default deny all traffic:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # Applies to all pods
  policyTypes:
  - Ingress
  - Egress
```

**Allow specific traffic:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-to-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: web-frontend
    ports:
    - protocol: TCP
      port: 8080
```

**Allow DNS resolution:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

Important considerations:

- Network policies require a CNI plugin that supports them (Calico, Cilium, Weave Net). The default kubenet CNI does not enforce network policies.
- Policies are additive -- if no policy selects a pod, all traffic is allowed. Once any policy selects a pod, only traffic matching the policy rules is allowed.
- Network policies operate at Layer 3/4 (IP and port). For Layer 7 policies (HTTP path, headers), use a service mesh (Istio, Linkerd) or Cilium.
- Always start with a default-deny policy and explicitly allow required traffic. This follows the principle of least privilege at the network level.

---

### Q5. What is Kubernetes RBAC and how do you configure it securely?

**Answer:**

Kubernetes RBAC (Role-Based Access Control) controls who can perform what actions on which Kubernetes resources. It is the primary authorization mechanism for the Kubernetes API server.

RBAC components:

- **Role/ClusterRole:** Defines a set of permissions (verbs on resources). A Role is namespace-scoped; a ClusterRole is cluster-wide.
- **RoleBinding/ClusterRoleBinding:** Associates a Role/ClusterRole with a subject (user, group, or service account).

```yaml
# Role: read-only access to pods in a namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]

---
# Bind the role to a specific user
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: production
subjects:
- kind: User
  name: developer@example.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Secure configuration practices:

**Least privilege service accounts:** Create dedicated service accounts for each workload. Do not use the `default` service account. Disable automatic token mounting when not needed.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: production
automountServiceAccountToken: false  # Do not mount unless needed
```

**Avoid cluster-admin:** The `cluster-admin` ClusterRole has unrestricted access. Limit its use to emergency access with strong audit logging. Create specific roles for specific administrative tasks.

**Restrict dangerous permissions:** Be cautious with verbs like `create`, `update`, `delete` on sensitive resources (secrets, roles, rolebindings, pods/exec, nodes). The ability to create pods in a namespace effectively grants access to all secrets in that namespace (via volume mounts).

**Audit RBAC configurations:** Regularly review who has access to what. Tools like `kubectl auth can-i --list` and rbac-lookup help audit effective permissions.

```bash
# Check what a service account can do
kubectl auth can-i --list --as=system:serviceaccount:production:myapp-sa
```

**Integrate with external identity:** Use an OIDC identity provider for user authentication to the Kubernetes API. This leverages existing identity management (SSO, MFA) rather than managing Kubernetes-specific credentials.

---

### Q6. How do you manage secrets in Kubernetes?

**Answer:**

Kubernetes Secrets store sensitive data (passwords, tokens, keys) and make them available to pods. However, default Kubernetes secrets have significant security limitations that must be addressed.

**Default limitations:**

- Secrets are stored in etcd in base64-encoded format (not encrypted by default)
- Any pod in a namespace can mount any secret in that namespace
- Anyone with `get` access to secrets can read all secrets in the namespace
- Secrets are passed to pods as environment variables or volume mounts in plaintext

**Encryption at rest:** Enable encryption at rest for etcd using an EncryptionConfiguration:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-encoded-key>
  - identity: {}
```

For managed Kubernetes (EKS, GKE, AKS), enable the cloud provider's envelope encryption (e.g., EKS with KMS).

**External secrets management:** Use external secrets managers instead of or in addition to native Kubernetes secrets:

- **AWS Secrets Manager / SSM Parameter Store** with the Secrets Store CSI Driver
- **HashiCorp Vault** with the Vault Agent Injector or CSI provider
- **External Secrets Operator** that syncs external secrets into Kubernetes secrets

```yaml
# External Secrets Operator example
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: app-secrets
  data:
  - secretKey: database-password
    remoteRef:
      key: prod/database
      property: password
```

**RBAC for secrets:** Restrict `get`, `list`, and `watch` permissions on secrets. Use namespace isolation to limit the blast radius. Avoid granting `watch` on secrets at the cluster level.

**Avoid environment variables for secrets:** Prefer volume mounts over environment variables because environment variables appear in pod specs, container inspection output, and may be logged by application crash handlers.

---

### Q7. What is a service mesh and how does it improve security?

**Answer:**

A service mesh is an infrastructure layer that handles service-to-service communication in a microservices architecture. It uses sidecar proxies (deployed alongside each service) to intercept and manage all network traffic between services.

Popular service meshes: Istio, Linkerd, Consul Connect.

Security improvements provided by a service mesh:

**Mutual TLS (mTLS):** The service mesh automatically encrypts and authenticates all inter-service traffic using mutual TLS. Each service gets a certificate issued by the mesh's built-in CA, and both sides of every connection verify each other's identity. This is transparent to the application code.

```yaml
# Istio PeerAuthentication - require mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

**Authorization policies:** Define fine-grained access control rules based on service identity, HTTP methods, paths, and headers:

```yaml
# Istio AuthorizationPolicy
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: api-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-server
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/production/sa/web-frontend"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/v1/*"]
```

**Observability:** The service mesh captures detailed metrics, traces, and logs for all inter-service communication. This provides visibility into traffic patterns, latency, and error rates -- useful for detecting anomalous behavior.

**Traffic control:** Rate limiting, circuit breaking, and retry policies are configured at the mesh level, providing consistent security controls across all services.

The trade-off is complexity and resource overhead. Each sidecar proxy consumes CPU and memory, and the mesh control plane adds operational burden.

---

### Q8. How do you secure the Kubernetes API server?

**Answer:**

The Kubernetes API server is the central management component. Compromising it grants control over the entire cluster.

**Authentication:** Configure the API server to use strong authentication methods:
- OIDC tokens (integrated with corporate identity provider)
- X.509 client certificates
- Service account tokens (for workloads)
- Disable anonymous authentication: `--anonymous-auth=false`

**Authorization:** Enable RBAC (the default in modern Kubernetes) and disable ABAC. Ensure the API server uses `--authorization-mode=Node,RBAC`.

**Admission controllers:** Enable admission controllers that enforce security policies:
- `PodSecurity` (Pod Security Standards)
- `NodeRestriction` (restricts kubelet API access)
- `ValidatingAdmissionWebhook` (for custom policies via OPA Gatekeeper)

**Network access:** The API server should not be publicly accessible. In cloud environments, use private endpoints:
- EKS: Enable private endpoint, disable public endpoint
- GKE: Enable private cluster with authorized networks
- AKS: Enable private cluster

**Audit logging:** Enable Kubernetes audit logging to record all API requests:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: RequestResponse
  resources:
  - group: ""
    resources: ["secrets", "configmaps"]
- level: Metadata
  resources:
  - group: ""
    resources: ["pods", "services"]
```

**etcd security:** Encrypt etcd data at rest, restrict network access to etcd (only the API server should connect), use TLS for etcd client and peer communication.

---

### Q9. What is container runtime security and how does it work?

**Answer:**

Container runtime security monitors and controls the behavior of running containers, detecting and preventing malicious activity that occurs after deployment.

Runtime security tools (Falco, Sysdig Secure, Aqua Security, Prisma Cloud) monitor system calls, network activity, and file system operations within containers.

**Syscall monitoring:** Every action a container takes (reading files, opening network connections, executing processes) involves system calls. Runtime security tools monitor these syscalls against expected behavior profiles and alert on anomalies.

Example Falco rules:

```yaml
# Detect shell spawned in container
- rule: Terminal shell in container
  desc: A shell was spawned in a container
  condition: >
    spawned_process and container and
    proc.name in (bash, sh, zsh, dash) and
    not proc.pname in (expected_parent_processes)
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name shell=%proc.name)
  priority: WARNING

# Detect sensitive file access
- rule: Read sensitive file in container
  desc: An attempt to read a sensitive file in a container
  condition: >
    open_read and container and
    fd.name in (/etc/shadow, /etc/passwd, /proc/self/environ)
  output: >
    Sensitive file read in container
    (file=%fd.name container=%container.name)
  priority: WARNING
```

**Network monitoring:** Detect unexpected network connections -- a container establishing a connection to a cryptocurrency mining pool, an unknown external IP, or an internal service it should not access.

**File integrity monitoring:** Detect modifications to critical files within the container. In containers with read-only root filesystems, any write attempt to the root filesystem is suspicious.

**Process allowlisting:** Define the expected processes for each container image. Alert when unexpected processes are executed (e.g., a web server container running `curl` or `wget`).

---

### Q10. How do you implement a secure CI/CD pipeline for container deployments?

**Answer:**

A secure CI/CD pipeline for containers must verify the integrity and security of every artifact from code commit to production deployment.

Pipeline stages and security controls:

```
[Code Commit] --> [Build] --> [Test] --> [Scan] --> [Sign] --> [Deploy] --> [Monitor]
```

**Code stage:**
- Branch protection: require PRs with approvals
- Pre-commit hooks: detect secrets, lint security rules
- SAST (Static Application Security Testing): scan code for vulnerabilities

**Build stage:**
- Use hardened, minimal base images from a trusted registry
- Pin base image versions by digest
- Multi-stage builds to minimize final image size
- No secrets in build context

**Test stage:**
- Unit tests for security-relevant logic (input validation, auth)
- Integration tests for access control (verify unauthorized access is denied)
- DAST (Dynamic Application Security Testing) against staging environment

**Scan stage:**
- Image vulnerability scanning (Trivy, Grype, Snyk)
- IaC scanning (Kubernetes manifests, Helm charts) with kubesec, Checkov
- License compliance scanning

```yaml
# GitHub Actions pipeline example
- name: Scan container image
  run: |
    trivy image --exit-code 1 --severity CRITICAL,HIGH $IMAGE_TAG

- name: Scan Kubernetes manifests
  run: |
    kubesec scan k8s/deployment.yaml
```

**Sign stage:**
- Sign images with cosign (Sigstore) or Notary
- Generate and sign SBOM (Software Bill of Materials)

**Deploy stage:**
- Admission controller verifies image signatures before allowing deployment
- Deploy to staging first with automated smoke tests
- Progressive rollout (canary or blue-green) with automatic rollback on anomalies
- GitOps: cluster state matches Git repository (ArgoCD, Flux)

**Monitor stage:**
- Runtime security monitoring (Falco)
- Resource consumption monitoring
- Audit logging
- Automated alerting on anomalies

See also: [Cloud Security](cloud_security.md) for cloud-native security controls that complement container security.
