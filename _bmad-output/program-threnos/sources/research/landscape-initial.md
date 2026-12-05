---
source: research subagent (desk research)
date: 2026-12-05
labels: "[V] verified in a cited source this session; [R] recalled, unverified; [inference] agent inference"
note: First-pass landscape and platform-feasibility scan. Superseded in depth by competitive-workflows.md and windows-driver-test-infra.md, kept for provenance.
---

# Initial research: open-source EDR landscape and platform feasibility

## 1. Competitive landscape
- **Wazuh** — GPLv2 [V] (https://github.com/wazuh/wazuh). Agents Windows/Linux/macOS [R]. No kernel driver; prevention limited to scripted "active response" after detection [V] (https://groups.google.com/g/wazuh/c/4qX0b09yrHQ). Described by third parties as SIEM/XDR with "EDR-like" features [V] (https://ayinedjimi-consultants.fr/articles/wazuh-plateforme-xdr-siem-open-source). Mature, widely deployed.
- **Velociraptor** — AGPL-3.0 [V], owned by Rapid7 [V]. DFIR/hunting with central GUI, Windows/Linux/macOS; no inline real-time blocking. Abused as attacker C2 [V] (https://www.rapid7.com/blog/post/pt-identifying-and-mitigating-potential-velociraptor-abuse/).
- **OpenEDR (Comodo/Xcitium)** — Windows kernel minifilter [V]; CVE-2025-69784 (CVSS 8.8) local privilege abuse via IOCTL in 2.5.1 driver [V] (https://cvefeed.io/vuln/detail/CVE-2025-69784); maintenance described as stagnant.
- **osquery + Fleet** — visibility/querying only, no prevention [R].
- **Elastic Defend** — strongest free prevention-capable EDR, but not FOSS; 2024 AGPL option covers parts of Elasticsearch/Kibana source only [V] (https://www.businesswire.com/news/home/20240829537786/en); only Linux eBPF modules GPL-2.0/BSD [V] (https://www.elastic.co/third-party-dependencies).
- **Falco / Tetragon / Tracee** — Linux-only, container-focused; Tetragon Override needs `CONFIG_BPF_KPROBE_OVERRIDE` [V].
- **Rust projects** — Rustinel (Apache-2.0; ETW + eBPF, user mode, detection-first, no console) [V] (https://www.helpnetsecurity.com/2026/05/11/rustinel-open-source-endpoint-detection-windows-linux/); Sanctum (abandoned Windows PoC) [V] (https://github.com/0xflux/sanctum).

## 2. Windows feasibility
- Attestation signing needs Hardware Dev Center + EV certificate → legal entity [V] (https://learn.microsoft.com/windows-hardware/drivers/dashboard/code-signing-attestation); "for testing purposes only", Windows 10/11 desktop only [V].
- Windows Server 2016+ loads only HLK-tested, dashboard-signed drivers [V] (https://learn.microsoft.com/windows-hardware/drivers/dashboard/driver-signing-offerings). ELAM needs HLK submission [V].
- ELAM submissions require MVI membership [V] (https://learn.microsoft.com/en-us/windows-hardware/drivers/install/elam-prerequisites). AM-PPL requires an ELAM driver; all loaded DLLs signed with that cert; no UI [V] (https://learn.microsoft.com/en-us/windows/win32/services/protecting-anti-malware-services-).
- MVI criteria: commercially available product with real-time protection; organisation with industry reputation, NDA and program licence; Microsoft Trusted Signing; certification by accepted test lab in last 12 months [V] (https://learn.microsoft.com/en-us/defender-xdr/virus-initiative-criteria).
- Windows Resiliency Initiative; Windows endpoint security platform GA on Windows 11 Nov 2026 with user-mode filtering [V] (https://techcommunity.microsoft.com/blog/windows-itpro-blog/whats-next-windows-endpoint-security-platform/4572663); access criteria and Server timeline not published.

## 3. macOS
- `com.apple.developer.endpoint-security.client` is a restricted entitlement requested from Apple [V] (https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.endpoint-security.client); anecdotal reports of long waits and dev-only approvals [V, anecdotal].

## 4. Linux
- BPF LSM: 5.7+ x86_64, 6.4+ arm64; requires `bpf` in `CONFIG_LSM` or `lsm=` boot parameter, rarely default [V] (https://aquasecurity.github.io/tracee/dev/docs/install/lsm-support). RHEL/Rocky 9 default unverified; RHEL 8 not available [R].
- CO-RE/BTF: RHEL 8.2+, Fedora 31+, Ubuntu 20.10+, Debian 11 ship BTF [V] (https://github.com/libbpf/libbpf).
- fanotify FAN_OPEN_EXEC_PERM since Linux 5.0 [V] (https://man7.org/linux/man-pages/man2/fanotify_mark.2.html).

## Implications (agent's, not decisions)
1. Position on the specific gap rather than "no mature FOSS EDR".
2. Commercial-grade Windows kernel prevention is entity-dependent at release time.
3. Track the Windows endpoint security platform's access terms.
4. Windows Server without HLK drivers ⇒ user-mode only.
5. Linux is the more tractable prevention platform.
6. Defer macOS.
7. Tamper resistance will be weaker than commercial products; state openly.
8. Control plane and console effort likely rivals the agents.
