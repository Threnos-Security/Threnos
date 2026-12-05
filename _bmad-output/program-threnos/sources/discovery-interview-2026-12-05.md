---
source: owner interview (BMad discovery, John/PM facilitation)
date: 2026-12-05
status: record of owner statements — authoritative for what the owner said; decisions are captured in the Program PRD
---

# Discovery interview record — 2026-12-05

Owner statements are quoted or closely paraphrased. Owner directives that were pasted as text are kept verbatim.

## Round 1 — vision, users, success, arc

1. Within today's EDR market there is an obviously glaring gap in Free Software that is not just a single agent like ClamAV, but has the maturity of a product such as ESET Protect. Most of these are older and more domain specific, and do not have the analyst in mind. Threnos is Free Software, but will allow me to also offer it commercially in a SaaS/Sovereign Cloud fashion. It is Rust based, memory safe and highly secure. It is analyst/security professional first, with a focus on technical honesty and power. We're not building a small ClamAV clone, we're building a Free and Open Source rival to ESET, MDE, etc. All Open Source, Self-Hostable or Sovereign SaaS.
2. Threnos is for small to medium enterprises, up to large enterprises that care about where their security data is. We will be differentiating between Threnos Community (Self-hosted) and Threnos Cloud. Importantly with Threnos Cloud, We're not reinventing it. Every customer gets its own deployment stack which only the customer has access to. Our management will use a separate Management API which has no access to data, but can manage the instance's lifecycle.
3. In 12 months, Threnos should be a fully featured EDR for both Linux and Windows, with both server and agent written in Rust. In 3 years i hope for multiple organizations to have adopted it, and for our SaaS offering to be ready and running.
4. The Community Arc: Organization installs Threnos Community in 3 ways: 1. a bootable ISO based on an enterprise-ready distro like Rocky that sets itself up as a bare-bones Threnos Server Install. 2. a docker or Kubernetes setup, setting up the server services declaratively. or if they want, compiled from source and set up themselves. After this, they install the Agent on Windows, Linux or MacOS devices, the agent is installed unattended with a commandline including the server address and a registration token predefined in the server. The Agent registers with the server, pulls its defined groups and policies that were assigned to the token, then begins working and sending telemetry. For SaaS it is very similar, but instead of setting up Threnos themselves, the company pays for a subscription, me or someone else working on it manually approves it, their environment is provisioned via Terraform and Ansible and an initial login credential is given to them to create their Break Glass Administrator. After this the experience is the exact same, with the customer logging in at companyname.cloud.threnos.net for their actual threnos install, and cloud.threnos.net to manage it.
5. Previous discussions supplied as second-class input: [preliminary-design-notes.md](preliminary-design-notes.md).

## Round 2 — owner directives (verbatim)

### Windows kernel development vs production distribution

Distinguish Windows kernel driver development and testing from production distribution.

We can develop, locally test-sign and execute Windows kernel drivers in dedicated Proxmox test VMs without obtaining production signing approval.

Do not remove Windows kernel-level detection and prevention from the development roadmap merely because production signing and certification are external dependencies.

Treat Microsoft production signing, HLK certification, ELAM, protected antimalware processes and access to restricted Windows security interfaces as separate release dependencies.

Document which security properties can be verified in test-signing environments and which require production-equivalent configurations.

Research an automated Windows kernel driver testing infrastructure using GitHub Actions and disposable Proxmox VMs.

The absence of a legal entity must not unnecessarily restrict engineering scope, but it must be reflected accurately in production release criteria.

### Market positioning

I disagree partially with the proposed market positioning.

I acknowledge that Wazuh, Velociraptor and other open-source projects provide overlapping EDR capabilities. However, the existence of individual capabilities does not establish the existence of a comprehensive, integrated and operationally mature alternative to commercial enterprise endpoint security platforms.

Wazuh provides reactive response through its Active Response framework, but this is fundamentally different from integrated endpoint-local prevention and enforcement.

Velociraptor is an excellent DFIR and threat-hunting platform, but it is not intended to replace a comprehensive endpoint protection product.

Threnos is intended to combine EPP and EDR capabilities into a single cohesive, fully free-software product.

The competitive benchmark should be whether an organization could realistically replace its existing commercial endpoint protection solution with Threnos, rather than whether individual open-source projects provide overlapping features.

Threnos Cloud is an additional offering, not a prerequisite for the product's differentiation.

I want the competitive analysis to evaluate products against complete operational workflows, including:

