# CKS Syllabus Breakdown (v1.34)

## Domain 1 — Cluster Setup (15%)

Securing the cluster infrastructure: NetworkPolicy, CIS Benchmark, Ingress TLS, GUI security.

### 1.1 — Use Network Policies to Restrict Cluster-Level Access

Once **any** NetworkPolicy selects a Pod, all traffic that isn't explicitly allowed is denied for that Pod.

**Approach:** apply a default deny first, then open each required flow.

!!! warning "Gotchas"
    - **Egress → allow DNS** (port 53 UDP/TCP), or name resolution breaks.
    - **One `-` = AND, separate `-` = OR:**

    ```yaml
    - namespaceSelector: {...}   # AND: ns AND pod
      podSelector: {...}

    - namespaceSelector: {...}   # OR: ns OR pod
    - podSelector: {...}
    ```

### 1.2 — Use CIS Benchmark to Review Component Security

- Authentication: Bạn là ai?
- Authorization: Bạn được phép làm gì?

**kube-bench** checks the cluster against CIS best practices.

```bash
kube-bench run --targets=master          # also: node, etcd
kube-bench run --targets=node
kube-bench run --targets=etcd

kube-bench run --targets=master --check=1.2.16   # one check
```

Read each FAIL → its **Remediation** text tells you exactly which file/flag to change.

**kube-apiserver** (`/etc/kubernetes/manifests/kube-apiserver.yaml`):

```bash
--anonymous-auth=false
--authorization-mode=Node,RBAC
--enable-admission-plugins=NodeRestriction
--profiling=false
--audit-policy-file=/etc/kubernetes/audit/policy.yaml
--audit-log-path=/var/log/kubernetes/audit/audit.log
```

**kubelet** (`/var/lib/kubelet/config.yaml`), then `systemctl restart kubelet`:

```yaml
authentication:
  anonymous: {enabled: false}
  webhook: {enabled: true}
authorization:
  mode: Webhook
readOnlyPort: 0
protectKernelDefaults: true
```

!!! warning "Gotchas"
    - `--insecure-port` was removed in v1.24. Adding it now crashes the apiserver.
    - Back up the manifest **outside** `manifests/` before editing, then wait with `watch crictl ps` for it to come back.

### 1.3 — Set Up Ingress with TLS

Pattern: **TLS Secret → reference it in `spec.tls`**.

```bash
# self-signed cert (the exam may pre-create it)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=app.example.com"

k create secret tls tls-secret --cert=tls.crt --key=tls.key -n <ns>
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts: [app.example.com]
    secretName: tls-secret
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: {name: my-service, port: {number: 80}}
```

!!! warning "Gotchas"
    - The Secret must be in the **same namespace** as the Ingress.
    - `tls.hosts` must match `rules.host`, and the CN/SAN of the cert.
    - Verify: `curl -k https://app.example.com --resolve app.example.com:443:<ingress-ip>`

### 1.4 — Protect Node Metadata and Endpoints

Cloud metadata API (`169.254.169.254`) can leak node credentials/tokens. Pods must not reach it → egress NetworkPolicy with `ipBlock.except`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: block-metadata
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except: [169.254.169.254/32]
```

| Range | Meaning |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private IP |
| `169.254.0.0/16` | Link-local (metadata lives here) |

!!! warning "Gotchas"
    - Policies are **additive** (union of allows). Another policy that allows egress to a broader range (e.g. `egress: [{}]`) re-opens the metadata IP.
    - With a `deny-all`, this policy opens egress to everything except metadata. Fine for this task, but it widens a strict setup.
    - Test from a Pod: `curl -m 3 169.254.169.254` should time out.

### 1.5 — Minimize Use of, and Access to, GUI Elements

Kubernetes Dashboard is an attack surface. Don't install it unless asked; if it exists, lock it down.

```bash
k get pods,svc -n kubernetes-dashboard                  # is it running?
k get clusterrolebinding -o wide | grep dashboard       # what can its SA do?
```

Check:

- Dashboard SA is **not** `cluster-admin`. Give it a minimal Role/ClusterRole.
- Service is `ClusterIP`, not `NodePort`/`LoadBalancer`. Reach it with `kubectl proxy` or port-forward.
- Access requires authentication (no `--enable-skip-login`, no `--authentication-mode=basic`).

!!! warning "Gotcha"
    A common fix is to delete the over-privileged ClusterRoleBinding: `k delete clusterrolebinding <name>`. Check what else uses that SA first.

### 1.6 — Verify Platform Binaries Before Deploying

Compare the binary's hash with the official checksum before using it.

```bash
curl -LO "https://dl.k8s.io/release/v1.34.0/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/v1.34.0/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check   # kubectl: OK
```

If the exam gives you a hash to compare (e.g. a sha512), just compute it and diff:

```bash
sha512sum kubectl            # compare with the expected value
```

!!! warning "Gotcha"
    Two spaces between hash and filename in the `echo` line. Mismatch → delete the binary and don't use it.

## Domain 2 — Cluster Hardening (15%)

RBAC, ServiceAccount security, keeping Kubernetes updated.

### 2.1 — Restrict Access to the Kubernetes API

```bash
curl -k https://localhost:6443/api/v1/pods     # anonymous → must be 401/403
grep -E "anonymous-auth|authorization-mode|enable-admission" /etc/kubernetes/manifests/kube-apiserver.yaml
```

- `--anonymous-auth=false`
- `--authorization-mode=Node,RBAC` (never `AlwaysAllow`)
- `--enable-admission-plugins=NodeRestriction`
- Prefer client certs / short-lived tokens; restrict network access to the API server (firewall).

### 2.2 — Use RBAC to Minimize Exposure

Least privilege: grant only what's needed.

```bash
k create role pod-reader --verb=get,list,watch --resource=pods -n dev
k create rolebinding read-pods --role=pod-reader --serviceaccount=dev:my-sa -n dev

k auth can-i list pods   -n dev --as=system:serviceaccount:dev:my-sa   # yes
k auth can-i delete pods -n dev --as=system:serviceaccount:dev:my-sa   # no
```

Audit for over-privileged accounts:

```bash
k get clusterrolebinding -o wide | grep cluster-admin                  # who is cluster-admin?
k auth can-i --list --as=system:serviceaccount:default:default         # what can this SA do?
```

!!! warning "Gotcha"
    Same ClusterRole, different scope: with a **RoleBinding** it applies only in that namespace, with a **ClusterRoleBinding** it applies cluster-wide.

### 2.3 — Exercise Caution Using ServiceAccounts

Tokens are auto-mounted into Pods by default. Turn it off unless the Pod really calls the API.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: secure-sa}
automountServiceAccountToken: false     # on the SA
---
# or on the Pod (Pod setting wins over the SA)
spec:
  serviceAccountName: secure-sa
  automountServiceAccountToken: false
```

```bash
k patch sa default -n <ns> -p '{"automountServiceAccountToken": false}'
k get rolebinding,clusterrolebinding -A -o wide | grep default         # default SA with bindings?
```

- Use a dedicated SA per workload, not `default`.
- Use short-lived tokens (`k create token <sa>`) instead of long-lived Secret tokens.

### 2.4 — Restrict Access to Kubernetes Dashboard

Same as 1.5: the Dashboard SA gets view-level permissions only, never `cluster-admin`, and no public exposure without authentication.

### 2.5 — Update Kubernetes Frequently

Upgrade to get CVE/security fixes. Mechanics are the same as CKA (`kubeadm upgrade`: control plane first, then workers). For CKS, know **why** you upgrade.
