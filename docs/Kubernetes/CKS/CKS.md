# CKS — Certified Kubernetes Security Specialist

Tổng quan kỳ thi và checklist học 30 ngày để chuẩn bị thi chứng chỉ CKS, theo curriculum hiện hành (Kubernetes v1.35).

!!! warning "Điều kiện bắt buộc"
    Phải có chứng chỉ **CKA còn hiệu lực** tại thời điểm thi CKS. Nên thi CKS ngay sau CKA, khi kiến thức kubeadm, RBAC, NetworkPolicy còn mới.

## Thông tin kỳ thi

- **Thời lượng:** 2 giờ, thi online, có giám sát (proctored), dạng performance-based (khoảng 15-20 task làm trực tiếp trên terminal)
- **Điểm đậu:** 67%
- **Phiên bản Kubernetes:** v1.35 (kiểm tra lại trên trang Linux Foundation trước khi đăng ký)
- **Hiệu lực chứng chỉ:** 2 năm
- **Chi phí:** $445 (bao gồm 1 lượt thi lại)
- **Môi trường thi:** PSI Secure Browser, terminal Ubuntu Linux. Ngoài tài liệu Kubernetes (kubernetes.io/docs, kubernetes.io/blog, github.com/kubernetes), được mở thêm tài liệu của các tool bảo mật trong curriculum như Falco, Trivy, AppArmor, etcd, Cilium. Danh sách chính xác nằm trong mục *Resources Allowed* của trang chứng chỉ.
- **Copy/paste:** Ctrl+Shift+C/V trong terminal, Ctrl+C/V trong notepad
- **Simulator:** 2 lượt dùng Killer.sh (mỗi lượt 36 giờ truy cập)

!!! note "Khác biệt lớn nhất so với CKA"
    CKA chủ yếu là thao tác `kubectl`. CKS thì phần lớn thời gian nằm ở việc **sửa file trên node**: manifest static Pod của kube-apiserver, config kubelet, audit policy, AppArmor profile, rule Falco. Các tình huống thường gặp là sửa sai YAML làm apiserver không lên, hoặc quên restart kubelet hay reload profile.

## Domain & trọng số

| Domain | Trọng số |
|---|---|
| Minimize Microservice Vulnerabilities | 20% |
| Supply Chain Security | 20% |
| Monitoring, Logging and Runtime Security | 20% |
| Cluster Setup | 15% |
| Cluster Hardening | 15% |
| System Hardening | 10% |

### Nội dung chính từng domain

=== "Cluster Setup (15%)"

    - NetworkPolicy để giới hạn truy cập ở mức cluster (default deny, chặn truy cập metadata endpoint `169.254.169.254`)
    - Dùng **kube-bench** (CIS Benchmark) để rà soát cấu hình các component
    - Ingress có TLS
    - Bảo vệ metadata và endpoint của node
    - Xác minh binary của platform (so `sha512sum` với bản release chính thức)

=== "Cluster Hardening (15%)"

    - RBAC theo nguyên tắc least privilege
    - ServiceAccount: tắt `automountServiceAccountToken`, không dùng SA `default`
    - Hạn chế truy cập Kubernetes API: tắt anonymous auth, bỏ insecure port, `NodeRestriction` admission
    - Upgrade Kubernetes để tránh lỗ hổng (kubeadm upgrade)

=== "System Hardening (10%)"

    - Thu hẹp bề mặt tấn công của OS host: tắt service, gỡ package, đóng port không cần (`ss -tlpn`, `systemctl`)
    - Least privilege cho IAM và user trên node
    - Hạn chế truy cập mạng ra ngoài
    - Kernel hardening: **AppArmor** (load profile bằng `apparmor_parser`, gắn qua `securityContext.appArmorProfile`) và **seccomp** (`RuntimeDefault`, `Localhost`)

