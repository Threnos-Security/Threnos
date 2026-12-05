---
source: owner
received: 2026-12-05
status: background — second-class input, NOT approved architecture
note: Supplied verbatim by the project owner during initial discovery. The owner rated these notes as less certain than their direct interview answers. Treat every item as a proposal to challenge.
---

# Threnos — Existing Project Knowledge and Preliminary Design

## 1. Project overview

Threnos is an open-source Endpoint Detection and Response (EDR) platform, primarily written in Rust.

The objective is to develop a serious, enterprise-capable endpoint security platform with strong security guarantees, transparent architecture, extensive detection capabilities and a high degree of operational control.

Threnos is not intended to be merely an antivirus product. It should provide comprehensive endpoint visibility, threat detection, prevention, investigation and response capabilities.

Security, correctness, reliability and maintainability take precedence over development speed.

The project is hosted under the GitHub organization `Threnos-Security`.

The project is currently greenfield. Previous architectural discussions exist, but no comprehensive architectural baseline has been formally approved.

## 2. Project philosophy

The following principles are important to the project:

- Free and open-source software.
- Strong copyleft licensing.
- Transparency of security mechanisms.
- Security by design and by default.
- Defence in depth.
- Explicit trust boundaries.
- Minimal trusted computing base.
- Principle of least privilege.
- Predictable and auditable behaviour.
- Resistance to endpoint tampering.
- Avoidance of unnecessary external dependencies.
- Enterprise-grade operational capabilities.
- Architectural decisions backed by documented technical reasoning.
- No implicit acceptance of security risks.
- Reusable components should benefit the wider open-source ecosystem.

The licensing philosophy is strongly influenced by GNU and the Free Software Foundation.

AGPL-3.0-or-later has previously been identified as the preferred license for Threnos and its reusable software components. CC BY-SA has been considered for knowledge-base content. Exact licensing boundaries remain subject to confirmation.

## 3. Technology preferences

Rust is the primary implementation language.

Rust was chosen because of its suitability for systems programming, memory safety, strong type system, performance and ability to express complex state machines.

There is a strong preference for:

- Explicit enums and state machines.
- Strongly typed interfaces.
- Explicit error handling.
- Compile-time enforcement of invariants wherever possible.
- Minimal and carefully reviewed unsafe Rust.
- Well-defined component interfaces.
- Clear separation of responsibilities.
- Avoidance of unnecessarily complex abstractions.
- Comprehensive automated testing.

A monorepo has been selected as the initial repository topology.

A Cargo workspace containing multiple independently maintained crates and components has been discussed, but its exact structure has not been approved.

The database technology, frontend technology, communication protocols and deployment architecture remain open architectural decisions.

## 4. High-level platform concept

Threnos has previously been envisioned as a centrally managed EDR platform consisting of:

- Endpoint agents.
- Platform-specific privileged enforcement components.
- Central management server.
- Management console.
- Detection and analysis engines.
- Endpoint telemetry collection.
- Security policy distribution.
- Incident investigation and response capabilities.
- External security platform integrations.
- Reusable security and infrastructure libraries.

Linux and Windows have both been discussed as target endpoint platforms.

The implementation order, supported operating system versions and minimum kernel requirements remain undecided.

## 5. Named components

Several components have previously been discussed using names derived from Greek mythology.

These names and responsibilities should be treated as preliminary component concepts rather than finalized architectural boundaries.

### Apollo

Apollo is intended to be a standalone, general-purpose Rust syslog transmission library.

Although designed with Threnos requirements in mind, Apollo should be usable by unrelated Rust applications.

The intended developer experience is simple: an application instantiates an Apollo client and submits messages through an interface conceptually resembling:

`client.enqueue(message)`

Apollo should encapsulate the complexity of reliable syslog transmission rather than requiring every consuming application to implement it independently.

Queueing and reliable delivery have been discussed.

The following require architectural clarification:

- Supported syslog standards.
- TCP, UDP and TLS support.
- Persistent versus in-memory queues.
- Delivery guarantees.
- Retry behaviour.
- Backpressure.
- Queue limits.
- Message ordering.
- Failure handling.
- Certificate validation.
- Observability.
- Behaviour during prolonged destination outages.

Apollo should not become unnecessarily dependent on Threnos-specific types or infrastructure.

### Aegis

