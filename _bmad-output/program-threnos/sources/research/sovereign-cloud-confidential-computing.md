# Research: "Sovereign" managed SaaS for an open-source EDR — operator-blind single-tenant deployments using confidential computing

- **Status:** RESEARCH INPUT ONLY. Nothing here is a decision, ADR, or approved architecture. Everything marked CANDIDATE needs owner review and the independent specialist reviews required by governance.
- **Research date:** 2026-12-05. Web sources were accessed this session.
- **Evidence labels:**
  - **[V]** verified this session against the cited source. Sources are vendor docs, project repos, papers or reputable press. Where only a search-result summary was available, the claim is marked **[V-s]**, meaning a weaker search-snippet verification.
  - **[R]** recalled from background knowledge and not verified this session.
  - **[I]** inference or analysis by the author.
- **Scope of the threat model under study** (from the brief):
  - In scope (confidentiality and integrity): a malicious or compromised provider administrator, compromised management infrastructure, compromised CI/CD, and malicious software updates.
  - Out of scope: availability attacks by the provider.
- **No absolute claims.** Every protection below holds only under the stated assumptions and leaves the residual trusted components listed in §9.

---

## 1. Executive findings

1. **The hard problem is the update path, not the hardware.** [I]
   - The provider must be able to "orchestrate updates". Any code that runs in the data plane with access to keys can exfiltrate them.
   - Operator-blindness therefore requires two separations:
     - The provider may *build, sign and stage* a release.
     - Only a *customer-controlled policy* may authorize a measured image to receive data-decryption keys.
   - Confidential VMs (CVMs) are what make that separation enforceable at the hardware level. Without it, CVMs only protect against a passive host.
2. **The EDR's own capabilities widen the blast radius.** [I]
   - A data-plane server that can push response actions or agent updates to endpoints is a remote-code-execution channel into the customer's whole fleet.
   - A malicious server image is therefore worse than a data-exfiltration risk. Update authorization must cover endpoint-facing capabilities, not only telemetry confidentiality.
   - Endpoint agents must also authenticate the *attested* server (TLS key born inside the CVM, certificate issued by a customer-controlled CA after attestation). Otherwise the provider can redirect DNS or IPs to a non-confidential impostor that harvests telemetry or issues commands.
3. **Physical access defeats current CVMs, and vendors call this out of scope.**
   - Battering RAM (DDR4, ~$50 interposer, Oct 2025) breaks SGX and SEV-SNP, including SEV-SNP attestation via launch-digest replay. [V-s]
   - TEE.fail (DDR5, <$1000, Oct 2025) breaks SGX, TDX and SEV-SNP with Ciphertext Hiding. It extracted Intel's per-CPU Provisioning Certification Key, allowing forged TDX quotes that verify as "UpToDate". [V]
   - AMD (AMD-SB-3040) and Intel consider interposers out of scope and plan no mitigations. [V]
   - **Consequence** [I]: if the provider's own staff have physical access to the hosts (self-operated bare metal or colo), a malicious provider admin is effectively a physical attacker, and the CVM guarantee against that admin is weak. Separating "who operates the SaaS" from "who has physical access" is architecturally significant.
4. **European provider availability of customer-verifiable CVMs is thin (as of Dec 2026).**
   - **IONOS Cloud:** offers SEV-SNP CVMs (EPYC Turin, announced 2026-09-18 after beta). The customer runs attestation (SNPGuard) and holds the LUKS key. [V]
   - **STACKIT:** Confidential Server is preview/limited, and public material names SEV-ES only. [V-s]
   - **OVHcloud:** bare metal advertises "AMD SEV" on the Scale 2026 range; SEV-SNP is not confirmed. [V]
   - **Hetzner and Scaleway:** no current SEV-SNP/TDX offering found. [V-s]
   - **Open Telekom Cloud (T-Systems):** SGX-based only. [V-s]
   - **Hyperscalers:** AWS, GCP and Azure all offer SEV-SNP and/or TDX with differing trust models (§4).
5. **Self-operated KVM is now upstream.**
   - SEV-SNP host support landed in Linux 6.11, after the x86 part in 6.9. [V-s]
   - TDX host support landed in Linux 6.16; QEMU 10.1 (2025-08-26) adds TDX and SEV-SNP launch with IGVM. [V-s]
   - Proxmox VE added SEV-SNP in 8.4 (community/contributor claim) [V-s] and initial TDX in 9.1 (Nov 2025, contributed by CanaryBit). [V-s]
6. **The confidential Kubernetes landscape is in flux.**
   - Constellation was archived on 2026-01-22. Edgeless says development continues in Contrast. [V]
   - Contrast is **Business Source License**, so production use requires a commercial license. [V] That matters for an AGPL project (§7).
   - The AKS Confidential Containers preview was scheduled to sunset in March 2026. [V-s]
   - Upstream CNCF Confidential Containers + Trustee (Apache-2.0) remains the open option. [V for Trustee components; license R]
7. **Key loss means data loss, by design.** If root keys are only customer-controlled, then lost customer keys cannot be recovered by the provider, including backups. This must be a contractual and UX decision, not an implementation detail. [I]

---

## 2. CANDIDATE trust-boundary diagram (NOT A DECISION)