- Endpoint-local prevention.
- Behavioural detection.
- Malware detection.
- Process and execution control.
- Tamper resistance.
- Centralized policy management.
- Threat hunting.
- Incident investigation.
- Integrated response actions.
- Encrypted quarantine and restoration.
- Endpoint isolation.
- Enterprise deployment and maintenance.
- Analyst usability.
- Fully open-source licensing.

Evaluate both feature availability and the operational maturity of those features.

Do not dismiss existing competitors, but do not equate extensibility through custom scripts or third-party integrations with mature, integrated product capabilities.

The ambition is to create a credible free-software alternative to commercial enterprise EPP/EDR platforms.

### Tenancy

I say we go with ONE Tenant per install. MSSPs are not currently a priority and if they come up, will use a different Threnos Cloud that allows them to provision environments with special access keys for them.

### Threnos Cloud sovereignty

My ambition for Threnos Cloud is technical data sovereignty rather than merely contractual assurances.

Investigate an architecture in which Threnos Cloud retains infrastructure lifecycle management capabilities but does not possess unilateral authority to access customer security data.

Specifically, investigate:

- Strict separation between the management control plane and customer data planes.
- Dedicated customer deployments.
- Confidential computing using technologies such as AMD SEV-SNP and Intel TDX.
- Customer-controlled cryptographic root keys.
- Hardware-backed remote attestation.
- Attestation-based release of encryption keys.
- Encrypted persistent storage and backups.
- Restricted, declarative lifecycle management interfaces.
- Elimination of unrestricted provider SSH, shell and guest administration access.
- Customer-controlled workload authorization.
- Separation of software release signing from authorization to execute software with access to customer data.
- Reproducible builds and transparent release provenance.
- Customer-approved or independently authorized updates.

The threat model must explicitly include a malicious or compromised Threnos Cloud administrator, compromised management infrastructure, compromised CI/CD infrastructure and malicious software updates.

Threnos Cloud should retain the ability to provision, start, stop, resize, monitor and orchestrate updates for customer instances without requiring access to customer telemetry, incidents, credentials or encryption keys.

Distinguish confidentiality and integrity guarantees from availability guarantees. I accept that an infrastructure provider necessarily retains some ability to disrupt availability.

Do not claim absolute security or technical impossibility without defining the assumptions and remaining trusted components.

Research the feasibility, infrastructure requirements, operational complexity, customer experience and costs of this architecture before proposing a final design.

Treat these mechanisms as architectural candidates, not approved technology selections.

## Round 3 — answers

- Program folder and sources: approved.
- 1 (Management API): Yes. The Management API is our crown jewel. I am happy to invest additional engineering and research into protecting it. Availability loss is, while not great, an accepted alternative to Confidentiality and Integrity damage. If we cannot guarantee Confidentiality and Integrity, i am considering a "pull" mechanic, where our Management API is unable to actually update an environment automatically, and customers must accept the update, being given hashes, signature, etc. But we first try to give ourselves the ability to update customer environments with our security goals.
- 2 (scoped administration): use ESET's model here: Hosts are part of groups, and administrators can be given rights based on groups. For instance the administrator might create a Role called "Team Washington" which may access all hosts in the "Washington" Group.
- 3 (evidence): we'll definitely eventually want external audits, lab results and a reference customer.
- 4a: me and AI, potentially others later but the initial development is just me.
- 4b: macOS is OUT for the initial project in 12 months.
- 4c: yes (Windows Server: detection plus user-mode response acceptable until production driver signing exists).
- 4d: initially no [legal entity], let's concentrate on Linux for now (still test Windows to build the scaffolding), and if this sees success as a FOSS offering we incorporate. Prove before that, that this works and there is need.

## Round 4 — scope (owner answers, verbatim)

