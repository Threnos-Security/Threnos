# Competitive workflow assessment: can an organization replace its commercial EPP/EDR with a free-software product?

Research date: 2026-12-05. Status: research input for planning, not an approved decision.

## 1. Method

- **Test applied:** For each product and workflow, the question is whether the workflow works end to end inside the product, at a maturity an enterprise SOC would accept in place of ESET PROTECT + Inspect, Microsoft Defender for Endpoint (MDE) P2, or CrowdStrike Falcon. Having a related feature, or being able to build one from scripts, does not count as replacement.
- **Availability scale:** **N** = None; **S** = only through scripts, custom artifacts or third-party integration; **P** = partial native (part of the workflow, some platforms only, or detection without the action); **F** = full native.
- **Maturity scale:** **Exp** = experimental or early; **Basic** = works but limited, little hardening or scale evidence; **Prod** = used in production with documented operations; **Ent** = enterprise-grade (scale, RBAC, audit, support, independent efficacy evidence). Cells read "Availability/Maturity", for example `F/Ent`.
- **Evidence labels:** [V] = verified in a source fetched or searched during this session (URL given). [R] = recalled, not re-verified this session. [I] = my inference from the verified facts. The matrix ratings are **[I] judgements** built on the cited facts in sections 3 and 4.
- **Limits of this research:**
  - These are desk ratings from documentation, vendor pages, test-lab reports and secondary roundups. No hands-on testing was done.
  - Commercial products were checked only on points that set the baseline. Their maturity is taken as `Ent` unless a documented gap applies.
  - Some secondary sources (Heimdal's 2026 roundup, community forum posts) are marked where used.
  - Elastic is split into two columns, because the free Basic tier and the paid tiers differ materially.

## 2. Matrix (Windows-first; Linux differences noted in brackets)

| Workflow | ESET PROTECT+Inspect | MDE P2 | CrowdStrike Falcon | Wazuh 4.14 | Velociraptor | Elastic Defend (Basic, free) | Elastic Defend (Platinum/Ent, paid) | OpenEDR | osquery + Fleet (free) | Falco / Tetragon (Linux only) | Rustinel |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 Endpoint-local prevention | F/Ent | F/Ent | F/Ent [Linux: F/Prod] | N (S/Basic: post-alert AR) | N | P/Prod (malware only) | F/Ent | N | N | Falco N; Tetragon P/Prod | N |
| 2 Behavioural detection | F/Ent | F/Ent | F/Ent | P/Prod (log/rule based) | P/Prod | P/Prod (SIEM rules; endpoint behaviour protection is paid) | F/Ent | P/Basic | P/Basic | F/Prod (container/host syscalls) | P/Exp |
| 3 Malware detection | F/Ent | F/Ent | F/Ent | S/Basic (FIM+VT/YARA/ClamAV) | P/Basic (YARA hunts) | F/Ent (lab-tested) | F/Ent | N | P/Basic (YARA/IoC) | N | P/Basic (YARA on exec) |
| 4 Process and execution control | F/Ent | F/Ent (restrict app execution: Windows only) | F/Ent | S/Basic | S/Basic | P/Basic (blocklist) | F/Prod | N | S/Basic | Tetragon P/Prod; Falco N | S/Exp |
| 5 Tamper resistance | F/Ent | F/Ent Win; [Linux: P/Basic, audit-only preview] | F/Ent [R] | P/Basic (Linux uninstall gate only; Windows N) | N [R] | N (Platinum+) | P/Prod (uninstall token; admin-bypassable) | P/Basic (self-protection driver) | N | N | N (stated) |
| 6 Centralized policy management | F/Ent | F/Ent | F/Ent | P/Prod | P/Prod | F/Prod | F/Ent | P/Exp | P/Prod | P/Prod (k8s CRDs/Helm) [R] | N |
| 7 Threat hunting | F/Ent | F/Ent | F/Ent | P/Prod | F/Ent | F/Prod | F/Ent | P/Basic | F/Prod | P/Basic | P/Basic (via external SIEM) |
| 8 Incident investigation | F/Ent | F/Ent | F/Ent | P/Basic | F/Prod (DFIR) | P/Prod | F/Ent | P/Basic | P/Basic | P/Basic | N |
| 9 Integrated response actions | F/Ent | F/Ent | F/Ent | S/Basic | P/Prod | N (Enterprise) | F/Ent | N | S/Basic | S/Basic (Talon, k8s) | S/Exp |
| 10 Encrypted quarantine and restore | F/Ent [R] | F/Ent (Win; restore via CLI) | F/Ent | N (delete only) | N | P/Prod [R] | F/Prod [R] | N | N | N | N |
| 11 Endpoint isolation | F/Ent | F/Ent (Win/mac/Linux) | F/Ent | S/Basic (IP drop only) | P/Prod (Win IPsec, Linux nftables) | N | F/Ent | N | N | S/Basic (pod NetworkPolicy) | N |
| 12 Enterprise deployment and maintenance | F/Ent | F/Ent | F/Ent [Linux kernel/RFM caveat] | F/Prod | P/Prod (10–15k/server) | F/Prod | F/Ent | P/Exp | P/Prod (agent-version control is paid) | P/Prod (k8s); Basic on bare hosts | P/Basic |
| 13 Analyst usability | F/Ent | F/Ent | F/Ent | P/Prod | P/Prod (needs DFIR skill) | F/Prod | F/Ent | P/Basic | P/Prod | P/Basic | P/Basic |
| 14 Fully open-source (OSI) agent + server + console | N | N | N | **F** (GPLv2; 5.0 engine AGPL per secondary) | **F** (AGPL-3.0) | N (ELv2/proprietary endpoint) | N | N (CASL) | P (MIT core; `ee/` proprietary) | **F** (Apache-2.0) | **F** agent only (Apache-2.0; no server or console) |

Reading the matrix: the commercial columns are near-uniformly `F/Ent`. No free-software column reaches `F/Prod` across workflows 1, 3, 5, 9, 10 and 11 at the same time.

## 3. Per-product notes with evidence

### Commercial baseline

**Microsoft Defender for Endpoint P2**
- **Response actions:** One device-page action set covers live response, investigation package, AV scan, restrict app execution, isolate, contain device, contain user and an Action center audit trail. [V] https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts
- **Plan 1 is limited:** It includes only manual AV scan, isolate, stop-and-quarantine and indicators. [V] same URL
- **Isolation:** Covers Windows, macOS and Linux (Linux needs iptables). Isolation lifts automatically after 7 days, and an offline device is retried for 3 days. [V] same URL
- **Restrict app execution:** Windows only, enforced through a WDAC code-integrity policy. [V] same URL
- **Stop and quarantine file:** Windows only. Restoring a file requires running `MpCmdRun -Restore` on each device. Quarantined files can be cloud-backed for download. The action is capped at 1,000 devices. [V] https://learn.microsoft.com/en-us/defender-endpoint/respond-file-alerts
- **Restore is not one-click:** The restore step above is an example of a rough edge even in the market leader. [I]
- **Tamper protection:** Blocks on Windows and macOS. On Linux it is audit-only and in preview. [V] https://learn.microsoft.com/en-us/defender-endpoint/prevent-changes-to-security-settings-with-tamper-protection
- **Independent tests:**
  - AV-Comparatives Business Security Test Aug–Nov 2025: 99.1% real-world protection with 2 false positives (FP), and 100% malware protection. [V] https://av-comparatives.org/tests/business-security-test-2025-august-november/
  - Microsoft skipped MITRE ATT&CK Evaluations Enterprise 2025. [V] https://www.scworld.com/brief/palo-alto-microsoft-sentinelone-skip-2025-mitre-attck-evaluations

**CrowdStrike Falcon**
- **Network containment:** Limits a host to the Falcon cloud plus admin-allowed IPs. [V] https://www.crowdstrike.com/blog/tech-center/network-contain-endpoint-falcon/
- **Real Time Response (RTR):** Three permission tiers. [V] https://developer.crowdstrike.com/accomplish/automate-response/
- **Quarantine:** There is a Quarantine API with release. [V] https://developer.crowdstrike.com/api-reference/collections/quarantine/
- **Linux kernel caveat:** On an unsupported kernel the Linux sensor drops to "Reduced Functionality Mode" and sends heartbeats only. [V] https://oit.duke.edu/help/articles/kb0038677/
- **Linux containment regression:** Sensors older than 7.23 failed network containment on RHEL 9.6/10 after eBPF verifier changes. [V] https://access.redhat.com/node/7128059
- **What the Linux caveats mean:** Even the leader has real Linux maturity caveats. [I]
- **Independent tests:**
  - AV-Comparatives Aug–Nov 2025: 99.3% real-world protection with 20 FPs. It was rated "Very high" on the uncommon-files false-alarm test. [V] AV-Comparatives URL above
  - Took part in MITRE 2025. [V] https://www.securityweek.com/mitre-posts-results-of-2025-attck-enterprise-evaluations/

**ESET PROTECT + ESET Inspect**
- **Response actions:** Isolate from network (ESET-to-ESET traffic still allowed), kill process, and block executable by SHA-1/SHA-256. "Clean & block" deletes the file. Actions can be triggered automatically by rules and have rate limits. There is a REST API for isolate and reconnect. [V] https://help.eset.com/ei_navigate/2.8/en-US/rule_remediate.html ; https://help.eset.com/ei_rules/3.2/en-US/actions.html
- **Independent tests:**
  - AV-Comparatives Aug–Nov 2025: 100% real-world protection with 6 FPs, and 100% malware protection. [V]
  - Took part in MITRE 2025. [V]
- **Quarantine:** Encrypted local quarantine with restore from the console. [R]

### Free / open / source-available

**Wazuh (4.14.x stable; 5.0 at release-candidate stage)**
- **Licence:** GPLv2 for 4.x, with an AGPLv3+ engine in 5.0 code. [V, secondary] https://heimdalsecurity.com/blog/open-source-edr-tools/
- **Malware detection:**
  - Wazuh detects malware through rootcheck signatures, FIM combined with VirusTotal/CDB hash lists, YARA, and ingestion of ClamAV and Windows Defender logs. [V] https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/index.html
  - The docs note that "on its own, the FIM module cannot detect malicious files". [V] same URL
  - The docs describe no blocking. [V] same URL
- **Default active-response scripts:** On Linux they are firewall-drop, host-deny, disable-account, route-null and similar. On Windows there are only `netsh` IP block, `route-null` and restart. [V] https://documentation.wazuh.com/current/user-manual/capabilities/active-response/default-active-response-scripts.html
- **Malware removal:** Works by deleting files through a custom active-response script driven by VirusTotal. It is not a quarantine. [V] https://documentation.wazuh.com/current/user-manual/capabilities/active-response/ar-use-cases/removing-malware.html
- **Anti-tampering:** Linux only. It requires manager validation before the package is uninstalled. [V] https://documentation.wazuh.com/current/user-manual/agent/agent-management/anti-tampering.html
- **4.14 additions:** Agent config hot-reload and IT Hygiene inventory. [V] https://wazuh.com/blog/introducing-wazuh-4-14-0/
- **5.0:** Brings a rebuilt engine with Sigma support. In-place upgrade from 4.x is reportedly unsupported. [V, secondary/community] https://groups.google.com/g/wazuh/c/aD4iCWMN4Yc
- **Assessment:** A mature, FOSS SIEM/XDR-style platform, strong on log analytics, FIM, compliance and fleet operations. It is not an EPP: there is no on-access prevention, no quarantine, and no real tamper resistance on Windows. [I]

**Velociraptor**
- **Licence and ownership:** AGPL-3.0, developed under Rapid7. [V] https://raw.githubusercontent.com/Velocidex/velociraptor/master/LICENSE ; https://docs.velociraptor.app/docs/overview/
- **Positioning:** A DFIR, hunting and monitoring platform, not prevention. [V] overview URL
- **Isolation:**
  - Native quarantine on Windows uses a local IPsec policy. It is re-applied every 10 minutes and undone when the query ends. [V] https://docs.velociraptor.app/artifact_references/pages/windows.remediation.quarantine
  - Native quarantine on Linux uses nftables. [V] https://docs.velociraptor.app/artifact_references/pages/linux.remediation.quarantine
- **Scale:** A single server serves 10k–15k endpoints, with multi-frontend for more. [V] https://docs.velociraptor.app/docs/deployment/server/multifrontend/
- **Security patching:** The docs advise updating to 0.77.3+ for multiple CVEs, so operators need a patch discipline. [V] overview URL
- **Assessment:** Best-in-class FOSS hunting and investigation, and production-grade isolation. It covers no EPP workflows. [I]

**Elastic Security / Elastic Defend**
- **Licensing:**
  - The `elastic/endpoint` repository is licensed under Elastic License 2.0 (ELv2). It serves for issues and releases, and no agent source is visible. [V] https://github.com/elastic/endpoint ; https://raw.githubusercontent.com/elastic/endpoint/main/LICENSE.txt
  - Detection content in `protections-artifacts` is ELv2. [V] https://github.com/elastic/protections-artifacts
  - Only the Linux eBPF modules are GPL-2.0/BSD-2. [V] https://www.elastic.co/third-party-dependencies
  - The AGPL option added in 2024 covers Elasticsearch and Kibana source, not the endpoint. [V] https://www.businesswire.com/news/home/20240829537786/en/Elastic-Announces-Open-Source-License-Elasticsearch-Kibana
  - ELv2 is not an OSI licence. [R; SPDX lists it as Elastic-2.0]
  - The endpoint core engine appears to be closed or source-unavailable. [I]
- **Tiers:**
  - Malware protection (Windows/macOS/Linux), blocklist, attack surface reduction and event collection are not marked paid, so they are available on Basic. [V] https://www.elastic.co/guide/en/security/8.19/configure-endpoint-integration-policy.html
  - Ransomware protection (Windows only), memory-threat and malicious-behaviour protection need Platinum/Enterprise. [V] same URL
  - Response actions are Enterprise. [V] same URL
  - Host isolation needs "the appropriate subscription", which earlier docs name as Enterprise. [V] https://www.elastic.co/guide/en/security/current/host-isolation-ov.html ; https://www.elastic.co/guide/en/security/8.19/host-isolation-ov.html
  - Agent tamper protection needs Platinum+. It is an uninstall token that "does not stop administrators". [V] https://www.elastic.co/guide/en/security/current/agent-tamper-protection.html
- **Efficacy evidence:** AV-Comparatives Aug–Nov 2025: 100% real-world protection with 13 FPs, and 100% malware protection. [V] AV-Comparatives URL above
- **Assessment:** Among the products here with a free tier, Elastic is the **only one with third-party-lab-validated prevention efficacy**. But it is not free software, and the free tier lacks behaviour protection, response, isolation and tamper protection. [I]

**OpenEDR (Xcitium / Comodo)**
- **Licence:** The Comodo Available Source License (CASL). It is source-available, its terms end if you charge fees, and it allows use only in free applications. It is **not OSI open source**. [V] https://raw.githubusercontent.com/ComodoSecurity/openedr/main/LICENSE.md
- **Components:** Windows kernel components (minifilter, process/registry monitors, a self-protection provider, a network monitor). Telemetry goes to self-hosted ELK or a vendor portal. [V] https://github.com/ComodoSecurity/openedr
- **Maintenance:** No substantive code changes since 2022, and the hosted option keeps only 3 days of events. [V, secondary] Heimdal URL above
- **Assessment:** Dormant, telemetry-centric and unsuitable as a replacement. [I]

**osquery + Fleet**
- **Licences:** osquery is Apache-2.0/GPLv2. [V, secondary] Heimdal URL. Fleet is MIT except the `ee/` directory, which is proprietary and requires a paid subscription for production use. [V] https://github.com/fleetdm/fleet/blob/main/LICENSE ; https://raw.githubusercontent.com/fleetdm/fleet/main/ee/LICENSE
- **Free tier:** Policies, CVE scanning, script execution, YARA/custom-IoC malware detection and "incident response". [V, inferred from checkmark layout] https://fleetdm.com/pricing
- **Premium:** RBAC, audit logging, agent-version control and lock/wipe. [V, same caveat] same URL
- **Isolation:** Not listed. [V] same URL
- **Assessment:** Excellent visibility and hunting. Response is scripts. There is no prevention or tamper resistance. [I]

**Falco / Tetragon (Linux and Kubernetes)**
- **Falco:** Apache-2.0, CNCF-graduated, and detection-focused. [V, secondary] Heimdal URL. Response relies on the separate Falco Talon (pod labelling, NetworkPolicy, pod deletion). [V] https://falco.org/blog/falco-talon-v0-1-0
- **Tetragon enforcement:** Enforces in the kernel by overriding return values on syscalls/security hooks, or by SIGKILL. SIGKILL alone does not guarantee the operation is blocked. [V] https://tetragon.io/docs/concepts/enforcement/
- **Tetragon licence:** Apache-2.0. [R]
- **Assessment:** Production-grade Linux runtime detection and inline enforcement for workloads. It has no Windows support, no malware engine, no quarantine and no desktop-fleet tooling. [I]

**Rustinel**
- **Licence and platforms:** Apache-2.0. Windows (ETW) and Linux 5.8+ (eBPF) are stable, and macOS is experimental. [V] https://github.com/Karib0u/rustinel
- **Detection:** Sigma, YARA and IOC engines, with ECS NDJSON output. [V] same URL
- **Stated non-goals:** "Not a replacement for a commercial EDR". It has no anti-tamper, no pre-execution blocking and no management console. [V] same URL
- **Response and gaps:** Optional active response with a dry-run mode. YARA memory scanning is still in development. [V] https://www.helpnetsecurity.com/2026/05/11/rustinel-open-source-endpoint-detection-windows-linux/
- **Relevance:** The closest architectural analogue to a Rust EPP+EDR. It is explicitly a detection engine. [I]

**Other notable 2024–2026 projects**
- **Kunai:** Linux, eBPF, written in Rust, GPL-3.0, a "Sysmon for Linux". [V] https://www.helpnetsecurity.com/2025/02/19/kunai-open-source-threat-hunting-tool-for-linux/
- **Fibratus:** Windows, Apache-2.0, kernel-event rule engine, no central console. [V, secondary] Heimdal URL
- **GRR:** Apache-2.0 remote forensics. [V, secondary]
- **OSSEC:** GPLv2 host intrusion detection (HIDS). [V, secondary]
- **Security Onion:** Mixed licences, including ELv2. [V, secondary]
- **Sysmon:** Freeware under a Microsoft EULA, telemetry only. [V, secondary]
- **LimaCharlie:** A commercial platform. [V, secondary]
- **ClamAV:** A GPL AV engine with Linux on-access scanning (`clamonacc`). It has no enterprise console and weak results on modern Windows threats. [R]
- **Assessment:** None of these changes the gap analysis below. [I]

## 4. Where no free-software product reaches replacement maturity

"Free software" here means an OSI licence for agent, server and console, which excludes Elastic, OpenEDR and Fleet `ee/`. [I, based on the licence evidence above]

| Workflow | Best FOSS today | Gap to replacement |
|---|---|---|
| 1 Endpoint-local prevention (Windows) | None | No FOSS product blocks pre-execution on Windows with an on-access engine. Tetragon covers Linux workloads only. **Gap: total on Windows.** |
| 3 Malware detection with validated efficacy | Wazuh+YARA/ClamAV, Rustinel YARA | No FOSS product appears in AV-Comparatives, AV-TEST or SE Labs results. Signature/ML content pipelines, cloud reputation and FP management are missing. **Gap: total, both platforms.** |
| 4 Process/execution control | Tetragon (Linux) | Windows has nothing native beyond scripts. There is no application-control policy workflow. |
| 5 Tamper resistance | Wazuh (Linux uninstall gate) | No FOSS agent has kernel-backed self-protection, protected-process status (needs MVI/ELAM) or a Windows uninstall gate. **Gap: total on Windows.** |
| 9 Integrated response | Velociraptor | Response is real but artifact- or script-driven. Approval workflows, a per-action RBAC model and an incident-bound audit trail are thinner than the commercial "Action center" model. |
| 10 Encrypted quarantine and restore | None | Wazuh deletes files, and Velociraptor offers no native file quarantine. **Gap: total.** |
| 11 Isolation | Velociraptor (Windows/Linux) | Production-grade, but tied to a DFIR tool. There is no macOS, no selective-isolation policy UX and no auto-isolation from detections. |
| Cross-cutting | — | There is **no single integrated console** spanning prevention → alert → investigation → response → recovery. Every FOSS route needs several products. |

Workflows where FOSS is genuinely competitive: 7 threat hunting (Velociraptor, osquery), 8 investigation (Velociraptor), 12 deployment at moderate scale (Wazuh), and 2 behavioural detection on Linux workloads (Falco/Tetragon). [I]

## 5. Strongest free-software combination today, and why it still falls short

**Combination:** [I]
- **Wazuh:** fleet agent, SIEM/correlation, FIM, compliance, vulnerability inventory, deployment and health.
- **Velociraptor:** hunting, DFIR and host isolation.
- **osquery:** state queries.
- **Falco + Tetragon:** Linux and Kubernetes runtime detection and enforcement.
- **YARA/ClamAV:** file scanning.
- **Sigma content:** across all of the above.

**Why it still falls short of replacement:** [I unless marked]
1. There is no Windows prevention layer. The realistic deployment keeps **Microsoft Defender Antivirus** (proprietary, but bundled with Windows) as the EPP. So the result is "FOSS EDR plus vendor AV", not a replacement. This hybrid is the most credible zero-licence-cost option today. Note that Defender AV alone tested at 99.1% real-world protection in the Aug–Nov 2025 AV-Comparatives test (Defender AV with Microsoft Endpoint Manager (MEM) in the test's product name). [V for that test result]
2. There is no tamper resistance on Windows, no encrypted quarantine or restore, and no auto-containment. Each of these is a CISO checklist item. [I; facts V above]
3. There are 3–5 consoles, three agents per host, separate RBAC/audit models and glue scripts. The integration burden falls on the customer, and no single vendor carries accountability or an SLA. [I]
4. There is no independent efficacy evidence (AV-lab, MITRE) for any FOSS component. [I; based on absence from AV-Comparatives Aug–Nov 2025 roster, which is V]
5. The combined agent footprint (performance, CPU, memory) has not been benchmarked. [I]

**Conclusion:**
- **Linux server fleets:** a FOSS stack can approach replacement, with Tetragon enforcement plus Wazuh/Velociraptor, if malware scanning is de-emphasised.
- **Windows desktop/server estates:** no FOSS combination can replace ESET, MDE or Falcon today. [I]

## 6. Implications for a new entrant

### Workflows that must reach at least Production maturity

These are the workflows a credible replacement claim needs on Windows and Linux. [I]
- **Must-have:**
  - 1 prevention (on-access/pre-execution, with ransomware behaviour)
  - 2 behavioural detection
  - 3 malware detection
  - 5 tamper resistance (Windows: driver-backed self-protection and protected service)
  - 6 central policy
  - 9 response with RBAC and audit
  - 10 encrypted quarantine with restore
  - 11 isolation with fail-safe recovery
  - 12 mass deploy/upgrade/health
  - 13 one integrated analyst console
- **Can lag at Basic for an initial claim:** 4 application control, 7 hunting and 8 deep investigation, because FOSS tools such as Velociraptor and osquery can complement here.
- **Without the must-haves:** the product is a FOSS EDR to run alongside Defender AV, which is a legitimate but different positioning.

### Evidence buyers expect

1. **Independent efficacy tests:**
   - AV-Comparatives Business/Enterprise tests report protection rates *and* false positives. Elastic's 13 FPs vs ESET's 6 show that FPs are scrutinised. [V] AV-Comparatives URL
   - AV-TEST and SE Labs certifications. [R]
2. **Microsoft Virus Initiative (MVI) membership:**
   - MVI requires certification by an approved lab within the last 12 months. The labs listed include AV-Comparatives, AV-TEST, SE Labs and VB100. [V] https://learn.microsoft.com/en-us/defender-xdr/virus-initiative-criteria
   - **ELAM (Early Launch Anti-Malware) drivers require MVI membership.** [V] https://learn.microsoft.com/en-us/windows-hardware/drivers/install/elam-prerequisites
   - MVI membership reportedly also gates running as a protected process and registering as primary AV. [V, vendor claim only] https://fieldeffect.com/blog/field-effect-earns-microsoft-virus-initiative-mvi-membership
   - This is a **structural prerequisite for Windows tamper resistance and EPP replacement**, and it depends on lab results first. [I]
3. **MITRE ATT&CK Evaluations:**
   - The participants in 2025 were CrowdStrike, ESET, Sophos, Trend Micro, WithSecure and others. [V] https://www.mitre.org/news-insights/news-release/mitre-attck-evaluations-advance-cloud-security-and-counter-espionage
   - Microsoft, Palo Alto and SentinelOne withdrew, so this evidence is valued but no longer universal. [V] scworld URL
4. **Operational evidence:** [R/I]
   - Performance-impact results (the AV-Comparatives performance test)
   - Kernel/OS compatibility matrices. Falcon's RFM and RHEL containment issues show why.
   - Signed, reproducible releases with a supported upgrade/rollback path
   - A documented support model and vulnerability-disclosure SLA
   - Third-party security audit of the agent and server
   - For any hosted offering: SOC 2/ISO 27001
5. **Detection-content operations:** [I]
   - A continuously updated content pipeline (signatures/ML/rules) with an FP-response process
   - Cloud or offline reputation
   - Rapid content rollback. The July 2024 Falcon content-update outage made staged content deployment a buyer question. [R]

### Strategic note

[I] A FOSS entrant's realistic differentiators are:
- a genuinely OSI-licensed full stack, a niche none of the products assessed here fills
- transparency of rules and code
- self-hosting and data sovereignty
- Linux-first enforcement

The hardest barriers are not features but **efficacy evidence, MVI/ELAM access and detection-content operations**. These need sustained funding and lab participation, and should be planned as first-class workstreams, not post-release activities.