```mermaid
flowchart LR
  %% CANDIDATE ARCHITECTURE - NOT A DECISION - FOR REVIEW ONLY
  subgraph CUST["Customer trust domain (customer-controlled)"]
    direction TB
    CHSM["Customer root key<br/>(HSM / KMS / Shamir quorum)"]
    CKBS["Customer key broker + verifier<br/>(e.g., Trustee KBS/AS/RVPS, OpenBao)<br/>Policy: allowed measurements, min TCB, debug=off"]
    CAPPROVE["Customer update approval<br/>(signs allowlist entries)"]
    CCA["Customer CA<br/>(issues server cert only after attestation)"]
    EP["Endpoints with EDR agents<br/>(pin customer CA / attested identity)"]
    ADM["Customer SOC analysts<br/>(browser, TLS to CVM)"]
  end

  subgraph PROV["Provider trust domain (UNTRUSTED for C+I; trusted for availability only)"]
    direction TB
    MCP["Management control plane<br/>(declarative lifecycle API: provision,<br/>start/stop, resize, stage update)"]
    CI["CI/CD + release signing<br/>(reproducible build, SLSA provenance)"]
    TLOG["Transparency log<br/>(e.g., Rekor / own tile log)"]
    MON["Ops metrics sink<br/>(allowlisted, structured, no content)"]
    NET["Provider network / DNS / LB<br/>(L4 pass-through only)"]
  end

  subgraph INFRA["Infrastructure operator (hyperscaler / EU cloud / colo)<br/>UNTRUSTED for C+I under CVM model; trusted for physical security"]
    direction TB
    HV["Hypervisor / host OS / VMM<br/>(untrusted for confidentiality)"]
    subgraph TEE["Hardware TEE boundary (SEV-SNP or TDX CVM) - per customer"]
      direction TB
      FW["Measured firmware + UKI<br/>(kernel+initrd+cmdline with dm-verity roothash)"]
      APP["EDR backend services<br/>(ingest, detection, response, console)"]
      DISK["Encrypted volumes + backups<br/>(DEK wrapped by customer KEK)"]
    end
    STORE["Block/object storage<br/>(ciphertext only)"]
    PSP["CPU security processor<br/>(AMD-SP / TDX module) - TRUSTED"]
  end

  CI -- "signed image + provenance" --> TLOG
  CAPPROVE -- "reviews TLOG entry, adds measurement" --> CKBS
  MCP -- "lifecycle ops (no shell, no data)" --> HV
  HV -- "launches" --> FW
  PSP -- "attestation report / quote" --> FW
  FW -- "evidence (report + nonce)" --> CKBS
  CKBS -- "key release only if policy matches" --> FW
  CHSM -- "wraps KEK" --> CKBS
  CKBS -- "CSR from attested key" --> CCA
  APP -- "ciphertext" --> STORE
  APP -- "allowlisted metrics" --> MON
  EP -- "mTLS terminated INSIDE CVM" --> NET --> APP
  ADM -- "TLS terminated INSIDE CVM" --> NET
```

**Key boundary rules in this candidate** [I]:
- (B1) No provider path into the TEE except the declarative lifecycle API and an attested, staged image.
- (B2) TLS for agents and analysts terminates inside the CVM. The provider network is L4 only.
- (B3) Key release is decided by a customer-controlled policy, never by the provider.
- (B4) Everything leaving the CVM is ciphertext or an allowlisted metric.
- (B5) The infrastructure operator remains trusted for physical security, which is a residual trust.

**Open placement question:** where the customer key broker runs. Options are customer on-prem, a customer cloud account, or a separate CVM whose policy is root-signed by the customer. This is a decision for the owner (§11).

---

## 3. Mechanism-by-mechanism analysis

### 3.1 Control-plane / data-plane separation and no provider shell access

**What it means** [I]:
- The provider's management plane can only call a narrow, declarative lifecycle API: create, start, stop, resize, set image version, and read health metrics.
- There is no SSH, serial console login, guest agent, or remote exec. The image has no interactive login, debug tooling, or package manager at runtime.
- All changes come from new measured images.

**Reference design: Apple Private Cloud Compute (PCC)** [V]:
- No remote shell, no interactive debugging, and no developer mode.
- No general-purpose logging. Only pre-specified, structured, audited logs and metrics may leave a node.
- Operators get a small, restricted set of operational metrics from purpose-built components.
- Measurements of all code are published to an append-only transparency log, and clients only send to nodes whose attested measurements are in the log.
- Source: https://security.apple.com/blog/private-cloud-compute/

**What replaces debugging and support** [I]:
- **Pre-defined observability:** a schema-checked metrics/log export with no free-text fields that could carry telemetry content. Crash reports are reduced to symbolized stack and error codes, with no heap dumps.
- **Customer-side diagnostics:** the customer's SOC admin, authenticated inside the app, can generate a diagnostic bundle. The customer reviews or redacts it and decides whether to share it with the provider.
- **Customer-consented break-glass:**
  - A separately built *debug image* has its own distinct measurement and a debug-enabled policy, or adds a shell.
  - The customer key broker must never release production data keys to that measurement unless the customer explicitly adds it to the allowlist, time-boxed and audited.
  - Alternative: the debug image boots against a *copy* with synthetic data.
  - A "debug" policy bit in SEV-SNP/TDX must be off in production. The policy must reject reports with debug enabled. [R]
- **Reproduce locally:** the provider reproduces bugs in its own staging environment with synthetic data. This is the default.
- **Cost:** slower incident resolution, and there will be classes of bugs (data-dependent) the provider cannot diagnose without customer consent. This is an inherent trade-off, not a defect. [I]

**Infrastructure requirements** [I]:
- An immutable image pipeline and a declarative orchestrator; Kubernetes operator-style or Terraform-style per customer.
- Health checks that do not require guest access.
- A secure export channel for metrics.

**Residual trust:** the lifecycle API can still destroy, stop, roll back, or starve resources. That is availability, which is out of scope, *but* rollback and replay of storage snapshots is an integrity issue (§3.4). [I]

### 3.2 Confidential computing hardware

| Tech | Protection model | Notes |
|---|---|---|
| AMD SEV-SNP | Per-VM memory encryption + Reverse Map Table (RMP) integrity against hypervisor remapping. Signed attestation report from the AMD-SP via VCEK (per-chip) or VLEK (cloud-provider-loaded). | VCEK vs VLEK on AWS: Dedicated Hosts use VCEK, shared tenancy uses VLEK [V]. Ciphertext Hiding and Secure TSC landed for SNP guests in Linux 6.18 [V-s]. |
| Intel TDX | Trust Domains managed by a signed Intel TDX Module in SEAM mode. Quotes via the SGX-based Quoting Enclave/PCK and Intel PCS. | Host support upstream in Linux 6.16. Kexec conflicts on some platforms [V-s]. |
| Arm CCA (RME/Realms) | Realm world managed by the RMM (TF-RMM). | Kernel docs exist. Server silicon is emerging (e.g., Fujitsu MONAKA). No general cloud offering found [V-s]. Not a near-term option for x86 EDR backends [I]. |