Aegis has been discussed as a detection and threat-analysis component.

Potential responsibilities include:

- File analysis.
- Signature-based detection.
- YARA integration.
- Heuristic analysis.
- Threat classification.
- Security verdict generation.
- Analysis of endpoint telemetry.
- Integration with platform-specific prevention mechanisms.

Aegis should conceptually distinguish between observing suspicious activity, determining its security significance and enforcing a security decision.

The exact boundaries between detection, correlation, classification and enforcement remain undecided.

### Poseidon

Poseidon has previously been identified as a named component within the Threnos ecosystem.

Its exact responsibilities are not sufficiently established in the currently consolidated project knowledge.

Its purpose and architectural boundaries must be clarified during discovery rather than inferred.

### Dionysus

Dionysus is intended to provide Wine-aware monitoring and interpretation capabilities on Linux.

Its purpose is to understand Windows executables and processes running through Wine.

Wine must not be treated as a security boundary.

Dionysus is not intended to run the Windows implementation of the Threnos endpoint agent under Wine.

Instead, it should provide reusable functionality that enables the native Linux endpoint agent to understand Wine environments and interpret their activity.

Potential capabilities previously discussed include:

- Discovery of Wine environments.
- Wine process identification.
- Windows executable identification.
- Mapping Windows concepts onto Linux processes and resources.
- Telemetry enrichment.
- Interpretation of Wine-specific behaviour.
- Attribution of activity to Windows applications.
- Understanding Wine prefixes.
- Optional instrumentation where technically justified.

Telemetry provenance and attribution confidence should be considered.

Dionysus should ideally be useful as an independent library outside Threnos.

Its exact technical implementation remains open.

### Aristotle

Aristotle has been discussed in connection with application-level security monitoring and potential integration with other open-source enterprise infrastructure projects, particularly OSD.

OSD is a separate concept for directory and enterprise identity management.

Potential integration scenarios include monitoring:

- Directory privilege changes.
- Group membership changes.
- Administrative operations.
- Policy modifications.
- Configuration changes.
- Plugin integrity.
- Credential-related activity.
- Application API activity.
- Audit logging.
- Application health and heartbeat information.

Threnos should retain independent endpoint-level visibility rather than blindly trusting application-provided telemetry.

The role of Aristotle, its relationship to Threnos and whether it should be part of the initial product scope remain undecided.

## 6. Endpoint agent architecture

A privilege-separated endpoint architecture has previously been discussed.

The fundamental concern is that an EDR agent requires powerful operating system privileges, but granting every agent component those privileges would unnecessarily increase the attack surface.

One preliminary Linux architecture separates the endpoint software into:

### Privileged enforcement component

Conceptually named `threnos-guard`.

Potential responsibilities:

- Managing privileged kernel interfaces.
- Enforcing execution restrictions.
- Managing kernel-level security policy.
- Receiving and applying authorized security verdicts.
- Providing narrowly scoped privileged operations.
- Maintaining protection mechanisms independently of less trusted components.

### General endpoint agent

Conceptually named `threnos-agent`.

Potential responsibilities:

- Server communication.
- Telemetry processing.
- Threat analysis.
- File scanning.
- Detection engine integration.
- Policy processing.
- Operational reporting.
- Coordination of response actions.

The general agent should ideally operate with substantially fewer privileges than the enforcement component.

Communication between components should use narrowly scoped, authenticated and strongly typed interfaces.

Unix domain sockets, peer credential verification, file descriptor passing and bounded IPC protocols have previously been suggested for Linux.

These mechanisms are proposals, not approved decisions.

The privileged component must not expose an unrestricted command execution interface to less privileged components.

## 7. Linux detection and prevention

Linux pre-execution detection and prevention have been discussed extensively.

Potential mechanisms include:

- fanotify.
- fanotify execution permission events.
- eBPF.
- Linux Security Modules.
- eBPF LSM.
- SELinux.
- Kernel-level policy enforcement.
- Userspace threat analysis.

A preliminary concept is to intercept certain executable launches, determine whether the executable is trusted or requires analysis, and allow or deny execution based on a security verdict.

Unknown executables could potentially be held temporarily while analysis is performed.

Aegis could participate in generating these verdicts.

Important unresolved considerations include:

- Execution coverage.
- Script and interpreter handling.
- Memory-backed execution.
- Race conditions.
- Time-of-check/time-of-use vulnerabilities.
- Deadlocks.
- Analysis latency.
- Kernel compatibility.
- Failure behaviour.
- Agent crashes.
- Boot-time protection.
- Performance overhead.
- Resistance to privileged attackers.

The architecture must not claim complete execution interception without demonstrating that the relevant operating system mechanisms provide sufficient coverage.

SELinux policies have also been considered as a means of restricting and protecting Threnos components on supported Linux systems.

## 8. Windows detection and prevention

Windows kernel-level monitoring and enforcement are of interest.

Potential capabilities include:

- Process creation monitoring.
- File activity monitoring.
- Registry activity monitoring.
- Security token monitoring.
- Privilege-related activity.
- Behavioural detection.
- Kernel-level prevention.
- Protection against suspicious privilege escalation.

One specific previously discussed scenario concerns abuse of `SeImpersonatePrivilege` to impersonate privileged identities such as SYSTEM.

The idea is to investigate whether Threnos could identify suspicious processes and prevent certain dangerous impersonation operations when their threat classification exceeds an appropriate threshold.

The intention is not necessarily to prohibit all legitimate impersonation.

Instead, prevention decisions could incorporate contextual threat information maintained by the EDR.

This is an exploratory concept. The feasibility, supported Windows kernel interfaces, compatibility implications and security guarantees have not been established.

Windows driver architecture, signing, distribution, protection and supported Windows versions require dedicated discovery.

## 9. Threat classification and contextual prevention

Threnos should potentially maintain security-relevant context about processes and other endpoint entities.

A process may accumulate evidence of suspicious behaviour over time.

Rather than evaluating every operation entirely independently, prevention mechanisms could potentially incorporate an entity's existing threat classification.

This may enable context-sensitive prevention policies.

The exact model remains open, including:

- Threat scores versus discrete classifications.
- Evidence accumulation.
- Confidence levels.
- State transitions.
- False-positive handling.
- Expiration of threat information.
- Process identity and lifetime.
- Policy evaluation.
- Enforcement thresholds.
- Administrative overrides.
- Explainability of security decisions.

Threat classifications must not become an opaque or unauditable mechanism for arbitrary process restrictions.

## 10. Agent connection state and operational health

A strong preference exists for explicit state machines representing agent status.

A previously discussed server-side agent connection state model includes:

- `Connecting`
- `Connected`
- `Stale`
- `Lost`

The connection state machine should answer one specific question:

Does the agent appear to be alive and communicating with the server?

Connection state must be kept separate from operational health.

An agent can be connected while experiencing significant operational problems.

Conversely, losing connectivity does not necessarily establish that the agent itself is unhealthy.

The last reported health information should potentially be preserved with an associated timestamp, rather than overwritten merely because connectivity has been lost.

The exact state transitions, heartbeat intervals, timeout semantics and health model remain open.

## 11. Tamper resistance

Tamper resistance is a major security objective.

Threnos should investigate mechanisms to protect against unauthorized:

- Agent termination.
- Service disabling.
- Agent uninstallation.
- Configuration modification.
- Policy modification.
- Binary replacement.
- Detection engine manipulation.
- Telemetry suppression.
- Security control disabling.
- Unauthorized maintenance operations.

The design should consider adversaries with administrative or root-level privileges.

However, Threnos must not promise absolute protection against attackers who control the operating system kernel, firmware or underlying hypervisor.

The architecture must explicitly document what level of attacker privilege each protection mechanism can realistically withstand.

Tamper detection, tamper prevention and tamper reporting should be considered separately.

## 12. Maintenance and security overrides

A controlled mechanism for temporarily overriding certain security protections has previously been discussed.

Overrides should have explicit expiration times.

The intention is to allow authorized maintenance without creating permanent exceptions or leaving endpoints indefinitely unprotected.

Potential requirements include:

- Explicit authorization.
- Clearly defined scope.
- Automatic expiration.
- Auditable activation and deactivation.
- Protection against unauthorized extension.
- Clear operational visibility.
- Defined behaviour during loss of connectivity.
- Restoration of normal protection after maintenance.

A TOTP-protected administrative shell or maintenance mechanism has also been discussed.

The exact authentication architecture and whether TOTP is appropriate for particular maintenance operations require security review.