1. You're right, we're going with a narrower version here: Protocol proof, some telemetry.
2. Let's simplify then until we get a solid baseline. The vision is still to have a "general purpose Linux EDR", but to get started focus on Debian Server and Fedora Workstation. That will still require us to do AppArmor and SELinux, but i think that's worth it early. We're going narrow here and going newest Fedora and newest Debian.
3. We're going with Endpoint telemetry only, but correlated across many endpoints. This is also "vision", not a requirement for an MVP. An easy use case could however be network telemetry matchup (10.0.0.3 -> 10.0.0.4 TCP/22 -> if both have Threnos enrolled we can acknowledge that the connection happened on both sides, this is just an example)
4. No Vulnerability and Patch Management, Network Intrusion Detection i wouldn't throw out (see previous answer), email/web protection isn't hard out, but is not a focus right now in the first 12 months
5. Shelve Poseidon, Dionysus is cheap so keep it, shelve Aristotle. Keep Poseidon in mind as a name if we develop a framework or library that gets reused throughout Threnos
- Earlier the same round: Threnos will never be a full SIEM, MDM, DLP or SOAR/automation platform. Its focus is EDR/XDR. The greek-god named parts are technologies we need for Threnos, not necessarily their own project. Apollo is possibly its own repository/project as i want to create a general-purpose Syslog Client that we, however, specifically use for Threnos.

## Round 5 — deployment, Management API, OKRs (owner answers)

- CPU: ignore arm until actual demand exists. ISO: defer; offer Docker Compose. Dionysus: library that enriches Linux telemetry. Threnos Cloud waits until incorporation; the Management API should be in the first release with basic commands (restart services, shutdown) as a scaffold.
- Measures fit; asked how OKR-3 is gathered. Proposed an opt-in anonymous ping (MD5 of public IP); after pushback (reversible, personal data, NAT) chose a random installation ID. First release date deferred until a barebones MVP exists.
- Management API: option (b), disabled by default, and tell people not to publish the port; later: Unix socket, Cloud adds a separate port-publishing service later (security consideration for later); authentication required from the start even on the socket. Bands: keep.

## Round 6 — invariants (owner answers, condensed)

- Endpoint: Threnos must never, because of a software error, damage a user's machine; a reasonably configured client should not damage a user's system. Meant like CrowdStrike's incident. Fail-close/fail-open configurable, default fail-close. "Reasonable" means not e.g. telling Threnos to kill PID 1. Agreed: if the agent is dead, enforcement fails open.
- Authority: an unelevated user should never fully disable Threnos without elevation or a Threnos credential; if possible make it harder for root and make it LOUD; must be able to disable on an endpoint when the server is unreachable (idea: per-agent credential created at registration, hashed on the endpoint).
- Data: key material never leaves server or clients in plaintext; admin credential hashes never handed out by the server. Agreed: endpoint keys never exported; server root keys exportable encrypted via audited backup; a global endpoint identity must survive re-enrollment.
- Honesty: never confidently claim a positive agent state; rather Stale/Lost than OK.
- Content: every rule and policy must be valid and signed/authenticated; misconfiguration by an admin is the admin's problem.
- Red line: never ship a general backdoor with data access; the Management API only manages lifecycle.
- Accepted proposals: widened INV-4/5, INV-9 scoped authority, INV-10 tamper-evident audit, INV-11 (except syslog via Apollo and customer SOAR API calls), INV-12 staged updates with rollback.

## Round 7 — nouns, seams, console, initiatives, rollout (owner answers, condensed)

- Re-enrollment ESET-style: "Re-enrollment" view; Re-enrol / Enrol as new (hostname -1, -2) / Ignore.
- Investigation (analyst-created) and Incident (automatic correlation) at the same level; later feature: correlation rules from an Investigation.
- Threat classification internal to detection: base score, increased by defined behaviours. Scoring step history short-lived (configurable, ~1 hour); when Threnos acts, preserve a detailed reason ("High Threat Classification", "Match Policy: No-Java", "Match Signature: <index>").
- One server-client protocol; platform-specific messages possible; bounded compatibility, not eternal.
- Console: native, Rust, fast, unbound by browser conventions, local caching; :443 site could host the client download; compatibility within minor release; decided native-first with a browser path possible later.
- Update repository field (default Threnos stable, changeable to a local repo); agreed server controls staged rollout, artifacts signed, repository changeable only by signed policy.
- SSO/LDAP and notifications: later.
- Linux blocking spike first; add a thin detection slice with a single enforcement path to the walking skeleton; keep INIT-01 and INIT-04 separate; closed beta first; release gate and risks kept as proposed.

## Research produced during discovery

- [research/landscape-initial.md](research/landscape-initial.md)
- [research/competitive-workflows.md](research/competitive-workflows.md)
- [research/windows-driver-test-infra.md](research/windows-driver-test-infra.md)
- [research/sovereign-cloud-confidential-computing.md](research/sovereign-cloud-confidential-computing.md)

All research is agent-produced desk research with [V]/[R]/[I] claim labels; it is not independent verification and was not hands-on tested.