**Provider-managed paravisor vs customer-verifiable launch** (important for "operator cannot read"):
- **Azure:**
  - Azure CVMs use a Microsoft-built paravisor that provides Secure Boot and a vTPM. Guest attestation evidence *includes the paravisor measurement*, chained to the SEV-SNP report via the vTPM AK. [V-s]
  - The customer cannot choose the paravisor or firmware, so Microsoft-built code inside the TEE is part of the TCB. [I, consistent with Microsoft docs]
  - TDX v6 series (GA 2026-02-26) uses **OpenHCL**, the open-source paravisor. That improves transparency, but Microsoft still builds and deploys the binary. [V]
  - MAA runs its own quote validation inside SEV-SNP confidential containers, which Microsoft claims keeps it operationally out of the TCB. [V-s]
  - Secure Key Release from Key Vault Premium/Managed HSM uses MAA tokens (8h validity). [V-s]
  - **Net:** Azure remains a vendor in the TCB (paravisor, MAA if used, AKV if used).
- **GCP:**
  - SEV-SNP is on N2D (Milan) only. TDX is on C3/C4 and A3 High. European zones are listed for both (§4). [V]
  - Google supplies the guest firmware. Customer-verifiable launch measurement requires trusting or reproducing Google's firmware build. [R: Google publishes signed firmware endorsements for TDX/SNP launch measurements; not verified this session]
- **AWS:**
  - SEV-SNP is on m6a/c6a/r6a (Milan) sizes. Shared tenancy is only in us-east-2 and eu-west-1; Dedicated Hosts are in any commercial region with VCEK. [V]
  - Pricing: +10% of the On-Demand rate on shared tenancy, nothing extra on Dedicated Hosts. [V]
  - Firmware updates on Dedicated Hosts require releasing and reallocating the host. Shared-tenancy maintenance requires a manual stop/start within 14 days. [V]
  - The OVMF is AWS-supplied. AWS publishes it for measurement reproduction. [R]
  - **Nitro model difference** [R]: AWS's default Nitro security model claims no operator access by design (Nitro has no interactive access, and the NCC Group audited it). That is an *AWS-attested policy claim* without customer-verifiable hardware attestation of the guest. Nitro Enclaves offer attestation, but AWS's Nitro hypervisor and AWS-signed PCRs stay in the TCB, and Nitro Enclaves are not supported together with SEV-SNP [V]. For a malicious-provider threat model where the "provider" is the SaaS vendor (not AWS), Nitro's guarantees are about AWS staff, not about the SaaS vendor's AWS account admins. Those admins can still snapshot EBS, change AMIs, etc. [I]
- **Self-operated / EU bare metal with own KVM:**
  - The customer (or SaaS) supplies OVMF/IGVM, kernel, initrd and cmdline. The launch measurement is fully precomputable, e.g., with virtee `sev-snp-measure`. [V]
  - This gives the cleanest "customer-verifiable launch measurement" story.
  - Weakness: whoever runs the bare metal has physical access (§1 finding 3).

### 3.3 Remote attestation and attestation-based key release

**Evidence**:
- SEV-SNP report: launch measurement, policy (debug, migration, SMT), REPORT_DATA (64 bytes for nonce or key binding), reported TCB, chip ID. Signed by VCEK/VLEK chained to AMD ARK/ASK. [V for VCEK/VLEK; R for field list]
- TDX quote: MRTD + RTMR0-3, signed via PCK chain to Intel. [R]

**Verifiers**:
- **Trustee** (Confidential Containers):
  - Components: KBS (relying party / secret release), Attestation Service (verifier), and RVPS (reference values). [V]
  - Policies are OPA/Rego. The default is to deny resource release without valid evidence, and token formats include EAR. [V-s]
  - Red Hat ships a "Red Hat build of Trustee". [V-s]
- **Veraison:**
  - CCC project, Apache-2.0, IETF RATS-aligned, written in Go. [V-s]
  - Strong on Arm CCA/PSA. SEV-SNP/TDX coverage is less mature. [R]
- **Intel Trust Authority:**
  - SaaS verifier, free with optional paid support. Supports TDX, SGX, SEV-SNP (V2 policies), TPM, and NVIDIA GPU. [V-s]
  - **Adds Intel as an online party in the trust chain** [I]. Acceptable only if the customer agrees.
- **Azure Attestation (MAA):** Azure-only, with Microsoft in the trust path (see above).
- **SNPGuard:** an open-source SEV-SNP attestation toolkit (initrd client + verifier releasing the LUKS key). IONOS uses it in its reference flow. [V]

**Attestation-based key release** [I]:
- The CVM generates an ephemeral keypair and puts its hash in REPORT_DATA or TDX REPORTDATA. The verifier checks measurement, TCB, policy and nonce.
- The KBS then wraps the disk/volume master key and the app KEKs to that ephemeral key.
- The production policy must enforce all of:
  - (a) measurement ∈ customer-approved allowlist;
  - (b) reported TCB ≥ customer minimum (firmware/microcode SVNs);
  - (c) debug off, migration agent off unless designed for, SMT policy as decided (StackWarp needs SMT [V-s]);
  - (d) page-move/swap disabled if supported, which mitigates Heracles per AMD-SB-3021 [V-s];
  - (e) freshness nonce.

**Measured, immutable images** [R/I]:
- UKI (kernel + initrd + cmdline in one signed PE). The cmdline carries the dm-verity root hash of a read-only root filesystem, so the launch measurement transitively covers the whole OS image.
- Writable state lives only on encrypted volumes. Tools: mkosi, systemd-repart/veritysetup, `ukify`.
- Disk encryption should provide integrity, e.g., dm-crypt + dm-integrity / AEAD, or app-level authenticated encryption, because plain XTS lets the host replay or corrupt blocks undetected. [R]

**Reproducible measurement:**
- The expected launch digest must be computable by anyone from public inputs (firmware + UKI + vCPU count/type), e.g., `sev-snp-measure`. [V]
- On hyperscalers, firmware is vendor-supplied, so reproduction depends on the vendor publishing firmware binaries or endorsements. [R]

### 3.4 Customer-controlled root keys