These are preliminary concepts, not finalized requirements.

## 13. Quarantine

File quarantine has previously been identified as an intended capability.

Quarantined files should be encrypted.

The architecture must establish:

- How quarantined files are identified.
- How files are securely moved or isolated.
- Encryption and key management.
- Protection against unauthorized restoration.
- Evidence preservation.
- Original file metadata.
- Auditability.
- Retention policies.
- Secure deletion.
- Behaviour during interrupted quarantine operations.
- Tenant isolation.
- Authorization of restoration and export.

Quarantine should not inadvertently introduce a new mechanism for unauthorized privileged file access.

The exact quarantine format and cryptographic design remain open.

## 14. Detection rules and signatures

YARA integration has previously been discussed.

Threnos should potentially support multiple detection mechanisms rather than relying exclusively on static signatures.

Detection rules and signatures should be managed as security-sensitive artifacts.

Important architectural considerations include:

- Rule provenance.
- Rule integrity.
- Distribution.
- Versioning.
- Compatibility.
- Rollback.
- Resource consumption.
- False-positive handling.
- Tenant-specific rules.
- Rule testing.
- Auditability.
- Protection against malicious or malformed rules.

Separate repositories for detection content and knowledge-base material have previously been suggested but have not been formally approved.

## 15. Multi-tenancy

Threnos is intended to support multiple tenants.

Tenant isolation must be treated as a fundamental security property rather than merely a user interface or database filtering concern.

The architecture should explicitly establish isolation requirements for:

- Endpoint identities.
- Telemetry.
- Policies.
- Detection rules.
- Incidents.
- Administrative identities.
- Response operations.
- Quarantined files.
- Cryptographic material.
- Integrations.
- Audit records.

Cross-tenant data access and cross-tenant command execution must be explicitly addressed in the threat model.

The exact tenancy model, storage isolation strategy and deployment options remain undecided.

> **Superseded by owner decision 2026-12-05:** one tenant per installation; MSSP multi-tenancy is a non-goal for now. See the Program PRD.

## 16. Central management and endpoint communication

A centrally managed agent/server architecture has been discussed.

Potential responsibilities of the central server include:

- Endpoint enrollment.
- Endpoint identity management.
- Agent connectivity monitoring.
- Security policy management.
- Telemetry ingestion.
- Incident management.
- Detection management.
- Response orchestration.
- Agent health monitoring.
- Administrative access control.
- External integrations.

The architecture must not assume that an authenticated endpoint is uncompromised.

Potential communication security mechanisms previously discussed include:

- Mutual TLS.
- Per-agent cryptographic identities.
- Certificate-based authentication.
- Identity revocation.
- Secure enrollment.
- Key rotation.
- Authenticated policy distribution.
- Replay protection.

These are architectural candidates, not approved protocol selections.

Communication behaviour during network outages and central server unavailability must be explicitly defined.

## 17. Security architecture and assurance

Every trust boundary must be explicitly identified, documented and reviewed.

Every accepted security risk must have a documented rationale and explicit human approval.

The desired assurance process is:

1. Document the architecture, assets, trust boundaries, assumptions and security invariants.
2. Identify threats, vulnerabilities and failure modes.
3. Propose mitigations and security controls.
4. Assign an independent agent to aggressively challenge the architecture and documentation.
5. Investigate and resolve findings.
6. Repeat adversarial review where necessary.
7. Obtain explicit human approval for residual risks.
8. Translate approved security properties into implementation specifications and verification requirements.

Independent reviewers should actively attempt to invalidate the architecture rather than simply confirm that documentation exists.

Security claims must be supported by technical reasoning and, where applicable, reproducible verification evidence.

Security-sensitive areas requiring particular attention include:

- Privileged components.
- Kernel interfaces.
- IPC.
- Authentication.
- Authorization.
- Cryptography.
- Enrollment.
- Remote response operations.
- Tenant isolation.
- Policy integrity.
- Update integrity.
- Detection content.
- Quarantine.
- Telemetry integrity.
- Dependency security.
- Build provenance.
- Administrative access.
- Recovery mechanisms.

## 18. Development methodology

Threnos is intended to use highly automated, specification-driven development.

BMAD has been installed as the engineering methodology and orchestration framework.

The project uses Claude Code as a primary AI engineering agent.

The human project owner retains the role of principal architect and final authority over architecture, security requirements and risk acceptance.

