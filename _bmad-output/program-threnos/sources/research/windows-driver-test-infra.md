# Windows kernel-driver development and test infrastructure: research note

- **Status:** RESEARCH INPUT ONLY. Nothing here is a decision. The architecture in section 5 is a **CANDIDATE** for owner review. It is not a proposal for approval.
- **Date of research:** 2026-12-05
- **Evidence labels:**
  - **[V]** I verified it this session against the cited source. Where the source is secondary, the claim says "secondary".
  - **[R]** I recalled it from prior knowledge and did not verify it this session.
  - **[I]** It is my inference or recommendation.
- **Scope:** Development and testing of a test-signed Rust Windows kernel driver in disposable Proxmox VE VMs, orchestrated from GitHub Actions. Production signing (attestation, HLK, WHCP), ELAM, AM-PPL and MVI are out of scope. They are release dependencies.

---

## 1. Development and test signing, and the Rust toolchain

### 1.1 Test-signing mode

- **[V]** By default Windows does not load test-signed kernel drivers. You enable them with `bcdedit /set TESTSIGNING ON` (administrator) and a reboot. Microsoft's page says: if the command fails with "The value is protected by Secure Boot policy and cannot be modified or deleted", reboot, go into firmware settings and **disable Secure Boot**. BitLocker can also interfere.
- **[V]** In test mode, "any certificate can sign drivers ... Certificate validation isn't required to come from a trusted root certification authority. However, each driver image file must have a digital signature". A "Test Mode" watermark is shown.
- **[V]** "Starting in Windows 10, version 1507, if you have Memory Integrity / HVCI enabled, you must test-sign the binary using any self-created test cert. An unsigned binary isn't supported."
- Source: https://learn.microsoft.com/windows-hardware/drivers/install/the-testsigning-boot-configuration-option

### 1.2 Secure Boot

- **[V]** Microsoft says "`TESTSIGNING` requires disabling Secure Boot, to present a difference in the testing and production environments." https://learn.microsoft.com/en-us/windows-hardware/drivers/install/preproduction-driver-signing-and-install
- **[V]** The only Microsoft-documented way to test **non-production** drivers with Secure Boot ON is **preproduction WHQL/WHCP signing**. The steps are:
  - Get the preproduction signature through the Partner Center Hardware dashboard (HDC).
  - Provision the Microsoft test root into the Secure Boot db with `EnableUefiSbTest.exe` from the WDK.
  - Copy `SecureBootPolicy.p7b` into the EFI partition.
  - This works on Windows 11 22H2 and later.
- **[I]** That path needs an HDC account. An HDC account in practice needs a legal entity with an EV certificate **[R]**, so it is unavailable to the project today. It belongs to the same release-dependency bucket as attestation signing.
- **[R]** In Proxmox you can turn off Secure Boot in OVMF in one of two ways:
  - Create the EFI disk with `pre-enrolled-keys=0`.
  - Toggle it in the OVMF setup menu.
  - Either way, the setting must be baked into the template.

### 1.3 HVCI / Memory Integrity / VBS

- **[V]** HVCI and test signing **can coexist**, as long as the driver is test-signed (section 1.1).
- **[V]** Microsoft's HVCI-compatibility verification is a three-step process (https://learn.microsoft.com/en-us/windows-hardware/test/hlk/testref/driver-compatibility-with-device-guard):
  1. Run Driver Verifier with the Code Integrity flag: `verifier /flags 0x02000000 /driver X.sys`. `/standard` does **not** include this flag.
  2. Test on a machine with memory integrity enabled.
  3. Run the HLK HVCI Readiness Test.
  - See also https://learn.microsoft.com/windows-hardware/drivers/devtest/code-integrity-checking and https://learn.microsoft.com/windows-hardware/drivers/driversecurity/implement-hvci-compatible-code