| Option | Pros | Cons / failure modes |
|---|---|---|
| Customer on-prem HSM + customer-run KBS | Strongest separation; provider never holds key material. | Customer must run a highly available, internet-reachable service. Instance cannot boot or unlock if it is unreachable (availability coupling). Customer ops maturity required. [I] |
| Customer's own cloud KMS (AWS KMS/Azure MHSM/GCP KMS) in *customer* account with attestation-conditioned policy | Familiar to customers; managed HA. | Cloud vendor in TCB. Attestation conditions are vendor-specific (Azure SKR+MAA; AWS KMS attestation conditions only for Nitro Enclaves [R]). |
| HashiCorp Vault (BSL) / OpenBao (MPL-2.0) as KBS backend | Open, scriptable, Shamir unseal built in [R]. | Vault licensing changed to BSL (2023) [R]. OpenBao avoids that. Attestation plugin not native; custom integration needed. [I] |
| KBS in a dedicated provider-hosted CVM, policy root-signed by customer key | Customer need not run infra. | Bootstrap: the KBS CVM's own secrets must be released by something the customer controls. Easy to accidentally re-centralize trust in provider. Requires careful design and independent review. [I] |
| Shamir / quorum (e.g., m-of-n customer officers) for root KEK recovery | Avoids single-person loss; enforces dual control. | Ceremony complexity; share custody; quorum unavailability = outage. [I] |

**Key lifecycle facts to decide** [I]:
- **Hierarchy:** customer root (HSM) → KEK per instance → DEKs per volume, backup set, and tenant data class. Rotate KEKs without re-encrypting bulk data by re-wrapping DEKs.
- **Backups:**
  - Encrypt inside the CVM with DEKs wrapped by a *customer* backup KEK, which may be separate from the runtime KEK.
  - The provider stores ciphertext only.
  - Restore requires an attested CVM + KBS.
  - **If the customer loses the backup KEK, backups are unrecoverable.** Offer optional escrow to a customer-chosen third party, never the provider by default.
- **Freshness/rollback:** the provider controls storage snapshots and can roll back the encrypted DB to an earlier state. Mitigations:
  - a monotonic counter or epoch held in the customer KBS, checked at unlock;
  - signed state checkpoints.
- **Revocation:** remove a measurement from the allowlist and raise the min-TCB to stop future key release.
  - Already-running instances keep in-memory keys, so a forced restart or re-key policy is needed.

### 3.5 Update integrity: separating "signed release" from "authorized to see data"