AI agents are expected to:

- Conduct technical research.
- Facilitate architectural discovery.
- Challenge architectural decisions.
- Maintain specifications.
- Identify ambiguities.
- Implement approved specifications.
- Generate automated tests.
- Perform independent code reviews.
- Conduct adversarial security reviews.
- Remediate defects.
- Maintain documentation.
- Operate CI workflows.
- Delegate work to appropriate specialist agents.

Development should employ iterative, autonomous execution loops inspired by the RALPH methodology.

Agents should continue implementation and remediation until objective acceptance criteria are satisfied, subject to defined security and operational boundaries.

Conventional human development timelines should not be treated as the primary measure of implementation feasibility.

However, autonomous development must never justify weakening security requirements, bypassing tests or accepting undocumented risks.

## 19. Specialist engineering agents

BMAD's existing engineering roles should be reused wherever appropriate.

Additional domain-specific specialist agents have been proposed for consideration:

- Windows internals.
- Linux internals.
- Rust systems programming.
- Applied cryptography.
- Offensive security and adversarial review.
- Detection engineering.
- Distributed systems.
- Software supply chain security.

This roster is preliminary.

The actual specialist agents should emerge from the architectural discovery process and have explicitly defined responsibilities, authority boundaries, tool permissions and verification requirements.

Independent reviewers should operate in separate agent contexts wherever possible.

## 20. Development infrastructure

The current development environment consists of:

- A remote Linux development VM.
- JetBrains RustRover through remote development over SSH.
- Claude Code.
- BMAD.
- tmux for persistent development sessions.
- GitHub for source control.
- GitHub Actions for CI and computationally expensive verification.

The development VM is shared with another active software development project and has limited computational resources.

Development should therefore follow a CI-first verification strategy.

GitHub-hosted runners should be preferred for suitable workloads such as:

- Comprehensive compilation.
- Cross-platform builds.
- Full regression suites.
- Static analysis.
- Dependency auditing.
- Fuzz testing.
- Release build verification.

Local compilation should primarily support rapid incremental feedback.

Privileged, destructive and kernel-level security testing should take place in explicitly authorized, isolated test environments.

GitHub workflow permissions and development credentials must follow least-privilege principles.

CI workflows should not be treated as inherently trusted simply because they execute on GitHub.

## 21. Current architectural status

The following represent established project intentions or strong preferences:

- Threnos is an open-source EDR.
- Rust is the primary implementation language.
- Strong copyleft licensing is preferred.
- The initial repository topology is a monorepo.
- Security is a foundational architectural requirement.
- The platform should support multi-tenancy.
- Linux and Windows endpoint capabilities are of interest.
- Reusable components should be independently useful where practical.
- Agent connectivity and operational health should be separate concepts.
- Temporary security overrides should expire.
- Quarantined files should be encrypted.
- The human project owner retains architectural authority.
- Security risks require explicit human acceptance.
- Independent adversarial review is mandatory.
- Implementation should be highly autonomous after specification approval.
- Resource-intensive verification should preferentially use CI.

The following are preliminary architectural concepts requiring validation:

- The exact component roster.
- Privilege-separated endpoint processes.
- Linux fanotify and eBPF-based enforcement.
- Windows kernel-level enforcement.
- Context-sensitive threat prevention.
- YARA integration architecture.
- TOTP-protected maintenance access.
- Mutual TLS and per-agent certificate identities.
- Apollo queueing and delivery semantics.
- Aegis component boundaries.
- Dionysus implementation.
- Poseidon responsibilities.
- Aristotle and OSD integration.
- Detection content repository separation.
- Exact specialist agent definitions.

No comprehensive architectural baseline has yet been approved.

## 22. Instructions for discovery

Treat this document as historical project context, not as an approved architecture specification.

Some ideas originated during exploratory technical discussions and may no longer be appropriate.

Challenge every consequential architectural assumption, including those documented here.

Do not infer that a technology or design is mandatory merely because it has previously been discussed.

Use this information to avoid unnecessarily repeating established discussions, while still obtaining explicit confirmation of architectural decisions.

Where information is incomplete, ask the principal architect.

The objective of the current discovery process is to transform these preliminary concepts into a coherent, defensible, independently reviewed architectural baseline suitable for subsequent autonomous implementation.