=== "Minimize Microservice Vulnerabilities (20%)"

    - **Pod Security Standards** và Pod Security Admission (label `pod-security.kubernetes.io/enforce` trên namespace)
    - `securityContext`: `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, drop capabilities
    - Quản lý Secret: encryption at rest (`EncryptionConfiguration`), đọc secret trực tiếp từ etcd để kiểm chứng
    - Sandbox runtime: **gVisor / Kata** qua `RuntimeClass`
    - **Pod-to-Pod encryption** (Cilium encryption, mTLS bằng service mesh)

=== "Supply Chain Security (20%)"

    - Giảm kích thước và attack surface của base image (multi-stage, distroless, non-root `USER`)
    - **SBOM**: tạo và đọc SBOM bằng `bom` hoặc `trivy`
    - Bảo mật supply chain: allowlist registry, ký và xác minh image, dùng digest thay vì tag
    - Phân tích tĩnh workload: **kubesec**, review Dockerfile và manifest
    - Scan lỗ hổng image bằng **Trivy**
    - Admission: ImagePolicyWebhook, ValidatingAdmissionPolicy

=== "Monitoring, Logging & Runtime Security (20%)"

    - Phân tích hành vi syscall/process bằng **Falco** (đọc alert, viết và sửa rule, đổi output format)
    - Phát hiện mối đe dọa trên host, container, network
    - Điều tra container bị xâm nhập: tìm Pod/process vi phạm, xoá hoặc scale về 0
    - Container bất biến (immutable): `readOnlyRootFilesystem`, không có shell
    - **Audit logging**: viết audit `Policy`, bật trên kube-apiserver (`--audit-policy-file`, `--audit-log-path`, mount volume)

## Những thay đổi gần đây trong curriculum cần lưu ý

- **PodSecurityPolicy đã bị xoá hoàn toàn**, thay bằng Pod Security Admission. Tài liệu cũ còn nhắc PSP thì bỏ qua.
- **Cilium**: Pod-to-Pod encryption (WireGuard/IPsec) và CiliumNetworkPolicy đã có trong curriculum.
- **SBOM**: tạo SBOM bằng `bom generate` hoặc `trivy image --format spdx-json`/`cyclonedx`.
- **AppArmor GA**: dùng field `securityContext.appArmorProfile`. Annotation `container.apparmor.security.beta.kubernetes.io/...` đã deprecated.
- **ValidatingAdmissionPolicy (GA)**: policy dựa trên CEL, có thể ra thi thay cho webhook.
- **OPA Gatekeeper** không còn được nhắc trực tiếp trong curriculum mới nhưng vẫn có thể gặp trong Killer.sh. Nên biết cấu trúc `ConstraintTemplate` + `Constraint`.

## 6 kỹ năng bắt buộc phải làm được trước khi thi

1. Sửa `/etc/kubernetes/manifests/kube-apiserver.yaml` (thêm flag, thêm `volumes`/`volumeMounts`) mà không làm chết apiserver, và biết debug khi nó chết: `crictl ps -a`, `crictl logs`, `/var/log/pods/`, `journalctl -u kubelet`
2. Bật **audit logging** với policy nhiều rule (thứ tự rule quan trọng, rule match đầu tiên thắng)
3. Bật **encryption at rest** cho Secret, re-encrypt secret cũ (`kubectl get secrets -A -o json | kubectl replace -f -`), rồi kiểm chứng bằng `etcdctl get`
4. Load **AppArmor** profile trên node và gắn vào Pod; dùng **seccomp** profile `Localhost`
5. Dùng **Falco**: tìm rule tương ứng với alert, sửa output, xác định Pod vi phạm
6. Scan image bằng **Trivy** để lọc ra image có CVE HIGH/CRITICAL, rồi xoá hoặc sửa workload dùng image đó

## Chiến thuật làm bài thi (two-pass)

- **Pass 1 (~80 phút):** làm tuần tự tất cả câu hỏi. Câu nào phải sửa kube-apiserver mà mất hơn 8 phút thì flag lại và bỏ qua.
- **Pass 2 (~40 phút):** quay lại các câu đã flag.
- **Backup trước khi sửa:** `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/kube-apiserver.yaml.bak`. Không lưu bản backup trong thư mục `manifests/`, vì kubelet sẽ tạo thêm một static Pod từ file đó.
- **Chờ apiserver khởi động lại:** sau khi sửa, chạy `watch crictl ps` cho đến khi container `kube-apiserver` lên lại rồi mới làm tiếp. Không dùng `kubectl` trong lúc chờ.
- **SSH đúng node:** mỗi câu thường yêu cầu `ssh` vào một node khác nhau. Làm xong nhớ `exit` về lại terminal gốc.

## Nguồn tham khảo

- [Trang chứng chỉ CKS — Linux Foundation Training](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
- [CKS Curriculum — CNCF](https://github.com/cncf/curriculum)
- [Kubernetes Documentation — Security](https://kubernetes.io/docs/concepts/security/)
- [Falco Documentation](https://falco.org/docs/)
- [Trivy Documentation](https://trivy.dev/)
- [AppArmor Documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation)
- [Cilium Documentation](https://docs.cilium.io/)
- [kube-bench](https://github.com/aquasecurity/kube-bench)

## Checklist học hằng ngày

Xem [CKS_Checklist](CKS_Checklist.md) — kế hoạch 30 ngày, mỗi ngày một chủ đề, để tick dần tiến độ.
