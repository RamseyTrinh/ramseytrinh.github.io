# CKS — Checklist to GOAL

Study one topic each day, following the CKS exam domain weights (see [CKS](CKS.md)). Tick each box when completed.

!!! tip "How to use this checklist"
    CKS assumes everything from CKA. The three 20% domains (**Microservice Vulnerabilities**, **Supply Chain**, **Runtime Security**) make up 60% of the score, so they get the most days. Most CKS tasks require editing files on a node (kube-apiserver manifest, kubelet config, AppArmor/Falco files), so practise on a **kubeadm cluster with SSH access to the nodes**. A kind cluster isn't enough for this. Reserve one day at the end of each week for review, and repeat everything manually without referring to the documentation.

## Week 1 — Cluster Setup (15%) + Cluster Hardening (15%)

- [ ] Day 1: Set up a practice cluster with kubeadm (1 control plane + 1 worker) and install Falco, Trivy, kube-bench, and AppArmor utilities on the nodes
- [ ] Day 2: NetworkPolicy for security — default deny ingress/egress, allow DNS, block the cloud metadata endpoint `169.254.169.254` with `ipBlock.except`
- [ ] Day 3: **kube-bench** (CIS Benchmark) — run it against the control plane and workers, then fix the FAIL items in the kube-apiserver, kubelet, and etcd configuration
- [ ] Day 4: Ingress with TLS (create a TLS Secret and reference it in `spec.tls`); verify platform binaries with `sha512sum` against the official release
- [ ] Day 5: RBAC least privilege — find and remove overly broad Roles/ClusterRoles; ServiceAccounts with `automountServiceAccountToken: false`; avoid the `default` SA
- [ ] Day 6: Restrict API access — `--anonymous-auth=false`, `--authorization-mode=Node,RBAC`, `NodeRestriction` admission, remove NodePort exposure of the apiserver; kubeadm upgrade (control plane first, then workers)
- [ ] Day 7: Review week 1 + repeat everything manually (without documentation)

## Week 2 — System Hardening (10%) + Minimize Microservice Vulnerabilities (20%)

- [ ] Day 8: Host OS hardening — find and stop unneeded services (`systemctl`), listening ports (`ss -tlpn`), and packages; remove unnecessary users and permissions
- [ ] Day 9: **AppArmor** — write and load a profile with `apparmor_parser`, check it with `aa-status`, and attach it through `securityContext.appArmorProfile`
- [ ] Day 10: **seccomp** — `RuntimeDefault`, a `Localhost` profile under `/var/lib/kubelet/seccomp/`; enable the default seccomp profile in the kubelet
- [ ] Day 11: **Pod Security Admission** — the `privileged`/`baseline`/`restricted` levels and the `enforce`/`audit`/`warn` namespace labels; fix Pods so they pass `restricted`
- [ ] Day 12: `securityContext` hardening — `runAsNonRoot`, `runAsUser`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `privileged: false`
- [ ] Day 13: **Secrets** — `EncryptionConfiguration` (aescbc/secretbox) on kube-apiserver, re-encrypt existing Secrets, verify with `etcdctl get /registry/secrets/...`; **RuntimeClass** with gVisor (`runsc`)
- [ ] Day 14: Pod-to-Pod encryption with **Cilium** (WireGuard/IPsec); basic CiliumNetworkPolicy; review week 2 + repeat everything manually

## Week 3 — Supply Chain Security (20%)

- [ ] Day 15: Minimize base images — multi-stage builds, distroless/alpine, a non-root `USER`, no unnecessary package managers or shells; review Dockerfiles for security issues
- [ ] Day 16: **Trivy** — `trivy image --severity HIGH,CRITICAL`; find Pods running vulnerable images in a namespace and delete or fix them
- [ ] Day 17: **SBOM** — generate one with `bom generate` and `trivy image --format spdx-json` / `cyclonedx`; find a package/version in an SBOM
- [ ] Day 18: Static analysis — **kubesec** scan for manifests; manually review manifests for insecure fields (hostPath, hostNetwork, privileged)
- [ ] Day 19: Image admission — **ImagePolicyWebhook** (AdmissionConfiguration + kubeconfig, `defaultAllow: false`); allowlist registries; use image digests instead of tags
- [ ] Day 20: **ValidatingAdmissionPolicy** with CEL (e.g. reject images that are not from an allowed registry); basic OPA Gatekeeper (`ConstraintTemplate` + `Constraint`)
- [ ] Day 21: Review week 3 + repeat everything manually

