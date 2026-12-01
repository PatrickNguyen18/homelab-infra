# Zero-Trust Homelab & CIS-Hardened Kubernetes DevSecOps Platform

[![OS](https://img.shields.io/badge/OS-Ubuntu_LTS-E95420?logo=ubuntu&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Containers-19%2B_Services-2496ED?logo=docker&logoColor=white)](#)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-K3s_v1.37-326CE5?logo=kubernetes&logoColor=white)](#)
[![GitOps](https://img.shields.io/badge/GitOps-FluxCD-5468FF?logo=flux&logoColor=white)](#)
[![CIS Benchmark](https://img.shields.io/badge/CIS_Benchmark-84_PASS_%7C_0_FAIL-2ea44f?logo=checkmarx&logoColor=white)](#41-cis-kubernetes-benchmark-hardening-kube-bench)
[![Secrets](https://img.shields.io/badge/Secrets-SOPS_%2B_Age_(AES256--GCM)-ffb000?logo=mozilla&logoColor=white)](#42-end-to-end-secret-encryption-in-git--at-rest)
[![Runtime Security](https://img.shields.io/badge/Runtime_eBPF-Falco_%2B_Kyverno_CEL-00aec7)](#43-policy-as-code--zero-trust-network-isolation)

> **Infrastructure-as-Code (IaC) & GitOps monorepo** powering my 24/7 self-hosted Linux server and isolated Kubernetes (`K3s`) security lab — built with a **Defense-in-Depth** and **Shift-Left DevSecOps** architecture.

---

## 👋 About Me & Why I Built This

Hi, I'm **Phuc Thanh Nguyen** — an **Information Assurance (Cybersecurity)** undergraduate at **FPT University** (GPA 3.5/4.0, Cisco **CCNA** & **CyberOps Associate** certified).

Instead of stopping at textbook labs, I built and operate this bare-metal homelab to solve real production infrastructure problems end-to-end:
- How do you expose self-hosted apps **without opening router ports** or trusting flat LAN networks?
- How do you enforce **zero plaintext secrets in Git** while keeping deployments 100% automated?
- How do you take a vanilla Kubernetes cluster, audit it against the **CIS Benchmark**, remediate every failure to **0 FAIL**, and combine **Admission Control (Prevent)** with **eBPF Kernel Monitoring (Detect)**?

---

## 🏗️ System Architecture

The platform is segmented into **two isolated environments** on a single bare-metal Ubuntu host (Intel Core i5-10400F, 16 GB RAM, NVIDIA GTX 1050 Ti, NVMe + ext4 storage):
1. **Production Docker Environment** — 19+ daily-driver & security services (`Traefik v3`, `Authelia SSO/2FA`, `CrowdSec IPS`, `Forgejo`, `Woodpecker CI`, `Vaultwarden`, `Immich` w/ GPU, `Backrest/Restic`, `Beszel`).
2. **Isolated KVM/Multipass Kubernetes (`K3s`) Security Lab** — sandboxed at the hypervisor and `nftables` firewall layers (`mpqemubr*` blocked from home LAN `192.168.1.0/24`) for GitOps, Policy-as-Code, CIS hardening, and runtime threat detection drills.

```mermaid
flowchart TB
    subgraph Access["Zero-Trust Edge & Access"]
        CF["Cloudflare Tunnel + Access"]
        TS["Tailscale (WireGuard VPN)"]
        NFT["Stateful Host Firewall (nftables policy drop)"]
    end

    subgraph Prod["Layer 1 & 2: Production Docker + Shift-Left CI/CD"]
        TR["Traefik v3 + CrowdSec IPS + Authelia (SSO/2FA)"]
        FG["Forgejo Git (Push-Mirrored to GitHub)"]
        WP["Woodpecker CI<br/>Gitleaks -> Trivy IaC -> SOPS Deploy"]
        APPS["Isolated Bridge Services<br/>Vaultwarden | Immich | Syncthing | Beszel (Socket Proxy) | Backrest"]
    end

    subgraph K8sLab["Layer 3: Isolated KVM VM — CIS-Hardened K3s Cluster"]
        FLUX["FluxCD GitOps + SOPS/Age Decryption"]
        KYV["Kyverno v1.20 (CEL ValidatingPolicy)"]
        NP["Default-Deny Ingress/Egress NetworkPolicies"]
        ETCD["Hardened K3s + mTLS Embedded etcd<br/>AES-CBC Secret Encryption & Audit Logs"]
        FALCO["Falco (modern_ebpf) + Falcosidekick UI"]
    end

    CF & TS --> NFT
    NFT --> TR --> APPS
    FG --> WP --> APPS
    FG -.->|"Push Mirror"| FLUX
    FLUX -->|"1. Enforce Policies"| KYV & NP
    FLUX -->|"2. Decrypt & Reconcile"| ETCD
    ETCD --- FALCO
```

---

## 📂 Repository Structure

```text
homelab-infra/
├── clusters/lab/                 # FluxCD GitOps entrypoint & Kustomizations
│   ├── flux-system/              # Flux controllers & GitRepository source
│   ├── policies.yaml             # Reconciles security policies BEFORE workloads
│   └── apps.yaml                 # Reconciles apps with SOPS/Age decryption enabled
├── k8s/                          # Kubernetes declarative manifests managed by FluxCD
│   ├── policies/
│   │   ├── require-non-root.yaml # Kyverno v1.20 CEL ValidatingPolicy (blocks root & :latest)
│   │   └── network-policies.yaml # Zero-Trust Default-Deny Ingress/Egress + DNS allowlist
│   └── apps/demo-app/
│       ├── deployment.yaml       # Pod Security 'restricted' workload (drop ALL caps, seccomp)
│       └── demo-secret.sops.yaml # AES256-GCM SOPS/Age encrypted Kubernetes Secret
├── traefik/                      # Reverse proxy v3, TLS & ForwardAuth dynamic routing
├── authelia/                     # Centralized SSO & 2FA authentication portal
├── crowdsec/                     # Collaborative IPS analyzing proxy & host logs
├── forgejo/                      # Self-hosted Git server (push-mirrored to GitHub)
├── beszel/                       # Lightweight host/GPU telemetry + read-only Docker Socket Proxy
├── backrest/                     # Automated deduplicated & AES-encrypted Restic backups
├── cloudflare/                   # Outbound-only Zero-Trust tunnel connector (.env.enc)
├── immich/  syncthing/  glance/  vaultwarden/  dockge/
├── .sops.yaml                    # Age public-key encryption rules for Docker & K8s secrets
└── renovate.json                 # Automated dependency & CVE update PR configuration
```

---

## 🔐 Key DevSecOps Engineering Highlights

### 4.1. CIS Kubernetes Benchmark Hardening (`kube-bench`)
Audited the K3s cluster against **`k3s-cis-1.11`** using Aqua `kube-bench v0.17.0` and remediated every automated finding down to **0 FAIL**:

| CIS Benchmark Section | Baseline (`PASS / FAIL / WARN`) | Hardened (`PASS / FAIL / WARN`) | Key Remediations Applied |
| :--- | :---: | :---: | :--- |
| **1. Control Plane / Master** | `37 / 2 / 12` | **`50 / 0 / 1`** | Disabled SA token auto-extension (`1.2.30`), enabled `EventRateLimit` & `DenyServiceExternalIPs`, API Audit Policy & log rotation, `0600` kubeconfig |
| **2. Etcd Datastore** | `0 / 0 / 7` | **`7 / 0 / 0`** | Migrated live datastore from SQLite to **mTLS embedded `etcd`** (`cluster-init: true`) |
| **3. Control Plane Config** | `0 / 0 / 5` | **`1 / 0 / 4`** | Configured structured API Server authentication & encryption providers |
| **4. Worker Node / Kubelet** | `16 / 1 / 3` | **`19 / 0 / 1`** | Enforced `protect-kernel-defaults`, `seccomp-default=true`, `pod-max-pids=4096`, AEAD TLS cipher suites, `read-only-port=0` |
| **5. Policies & RBAC** | `4 / 0 / 31` | **`7 / 0 / 28`** | Enforced `restricted` Pod Security labels, `automountServiceAccountToken: false`, Default-Deny `NetworkPolicies` |
| **Total Score** | **`57 PASS / 3 FAIL / 58 WARN`** | **`84 PASS / 0 FAIL / 34 WARN`** | **+27 PASS, 100% FAIL remediated** *(remaining WARNs are manual org review items)* |

### 4.2. End-to-End Secret Encryption (In-Git & At-Rest)
Secrets never exist in plaintext in Git history or unencrypted in cluster storage:
1. **In Git (`SOPS + Age`)**: `.sops.yaml` enforces `AES256-GCM` encryption on both Docker `*.env.enc` files and Kubernetes `k8s/**/*.sops.yaml` manifests (`encrypted_regex: ^(data|stringData)$`).
2. **In Deployment (`FluxCD` / `Woodpecker CI`)**: FluxCD's `kustomize-controller` decrypts `demo-secret.sops.yaml` strictly in memory using the cluster's `sops-age` key; Woodpecker CI decrypts `.env.enc` files into `chmod 600` runtime files during deployment.
3. **At Rest (`etcd` Encryption)**: K3s `secrets-encryption: true` re-encrypts all Kubernetes Secrets on disk using `AES-CBC` (`k8s:enc:aescbc:v1:aescbckey:...` verified directly via `etcdctl`).

### 4.3. Policy-as-Code & Zero-Trust Network Isolation
- **Admission Control (`Kyverno v1.20` CEL)**: `ValidatingPolicy` rejects any Pod running as root (`runAsNonRoot: true`), allowing privilege escalation, or using mutable `:latest` / untagged images. Flux `dependsOn: [policies]` guarantees policies are active before application manifests reconcile.
- **Micro-Segmentation (`NetworkPolicy`)**: `default-deny-all` (Ingress + Egress) locks down `gitops-demo` and `vuln-lab`, permitting only `kube-system` DNS (`53/UDP,TCP`) and explicitly allowlisted intra-namespace ports — verified by blocking lateral movement (`Connection refused`) and unauthorized Internet egress from sandboxed pods.
- **Runtime Detection (`Falco modern_ebpf`)**: Monitors Linux kernel syscalls with minimal overhead to alert in real time on container shell spawns or sensitive file reads (e.g., `/etc/shadow`), surfaced through an on-demand socket-activated `Falcosidekick` Web UI.

### 4.4. Shift-Left CI/CD & Host Hardening
- **Security-Gated Pipeline (`Forgejo` + `Woodpecker CI`)**: Every push runs **Gitleaks** (commit history secret scanning) and **Trivy IaC** (`HIGH`/`CRITICAL` misconfiguration gate with `--exit-code 1`) prior to SSH deployment, while **Renovate Bot** opens automated version-bump PRs.
- **Host & Container Least Privilege**: Eliminated `network_mode: host` on internet-facing services, bound management interfaces to `127.0.0.1`, wrapped `/var/run/docker.sock` behind a read-only **Docker Socket Proxy** (`POST=0` -> `HTTP 403` on container creation), and enforced custom `nftables` forward-chain filters so published Docker ports cannot bypass host firewall rules.
- **Resilient Storage & Operations**: Configured `systemd` mount/network ordering (`RequiresMountsFor`, `After=tailscaled.service`) to prevent boot-time race conditions, paired with automated deduplicated `Backrest` (`Restic`) backups and `smartctl` health monitoring.

---

## 📬 Contact

- **Author**: Phuc Thanh Nguyen
- **Email**: [phucthanh124@gmail.com](mailto:phucthanh124@gmail.com)
- **GitHub**: [github.com/PatrickNguyen18](https://github.com/PatrickNguyen18)
- **Location**: Ho Chi Minh City, Vietnam