- **Supply chain**:
  - Reproducible builds for the Rust services: rustc supports `--remap-path-prefix` and `--remap-path-scope`.
  - Known gaps exist: linker paths, some non-Linux targets, and absolute paths surviving in `.rustc` sections (rust-lang/rust#120825, #89911, #129117). [V-s]
  - Practical approach: pinned toolchain + `Cargo.lock` + vendored crates + hermetic builder (Nix/Guix or pinned container), with the build run twice on independent builders to compare. [R/I]
  - The OS image is built reproducibly (mkosi with pinned package snapshots, SOURCE_DATE_EPOCH). [R]
- **Provenance:**
  - SLSA provenance and in-toto attestations bind the image digest → source commit → builder identity. [R]
  - Transparency log: Rekor v2 is GA (2025-10-10) on a tile-backed log, but the public-good instance keeps **v1 as default "for the foreseeable future"** (2026-06-28 post). [V]
  - Alternative: run a dedicated tile log (Trillian-Tessera) or publish measurements to an append-only log as PCC does. [V for PCC; I for applicability]
- **Authorization policy** [I]:
  - Provider CI signs and logs the release and its *expected launch measurement*.
  - The customer, or a customer-delegated auditor, approves by adding the measurement to the customer KBS allowlist.
  - Approval can be automated with customer-defined rules, e.g., auto-approve if: (1) signed by ≥2 independent provider keys, (2) independently rebuilt by a customer-chosen or community rebuilder with a matching measurement, (3) logged in the transparency log for ≥N hours, (4) severity tag.
- **The delayed-patch trade-off** [I]:
  - Customer-gated approval means vulnerable versions can keep running.
  - Mitigations:
    - publish advisories;
    - set a policy-enforced "max staleness", e.g., the KBS refuses to release keys to measurements marked revoked after a customer-set grace period, so the customer pre-commits;
    - a separate fast path for emergency security patches with a shorter auto-approval delay but the same rebuild/log checks;
    - surface staleness prominently in the console.
  - The provider cannot force a patch without the customer's policy allowing it. That is the point.
- **Endpoint agents** [I]: agent updates and response-action signing must be authorized by keys that do not exist in the provider build pipeline alone. Otherwise a malicious server update could still compromise endpoints via legitimately signed agent binaries.

### 3.6 Confidential Kubernetes/containers vs. CVM-per-customer

| Option | Status (Dec 2026) | Fit |
|---|---|---|
| CVM per customer (one or a few CVMs running the whole stack) | Supported on all listed SEV-SNP/TDX providers. | Simplest TCB and measurement story. Single-tenant per install already provides isolation between customers. Recommended baseline to evaluate first. [I] |
| Upstream Confidential Containers (Kata CoCo) + Trustee | Active CNCF project. Red Hat productizes OpenShift sandboxed containers + Trustee [V-s]. | Pod-level attestation, but more moving parts (Kata agent policy, guest pull, KBS). Useful if the stack needs K8s orchestration *inside* the trust boundary. [I] |
| Constellation (Edgeless) | **Archived 2026-01-22, no longer maintained** [V]. | Do not adopt. |
| Contrast (Edgeless) | Active. Supports bare-metal SEV-SNP and TDX and managed K8s with bare-metal nodes [V]. **BSL license; production requires commercial license** [V]. | License friction with an AGPL, open-source-first project and with "customer can verify everything". Evaluate only as a commercial dependency. [I] |
| AKS Confidential Containers (preview) | Scheduled to sunset March 2026 [V-s]. | Not viable. |
| enclaive, Anjuna, Fortanix | Commercial; not deeply verified this session. | Possible vendors. Each adds its own control plane or KMS to the TCB. [I] |

**Reasoning** [I]: with one dedicated stack per customer, a confidential *cluster* adds TCB (kubelet / K8s control plane inside or outside the boundary) without adding tenant isolation. A small number of CVMs with a fixed, measured service set is easier to attest, reproduce and review.

---

## 4. Provider availability (SEV-SNP / TDX), with sources and access date

Access date for all entries: **2026-12-05**.

| Provider | Offering | Tech | Status / regions | Customer-verifiable launch? | Source |
|---|---|---|---|---|---|
| AWS | EC2 m6a/c6a/r6a (selected sizes) | SEV-SNP (Milan) | Shared tenancy: us-east-2, eu-west-1. Dedicated Hosts: all commercial regions (Jul 2026). +10% on-demand fee (shared) [V] | Partial: AWS-supplied OVMF; VLEK (shared) / VCEK (DH) [V] | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/sev-snp.md ; https://aws.amazon.com/about-aws/whats-new/2026/07/ec2-amd-sev-snp-dedicated-hosts [V-s] |
| Azure | DCasv5/ECasv5, DCa/ECa v6 | SEV-SNP | GA. v6 expanded to 11 more regions Jan 2026 incl. Germany, Norway [V-s] | No: Microsoft paravisor/vTPM in TCB [V-s] | https://learn.microsoft.com/en-us/azure/confidential-computing/guest-attestation-confidential-virtual-machines-design ; https://mc.merill.net/message/AZ553966 |
| Azure | DCesv6/ECesv6 | TDX + OpenHCL | GA 2026-02-26: West US, West US 3, West Europe, East US, South Central US [V] | Paravisor open-source but Microsoft-deployed [V] | https://techcommunity.microsoft.com/t5/azure-confidential-computing/announcing-general-availability-of-azure-intel-tdx-confidential/ba-p/4495693 |
| GCP | N2D Confidential VM | SEV-SNP (Milan) | EU: europe-west3 a/b/c, europe-west4 a/b/c; no live migration [V] | Google-supplied firmware [R] | https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/supported-configurations |
| GCP | C3, C4, A3 High | TDX | EU: europe-west1/3/4/9 (series-dependent); no live migration [V] | Google-supplied firmware [R] | same |
| IONOS Cloud | Confidential VM | SEV-SNP (EPYC Turin) | Available after beta, announced 2026-09-18. de/fra/2 confirmed; "EU data centers" [V] | **Yes**: customer-operated attestation (SNPGuard), customer holds LUKS VMK [V] | https://www.ionos.de/newsroom/news/zero-trust-fuer-sensible-workloads-ionos-cloud-startet-confidential-computing/ ; https://docs.ionos.com/cloud/compute-services/compute-engine/confidential-computing-vm/confidential-vm-faq |
| STACKIT | Confidential Server | SEV-ES named (not SNP) | Preview / limited, on request; no public OS images [V-s] | Unknown | https://stackit.com/en/products/confidential/stackit-confidential-server ; https://stackit.de/en/?p=41738057 |
| OVHcloud | Bare Metal (Advance/Scale; Scale 2026 on EPYC 9005) | "AMD SEV" (SNP not stated); SGX on Intel Xeon E | Scale 2026 announced 2026-02-09 [V]. SEV guide dates from 2020 [V-s] | Self-operated KVM on rented bare metal; physical access remains with OVH [I] | https://corporate.ovhcloud.com/en/newsroom/news/ovhcloud-bare-metal-2026-amd/ ; https://www.ovhcloud.com/en/bare-metal/uc-confidential-computing/ |
| Hetzner | Dedicated (AX, EPYC Genoa) | None advertised (AMD-V only) | No SEV/SNP offering found [V-s] | BIOS control unknown; would need confirmation [I] | https://www.hetzner.com/dedicated-rootserver/ax162/ |
| Scaleway | ENT1 (2023, SEV), Elastic Metal (Infinity Guard) | SEV (older) | No current SNP/TDX product found [V-s] | Unknown | https://www.scaleway.com/en/docs/elastic-metal/reference-content/elastic-metal-security-features/ |
| Open Telekom Cloud (T-Systems) | c7t physical ECS | Intel SGX | SGX only; no SNP/TDX found [V-s] | N/A for CVMs | https://www.open-telekom-cloud.com/en/security/confidential-computing |
| Self-operated bare metal | Linux KVM + QEMU 10.1 (+libvirt 11.6) / Proxmox | SEV-SNP (Linux ≥6.11), TDX (Linux ≥6.16) | Upstream [V-s]. Proxmox: SNP in 8.4 [V-s], TDX in 9.1 (Nov 2025) [V-s] | **Yes**: full control of firmware/IGVM/UKI | https://www.phoronix.com/news/Linux-6.11-KVM ; https://www.qemu.org/2025/08/26/qemu-10-1-0/ ; https://lists.proxmox.com/pipermail/pve-devel/2025-November/076839.html |

Other providers were not researched this session and remain open: Exoscale, UpCloud, Cleura, Gcore, Oracle OCI (offers AMD confidential computing [R]), Bleu/S3NS (sovereign Azure/GCP joint ventures), and the AWS European Sovereign Cloud.

**Operational limits seen across providers** [V for IONOS/GCP/AWS]:
- No live migration, so host maintenance means downtime: IONOS, GCP, and AWS shared tenancy (14-day notice).
- IONOS cannot resize vCPU/RAM after creation.
- IONOS blocks snapshots of boot volumes.
- GCP: no kdump.
- These hit the "resize" and "orchestrate updates" requirements. Resize becomes redeploy-with-new-instance plus state migration via encrypted volumes. [I]

---

## 5. Known attacks and limitations (2023–2026)

| Attack | Year | Target | Attacker | Status / vendor response | Source |
|---|---|---|---|---|---|
| CacheWarp (CVE-2023-20592) | 2023 | SEV/SEV-ES/SEV-SNP (EPYC gen 1–3) | Malicious hypervisor (INVD drops guest writes) | Microcode fix for gen 3; none for gen 1–2; Genoa not affected (AMD-SB-3005) [V-s] | https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3005.html |
| Heckler / WeSee (CVE-2024-25742/3/4) | 2024 | Heckler: SNP + TDX; WeSee: SNP | Malicious hypervisor injecting interrupts | Guest-kernel fixes upstream (AMD-SB-3008) [V-s] | https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3008.html |
| TDXdown (CVE-2024-27457) + StumbleStepping | 2024 | TDX | Malicious host single-stepping | Fixed in TDX module 1.5.06. StumbleStepping (instruction counting) not remedied [V-s] | https://uzl-its.github.io/tdxdown |
| BadRAM (CVE-2024-21944) | 2024 | SEV-SNP (EPYC gen 3/4) | Physical/SPD tampering creating memory aliases (≈$10) | Firmware SPD validation (AMD-SB-3015); Intel TDX/SGX have alias countermeasures [V-s] | https://www.theregister.com/2024/12/10/amd_secure_vm_tech_undone/ |
| SEV-SNP physical memory aliasing (AMD-SB-3024) | 2025 | SEV-SNP | — | AMD: outside threat model, no mitigation planned [V-s] | https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3024.html |
| Heracles / Relocate-Vote | 2025 | SEV-SNP | Hypervisor page move → chosen-plaintext / ciphertext side channels | Guest policy can disable page move/swap (AMD-SB-3021) [V-s] | https://heracles-attack.github.io ; https://www.amd.com/en/resources/product-security/bulletin/amd-sb-3021.html |
| Battering RAM | 2025 | SGX, SEV-SNP (DDR4) | Physical interposer ~$50; breaks SNP attestation via replay | Vendors: physical attacks out of scope [V-s] | https://thehackernews.com/2025/10/50-battering-ram-attack-breaks-intel.html |
| TEE.fail | 2025 | SGX, TDX, SEV-SNP (+Ciphertext Hiding) on DDR5 | Physical interposer <$1000; extracted Intel PCK → forged TDX quotes | Intel and AMD (SB-3040): out of scope, no fixes [V] | https://tee.fail/ |
| RMPocalypse (CVE-2025-0033) | 2025 | SEV-SNP Zen 3/4/5 | Admin-privileged host corrupts RMP during SNP init | AMD fixes released; Azure updating [V-s] | https://thehackernews.com/2025/10/rmpocalypse-single-8-byte-write.html |
| StackWarp (CVE-2025-29943) | disclosed Jan 2026 | SEV-SNP Zen 1–5 | Malicious host toggling stack-engine MSR; needs SMT | Microcode (Jul 2025) + OEM firmware; low/medium severity [V-s] | https://www.theregister.com/2026/01/15/stackwarp_bug_amd_cpus/ ; https://cispa.de/en/stackwarp |
| Staleus | 2026 (USENIX Sec '26) | SEV-SNP | — | Not reviewed this session [V-s exists] | https://www.usenix.org/system/files/usenixsecurity26-schlueter-staleus.pdf |

**Structural implications** [I]:
1. **Expect a steady stream of hypervisor-level attacks.** The cadence has been several per year. Key-release policy must enforce **minimum TCB versions**, and the process must include customer-visible TCB advisories and the ability to raise the minimum quickly.
2. **The hypervisor is untrusted for confidentiality and integrity but controls interrupts, I/O, scheduling, page placement, and timing.** Side channels (instruction counting, page-fault patterns, ciphertext side channels) are not fully closed. Guest-side hardening is needed:
   - constant-time crypto;
   - avoid secret-dependent page access where feasible;
   - disable page-move, debug and migration in policy;
   - consider SMT policy.
3. **Physical attacks are explicitly out of the vendor threat model.** The physical-access holder is a trusted party.
4. **Attestation verifiers must handle forged-quote risk from extracted keys (TEE.fail).** Mitigations include:
   - pin acceptable platform identities (chip IDs / PPIDs) where the deployment model allows it, e.g., self-operated or dedicated hosts;
   - prefer VCEK (per-chip) over VLEK where pinning matters;
   - monitor vendor revocations.

---

## 6. "What each mechanism protects against / what remains trusted"

| Mechanism | Protects against (assuming correct implementation) | Does NOT protect against | Remains trusted |
|---|---|---|---|
| Control/data plane separation, no shell | Casual or insider admin access via SSH/console; credential theft of ops accounts giving data access | Host-level memory reading (without CVM); malicious image updates; snapshot copying of unencrypted disks | Orchestrator code, image contents, the people who build images |
| CVM (SEV-SNP/TDX) alone, no attestation | Passive host memory scraping, cold boot by host software | Provider launching a modified image; host substituting firmware; physical interposers; side channels | CPU vendor, firmware, guest image, whoever chose the image |
| CVM + remote attestation (verifier controlled by customer) | Launching an unapproved image with access to keys; host firmware substitution (on self-supplied firmware platforms); stale TCB | Approved-but-malicious image; physical attacks; side channels; verifier bugs | CPU vendor root keys and PKI, firmware/TDX module, verifier code, allowlist approver |
| Attestation-based key release + customer-controlled root keys | Provider decrypting disks, backups or volumes offline; provider unlocking via own KMS | Approved image exfiltrating keys at runtime; customer key loss (data loss); rollback of state without freshness checks | Customer HSM/KBS operators, KBS software, attestation verifier |
| Measured boot + UKI + dm-verity immutable image | Runtime modification of OS/app by host (integrity of code); persistence of tampering | Bugs in approved code; data-dependent exploits; writable state tampering (needs AEAD) | Image build pipeline, kernel, verity implementation |
| Reproducible builds + transparency log + provenance | Provider CI/CD silently inserting code; targeted per-customer malicious builds (split-view, if log is monitored) | Malicious code present in source (needs review); compromise of all independent rebuilders; unmonitored log | Source review, rebuilders' independence, log witnesses/monitors |
| Customer-approved update allowlist | Malicious provider-pushed update gaining keys | Customer approving a malicious update without review; delayed patching risk | Customer's review process or delegated auditor |
| Agent-side pinning of attested server identity | Provider DNS/IP redirection to an impostor server; MITM at provider LB | Compromised approved server image | Customer CA, attestation-to-certificate issuance flow |
| Encrypted backups with customer KEK | Provider reading backups | Provider deleting backups (availability, out of scope); customer KEK loss | Customer key custody |

---

## 7. Comparable products and how they substantiate "operator cannot read"

| Product/project | Claim substantiation | Notes |
|---|---|---|
| Apple Private Cloud Compute | Published images within ~90 days; append-only transparency log of measurements; client refuses nodes not in log; no shell/debug; structured audited metrics only; Virtual Research Environment; bug bounty [V] | Best public design reference for the "no privileged runtime access + verifiable transparency" pattern. Apple controls hardware, which differs from this project. |
| Signal (SGX: contact discovery, SVR) | Client pins enclave measurement (MRENCLAVE) in build config; reproducible enclave builds; SVR3 splits trust across multiple enclave types/clouds [V-s] | Demonstrates client-side measurement pinning and multi-TEE trust splitting, which is relevant to agent pinning and quorum key custody. |
| Edgeless Systems (Contrast, Privatemode) | Attested confidential containers; removing infra provider from TCB [V] | Constellation archived 2026-01 [V]; Contrast is BSL [V]. |
| Azure confidential VMs + SKR | Hardware attestation via MAA; HSM key release policy [V-s] | Microsoft remains in TCB (paravisor, MAA, AKV). |
| IONOS Confidential VM | Customer-run attestation service releases LUKS key; IONOS "does not store or access these keys" [V] | Closest EU analogue to the candidate model. |
| Mithril Security (BlindAI) | SGX-based, audited by Quarkslab [V-s] | Company acquired by H Company (2024) [V-s]; not a current option. |
| Anjuna, Fortanix, enclaive | Commercial CC platforms with own attestation/KMS [R] | Not verified this session; each adds a vendor to the TCB. |
| Proton | Mainly *client-side end-to-end encryption*, not server TEEs [R] | A different model: operator-blindness through E2EE, which is not applicable to server-side detection analytics that must process plaintext telemetry. [I] |

**Pattern across credible claims** [I]:
- (1) open or published code;
- (2) reproducible measurement;
- (3) a public, append-only log of what is allowed to run;
- (4) client- or customer-side enforcement of that log;
- (5) no privileged runtime access;
- (6) third-party audit.

Claims without (2)–(4) are policy promises, not technical guarantees.

---

## 8. Cost and complexity estimates (with uncertainty)

### 8.1 Infrastructure price premium

| Platform | Premium vs equivalent non-confidential | Confidence |
|---|---|---|
| AWS SEV-SNP shared tenancy | +10% of On-Demand rate (separate fee; RIs/Savings Plans don't reduce it) | High [V] |
| AWS SEV-SNP Dedicated Host | 0% extra over Dedicated Host price, but DH itself is costly at small scale | High [V] |
| GCP SEV-SNP (N2D) | Surcharge ≈ $0.00275/vCPU-h + $0.00037/GiB-h on top of N2D. Order of +5–10% for typical shapes [I from snippet numbers] | Medium-low [V-s, page fetch failed] |
| GCP TDX (C3) | Surcharge ≈ $0.0034/vCPU-h + $0.00046/GiB-h | Medium-low [V-s] |
| Azure SEV-SNP DCasv5 | Third-party price trackers suggest ≈ +55% for small sizes (DC2as_v5 ~$0.086/h vs D2as_v5 ~$0.056/h, East US); data inconsistent at large sizes | Low [V-s, third-party] |
| IONOS SEV-SNP | Quote only; no public pricing | Unknown [V] |
| Self-operated bare metal | No per-hour premium. Requires SNP/TDX-capable CPUs + BIOS control; fewer VMs/host if dedicated; ASID limits [R] | Medium [I] |

**Hidden infrastructure costs** [I]:
- Inability to live-migrate means redundant instances are needed for availability.
- Cannot resize in place, so blue/green redeploys.
- Customer KBS hosting.
- Independent rebuilder infrastructure.
- Transparency log and monitors.
- Rough uplift on total infra cost: **+15% to +60%** depending on platform and HA approach. **High uncertainty.**

### 8.2 Engineering and operational complexity

Relative T-shirt sizes. These are not schedule commitments, per governance §4.

| Work item | Complexity | Uncertainty | Notes |
|---|---|---|---|
| Immutable, reproducible OS image (UKI + dm-verity) + measurement precomputation | L | Medium | mkosi tooling exists; reproducibility across distro snapshots is fiddly [R] |
| Reproducible Rust service builds + dual independent rebuild | M | Medium | Known rustc path/linker caveats [V-s] |
| Attestation + key release (Trustee or custom) incl. SNP and TDX evidence, min-TCB, policy | L | High | Most security-critical; needs crypto and adversarial review |
| Customer key broker packaging (on-prem/cloud), HA, Shamir/quorum ceremony tooling | L | High | Customer-facing product in itself |
| Update approval workflow (log, auto-approve rules, emergency path, staleness policy) | M–L | High | UX + policy design heavy |
| Declarative lifecycle orchestrator with no guest access, health without shell | M | Medium | |
| Observability allowlist / diagnostic bundle / consented debug image | M | Medium | PCC-style schema review process |
| Agent-side server attestation binding (customer CA issuance after attestation) | M | High | Interacts with enrollment design (separate ADR) |
| Encrypted backups with freshness/anti-rollback | M | High | |
| Multi-platform support (SNP + TDX + ≥2 providers) | L–XL | High | Each platform differs in firmware, evidence, and limits |
| Ongoing: TCB advisory tracking, vulnerability response (several CVM CVEs/yr) | Continuous | — | Requires a standing process |

### 8.3 Customer experience

**Onboarding** [I]:
- Key ceremony: generate root key in customer HSM, or perform a Shamir share split with m-of-n officers.
- Deploy or connect the customer KBS.
- Register the initial measurement allowlist.
- Enroll the customer CA for agent pinning.
- Estimated as a guided, multi-hour exercise needing security staff. Small customers may not manage it. A "managed but less sovereign" tier may be needed, as an explicit, documented trade-off.

**Ongoing** [I]:
- Approve updates, either manually or via an auto-approval policy.
- Respond to TCB/staleness warnings.
- Keep the KBS available. An outage blocks restarts.
- Perform break-glass consent for support.

**Failure UX:** clear consequences of key loss (permanent data loss) and of KBS unavailability (cannot boot or unlock), with signed acknowledgement. [I]

---

## 9. Explicit residual-trust list

Applies even with all mechanisms correctly implemented.

1. **CPU vendor (AMD/Intel):**
   - silicon and microcode correctness;
   - AMD-SP firmware / Intel TDX Module and SEAM loader;
   - vendor root keys and PKI (ARK/ASK/VCEK/VLEK; Intel PCS/PCK);
   - vendor's handling of key extraction events and revocation.
2. **Physical security of the hosts.** Whoever has physical access is trusted (Battering RAM, TEE.fail, BadRAM-class attacks are out of vendor scope). If the SaaS provider's own staff have physical access, this undermines the malicious-provider-admin goal.
3. **Platform firmware supplied by the infrastructure operator** where the customer cannot supply its own: hyperscaler OVMF/paravisor/vTPM, e.g., Microsoft's paravisor on Azure.
4. **The attestation verifier and key broker**: code, policy and operators. These are customer-controlled in the candidate, but still trusted.
5. **The approved image content**: open-source code plus dependencies. A bug or backdoor in approved code defeats everything. Mitigated by review and reproducibility, not eliminated.
6. **Build toolchain and rebuilders**: compiler, linker, base OS packages, and the independence of rebuilders (trusting-trust class risk).
7. **The customer's own approval process** (or delegated auditor) and customer key custody.
8. **Transparency log operators/witnesses**, unless clients verify consistency proofs and gossip.
9. **Side-channel resistance of the guest software**: crypto libraries and access-pattern hygiene.
10. **Time and freshness sources**: the host controls time unless Secure TSC / trusted time is used. Certificate validity and nonce checks rely on it.
11. **Endpoint agents and their update/command signing keys.** A compromise here bypasses server-side protections.
12. **Legal/jurisdictional compulsion** of the CPU vendor or infrastructure operator. Not technically addressed.

---

## 10. Failure scenarios to drive review

All entries are [I].

- **F1 Malicious update:**
  - Scenario: provider CI is compromised → signs image with an exfil hook → stages it.
  - Expected: the customer KBS denies keys because the measurement is not allowlisted, or the independent rebuild does not match. The instance fails closed (availability loss accepted).
- **F2 Impostor server:**
  - Scenario: provider DNS points agents at a plain VM.
  - Expected: agents reject it because the server cert was not issued by the customer CA via attestation.
- **F3 Snapshot rollback:**
  - Scenario: provider restores a week-old encrypted volume.
  - Expected: KBS epoch counter mismatch → refuse unlock or alert.
- **F4 Stale TCB:**
  - Scenario: host firmware has a known SNP CVE.
  - Expected: reported TCB is below the minimum → KBS denies.
- **F5 Debug image:**
  - Scenario: provider launches a debug-policy guest.
  - Expected: the report's debug bit is set → deny.
- **F6 KBS outage:**
  - Scenario: the customer KBS is unreachable during host maintenance (no live migration).
  - Expected: the instance cannot restart. This must be documented and monitored.
- **F7 Physical attacker at host operator:**
  - Not prevented.
  - Mitigation is choosing an operator whose physical-access staff are independent of the SaaS provider, plus contractual and audit controls.
- **F8 Customer key loss:**
  - Permanent data loss unless customer-chosen escrow exists.

---

## 11. Questions the project owner must decide

1. **Threat-model boundary for physical access:**
   - Is "the SaaS provider (us)" allowed to have physical access to hosts?
   - If yes, we must state that a malicious provider admin with physical access is *not* defended against by current CVMs.
   - If no, we need a third-party infrastructure operator (hyperscaler or EU cloud), which then becomes a trusted party for physical security.
2. **Platform choice:**
   - Choose among: hyperscalers (broad availability, vendor firmware or paravisor in TCB), IONOS (EU, customer-run attestation, limited regions and quote-only pricing), and self-operated bare metal at a colo (full firmware control, physical-access issue).
   - Decide whether multi-platform support is required at v1.
3. **Who runs the key broker/verifier?**
   - Customer-run only, a customer-cloud-account option, or a provider-hosted CVM with customer-signed policy?
   - Is a less-sovereign managed tier acceptable, and how is it labeled?
4. **TEE technology scope:** SEV-SNP only, TDX only, or both? Arm CCA is deferred.
5. **Key loss policy:** accept unrecoverable data on customer key loss? Offer optional third-party escrow? Must the provider never be an escrow agent?
6. **Update authorization model:**
   - Manual customer approval, customer-defined auto-approval rules, or delegated independent auditor/rebuilder?
   - What emergency-patch path exists, and what maximum staleness can customers pre-commit to?
7. **Reproducibility requirement:** must every released image be independently rebuilt to a bit-identical measurement before it becomes eligible for key release? By whom (community, customer, third party)?
8. **Transparency log:** use the public Sigstore (v1 default; v2 opt-in) or operate a dedicated log with witnesses? Must customers verify inclusion before approval?
9. **Support model:**
   - Is "provider cannot debug with customer data without explicit consent" acceptable commercially?
   - What break-glass mechanism (consented debug image, time-boxed allowlist entry) is permitted, and how is it audited?
10. **Endpoint trust binding:** must agents verify server attestation, or a customer-CA cert issued only post-attestation? How does this interact with enrollment and agent update signing (separate domains)?
11. **Confidential Kubernetes vs CVM-per-customer:** is K8s inside the trust boundary required? This affects whether Trustee/Kata CoCo is needed. A BSL dependency such as Contrast is a licensing decision.
12. **Anti-rollback/freshness:** accept the KBS-held epoch counter approach, and its availability coupling?
13. **SMT and performance policy:** disable SMT (StackWarp-class mitigations) at a cost in capacity?
14. **Observability allowlist:** who approves the metrics schema? Is it customer-visible and versioned in the measured image?
15. **Cost positioning:** is a +15–60% infrastructure uplift plus significant engineering acceptable for the sovereign tier? Should non-confidential self-hosted deployments remain the primary sovereign option?

---

## 12. Gaps / not verified this session

- GCP pricing page could not be fetched; figures come from search snippets.
- Google and AWS firmware endorsement / reproducibility mechanisms are [R].
- Azure SEV-SNP paravisor open-source status (OpenHCL vs older HCL on DCasv5) is not confirmed.
- STACKIT Confidential Kubernetes technical details are not found.
- Hetzner/Scaleway BIOS-level SEV-SNP enablement is not confirmed either way.
- Exoscale, UpCloud, Cleura, OCI, Bleu/S3NS and the AWS European Sovereign Cloud were not researched.
- Anjuna, Fortanix and enclaive capabilities are not verified.
- Trustee license and release cadence are not verified (repo showed no releases section in fetch).
- Staleus paper content is not reviewed.
- Rust reproducibility status in late 2026 is not re-checked beyond the cited issues.
- Arm CCA cloud availability: none found.