## Week 4 — Monitoring, Logging & Runtime Security (20%) + Final Review

- [ ] Day 22: **Audit logging** — write a multi-rule audit `Policy` (levels `None`/`Metadata`/`Request`/`RequestResponse`; the first matching rule wins), enable it on kube-apiserver with flags + volumes, and read the log
- [ ] Day 23: **Falco** — read alerts (`journalctl -u falco`), find the rule matching an alert, override a rule in `falco_rules.local.yaml`, and change its output format
- [ ] Day 24: Runtime investigation — find the Pod/container behind a suspicious process (`crictl ps`, `crictl inspect`, `/proc`), then delete it or scale it to 0; make containers immutable (`readOnlyRootFilesystem`, `emptyDir` for writable paths)
- [ ] Day 25: Debug a broken kube-apiserver under time pressure — `crictl ps -a`, `crictl logs`, `/var/log/pods/`, `journalctl -u kubelet`; review audit + encryption at rest
- [ ] Day 26: Run **Killer.sh, attempt 1** (strict 120-minute limit) — record slow or incorrect areas for review
- [ ] Day 27: Review the weak areas identified by Killer.sh; repeat the questions you answered incorrectly from scratch
- [ ] Day 28: Speed practice — editing the kube-apiserver manifest, AppArmor, Falco, Trivy; make sure you know where each tool's documentation lives on the allowed sites
- [ ] Day 29: Run **Killer.sh, attempt 2** (recommended three days before the exam); aim to finish in two hours using a two-pass strategy
- [ ] Day 30: Light final review and rest; check the pre-exam tools checklist (kubectl context, aliases, vim configuration, SSH into nodes)

## Exam Day Checklist

### 1 Week Before

- [ ] Confirm your CKA certification is still valid on the exam date (it's a prerequisite)
- [ ] Schedule the exam — pick a time when you're sharpest
- [ ] Verify your CNCF account name matches your government ID EXACTLY
- [ ] Do Killer.sh session 2
- [ ] Review your weakest domain one more time
- [ ] Test your webcam, microphone, and internet — the PSI system check catches issues early

### 1 Day Before

- [ ] Clear your desk completely — nothing on it except laptop, keyboard, mouse
- [ ] Remove second monitors, disconnect external screens
- [ ] Switch to wired ethernet if possible
- [ ] Run through the first 60 seconds setup from memory one last time
- [ ] Don't cram new content — it won't stick
- [ ] Sleep.

### 30 Minutes Before

- [ ] Close every app except the PSI browser — it checks for background processes
- [ ] Go to the bathroom. You can't pause the exam.
- [ ] Have water ready in a clear bottle with no label
- [ ] Start PSI check-in 15 minutes early
- [ ] Show the proctor your desk, under your desk, and your walls

### During the Exam

- [ ] Type your aliases and vim config FIRST — before even reading question 1
- [ ] Switch context before every question, and `ssh` to the node the question names
- [ ] Back up any file before editing it: `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/` (NOT inside `manifests/`)
- [ ] After editing kube-apiserver, wait with `watch crictl ps` until it's back up before running `kubectl`
- [ ] If the apiserver doesn't come back, check `/var/log/pods/kube-system_kube-apiserver*` and `crictl logs`; restore the backup if you're stuck
- [ ] After changing kubelet config: `systemctl daemon-reload && systemctl restart kubelet`
- [ ] Flag anything that looks like it'll take >8 minutes. Come back after you've scored the easy points.
- [ ] Verify everything: `k get`, `k describe`, check the namespace, re-run the scan/check the question asked for
