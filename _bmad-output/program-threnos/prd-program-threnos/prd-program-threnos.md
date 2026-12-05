---
title: "Threnos — Program PRD"
template: prd-program
label: "Program PRD"
version: 1.1.0
status: final
created: "2026-12-05"
updated: "2026-12-05"
sources:
  - ../sources/discovery-interview-2026-12-05.md
  - ../sources/preliminary-design-notes.md
  - ../sources/research/landscape-initial.md
  - ../sources/research/competitive-workflows.md
  - ../sources/research/windows-driver-test-infra.md
  - ../sources/research/sovereign-cloud-confidential-computing.md
---

# Threnos — Program PRD

## Table of Contents

- [Problem and vision](#problem-and-vision) — why Threnos exists, who it serves, end state
- [Scope and non-goals](#scope-and-non-goals) — Wave 1, later waves, never
- [OKRs](#okrs) — graded outcomes
- [Invariants](#invariants) — rules every initiative inherits
- [Shared nouns and seams](#shared-nouns-and-seams) — cross-initiative nouns and contracts
- [Initiative map](#initiative-map) — INIT-01.. and Wave 1
- [Rollout and integration strategy](#rollout-and-integration-strategy) — waves and gates
- [Deferred decisions and risks](#deferred-decisions-and-risks) — OQ-N and program risks

## Problem and vision

Readers: the owner (principal architect), the architecture facilitator and reviewers, and the agents that will slice and build. Built on the [discovery interview](../sources/discovery-interview-2026-12-05.md), the owner's [preliminary design notes](../sources/preliminary-design-notes.md) (background only) and four desk-research reports in [sources/research](../sources/research/).

**Problem.** No free-software product lets an organization replace its commercial endpoint protection (ESET PROTECT, Microsoft Defender for Endpoint, CrowdStrike Falcon). Free projects cover parts of the job: Wazuh (fleet operations, reactive scripted response), Velociraptor (hunting and investigation), Falco/Tetragon (Linux runtime detection). None combines endpoint-local prevention, behavioural and malware detection, tamper resistance, encrypted quarantine, isolation and one analyst console in a single integrated product. The strongest free combination today still depends on proprietary vendor antivirus for prevention and spreads work over three to five consoles ([competitive analysis](../sources/research/competitive-workflows.md)).

**Who has it.** Small, medium and large organizations that care where their security data lives and want a free-software option they can inspect, self-host or run as a sovereign service.

**What Threnos is.** One cohesive, fully free-software EPP + EDR platform, written in Rust, analyst-first, with technical honesty about what each protection does and does not withstand. Benchmark: an organization could realistically replace its commercial endpoint protection with Threnos, judged per workflow on availability and operational maturity.

**Editions.**
- **Threnos Community** — self-hosted: Docker Compose in the first release, or build from source; a bootable ISO (enterprise distribution base) and Kubernetes deployment come later.
- **Threnos Cloud** — an additional, later offering: one dedicated stack per customer, managed through a Management API that has no access to customer data; technical, not contractual, data sovereignty.

**End state.** 12 months: a Linux EPP + EDR baseline on newest Debian (server) and newest Fedora (Workstation), plus a Windows proof of concept showing the agent–server protocol works on both platforms. Vision: a general-purpose Linux EDR, then Windows, with endpoint telemetry correlated across many endpoints. 3 years: multiple organizations have adopted Threnos and Threnos Cloud is running.

**Development reality.** Initial development is the owner plus AI agents. No legal entity yet; incorporation follows proof that Threnos works and is needed.

## Scope and non-goals

- **In, first 12 months:**
  - **Linux endpoint, the focus.** Narrow start for a solid baseline: newest Debian (server) and newest Fedora (Workstation). This means both SELinux (Fedora) and AppArmor (Debian) self-protection from the start.
  - **Windows protocol proof.** Enough of the Windows agent to prove the agent–server protocol works on both platforms, with some telemetry; test-signed kernel detection and prevention development in disposable lab VMs continues on the development roadmap (INIT-03); only production distribution waits for its release dependencies.
  - **Server and console** for one tenant per installation.
  - **Group-based scoped administration** — hosts in groups; roles grant rights per group.
  - **Dionysus** — a library that enriches Linux telemetry with Wine awareness; not a separate product.
  - **Deployment:** Docker Compose for the server. x86_64 only.
  - **Management API scaffold** — basic lifecycle commands only (restart services, shut down), so the Cloud has a foundation later. In Community it ships disabled; enabling it is an explicit local administrator action; it is reachable only through a local Unix socket and requires authentication from the start. The Cloud later adds a separate service that publishes a port and uses that socket (a security consideration for INIT-07). Documentation tells operators never to publish it.
  - **Opt-in adoption signal** — off by default (see OKR-3).
- **Later (with trigger):**
  - **General-purpose Linux** (other distributions, older versions) — trigger: solid baseline on Debian and Fedora.
  - **Usable Windows agent** (detection and user-mode response, including Windows Server) — trigger: Linux baseline proven (OQ-19).
  - **Windows production kernel features** (production signing, HLK, ELAM, AM-PPL, Microsoft Virus Initiative) — trigger: legal entity plus independent lab certification.
  - **Cross-endpoint correlation** (vision, not MVP), e.g. a connection 10.0.0.3 → 10.0.0.4 TCP/22 confirmed from both enrolled ends; network-level detection built on endpoint telemetry fits here.
  - **Email/web protection** — not a focus in the first 12 months.
  - **Threnos Cloud** — trigger: incorporation after the Community edition shows adoption and community interest.
  - **Bootable ISO and Kubernetes deployment** — deferred; no trigger yet (OQ-20).
  - **arm64** — trigger: actual demand.
  - **macOS** — out of the first 12 months; trigger not yet named (OQ-20).
  - **MSSP / multi-tenant provisioning** — separate Cloud variant if demand appears.
- **Never:** a full SIEM, an MDM, a DLP product, a SOAR/automation platform, vulnerability and patch management. Telemetry scope is the endpoint only: Threnos does not ingest third-party sources (firewalls, identity providers, email, cloud services).
- **Shelved:** Aristotle (application/directory monitoring, OSD integration). Poseidon — name kept for a future framework or library reused throughout Threnos.
- **Apollo** — general-purpose syslog client used by Threnos; possibly its own repository.

What "fully featured" means at 12 months is graded by OKR-1.

## OKRs

The owner confirmed these four measures and their bands on 2026-12-05. The OKR-2 technique set, the reference machine and the counter-metric thresholds are open (OQ-21).

**Objective 1 — Threnos works:** a Debian or Fedora organization could run it as its endpoint protection.

| ID | Measure | Today | Passable | Good | Excellent | How production measures it | Initiatives |
|---|---|---|---|---|---|---|---|
| OKR-1 | **Linux replacement readiness:** the 14 workflows at "Production" maturity on Debian and Fedora (competitive-analysis rubric) | 0 | 7/14 | 10/14 | 14/14 + external audit | Independent review agent at each release; owner and at least one closed-beta organization co-sign | INIT-01, 02, 04, 05, 06 |
| OKR-2 | **Detection efficacy:** share of a fixed, public set of Linux attack techniques detected or blocked | n/a | 60% | 80% | 95% + independent lab test | Reproducible CI suite every release | INIT-02, 04 |

**Objective 2 — There is need:** read 6 months after the first public release (date open: OQ-9).

| ID | Measure | Today | Passable | Good | Excellent | How production measures it | Initiatives |
|---|---|---|---|---|---|---|---|
| OKR-3 | **Adopting organizations:** organizations running Threnos on 10+ real endpoints | 0 | 3 | 10 | 25 + 1 public reference | Leading indicator: opt-in signal — a random installation ID (not derived from any machine or organization data), Threnos version and an endpoint-count bucket (1–9, 10–99, 100–999, 1000+), sent about weekly; count unique IDs reporting 10+. Key result: organizations that confirm directly or list themselves in an adopters file. Receiving service configured not to log IPs; docs state what is sent. | INIT-01, 06 |
| OKR-4 | **Community:** outside people with a merged non-trivial contribution (code, rules, docs) | 0 | 3 | 10 | 25 | Git history | all |

**Counter-metrics:**
- False positives on normal desktop and server workloads — keeps OKR-2 honest.
- Endpoint overhead (CPU and memory on a reference machine) — keeps OKR-1 honest.
- Not used: GitHub stars, download counts.

## Invariants

Owner's rules, worded by John and confirmed in substance on 2026-12-05 unless marked open.

- **INV-1 — No damage from Threnos faults.** Intent: prevent an incident like the CrowdStrike outage of July 2024. A "reasonable configuration" excludes policies that deliberately target critical system processes. The time bounds that separate "slow" from "absent" are open and the Wave 0a spike gives the evidence (OQ-22).
  - IF a Threnos component or content update fails on an endpoint with a reasonable configuration, THEN Threnos shall keep the endpoint bootable and its user sessions working.
  - IF a Threnos component or content update fails, THEN Threnos shall not lose user data.
  - IF the agent is running and responding but gives no verdict within the verdict time bound, THEN execution control shall deny the launch, unless the policy selects fail-open.
  - IF the agent is not running, or does not respond within the liveness time bound, THEN execution control shall allow launches.
  - IF execution control allows launches because the agent is absent, THEN Threnos shall report the event as high priority.
  - WHILE the endpoint boots and the agent has not started, execution control shall allow launches.
- **INV-2 — No disabling without authority.** Owner idea, not a design: a per-agent credential created at registration and kept hashed on the endpoint.
  - Threnos shall not let a local user without elevation or a Threnos credential stop, disable, uninstall or reconfigure it.
  - Where the platform allows it, Threnos shall also require a Threnos credential from root.
  - Threnos shall report every attempt to stop it.
  - An authorized administrator shall be able to disable Threnos on an endpoint while the server is unreachable.
- **INV-3 — Key material stays put.**
  - Threnos shall not transmit or store any endpoint or server private key outside its host in plaintext.
  - Endpoint identity keys shall not leave the endpoint, also not in encrypted form.
  - Server root keys shall leave the server only encrypted, through a defined backup procedure.
  - The audit trail shall record every export of a server root key.
  - The server shall link a re-enrolled endpoint to an existing endpoint identity only by an explicit administrator decision.
- **INV-4 — No secret disclosure:** The Threnos server shall not return secrets (administrator credential hashes, enrollment tokens, API credentials, session tokens) through any interface, log or export in normal operation.
- **INV-5 — No false good news:** Threnos shall not show a positive security state (for example connected, healthy, quarantined, isolated, applied, deployed) without authenticated endpoint confirmation inside the defined freshness window (OQ-24).
- **INV-6 — Only authorized, valid content.** A valid but harmful configuration that an administrator chooses is the administrator's responsibility.
  - An endpoint shall accept only rules and policies that its own installation signed and that pass validation.
  - IF a rule or policy fails either check, THEN the endpoint shall reject it and keep its last valid set.
- **INV-7 — No backdoor:** Threnos shall not contain an interface that gives customer-data access to anyone except the installation's own administrators. The Management API manages lifecycle only.
- **INV-8 — Management API locked by default.**
  - The Management API shall be disabled in the default installation.
  - The Management API shall authenticate every request, also on the local socket.
- **INV-9 — Scoped authority, enforced server-side:** The server shall reject any administrative or response action on a host outside the groups of the actor's role.
- **INV-10 — Tamper-evident audit:** Threnos shall record each administrative, policy and response action with actor, scope, time and outcome, so that a change or deletion of a record leaves evidence.
- **INV-11 — Data goes only where the customer sends it.** Allowed destinations: the installation's own server; destinations that its administrators configure (for example syslog through Apollo); authenticated API clients that they authorize (for example a SOAR platform); the opt-in adoption signal. Agents download updates only through their own installation server.
  - Threnos shall not send telemetry or customer data to any other destination.
- **INV-12 — Updates cannot take the fleet down.**
  - Threnos shall roll out agent and detection-content updates in stages.
  - IF an endpoint fails repeatedly after an update, THEN it shall roll back to the last known-good version.
  - IF an endpoint rolls back, THEN it shall report the rollback.
- **INV-13 — Automatic decisions are explainable.** Examples of a reason: "High threat classification", "Matched policy: No-Java", "Matched signature: <signature index>". The step-by-step scoring history may expire sooner (about an hour, configurable).
  - Threnos shall record the detailed reason (evidence and rule) for each block or automatic response.
  - Threnos shall show that reason to the analyst.
  - Threnos shall keep that reason as long as the related alert and audit record.

## Shared nouns and seams

| Noun | What it is | Major states | System of record |
|---|---|---|---|
| **Installation** | One Threnos server deployment; one tenant | — | INIT-01 |
| **Endpoint** | An enrolled machine with one global identity kept across re-enrollment | Connection: Connecting, Connected, Stale, Lost; health tracked separately with its timestamp | INIT-01 |
| **Agent** | The Threnos software on an endpoint | Version; health | INIT-01 (record), INIT-02/03 (software) |
| **Enrollment token** | Pre-created token that enrolls agents into groups and policies | Active, Expired, Revoked | INIT-01 |
| **Group** | A set of hosts; the unit of policy and access scope | — | INIT-01 |
| **Role / Administrator** | An identity and its rights over groups | — | INIT-01 |
| **Policy** | Signed configuration applied to groups | Draft, Published, Applied (confirmed by endpoint) | INIT-01 |
| **Detection content** | Rules and signatures (including YARA) | Draft, Published, Deployed, Rolled back | INIT-04 |
| **Telemetry event** | An observed fact from an endpoint | — | INIT-02/03 produce; INIT-01 stores |
| **Alert** | A security-relevant finding from rules or behaviour | — | INIT-04 |
| **Incident** | Events and alerts correlated automatically into one collection | Open, Investigating, Resolved | INIT-04 |
| **Investigation** | An analyst-created collection of alerts, at the same level as an incident | Open, Closed | INIT-05 |
| **Response action** | An authorized action on an endpoint (kill, isolate, quarantine) | Requested, Authorized, Delivered, Confirmed, Failed | INIT-01 holds the lifecycle record; INIT-04 (or an analyst) requests |
| **Quarantine item** | An encrypted file taken out of use, restorable | Quarantined, Restored, Deleted | INIT-01 holds the record; INIT-04 decides; INIT-02 executes on the endpoint |
| **Override** | A time-limited, scoped lifting of protections | Active, Expired, Revoked | INIT-01 |
| **Audit record** | A tamper-evident record of an action | — | INIT-01 |

Not shared: **threat classification** is internal to detection (INIT-04; see its saved notes).

**Seams** (draft):

```mermaid
flowchart LR
  LA[Linux agent] -- agent-server protocol --> S[Server core]
  WA[Windows agent PoC] -- same protocol --> S
  S -- signed policies and content --> LA
  S -- console protocol --> C[Analyst console]
  S -- syslog via Apollo --> SIEM[(Customer syslog/SIEM)]
  SOAR[(Customer SOAR)] -- integration API --> S
  M[Management API local socket] --- S
  D[Dionysus library] --> LA
  R[(Update repository: Threnos stable or local mirror)] --> S
```

| Seam | What crosses | Contract | Sides |
|---|---|---|---|
| Agent-server protocol | Enrollment, telemetry, policies, content, response actions, health | One versioned protocol for all platforms; platform-specific message types allowed if they cannot be abstracted; backward and forward compatibility within a bounded window, not forever (window: OQ-18) | INIT-01 / INIT-02, INIT-03 |
| Console protocol | Everything an analyst or administrator does | Native-first client over TLS; a browser build of the same client stays possible later (toolkit choice for architecture); compatibility within a minor release | INIT-01 / INIT-05 |
| Integration API | Automation by customer tools (e.g. SOAR) | Authenticated; same authorization rules as the console | INIT-01 / customer |
| Syslog output | Events and alerts | Through Apollo; destinations set by administrators | INIT-01 / customer |
| Update repository | Agent and content artifacts | Agents download only through their own installation server. The server decides which version its agents run and rolls it out in stages. The server's "repository" setting (default: Threnos stable; changeable to a local mirror) says where the server fetches from. Every artifact is verified against the Threnos release signature whatever its source | INIT-06 / INIT-02, INIT-03 |
| Endpoint verdict interface | Observed launches and events in; verdicts and enforcement requests out | INIT-02 owns sensing and enforcement mechanisms; INIT-04 owns the rules and the verdict engine that runs on the agent (facts vs judgments rule, applied on the endpoint) | INIT-02 / INIT-04 |
| Content signing | Agent binaries, Threnos-published detection content, installation policies and rules | Which signature covers which artifact, and whether the installation re-signs upstream content: OQ-25 | INIT-06 / INIT-01, INIT-02 |
| Management API | Lifecycle commands | Local Unix socket, disabled by default, authenticated | INIT-01 / INIT-07 |

Later, not now: identity providers for administrator login (SSO, LDAP); email and notification output.

## Initiative map

Boundary rule between INIT-01 and INIT-04, and on the endpoint between INIT-02 and INIT-04: **server core (and, on the endpoint, the Linux and Windows endpoint initiatives) owns facts, mechanisms and authority** (what exists, what was observed, who may do what, what was delivered and confirmed); **detection and response owns judgments** (what is suspicious, what to do, and why). Detection and response requests actions; server core authorizes, delivers and audits them. Code that runs inside the server process (for example correlation) or on the agent (the verdict engine) may still belong to INIT-04.

### INIT-01: Server core
Enrollment and endpoint identity (including re-enrollment), groups and roles, signed policies, telemetry storage, audit trail, integration API, syslog output through Apollo, Management API scaffold. For administrators and every other initiative. Done when: an administrator can enroll, scope, configure and audit Linux endpoints, and every action is authorized server-side. Moves OKR-1, OKR-3. Depends on: none.
Saved for this initiative:
- Agent registers with server address + registration token; token assigns groups and policies.
- Group-based roles, e.g. role "Team Washington" may access all hosts in group "Washington".
- Re-enrollment (ESET-style): newly joined hosts with metadata similar to existing hosts appear in a "Re-enrollment" view; an administrator inspects each and picks "Re-enroll", "Enroll as new endpoint" or "Ignore". A new endpoint with a clashing hostname gets a suffix (-1, -2, ...).

### INIT-02: Linux endpoint
Agent and privileged enforcement component on newest Debian and newest Fedora; SELinux and AppArmor self-protection; Dionysus enrichment. For endpoints and the analysts watching them. Done when: the agent sees and can block program launches, survives its own faults without harming the machine (INV-1), and resists unprivileged disabling (INV-2). Moves OKR-1, OKR-2. Depends on: INIT-01 (protocol), INIT-06 (packaging).

### INIT-03: Windows protocol proof
Windows agent that enrolls, receives policy and sends some telemetry over the shared protocol; test-signed driver lab, which also holds ongoing kernel-level detection and prevention development. Done when: the same server manages a Windows and a Linux endpoint over one protocol. Production signing is a release dependency. Moves none directly (de-risks the protocol). Depends on: INIT-01 protocol after the walking skeleton.
Saved for this initiative:
- Document which security properties are verifiable under test-signing and which need production-equivalent configuration.
- Automated driver testing with GitHub Actions and disposable Proxmox VMs (candidate design in [research](../sources/research/windows-driver-test-infra.md); CI trust-boundary design needs owner approval).

### INIT-04: Detection and response
Rules and signatures (including YARA), threat classification, verdicts, incidents, response actions, encrypted quarantine, isolation, explanations (INV-13). For analysts. Done when: a Linux attack technique set is detected or blocked with explained, audited actions. Moves OKR-1, OKR-2. Depends on: INIT-01 (authority, storage), INIT-02 (enforcement).
Saved for this initiative:
- Scoring history is normally hidden and kept only briefly (about an hour); the threat classification score itself is kept longer.
- Threat classification idea: base score on first sight of a process; defined behaviours (privilege escalation, suspicious reads) raise it by a defined amount. Needs real engineering.
- Later feature (not in this roadmap): create correlation rules from an Investigation.

### INIT-05: Analyst console
Native-first Rust client for analysts and administrators: investigations, incidents, endpoints, policies, response. Done when: an analyst can take an alert from first sight to resolved response in the client. Moves OKR-1. Depends on: INIT-01 (console protocol).
Saved for this initiative:
- Decided: native-first. A native, Rust-written client — fast, not bound by browser conventions, local caching, a distinctive analyst experience. The Cloud's port 443 site could just offer the client download; the client connects to e.g. `company.cloud.threnos.net:8333`.
- Acknowledged downside: some SOC analysts cannot install software; a browser build of the same client stays possible later (evaluate Rust UI toolkits that target both native and WebAssembly).

### INIT-06: Distribution and updates
Docker Compose server deployment, `.deb` and `.rpm` packages, signed releases, update repositories (Threnos stable and local mirrors), staged rollout and automatic rollback (INV-12), opt-in adoption signal. Done when: an installation updates its fleet in stages and a broken update rolls back by itself. Moves OKR-1, OKR-3. Depends on: INIT-01.

### INIT-07: Threnos Cloud (after incorporation)
Per-customer provisioning, Management API service, subscriptions, sovereignty mechanisms. Done when: decided at its inception. Moves none in this program. Depends on: incorporation; INIT-01 Management API scaffold.
Saved for this initiative:
- Management API is the crown jewel; extra engineering and research to protect it is accepted.
- First aim: provider can orchestrate updates while meeting confidentiality and integrity goals; fallback: "pull" model where customers accept updates given hashes and signatures.
- Customer onboarding: manual approval, Terraform/Ansible provisioning, initial credential to create the break-glass administrator, `company.cloud.threnos.net` and `cloud.threnos.net`.
- Open product calls from research: provider staff physical access to hosts; key-loss vs escrow policy; update approval vs maximum version age and emergency patches.

**Wave 1** is the Linux baseline across INIT-01, 02, 04, 05 and 06, after Wave 0a (the Linux blocking spike) and Wave 0b (the walking skeleton). INIT-03 follows in Wave 2, once the protocol survives the skeleton. Boundary the owner is least sure of: INIT-01 / INIT-04 (handled by the rule above).

## Rollout and integration strategy

Program type: net-new greenfield.

- **Wave 0a — Linux blocking spike (first).** A disposable, separately authorized experiment in isolated lab VMs on newest Debian and newest Fedora. It answers: can Threnos hold a program launch until the agent decides; what latency it adds; what it misses (scripts, interpreters, memory-only execution); and whether it fails open when the agent dies (INV-1). Spike code is not production code and its result is not an architecture decision.
- **Spike fallback:** IF the spike shows Linux blocking is not reliable or not fail-safe enough, THEN Wave 0b proceeds with a detect-only slice and blocking is reattempted later.
- **Wave 0b — Walking skeleton.** Docker Compose server; Linux agents on Debian and Fedora enroll with a token, receive a signed policy and send process telemetry; the native client shows both; a staged agent update rolls out and a deliberately broken one rolls back (INV-12). It includes one thin detection slice with a single enforcement path to prove the main thesis: one simple rule (for example a file hash or one YARA match) blocks a launch on the agent, the alert reaches the client with its explanation (INV-13), and the action is in the audit trail.
- **Wave 1 — Linux baseline.** Depth across INIT-01, 02, 04, 05 and 06 toward OKR-1 and OKR-2.
- **Wave 2 — Windows protocol proof (INIT-03),** once the protocol survives the skeleton.
- **After incorporation — Threnos Cloud (INIT-07),** production Windows kernel features.

**Release stages:** closed beta with a few friendly organizations first (also the first OKR-3 adopters), then the first public release (date: OQ-9).
**Gate to first public release** (confirmed by the owner): no known open high-severity security issue in Threnos; OKR-1 at Passable; INV-1 and INV-12 demonstrated by tests.
**Rollback triggers:** any breach of INV-1 (Threnos harms an endpoint) or INV-12 (fleet-wide failure) stops the rollout of that release and rolls it back.

## Deferred decisions and risks

| ID | Decision or question | Owner | Needed by |
|---|---|---|---|
| OQ-2 | **Cloud physical-access stance** — third-party hosts only, or weaker promise on own hardware? | Owner | INIT-07 inception |
| OQ-3 | **Cloud key loss** — permanent loss accepted, or escrow? | Owner | INIT-07 inception |
| OQ-4 | **Cloud update approval** — maximum version age and emergency patch authority | Owner | INIT-07 inception |
| OQ-9 | **First public release date** — set after a barebones MVP shows the effort | Owner | After MVP |
| OQ-18 | **Protocol compatibility window** — how many versions back and forward agents and server must interoperate | Architecture (Winston), owner approves | Before architecture baseline |

**Program risks** (confirmed by the owner)

| Risk | Effect | Mitigation |
|---|---|---|
| **R1 — One person** builds with AI agents | Capacity limits; single point of knowledge | Thin waves; durable specifications so agents and later contributors can resume; OKR-4 grows contributors |
| **R2 — Linux blocking may not be reliable enough** | The EPP half of the thesis fails on Linux | Wave 0a spike first; honest coverage statement |
| **R3 — AI-written security-critical code** | Subtle flaws in privileged code | Independent review in fresh contexts (CLAUDE.md); fuzzing; later external audit |
| **R4 — Windows production depends on an entity, signing and lab certification** | Windows stays a proof of concept | Release dependency, not engineering blocker; revisit at incorporation |
| **R5 — Native client cost** | A polished multi-platform GUI absorbs capacity | Native-first, thin console in Wave 1; browser path possible later |
| **R6 — Adoption hard to see** without phone-home | OKR-3 is unreadable | Opt-in signal plus voluntary confirmation; closed beta organizations |
| **R7 — Independent lab tests and audits cost money** | OKR-1 and OKR-2 Excellent bands stay out of reach | Plan them after incorporation; publish reproducible own tests meanwhile |
| OQ-19 | **Usable Windows agent trigger** — confirm "Linux baseline proven" as the trigger | Owner | Before Wave 2 |
| OQ-20 | **Triggers for ISO, Kubernetes and macOS** | Owner | Before first public release |
| OQ-21 | **OKR-2 technique set; reference machine and thresholds for the counter-metrics** | Architecture (Winston) with INIT-04, owner approves | Before Wave 1 |
| OQ-22 | **INV-1 time bounds** — verdict time bound and agent liveness time bound | Architecture, from Wave 0a spike evidence | End of Wave 0a |
| OQ-24 | **Freshness window** for positive states (INV-5) | Architecture | Before architecture baseline |
| OQ-25 | **Signing roots** — release signature vs installation signature per artifact type | Architecture, owner approves | Before architecture baseline |
| OQ-27 | **Telemetry privacy and retention** — what is collected, how long telemetry, alerts and audit records are kept | Architecture, owner approves | Before architecture baseline |

Gaps in the OQ numbering are questions resolved during discovery.