- **[R]** It is unverified whether VBS/HVCI can run with Secure Boot **off**. My understanding is that VBS can start without Secure Boot when the "Platform Security Level" is configured permissively, and that UEFI-lock and "Secure Boot required" settings prevent it. **This needs an empirical check in the template.**
- **[V, community]** On Proxmox VE, VBS/HVCI inside a Windows guest needs the following (forum thread on PVE 9.2 / QEMU 11 / kernel 7.0: https://forum.proxmox.com/threads/windows-vbs-hvci-credential-guard-on-pve-9-2-amd-epyc-and-intel-xeon-test-results-hv-reenlightenment-vs-live-migration-and-questions.187576/):
  - `cpu: host` with nested virtualization (`+svm` or `+vmx`, and `nested-virt`).
  - Hyper-V enlightenments for acceptable performance.
- **[V, community]** Results reported in that thread:
  - **AMD EPYC:** VBS+HVCI works. Process spawn costs +9% to +52% and file I/O +14% to +92%, depending on the flags.
  - **Intel Cascade Lake:** HVCI was "unusable" (300–400% host CPU at idle). Guest freezes were linked to APICv+MBEC (PVE bug 7825).
  - Custom CPU `args:` require `root@pam`, so they **cannot be set through a least-privilege API token**.
  - The template must therefore be prepared by an administrator. CI clones it and does not edit CPU args **[I]**.
- **[I]** Host CPU vendor and generation therefore matter for the HVCI test lane. Before committing to an HVCI lane, benchmark it on the actual Proxmox host.

### 1.4 Kernel debugging in VMs

- **[V]** Microsoft recommends KDNET, configured with `kdnet.exe`. KDNET only works on supported NICs. https://learn.microsoft.com/windows-hardware/drivers/debugger/setting-up-a-network-debugging-connection-automatically
- **[V, 2021]** OSR reports that KDNET over QEMU/KVM needs specific hypervisor settings. It cites the KVM vendor-ID workaround "KVMKVMKVM", which was upstreamed in KVM but at the time not in QEMU. OSR also used a passed-through physical NIC. https://osr.com/blog/2021/10/05/using-windbg-over-kdnet-on-qemu-kvm
  - **[I]** Treat KDNET on virtio-net as **unproven**. Expect to use an emulated e1000/e1000e NIC dedicated to debugging, and verify it.
- **[V]** Microsoft documents a QEMU **EXDI** (gdbstub) kernel-debugging path. This is hypervisor-side debugging, independent of guest NIC support. https://learn.microsoft.com/windows-hardware/drivers/debugger/setting-up-qemu-kernel-mode-debugging-using-exdi
- **[R]** Serial (COM-port) kernel debugging over a QEMU virtual serial port works and is simple, but it is slow.
- **[I]** For **CI**, interactive debugging is not the primary need. Post-mortem crash dumps are. Configure the template as follows:
  - `CrashDumpEnabled` set to kernel or automatic dump.
  - `AutoReboot=1`.
  - A post-boot collector that detects a new `MEMORY.DMP` or minidump and runs `kd -z <dump> -c "!analyze -v;q"` inside the VM, using Debugging Tools installed in the template. That avoids needing Windows tooling on a Linux orchestrator.
  - Interactive KDNET or EXDI is a developer-only lane.

### 1.5 Driver Verifier

- **[V]** Standard flags cover the following: special pool, IRQL checking, pool tracking, I/O verification, DMA, deadlock detection, security checks, miscellaneous checks and DDI compliance. Code-integrity checking (`0x02000000`) must be added separately. https://learn.microsoft.com/windows-hardware/drivers/devtest/driver-verifier-options
- **[I]** In CI, enable Verifier (`/standard` plus the CI flag) on the driver under test in **every** functional test run, then reboot. Verifier runs cost one reboot, about 30–90 s on a VM **[I, unmeasured]**.

### 1.6 Rust for Windows drivers: microsoft/windows-drivers-rs

- **[V]** Repository: https://github.com/microsoft/windows-drivers-rs. It is active (last push 2026-12-03), with about 1.9k stars and 134 open issues.
- **[V]** Latest releases, published 2026-10-26: `wdk 0.5.0`, `wdk-sys 0.5.2`, `wdk-build 0.6.0`, `wdk-macros 0.5.2`, `wdk-panic 0.5.0`, `cargo-wdk 0.2.0`.
- **[V]** README status: "still in early stages of development and is not yet recommended for production use."
  - Crates on crates.io support only KMDF 1.33 by default. Other configurations require cloning the repo.
  - It supports WDM, KMDF, UMDF and Win32 services.
  - LLVM 17.0.6 is recommended for bindgen. LLVM 18 has ARM64 issues.
  - cargo-wdk is a preview that is meant to replace cargo-make.
  - By default it signs with a generated test certificate, `WDRLocalTestCert.cer`.
- **[V]** Microsoft blog "Towards Rust in Windows drivers" (Sept 2025, updated Nov 2025), https://techcommunity.microsoft.com/blog/WindowsDriverDev/towards-rust-in-windows-drivers/4449718:
  - Drivers still need "significant amounts of unsafe Rust".
  - Safe WDF abstractions are still being designed.
  - WHCP submission guidance for Rust drivers is promised "in the coming months", with **no date**.
  - **[I]** WHCP certifiability of a Rust driver is an open release risk.
- **[V]** **Building on GitHub-hosted runners works.** The upstream `build.yaml` runs on `windows-2025` (x64) and `windows-11-arm`. It installs WDK 10.0.22621 via winget and WDK 10.0.26100 / 10.0.28000 via **NuGet**, plus LLVM 17.0.6, with stable, beta and nightly Rust. It builds and packages with cargo-make and cargo-wdk. Third-party actions are pinned to SHAs, for example `actions/checkout@3d3c42e...`. https://github.com/microsoft/windows-drivers-rs/blob/main/.github/workflows/build.yaml
- **[V]** WDK with VS 2026 has been GA since May 2026. The latest WDK release noted is 10.0.28000.2526 (26H1, July 2026). https://learn.microsoft.com/windows-hardware/drivers/wdk-release-notes
  - A secondary snippet says Microsoft will focus native-driver support on the latest WDK from June 2027. That claim is unverified.
- **[V]** Microsoft also shows driver builds on `windows-latest` with WDK NuGet packages: https://techcommunity.microsoft.com/blog/windowsdriverdev/building-windows-driver-projects-with-ci-and-cd/4379200
- **[V, community]** `ObRegisterCallbacks` returns `STATUS_ACCESS_DENIED` unless the image is linked with `/INTEGRITYCHECK` and signed. Test signing satisfies the "signed" half. Sources: OSR threads, https://community.osr.com/t/obregistercallbacks-returning-access-denied/52198, and the linker docs, https://msdn.microsoft.com/ko-kr/library/dn195769.aspx.
  - **[I]** The Rust build must pass `/INTEGRITYCHECK` to the linker, and CI must assert that the PE header flag is set.

---

## 2. What test signing can verify, and what needs production-equivalent configuration

**Legend:**
- **TS-lab:** test-signed driver, Secure Boot off, testsigning on, disposable Proxmox VM.
- **TS-lab+HVCI:** the same as TS-lab, with VBS/HVCI enabled. Feasibility with Secure Boot off is to be confirmed (section 1.3).
- **Prod-eq:** Secure Boot on, production-signed driver, default code-integrity policy. This needs the release dependencies.

| # | Property / behaviour | TS-lab | TS-lab+HVCI | Needs Prod-eq | Notes |
|---|---|---|---|---|---|
| 1 | Minifilter functional behaviour (pre/post ops, altitude, instance setup, communication port) | Yes | Yes | No | **[I]** Altitude *assignment* is a Microsoft registration (release item). In the lab, any altitude works. |
| 2 | Process, thread and image notify callbacks (`PsSetCreateProcessNotifyRoutineEx`, etc.) and blocking via `CreationStatus` | Yes | Yes | No | **[I]**, with `/INTEGRITYCHECK` required **[R]** |
| 3 | Registry callbacks (`CmRegisterCallbackEx`), including blocking | Yes | Yes | No | **[I]** |
| 4 | `ObRegisterCallbacks` handle-access stripping | Yes | Yes | No | Needs `/INTEGRITYCHECK` and a signature. Test signing suffices. **[V, community]** |
| 5 | Blocking-logic correctness, rule evaluation, user/kernel IPC protocol and malformed-message handling | Yes | Yes | No | Fuzz IOCTLs and filter-port messages from user mode inside the VM. **[I]** |
| 6 | Crash/bugcheck behaviour, unload safety, refcount and IRQL bugs | Yes | Yes | No | Use Driver Verifier and crash-dump capture. **[V]** for the Verifier options. |
| 7 | HVCI compatibility (no RWX, NX pool, IAT placement) | Partial: Verifier CI flag only | **Yes** | HLK HVCI test needed for certification | **[V]** three-step guidance in section 1.3 |
| 8 | Performance and resource budgets of callbacks | Indicative only | Indicative only | Final numbers need representative hardware | **[I]** Nested virtualization and VBS distort timings (section 1.3 measurements). |
| 9 | Behaviour when the vulnerable-driver blocklist / App Control policy is present | Partial | Partial | **Yes** | **[V]** The blocklist is on by default since Windows 11 22H2 and is enforced with HVCI. Test that our *own* driver is not affected, and how our detection reacts to blocked BYOVD attempts. **[I]** Behaviour of the production signer under App Control can only be tested with production signing. |
| 10 | Load policy for production-signed drivers (WHCP/attestation acceptance, new 2026 kernel trust policy) | No | No | **Yes** | **[V]** From April 2026, cross-signed CAs are no longer trusted by default (evaluation then enforcement). WHCP-signed drivers are trusted. https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-driver-security-removing-trust-for-the-cross-signed-driver-pro/4504818 |
| 11 | Windows Server driver load policy | No | No | **Yes** | **[V]** Windows Server 2016+ loads only HLK-tested, dashboard-signed drivers. **Attestation signing is not sufficient for Server.** https://learn.microsoft.com/windows-hardware/drivers/dashboard/driver-signing-offerings. Functional behaviour on Server *can* be tested in TS-lab with a Server evaluation image. |
| 12 | ELAM boot ordering and boot-driver classification | Partial | Partial | **Yes** | **[V]** ELAM needs MVI and Microsoft ELAM signing. **[V, community]** Forum reports suggest test-signed ELAM with the ELAM EKU may work in test mode. Unconfirmed. https://community.osr.com/t/is-installelamcertificateinfo-only-for-production-will-not-work-for-test-certificate/58306 |
| 13 | AM-PPL service protection (`InstallELAMCertificateInfo`, Antimalware-Light) | Partial at best | Partial at best | **Yes** | **[V]** An anti-malware service runs protected only with an installed ELAM driver whose resource section carries the service cert info. https://learn.microsoft.com/windows/win32/services/protecting-anti-malware-services- |
| 14 | Tamper resistance against a local administrator | **No, meaningless** | **No** | **Yes** | **[I]** With testsigning on, an admin can load any self-signed driver. With Secure Boot off, boot-chain integrity is absent. Lab results here are not evidence about production tamper resistance. Only "our driver resists unload / handle access from user mode" is testable in the lab, and even that is weaker without PPL. |
| 15 | Measured boot / attestation of agent integrity | No | No | **Yes** | **[I]** Needs Secure Boot and a vTPM-measured production chain. |
| 16 | Update and rollback of the driver package (install, upgrade, failure recovery, Safe Mode behaviour) | Yes | Yes | Final signing-path check | **[I]** pnputil and service install mechanics are signing-independent. The production signature check is a separate gate. |
| 17 | Compatibility with Microsoft Defender and other filters at different altitudes | Yes | Yes | No | **[I]** |
| 18 | WESP (user-mode platform) integration | **No** | No | Needs MVI and a WESP-type Artifact Signing profile | **[V, secondary]** See section 3. |

**Key conclusion [I]:** Most *functional* and *robustness* properties can be verified, and should be verified continuously, under test signing. Every *anti-tamper / platform-trust* property is unverifiable until the release dependencies exist. The governance docs should record those as explicitly deferred security invariants, so the lab does not create false assurance.

---

## 3. Microsoft Windows endpoint security platform (WESP)

- **[V]** **GA on Windows 11** was announced on the Windows IT Pro Blog, "What's next: Windows endpoint security platform and driver quality" (dated 16/17 Nov 2026): https://techcommunity.microsoft.com/blog/windows-itpro-blog/whats-next-windows-endpoint-security-platform-and-driver-quality/4572663. From that post:
  - It "provides a set of Windows APIs that security products can use from user mode to observe relevant system activity". It covers filtering, notification and enforcement.
  - Initial coverage is "file systems, processes, the registry, and Object Manager".
  - Its aim is "reducing the need for security providers to implement those capabilities in their own kernel-mode components".
  - Vendor availability is Q4 2026 to H1 2027. The named vendors are Bitdefender, CrowdStrike, ESET, Microsoft Defender, SentinelOne, Sophos, Trellix and TrendAI.
  - The post does **not** mention Windows Server.
- **[V, secondary]** Access requirements, per windowsforum.com citing a Microsoft Learn requirements page I could not locate directly (https://windowsforum.com/news/windows-endpoint-security-platform-reaches-windows-11-vendor-rollout-and-kernel-changes.453781/):
  - The initial release is limited to **MVI members**.
  - It runs on Windows 11 25H2 build 26200.9818+ and 26H2 build 26300.9818+.
  - The product needs an **Artifact Signing** (formerly Trusted Signing) certificate profile with program type "Windows endpoint security platform". The main executable needs an embedded signature and `/integritycheck`. Catalog signing is not enough.
  - Microsoft assigns a capability tier, delivered through a Code Integrity policy via Windows servicing.
  - "Some future capabilities may not require MVI membership."
  - There is no public SDK or general sign-up. **Verify against the primary Microsoft Learn page before relying on any of this.**
- **[V]** Elastic Security Labs reverse-engineered Insider builds (Oct 2026): https://www.elastic.co/security-labs/blog/windows-endpoint-security-platform-wesp
  - `wesp.sys` is a Microsoft minifilter at altitude 329500 and uses process/thread/image notify routines.
  - `espclient.dll` exposes about 120 `Esp*` functions over a filter port.
  - The analysed builds showed no `FilterReplyMessage` import, which suggests synchronous user-mode **blocking** of process creation was not yet implemented.
  - The author expects clients to need PPL with a Microsoft signature.
  - Handle protection (Ob callbacks equivalent), network/WFP and ETW-TI coverage were not confirmed.
  - The analysis is of pre-release builds, and GA may differ.
- **[V]** MVI eligibility (https://learn.microsoft.com/en-us/defender-xdr/virus-initiative-criteria, updated 2026-12-05) requires all of the following:
  - An organization with a commercially available real-time protection product.
  - An industry reputation.
  - An NDA and a program licence agreement.
  - Use of Trusted Signing.
  - Certification within the last 12 months from an independent lab: AV-Comparatives, AV-Test, SE Labs, MRG Effitas, VB100, and others.
  - **[I]** An open-source project with no legal entity cannot currently qualify. MVI therefore gates WESP, ELAM and AM-PPL alike.

**Does WESP reduce the need for a kernel driver? [I]**

- **Long term:** probably yes for file, process, registry and object telemetry and basic blocking on Windows 11. This is the direction Microsoft is pushing, and it removes crash-the-OS risk.
- **For this project, now:** no.
  - (a) Access is MVI-gated.
  - (b) It covers Windows 11 client only, with no Server, while an enterprise EDR needs Server coverage.
  - (c) The coverage and blocking semantics are still maturing.
  - (d) There is no public dev/test access, so it cannot be evaluated in CI.
- **[I] Recommendation for the owner to consider:** design the endpoint sensor around a **sensor abstraction** with three back-ends:
  - our own kernel driver (test-signed in dev);
  - ETW (user-mode, available now);
  - a future WESP back-end.
  - That way, kernel-driver investment is not stranded if WESP becomes the only viable production path for a non-MVI vendor, or if Microsoft further restricts third-party kernel access (see the new kernel trust policy in row 10).

---

## 4. Automated test infrastructure options

### 4.1 Building blocks

**Proxmox API and permissions [V]** (https://pve.proxmox.com/wiki/User_Management):

- Tokens with privilege separation get "intersecting user and token permissions" and need explicit ACLs.
- Relevant privileges:
  - `VM.Clone`, `VM.Allocate`, `VM.PowerMgmt`, `VM.Snapshot`, `VM.Snapshot.Rollback`, `VM.Config.*`, `VM.Audit`, `VM.Console`
  - `VM.GuestAgent.Audit`, `VM.GuestAgent.FileRead`, `VM.GuestAgent.FileWrite`, `VM.GuestAgent.Unrestricted`
  - `Datastore.AllocateSpace`, `SDN.Use`, `Pool.Allocate`
- Clone needs (per forum quote of the API docs, https://forum.proxmox.com/threads/confusion-about-permissions-when-going-via-api.182761/):
  - `VM.Clone` on the source;
  - `VM.Allocate` on the new VM ID or on `/pool/{pool}`;
  - `Datastore.AllocateSpace` on the storage;
  - `SDN.Use` on the bridge.

**Candidate minimal token [I]:**

- User `ci-orch@pve`, token `ci-orch@pve!lab`, privilege-separated. Create a custom role `CILabRunner` containing:
  - `VM.Clone VM.Allocate VM.Audit VM.PowerMgmt VM.Config.Disk VM.Config.Network VM.Config.Options VM.Config.CDROM`
  - `VM.GuestAgent.Audit VM.GuestAgent.FileRead VM.GuestAgent.FileWrite`
  - `Datastore.AllocateSpace Datastore.Audit`
- ACLs:
  - `/pool/ci-windows-lab`: CILabRunner.
  - `/vms/<template-id>`: `PVETemplateUser`. Templates should be in a separate read-only pool.
  - `/storage/<ci-storage>`: Datastore.AllocateSpace.
  - `/sdn/zones/<lab-zone>/<vnet>`: `SDN.Use` (PVESDNUser).
- Deliberately excluded:
  - `VM.GuestAgent.Unrestricted` (arbitrary exec). **[I]** Weigh it against the alternative of SSH/WinRM over the isolated network.
  - `Sys.*`, `Permissions.Modify`, and node-wide `VM.Allocate`.
  - Any access to the template's config (no `VM.Config.*` on the template).
- **[V, community]** Custom CPU `args` require root. So the HVCI-capable CPU config must live in the template, not be set by CI.
- **[I]** Destroying VMs needs `VM.Allocate` on the pool. This means the token can also delete *any* VM in the pool. Keep only disposable VMs in that pool.

**Terraform/Packer:**

- **[V]** HashiCorp's Packer Proxmox plugin (`proxmox-iso`) supports OVMF, `tpm_config` and extra ISOs such as virtio-win: https://developer.hashicorp.com/packer/integrations/hashicorp/proxmox/latest/components/builder/iso
- **[V, community]** There is a Proxmox Windows Server 2019/2022/2025 Packer template set: https://forum.proxmox.com/threads/proxmox-packer-templates-for-windows-server-2019-2022-2025-%E2%80%94-cloudbase-init-ansible-openssh-repo-overview.185227/
- **[R]** The `bpg/proxmox` Terraform provider supports clone (full or linked) and API-token auth. I did not verify it this session.
- **[I]** For per-job ephemeral VMs, Terraform state is overhead. A small, reviewed script calling the REST API directly (clone, start, wait for guest agent, run, collect, destroy) is simpler and easier to audit. Use **Packer for golden images**, and **direct API calls for per-job lifecycle**.

**Windows licensing for disposable VMs:**

- **[V]** The Windows 11 Enterprise evaluation lasts 90 days: https://www.microsoft.com/evalcenter/evaluate-windows-11-enterprise
- **[V, community]** Windows Server evaluations last 180 days and allow repeated rearm: https://woshub.com/extend-windows-evaluation-period-rearm/
- **[V, community]** Client rearm counts are inconsistently reported, and some evaluation images arrived already expired.
- **[V]** An evaluation edition cannot be converted in place to a retail edition: https://learn.microsoft.com/en-us/answers/questions/735046/how-can-i-activate-an-evaluation-version-of-window
- **[I]** Linked clones inherit the template's install timestamp. **Rebuild golden images with Packer on a schedule, for example monthly**, well inside the 90-day window. That also keeps Patch Tuesday current.
- **[R]** Evaluation licence terms restrict use to evaluation and testing. That fits this purpose, but the **owner should confirm licence compliance**. Visual Studio / MSDN subscriptions grant dev-test rights. Microsoft's free "Windows dev environment" VMs were discontinued in 2024. **Do not publish images**: Windows images must never be uploaded as public CI artifacts.

**Network isolation:**

- **[V, community]** On Proxmox SDN, a simple or VLAN zone with **no SNAT and no gateway** is the least fragile way to cut internet access. VNet `isolate-ports` and VNet firewall behaviour have been inconsistent across nodes. https://forum.proxmox.com/threads/isolated-private-networks-with-sdn.137131/ and https://pve.proxmox.com/pve-docs/chapter-pvesdn.html
- **[I]** Candidate layout:
  - The lab VNet has no gateway.
  - The orchestrator gets a second NIC on that VNet.
  - The Proxmox host firewall drops lab-to-LAN and lab-to-host-management traffic.
  - Per-VM firewall rules allow only orchestrator to VM on SSH/WinRM and the KDNET port.
  - Windows Update and Defender signature updates happen only during Packer builds, on a separate build VNet with egress. Never during tests.
  - Make the VM's own NIC MAC/IP stable per clone slot so firewall rules can be pre-declared.

**Snapshot reset time [I, unmeasured]:**

- A linked clone from a template on ZFS or LVM-thin takes seconds.
- Windows 11 boot to guest-agent-ready takes roughly 30–90 s on SSD.
- Each reboot, for Verifier or a driver-install requirement, adds about 30–90 s.
- An alternative is per-slot persistent VMs with `rollback` to a "booted-ready" RAM snapshot (`vmstate`), which skips boot. That needs `VM.Snapshot.Rollback` and gives a reset of roughly 10–20 s.
  - Trade-off: a RAM snapshot reuses identical machine state (same RNG seeds, same boot session). That is acceptable for tests, and the driver is installed after rollback anyway.
  - **Measure on the target host.**

**Nested virtualization:**

- Not needed to *run* Windows on Proxmox.
- Needed **inside the guest** only for the VBS/HVCI lane (section 1.3).
- **[V]** GitHub-hosted runners: "nested virtualization is technically possible ... not officially supported". https://docs.github.com/en/actions/concepts/runners/github-hosted-runners

**Resources [I]:**

- Per test VM: 4 vCPU, 8 GB RAM, and a linked-clone delta of about 2–10 GB per run.
- Template: about 30–40 GB per OS variant (Windows 11 24H2/25H2, Server 2022/2025).
- Orchestrator VM: 2 vCPU, 2–4 GB, Linux.
- Three concurrent lanes: about 14 vCPU and 28 GB RAM reserved.
- Packer rebuilds: about 1–2 h of host time per image per month.
- No GitHub cost for public repositories on standard GitHub-hosted runners **[R]**.
- The Proxmox host should be **dedicated** to the lab, or at least separated from the shared development server. Kernel-mode code under test may try VM escape, and the resource budget is significant.

### 4.2 GitHub's own warnings (apply to every option)

- **[V]** "Self-hosted runners should almost never be used for public repositories", because any user can open a PR and compromise the environment. Environment secrets and required reviews **don't isolate** workflows on self-hosted runners. JIT runners "perform at most one job" but "there is no way to guarantee that a self-hosted runner only runs one job". https://docs.github.com/en/actions/reference/security/secure-use
- **[V]** Fork PR workflows can require maintainer approval, configured at repo, org or enterprise level. The default is approval for first-time contributors. Reviewers must inspect `.github/workflows/` changes. https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks
- **[V]** The JIT config API is `POST /repos/{owner}/{repo}/actions/runners/generate-jitconfig` (or the org-level equivalent). It returns `encoded_jit_config`. The caller needs a credential with administrative "self-hosted runners" write access. https://docs.github.com/en/rest/actions/self-hosted-runners
- **[V]** OWASP and other guides also recommend avoiding self-hosted runners on public repositories: https://cheatsheetseries.owasp.org/cheatsheets/GitHub_Actions_Security_Cheat_Sheet.html

### 4.3 Option comparison

| | (a) Self-hosted runner on an orchestrator VM calling the Proxmox API | (b) Ephemeral JIT runner inside each disposable test VM | (c) GitHub-hosted runner reaching Proxmox via a tunnel | (d) **Pull-based orchestrator, no self-hosted runner** (added) |
|---|---|---|---|---|
| Where untrusted code runs | Workflow YAML and steps run **on the orchestrator**, which holds the Proxmox token | In the disposable VM. Fine, because that is the sandbox. | On GitHub, but the job holds tunnel credentials and the Proxmox token | Built on GitHub-hosted runners. The artifact executes only in the disposable VM. |
| Secret exposure | **High**, unless the triggers are strictly trusted (`workflow_run`, `push` to main, `workflow_dispatch`). A malicious workflow edit that reaches main, or a misconfigured trigger, gets the token. | Low in the VM (only the job's `GITHUB_TOKEN`). But something must still mint the JIT config using an **admin-scoped GitHub credential** and create VMs. That is still an orchestrator. | **High**: Proxmox credentials sit in GitHub secrets, usable by any workflow that can read them. | Proxmox token and GitHub read token live only on the orchestrator. GitHub never holds Proxmox credentials. |
| Network | Orchestrator needs egress to GitHub. VMs stay isolated. | **Each test VM needs egress to GitHub** (`*.actions.githubusercontent.com`, etc.). This breaks "no internet from VMs under test" unless you add an allowlisting proxy. | Inbound path into the lab from the internet: the worst exposure. | Orchestrator needs outbound HTTPS to the GitHub API only. VMs fully isolated. |
| Fork PR handling | Must never run fork PRs. Use a two-stage `workflow_run` pattern. | Fork PR jobs could reach the VM runner label. That relies on approval gating, which GitHub itself says is not a full guarantee. | n/a (bad) | The orchestrator decides what to test, for example only artifacts from approved runs or a maintainer label. Results are posted back as a check run. |
| Complexity | Low to medium | High: runner image in the template, proxy, JIT minting service, and cleanup | Medium | Medium: a small daemon plus a GitHub App with checks:write and actions:read |
| GitHub-native UX (logs in the Actions UI) | Yes | Yes, the best | Yes | Partial: check-run summary plus uploaded logs. Or a hybrid of the trusted `workflow_run` job waiting on the orchestrator. |
| CI trust-boundary change | Yes (owner approval) | Yes, and the largest one | Yes | Yes (owner approval) |
| Verdict [I] | Acceptable **only** with a strictly trusted trigger and a runner group restricted to one workflow file | Not recommended now | Reject | **Preferred candidate.** A hardened variant of (a) is the fallback. |

**Notes on (a) hardening, if chosen [I]:**

- Register the runner at **repo** level with a unique label.
- Use an org runner group with "selected workflows" restricted to a single `windows-driver-test.yml` on `main`. **[R]** This feature needs an organization account; check whether it is available on the Free plan.
- Trigger only via `workflow_run` on completion of the build workflow. `workflow_run` executes the workflow definition from the default branch **[R]**. Treat the downloaded artifact as **data**: verify the artifact digest against the build job's attestation output. Do not run PR-controlled scripts on the orchestrator.
- Use `permissions: {}` at top level, minimal per job.
- Use a GitHub Environment `windows-lab` with required reviewers. This gives an approval UX, though GitHub notes it does **not** isolate self-hosted runners.
- Run the runner as an unprivileged user in an ephemeral container or VM that is reset per job.
- Keep the Proxmox token in a root-owned file, readable only by a separate local broker process. The runner user calls the broker's fixed verbs: `clone`, `inject`, `run`, `collect`, `destroy`. The token is never in the runner environment.

**Existing projects and blogs [V]:**

- `jc-lab/test-foundry`: QEMU-based automated testing of Windows drivers with snapshot restore. https://github.com/jc-lab/test-foundry
- Daynix **AutoHCK / HCK-CI**: automated HLK runs for virtio-win drivers on QEMU/KVM. https://kvm-forum.qemu.org/2021/HCK-CI_KVM_Forum.pdf
- Microsoft: driver CI builds on GitHub Actions with WDK NuGet (build only). https://techcommunity.microsoft.com/blog/windowsdriverdev/building-windows-driver-projects-with-ci-and-cd/4379200
- OSR community thread on automated driver build/test: https://community.osr.com/t/recommendations-for-automated-driver-build-test/57615
- `microsoft/windows-drivers-rs` CI: build and package matrix only, with no on-target load tests found in its workflow list **[V]**. Workflows: build, test, lint, codeql, cargo-audit, docs, and others.

---

## 5. CANDIDATE architecture (NOT a decision; requires owner review and approval as a CI trust-boundary change)

**Summary [I]:**

- Build and test-sign on **GitHub-hosted** Windows runners. They hold no secrets, which makes them safe for fork PRs. Use an **ephemeral, per-run test certificate** generated in the job, so no signing secret exists at all.
- A **pull-based orchestrator** on a dedicated Linux VM on the Proxmox host polls GitHub with a GitHub App installation token scoped to `actions:read` and `checks:write` on this one repository. It picks up eligible build runs:
  - `main`, merge-queue, or PRs carrying a maintainer-applied label;
  - fork PRs only after maintainer approval of the run.
- For each job, the orchestrator:
  1. Downloads the artifact and verifies its digest and build-provenance attestation.
  2. Clones a linked clone from the golden template in pool `ci-windows-lab` on an isolated VNet.
  3. Injects the artifact via SSH or WinRM over the lab VNet, or via guest-agent file-write.
  4. Runs a **fixed test harness that is baked into the template**, not supplied by the PR. Test *cases* from the PR are data for the harness. **[I] Open question:** test cases that are themselves executable code are equally untrusted and run only inside the VM, which is acceptable.
  5. Collects JUnit results, Verifier output, `!analyze -v` text, minidumps (size-capped) and ETW traces.
  6. Destroys the VM.
  7. Posts a check run and uploads sanitized logs.
- Full memory dumps stay on the lab storage with a retention limit. They are not uploaded to public CI. Dumps can contain sensitive memory, including the test cert private key, which is ephemeral and so harmless **[I]**.
- Lanes:
  - **L1:** Windows 11 (latest supported), TS-lab, Verifier.
  - **L2:** Windows 11 TS-lab+HVCI, Verifier CI flag. Only if the host CPU benchmark is acceptable.
  - **L3:** Windows Server 2022/2025 evaluation, TS-lab.
  - **Nightly:** IOCTL/filter-port fuzzing, longer soak.
- Golden images are built by **Packer** on a schedule, on a separate build VNet with egress (Windows Update). They are kept in a template pool where the CI token has read/clone rights only. The template config (OVMF with Secure Boot off, testsigning on, vTPM, CPU flags) is applied by an admin, because the CPU `args` need root.

```mermaid
flowchart LR
  subgraph GH["GitHub (public repo)"]
    PR["PR / push / merge queue"]
    B["GitHub-hosted windows-2025 runner<br/>cargo-wdk build + ephemeral test cert<br/>NO secrets, permissions: read"]
    ART["Artifact + build provenance attestation"]
    CHK["Check run: Windows driver lab"]
    PR --> B --> ART
  end

  subgraph PVE["Proxmox VE host (dedicated lab)"]
    subgraph MGMT["Mgmt network"]
      ORCH["Orchestrator VM (Linux)<br/>pull-based daemon<br/>GitHub App: actions:read, checks:write<br/>PVE token: pool-scoped CILabRunner"]
      API["Proxmox API"]
    end
    subgraph TPL["Pool: ci-templates (read/clone only)"]
      T1["Win11 TS-lab template"]
      T2["Win11 TS+HVCI template"]
      T3["Server eval TS template"]
    end
    subgraph LAB["Pool: ci-windows-lab / isolated VNet, no gateway, no SNAT"]
      VM["Disposable linked clone<br/>testsigning ON, Secure Boot OFF<br/>Driver Verifier, crash dump, harness"]
    end
    PKR["Packer build VNet (egress for Windows Update)"]
  end

  ART -- "poll + download (outbound HTTPS only)" --> ORCH
  ORCH -- "clone / start / destroy" --> API
  API --> VM
  T1 & T2 & T3 -. "linked clone" .-> VM
  ORCH -- "inject artifact, run harness, collect results/dumps (SSH/WinRM on lab VNet)" --> VM
  ORCH -- "results, sanitized logs" --> CHK
  PKR -. "scheduled rebuild" .-> TPL
```

**Security invariants the candidate aims for [I] (to be turned into testable criteria if adopted):**

1. No Proxmox credential is ever present in GitHub, in any GitHub-hosted job, or in any VM under test.
2. VMs under test have no route to the LAN, the internet, the Proxmox management interface or the orchestrator's management NIC. Only the orchestrator-initiated ports on the lab VNet are reachable.
3. Every test VM is destroyed or rolled back after each job. No VM serves two jobs. Verify by checking the VM ID / creation time logged per job.
4. The orchestrator never executes artifact content or PR-supplied scripts on itself.
5. Artifacts are accepted only if their digest matches the build run's attestation. The build run must come from an eligible trigger.
6. The test-signing certificate is generated per build and never reused. Neither the lab nor the product trusts it outside the disposable VM.
7. The orchestrator's GitHub credential cannot push code, modify workflows or manage runners.

---

## 6. Open risks

| # | Risk | Severity [I] | Notes |
|---|---|---|---|
| R1 | Lab results are mistaken for evidence of tamper resistance or production load behaviour | High | Section 2 rows 9–15. Track these as deferred invariants. |
| R2 | VM escape from kernel code under test (QEMU/KVM vulnerability) reaches the Proxmox host and the lab network | High | Dedicated host, patched PVE, no other workloads, isolated VNet, minimal virtual devices. |
| R3 | Orchestrator compromise exposes the Proxmox token, which can destroy or clone anything in the lab pool | Medium–High | Pool scoping, broker process, no `Sys.*`, token rotation, audit log review. |
| R4 | Fork-PR abuse of CI (crypto-mining, lab DoS, exfiltration attempts via test output) | Medium | Approval gating, label gating, per-job time and resource caps, output size caps. |
| R5 | HVCI lane infeasible or too slow on the host CPU (Intel reports) | Medium | Benchmark first. The lane may need a different host. |
| R6 | KDNET does not work on Proxmox virtual NICs | Low–Medium | Fall back to serial or EXDI for dev, and crash dumps for CI. |
| R7 | Windows evaluation licence expiry or compliance problems | Medium | Packer rebuild cadence. Owner confirms the licence route. |
| R8 | windows-drivers-rs immaturity: API churn, missing safe abstractions, extensive `unsafe` | High for production, Medium for dev | Pin versions. An unsafe-review gate for every FFI block, per governance. |
| R9 | WHCP certifiability of a Rust driver is unconfirmed by Microsoft | High (release) | Microsoft has promised guidance. Track it. |
| R10 | Platform direction: WESP and the 2026 kernel trust policy shrink third-party kernel access. MVI is unattainable without an entity and a commercial product. | High (strategic) | Sensor abstraction. Keep ETW / user-mode back-ends viable. |
| R11 | Windows Server needs HLK/WHCP-signed drivers (attestation insufficient) | High (release) | Server support implies the full HLK path. |
| R12 | Crash dumps and logs leak sensitive data into public CI artifacts | Medium | Upload only `!analyze` text and capped minidumps. Keep full dumps local with a retention limit. |
| R13 | Shared dev server resource contention, if the lab is co-hosted | Medium | Governance prefers a dedicated host. |

## 7. Questions the owner must decide

1. Which CI execution model: **(d)** pull-based orchestrator, hardened **(a)**, or another? Any choice is a CI trust-boundary change that requires your approval.
2. Is a **dedicated** Proxmox host available for the lab? What CPU vendor and generation does it have? This decides HVCI lane feasibility.
3. Which Windows targets are in the dev matrix (Windows 11 versions, Server 2022/2025, ARM64?), and which is the minimum supported OS?
4. Licensing route for test VMs: evaluation media with a scheduled rebuild, or a Visual Studio subscription / volume licence? Please confirm evaluation-licence compliance for CI use.
5. Should fork PRs ever reach the Windows lab? If so, what gate: maintainer label, approval, or post-merge only?
6. Retention and publication policy for crash dumps and kernel logs: what may appear in public CI?
7. Is an HVCI-enabled lane required for "done" on driver tasks, or only nightly?
8. Do you accept the **sensor abstraction** principle (driver / ETW / future WESP back-ends) as an ADR candidate?
9. Should the kernel driver be gated behind an earlier user-mode-only (ETW-based) milestone, given section 3 and R10?
10. Artifact provenance: is GitHub artifact attestation acceptable as the integrity mechanism between build and lab?
11. Which tool for VM lifecycle: Terraform `bpg/proxmox`, or a minimal reviewed API script? Packer for golden images?
12. Should the release-dependency track (legal entity, EV cert / HDC, Artifact Signing, MVI, lab certification) be recorded now as an explicit roadmap item with an owner, given that MVI also requires independent AV-lab certification?

## 8. Verification gaps in this research

- I did not locate the primary Microsoft Learn page for WESP requirements. The MVI-only, Artifact Signing program-type and build-number claims are from a secondary source.
- VBS/HVCI with Secure Boot **off** under test signing is not confirmed (marked [R]). It needs an empirical test in a Proxmox VM.
- KDNET on current QEMU/Proxmox (2026) is not verified. The OSR data is from 2021.
- `bpg/proxmox` capabilities and the GitHub org runner-group "selected workflows" availability on the Free plan are not verified.
- Whether test-signed ELAM/AM-PPL works in test mode rests only on forum anecdote.
- All timings and resource numbers are estimates and must be measured.
