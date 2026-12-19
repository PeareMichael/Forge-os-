# Forge OS — Master Roadmap
**Product:** Forge OS — The Software Creation Platform (tagline proposed, not yet approved)  
**Roadmap status:** Comprehensive audited planning baseline; supporting design artefacts, independent review and explicit implementation approval remain outstanding  
**Repository:** `PeareMichael/Forge-os-`  
**Primary branch:** `main`  
**Last updated:** 19 December 2026

---

## 1. Product direction and scope

Forge OS is intended to be a software creation platform.

### Initial platform priority
- **Build websites and web applications first.**
- Design the architecture so Android applications and desktop/computer software can be added later.
- Do not make Android and desktop first-release targets. Do not let future platform support complicate the first useful web release unnecessarily.

### Product principle
Deliver a complete, dependable path from an idea to a working, tested, reviewable and exportable web application before expanding into advanced autonomy or additional platforms.

### First useful release — proposed scope
A user should be able to:
1. Create and manage a project.
2. Describe an application idea and provide requirements.
3. Turn the idea into a reviewable specification and plan.
4. Produce an initial design and web application code.
5. Build and run that code in an isolated environment.
6. Preview the running application.
7. Run meaningful automated checks and tests.
8. Review changes, results, limitations and evidence.
9. Explicitly approve consequential actions.
10. Export the project and its relevant records.

This is a proposed minimum useful release, to be confirmed during Phase 0.

---

## 2. Design principles

1. **Web-first, extensible:** optimise the first release for web projects while keeping platform-specific capabilities behind replaceable interfaces.
2. **Security by design:** generated code, imported projects, dependencies, prompts and external content are untrusted.
3. **Human authority:** AI may prepare and recommend actions, but cannot grant itself permission or silently cross approval boundaries.
4. **Evidence over claims:** distinguish proposed, completed, tested, verified, approved and released work.
5. **Recoverability:** protect project data, source, configuration, build outputs and decision history.
6. **Modularity without premature complexity:** begin with clear module boundaries; split services only when measured needs justify it.
7. **Replaceable providers:** avoid locking core workflows to one AI model, cloud, framework or deployment provider.
8. **Traceability:** connect user requirements to design decisions, code changes, tests and release evidence.
9. **Measured quality:** use explicit acceptance criteria, repeatable tests and recorded results.
10. **Practical delivery:** prioritise a working end-to-end product over a large collection of disconnected features.

---

## 3. Proposed system architecture

### High-level flow

`User Interface → Central Controller → Governance and Project Services → Forge Production Engine → Platform Build Adapters → Isolated Build/Test Workers → Verified Artifacts → Preview/Export/Deployment`

The **Forge Production Engine** is the shared production orchestration capability. It coordinates real source creation and change management, toolchain selection, compilation/build execution, application launch, testing, diagnostics, authorised repair, packaging and delivery. It is not itself a compiler and must not pretend that generated source code is a completed application. Platform-specific adapters provide the actual toolchains and runtime behaviours.

Cross-cutting services provide identity and access control, records/audit, data management, secrets, observability, provider integrations and recovery.

### Proposed architectural shape
- Start with a **modular monolith** for the main application and its business logic.
- Define strict module boundaries, ownership of data, internal contracts and versioned APIs.
- Use separate job queues and isolated worker environments for builds, tests and other untrusted execution.
- Use a relational database for core structured records.
- Use object storage for source archives, project assets, logs and build artefacts where appropriate.
- Keep secrets in a dedicated secrets-management facility; never store credentials in prompts, source files or ordinary logs.
- Maintain append-only, tamper-evident audit events for important actions.
- Use model-independent AI orchestration and provider adapters.
- Use documented, versioned APIs and replaceable integration adapters.
- Add standardised logs, metrics and distributed traces; OpenTelemetry is a candidate vendor-neutral foundation.
- Evaluate hardened sandbox options (including gVisor or equivalent) against the actual threat model. Ordinary containers alone must not be assumed to provide sufficient isolation.
- Do not begin with microservices by default. Split a module into a separate service only when security, scaling, reliability, team ownership or operational evidence justifies it.

**These are architecture recommendations, not final technology selections.** The detailed options, costs, trade-offs and decisions belong in Phase 0 and an Architecture Decision Register.

---

## 4. Governance, permissions and AI authority

### Proposed authority levels
- **L0 — Read and analyse:** inspect permitted project data and report.
- **L1 — Prepare:** draft plans, specifications, proposed changes and commands; no consequential execution.
- **L2 — Scoped changes:** make only changes explicitly approved within a defined scope.
- **L3 — Build and test:** execute approved builds and tests in authorised isolated environments.
- **L4 — Sensitive operations:** deployment, publication, destructive actions, production changes or access to sensitive resources; require explicit authorisation appropriate to the operation.

Rules:
- No AI model, agent, module or worker can increase its own authority.
- Permissions are enforced by trusted application services, not by model instructions alone.
- Approval must be specific to the action, scope and relevant target; approval for one action is not blanket approval for others.
- Keep user credentials and provider credentials separate from model context.
- Record who or what initiated an action, its authority, approvals, inputs, outputs and outcome.
- Apply quotas and limits for time, compute, API use and spend.
- Fail safely when a model, provider, permission service or dependency is unavailable.
- Treat AI output as untrusted until validated.

### Work-state vocabulary
Every task and deliverable must clearly distinguish:
- Proposed
- In progress
- Completed
- Tested
- Verified
- Approved
- Released

A completed task is not automatically tested, verified, approved or released.

---

## 5. Master roadmap and delivery phases

### Phase 0 — Product definition and architecture blueprint
**Purpose:** resolve the important design questions before implementation.

Deliverables:
- Confirm product requirements, target users and first-release scope.
- Define user journeys and end-to-end workflows.
- Produce detailed architecture diagrams and module boundaries.
- Compare technology-stack and infrastructure options.
- Define database strategy, data ownership and storage boundaries.
- Produce security threat model, trust boundaries and abuse cases.
- Specify AI authority, permissions, approvals and audit requirements.
- Design isolated build/test execution and software supply-chain controls.
- Define testing strategy and independent release assurance.
- Set backup, disaster recovery and recovery objectives.
- Set performance, capacity, cost and usage targets.
- Assess privacy, legal, licensing, acceptable-use, product-safety and data-protection obligations for intended markets and users.
- Define customer/tenant model, trust and abuse controls, account lifecycle and any conditional commercial/billing model.
- Define customer support, incident communications, security vulnerability disclosure and service-retirement responsibilities.
- Define repository structure, branching, review and development workflow.
- Define phase acceptance criteria and release gates.
- Run architecture stress tests and failure simulations.
- Create and maintain the Architecture Decision Register and Risk Register.

**Gate:** no implementation baseline is frozen until the scope, architecture, risks, authority boundaries, data model, test strategy and acceptance criteria are reviewed and explicitly approved.

### Phase 1 — Secure foundation
Build:
- Application shell and core navigation.
- Identity, authentication and access control appropriate to the initial product.
- Central Controller and permission enforcement.
- Project/workspace boundaries and isolation.
- Core database and storage foundations.
- Audit and activity records.
- Secrets and credential management.
- Configuration and environment management.
- Job queue and worker orchestration foundations.
- Backup and recovery foundations.
- Logging, metrics and tracing foundations.
- Basic abuse protection, rate limits and resource controls.
- Secure account lifecycle: verification, recovery, session/device management, MFA/passkeys where appropriate, and organisation roles where applicable.

**Gate:** access boundaries, project isolation, auditability, secrets handling, backup/restore and failure behaviour pass defined tests.

### Phase 2 — Core web factory
Build:
- Project creation and management.
- Requirements capture and clarification.
- Specification and architecture planning.
- UI/UX design workflow.
- Web application generation.
- Technology and framework management.
- Reusable component library.
- Visual website editor, where it proves useful for the first release.
- Integration manager and approved connectors.
- Project import/export.
- Version history and change review.
- User-facing workspace and project dashboard.

**Gate:** a user can move from an idea to a coherent, reviewable web project with traceable requirements and controlled changes.

### Phase 3 — Forge Production Engine and complete web build pipeline
Build the first working production path for web projects, including:
- Shared production orchestration, durable job state, queues and cancellation.
- A versioned platform-adapter contract and the initial web build adapter.
- Secure, disposable execution environments and controlled toolchain images.
- Project preparation, dependency resolution and installation.
- Actual compilation/build execution, application launch, runtime health checks and preview.
- Environment configuration without exposing secrets.
- Structured build logs, diagnostics and actionable error reporting.
- Repeatable build outputs, artifact storage, integrity checks and export.
- Bounded, policy-controlled repair/rebuild cycles.
- Recovery from interrupted, failed or partially completed jobs.
- Build provenance linking source revision, toolchain, dependencies, configuration, job and resulting artifact.

**Gate:** a representative web project can be generated, built using the real toolchain, launched, exercised, previewed, stopped, rebuilt and exported as a working deliverable. The test must verify the running application and artifact, not merely successful code generation. Isolation and recovery tests must pass.

### Phase 4 — Quality, security and production verification
Build:
- Automated unit, integration and end-to-end test workflows.
- Requirements-to-test traceability.
- Static analysis and dependency/security scanning.
- Accessibility checks, using WCAG 2.2 as a candidate baseline.
- Responsive and browser compatibility testing.
- Visual comparison and regression checks.
- Performance and reliability checks.
- Software bill of materials and dependency reporting where appropriate.
- Build provenance and artefact integrity records.
- Regression suite for Forge OS itself.
- Test evidence and defect tracking.
- Generated-application abuse/security checks appropriate to declared use cases, including unsafe redirects, credential collection, phishing patterns, malware delivery and malicious deployment behaviour.

**Gate:** generated projects and Forge OS itself pass defined quality/security criteria; failures are visible, reproducible and actionable.

### Phase 5 — Independent release assurance
Build:
- Release-readiness checklist.
- Independent verification workflow, separate from the agent that produced the change where practical.
- Evidence review for requirements, tests, security, accessibility and known limitations.
- Risk acceptance and exception recording.
- Release decision and approval records.

**Important:** describe this as Forge OS release assurance or verification, not as OWASP certification. Standards such as OWASP ASVS may inform test requirements; they do not mean OWASP certifies Forge OS or its generated applications.

**Gate:** a release cannot be labelled approved or ready unless its required evidence exists and authorised reviewers accept it.

### Phase 6 — Deployment and operations
Build:
- Deployment profiles and provider adapters.
- Preview/staging/production separation.
- Explicit deployment approvals and rollback.
- Release/version management.
- Monitoring, alerting and operational dashboards.
- Incident response and emergency shutdown procedures.
- Backup verification and restore drills.
- Maintenance, dependency updates and vulnerability handling.
- Operational runbooks and support documentation.

**Gate:** deployment, rollback, monitoring, incident response and recovery are tested before production use.

### Phase 7 — Advanced factory intelligence
Consider after the core factory is dependable:
- Autonomous project manager with bounded authority.
- More advanced planning and task coordination.
- Cross-project learning with privacy and isolation safeguards.
- AI model/provider selection and fallback management.
- Automated optimisation and improvement proposals.
- Usage, performance and cost analytics.
- Guided documentation and support.
- Controlled self-improvement with review, testing and rollback.
- Specialist AI roles coordinated by the Central Controller, with explicit role contracts and an independent verification function.
- Reusable, versioned and provenance-tracked components, templates, build recipes and diagnostic knowledge.
- Continuous factory self-testing, staged upgrades and rollback of Forge OS itself.
- Governed integration catalogue for AI providers, source control, hosting, databases, testing and platform tools.
- Beginner guided mode and advanced developer mode over the same governed production engine.
- Factory performance and unit-economics dashboard with anti-gaming quality measures.

**Gate:** advanced autonomy must demonstrate measurable benefit without weakening security, traceability, user control or reliability. Knowledge reuse, self-improvement and integrations must be opt-in where they involve user assets or external access, independently tested, permission-scoped and reversible.

### Phase 8 — Platform expansion
After the web production path is proven, add specialist production factories in this order:
1. **Android Factory:** native Android project creation and import, Android SDK/toolchain management, Kotlin/Java support, Gradle builds, APK/AAB packaging, emulator testing, supported physical-device testing, signing and release preparation.
2. **Desktop Factory:** selected desktop operating systems and frameworks, platform-specific compilation, packaging, compatibility testing, signing/notarisation where applicable and release preparation.
3. Additional runtimes and deployment targets only where justified by user demand and a documented business, security and maintenance case.

The architecture must define the platform-adapter contract during the initial design, but Android and desktop toolchains are not first-release delivery commitments. Each platform must have its own isolated build workers, toolchain/version policy, compatibility matrix, permissions, packaging rules, signing model, test strategy and release gates. Reuse shared orchestration, governance, project records and evidence services without forcing platform-specific build steps into one generic pipeline. Platform expansion must not destabilise the proven web factory.

---

## 6. Capability register

The following capabilities are part of the roadmap. They should be integrated into coherent modules rather than automatically implemented as separate services.

### Previously identified core capabilities (110–122)
110. Autonomous project manager with bounded authority.  
111. Requirements-to-test traceability.  
112. Visual comparison and regression checking.  
113. Environment recovery and rollback.  
114. Independent release assurance.  
115. Central Controller.  
116. Permissions and approval management.  
117. Security and data protection.  
118. Resource, usage and cost controls.  
119. Audit trail and evidence management.  
120. Deployment and release management.  
121. Monitoring and maintenance.  
122. Controlled self-improvement safeguards.

### Additional capabilities (initial recommendations)
- Forge Production Engine and platform build-adapter framework.
- Real application build, launch, package and export workflows.
- Bounded automated diagnosis, repair, rebuild and retest.
- Existing-project import, analysis and continuation.
- End-to-End Build Pipeline.
- Secure Code Execution Environment.
- Visual Website Editor.
- Technology and Framework Manager.
- Reusable Component Library.
- Project Import and Export.
- Secrets and Credential Manager.
- Automated Backup and Version History.
- Integration Manager.
- User and Project Isolation.

### Further capabilities (123–134)
123. **Architecture Decision Register** — records decisions, alternatives, rationale, consequences and review triggers.  
124. **Threat and Risk Manager** — maintains threats, likelihood, impact, mitigations, owners and residual risk.  
125. **Data Lifecycle Manager** — governs collection, classification, access, retention, export, deletion and backup lifecycle.  
126. **Compatibility Manager** — tracks supported browsers, runtimes, frameworks, versions and platform constraints.  
127. **AI Model and Provider Manager** — manages provider adapters, model capabilities, availability, costs, limits and fallback behaviour.  
128. **Automated Abuse Protection** — rate limits, quotas, anomaly detection and safeguards against misuse.  
129. **Build Provenance Manager** — records source revision, dependencies, configuration, builder identity and artefact digests.  
130. **Factory Self-Test System** — tests Forge OS modules, integrations, permissions, workflows and failure handling.  
131. **Disaster Recovery Manager** — defines recovery objectives, backup verification, restore procedures and drills.  
132. **API and Integration Governance** — manages API contracts, versioning, authentication, permissions and deprecation.  
133. **Product Usage and Performance Analytics** — measures reliability, adoption, latency, resource use and cost with privacy controls.  
134. **Documentation and Support System** — maintains user guidance, technical documentation, troubleshooting and operational runbooks.  
135. **Specialist Agent and Role Manager** — defines specialist responsibilities, tool/data permissions, authority ceilings, hand-offs, budgets, escalation and performance evaluation under the Central Controller.  
136. **Knowledge and Reuse Governance** — manages reusable components, templates, recipes, diagnostics and lessons with provenance, licence, version, compatibility, review, opt-in and retirement controls.  
137. **Continuous Factory Verification** — runs automated self-tests, integration checks, upgrade tests, security regressions and recovery drills against Forge OS releases.  
138. **Integration Catalogue and Adapter Manager** — governs installable provider/tool adapters, scoped permissions, compatibility, secrets, health, revocation and deprecation.  
139. **Factory Performance and Unit-Economics Dashboard** — reports quality, delivery, reliability, latency, resource use and cost without rewarding misleading success metrics.  
140. **Guided and Advanced Operating Modes** — provides beginner workflows and expert controls through one consistent permission, project and production model.  
141. **Independent Verification Service** — separates creation/repair from verification, applies deterministic checks and records independent evidence.  
142. **Factory Release and Rollback Manager** — stages Forge OS changes, validates health, supports controlled rollout and restores the last known-good release.  
143. **Identity and Organisation Lifecycle Manager** — governs account verification/recovery, sessions, MFA/passkeys, memberships, roles, offboarding, ownership transfer and organisation security settings.  
144. **Commercial, Billing and Entitlement Manager** — conditionally governs plans, metering, invoices, payments, taxes, refunds, chargebacks, quotas and entitlement enforcement if Forge OS adopts a paid hosted-service model.  
145. **Trust, Safety and Acceptable-Use Manager** — prevents, detects and responds to abusive project creation, malicious outputs, phishing, malware, credential theft, spam and harmful deployment; includes reporting and appeals.  
146. **Intellectual Property and Licence Compliance Manager** — tracks source and asset provenance, open-source/model/data licences, user ownership terms, attribution, notices, infringement reports and takedowns.  
147. **Privacy and Regulatory Operations Manager** — coordinates data maps, controller/processor roles, notices, processing agreements, impact assessments, rights requests, retention, transfers, subprocessors and jurisdictional obligations.  
148. **Security Vulnerability and Disclosure Manager** — handles security contact, coordinated disclosure, triage, severity, remediation targets, advisories, emergency fixes and researcher communications.  
149. **Software Supply-Chain Transparency Manager** — manages SBOMs, dependency provenance, vulnerability/exploitability data, signed attestations, artifact verification and supplier risk.  
150. **Service Operations and Customer Support Manager** — coordinates on-call ownership, status communications, support cases, incident command, post-incident reviews, runbooks and service commitments.  
151. **Portability, Migration and Service Exit Manager** — proves complete export/import, customer migration, provider exit, data return, secure deletion and orderly service retirement.  
152. **Accessibility and Internationalisation Manager** — governs accessible Forge OS interfaces and generated outputs, localisation, language/locale handling, time zones, regional formats and right-to-left layouts.  
153. **AI System Assurance and Model Lifecycle Manager** — tracks model/provider versions, evaluations, drift, regressions, safety boundaries, disclosures, fallback, deprecation and retirement.

---

## 7. Security, privacy and supply-chain requirements

These requirements apply throughout all phases, not just a later security phase.

- Treat generated code, imported repositories, packages, prompts, uploaded files and external content as untrusted.
- Isolate builds and tests from the host, other users/projects and production credentials.
- Apply least privilege, network restrictions, resource limits and disposable execution environments.
- Validate and scan dependencies; record dependency versions and relevant provenance.
- Protect secrets in dedicated storage and prevent them leaking into logs, prompts, generated source or artefacts.
- Defend against prompt injection and tool misuse by enforcing permissions outside the model.
- Use secure defaults, input validation, output encoding and safe error handling.
- Define data classification, purpose, retention, deletion, export, residency, international transfer, subprocessor and access rules.
- Define controller/processor roles, privacy notices, data-processing terms, DPIA triggers, data-subject request handling and complaint processes where applicable.
- Minimise personal data and sensitive information collected.
- Assess UK GDPR, the Data Protection Act 2018, the Data (Use and Access) Act 2025 and other applicable legal requirements before launch; obtain specialist advice where required.
- Review open-source, model, dataset, font, image, icon, template and third-party licence obligations; define user-output rights and infringement/takedown handling.
- Maintain a public security contact and vulnerability disclosure process, severity-based remediation targets, patching, security advisories and incident response processes.
- Keep security exceptions documented, time-limited and approved.
- Test tenant/project isolation and hostile cross-project access explicitly.
- Apply acceptable-use rules and abuse response to prevent Forge OS being used to create or distribute phishing, malware, credential theft, spam, harmful impersonation or other prohibited software; include reporting, investigation, enforcement and appeal paths.
- Protect AI agent tools, memory, context, dynamic tool definitions and inter-agent messages against poisoning, privilege creep, identity spoofing and cascading failures.
- Define software bill of materials (SBOM), dependency provenance, vulnerability exploitability assessment, signed build attestations and artifact verification for Forge OS and generated deliverables.

Reference frameworks and standards (verify versions again at each release):
- **NIST SSDF:** use SP 800-218 v1.1 as the current final baseline; track SP 800-218 Rev. 1 / SSDF 1.2 as a draft until NIST publishes a final version. Consider NIST SP 800-218A for generative-AI-specific secure-development practices.
- **OWASP ASVS:** use version 5.0.0 as the current stable web-application security verification reference; select applicable requirements and verification depth rather than claiming blanket compliance.
- **SLSA:** use the approved v1.2 specification as the supply-chain reference. Select realistic Build/Source track targets based on threat model and platform maturity; do not claim a level without satisfying and evidencing its requirements.
- **WCAG:** use WCAG 2.2 as the target accessibility baseline, with a declared conformance level and manual plus automated evidence.
- **OWASP Top 10:2025:** use as a web application risk-awareness baseline alongside ASVS, not as a substitute for testable requirements.
- **OWASP Top 10 for Agentic Applications:** use to structure agent goal-hijack, tool misuse, identity/privilege, supply-chain, execution, memory/context, inter-agent, cascading-failure and human-trust threat tests.
- **OWASP MCP Top 10:** monitor as a living/beta project where Model Context Protocol or comparable tool-server integrations are used; verify its status before relying on it as a normative standard.
- **CISA 2026 SBOM Minimum Elements:** evaluate for machine-readable component transparency, including component hashes, licences, generation context and tool identity.
- **NIST AI RMF 1.0 and NIST AI 600-1 Generative AI Profile:** use as voluntary AI risk-management references while monitoring NIST's December 2026 SI RMF 2.0 draft and later revisions; do not treat a draft as a final requirement.
- **UK privacy law:** monitor ICO guidance implementing the Data (Use and Access) Act 2025 and applicable UK GDPR/Data Protection Act obligations.
- **EU AI Act:** assess Forge OS's actual provider/deployer/importer role, intended purpose, users and markets against the current amended application timetable; do not assume all provisions apply equally to every feature.
- **OpenTelemetry:** evaluate for vendor-neutral traces, metrics and logs.
- **Sandboxing:** evaluate gVisor and alternatives against the threat model, operational constraints and independent security evidence.

Standards are reference frameworks, not automatic compliance or certification. Record exact version, selected requirements, exclusions, evidence and review date in the Standards Register.

---

## 8. Reliability, testing and recovery

Forge OS must be tested as a product in its own right, not only by testing applications it generates.

Required test areas:
- Module and API contract tests.
- Real build, launch, runtime health, package installation and artifact-integrity tests for each supported platform.
- Build repeatability, clean-environment rebuilds, dependency-resolution failures and toolchain-version compatibility.
- Repair-loop limits, regression detection, repair approval boundaries and proof that failed checks remain visible.
- Import assessment, source preservation, conflict handling and successful rebuild of supported existing projects.
- End-to-end user workflows.
- Account verification, recovery, session revocation, MFA/step-up authentication and organisation-role boundary tests where applicable.
- Abuse and acceptable-use scenarios, including attempts to generate phishing, credential theft, malware delivery, spam and harmful public deployments; include false-positive appeal tests.
- Privacy rights, retention, export, deletion, backup expiry, legal hold and subprocessor/transfer control tests as applicable.
- Licence/provenance checks for dependencies, templates, fonts, images, generated assets and reusable-library content.
- SBOM completeness, dependency integrity, signed attestation verification and compromised-supplier response.
- AI model/provider/prompt/tool update regression, memory/context isolation, tool poisoning and inter-agent identity tests.
- Billing metering, entitlement enforcement, refund/chargeback and spend-limit tests if a paid hosted model is selected.
- Customer notification, support escalation, incident response, status communication and service-exit/export drills.
- Forge OS self-test coverage, including module contracts, adapter compatibility, permissions, upgrade/rollback and recovery.
- Reusable component/template regression, licence, provenance, compatibility and deprecation tests.
- Integration contract tests, permission-scope tests, provider outage and credential revocation tests.
- Specialist-agent coordination, independent verification and beginner/advanced workflow usability tests.
- Authentication, permissions and approval boundaries.
- User, project and worker isolation.
- AI refusal, hallucination, malformed output and provider outage cases.
- Prompt injection and tool misuse.
- Dependency and build-worker compromise scenarios.
- Interrupted jobs, queue failures and retry behaviour.
- Database corruption, failed migrations and upgrade/rollback.
- Backup restoration and disaster recovery.
- Performance, load, resource exhaustion and cost limits.
- Browser, framework and runtime compatibility.
- Accessibility and responsive behaviour.
- Deployment, rollback and incident procedures.

Every meaningful change should run an appropriate regression suite. Test results must record the version tested, environment, inputs, expected result, actual result, failures and supporting evidence.

Recovery planning must define measurable objectives (including RPO and RTO) during Phase 0, then prove them with restore and recovery drills.

---

## 9. Phase acceptance and release gates

Every phase must have an acceptance specification containing:
- Scope and explicit exclusions.
- User and system requirements.
- Architecture and dependencies.
- Security and privacy considerations.
- Acceptance criteria with measurable pass/fail conditions.
- Test cases and test environment.
- Expected and actual results.
- Evidence and unresolved defects.
- Known limitations and residual risks.
- Required approvals.
- Rollback or recovery approach.

A phase is not complete merely because code exists or a demonstration works. The relevant tests, evidence and approvals must be recorded.

---

## 10. Principal risks and controls

| Risk | Required control |
|---|---|
| Scope creep and overengineering | Confirm first-release scope; phase gates; defer advanced features |
| Unsafe generated or imported code | Isolated disposable workers; least privilege; scanning; resource/network limits |
| AI takes unauthorised action | External permission enforcement; explicit approvals; auditable authority levels |
| Cross-user or cross-project data exposure | Strong identity and isolation model; hostile isolation tests |
| Unreliable builds | Reproducible workflows; pinned dependencies; logs; retries; regression tests |
| False claims of quality or certification | Evidence-based task states; independent assurance; accurate naming |
| Data loss or corruption | Backups, version history, restore drills and recovery targets |
| Provider or vendor lock-in | Replaceable adapters, documented APIs and exportable project data |
| Cost or resource runaway | Quotas, budgets, timeouts, usage monitoring and safe cancellation |
| Legal, privacy or licence failures | Data lifecycle controls, legal review, licence inventory and release checks |
| Upgrades break existing projects | Compatibility policy, migrations, regression tests and rollback |
| Incident or compromise | Monitoring, alerting, incident playbooks, containment and recovery |

This register must be expanded and ranked in Phase 0 with owners, likelihood, impact, mitigations, residual risk and review dates.

---

## 11. Phase 0 completion checklist

The following must be completed and reviewed before the implementation baseline is frozen:

- [ ] Product requirements and first-release scope.
- [ ] Detailed architecture and module interfaces.
- [ ] Technology stack and infrastructure comparison.
- [ ] Database, storage and data ownership design.
- [ ] Security threat model and trust boundaries.
- [ ] AI authority, permission and approval specification.
- [ ] Build isolation and supply-chain design.
- [ ] Testing and independent assurance specification.
- [ ] Backup, disaster recovery, RPO and RTO targets.
- [ ] Cost, capacity, performance and usage targets.
- [ ] Privacy, legal and licensing assessment.
- [ ] Repository structure and development workflow.
- [ ] Phase acceptance criteria and release gates.
- [ ] Failure simulations and architecture stress tests.

Checklist completion must be evidenced; ticking an item is not a substitute for review or approval.

---

## 12. Working status and next actions

### Current recorded position
- Product name: **Forge OS**.
- Initial scope: **websites and web applications first**.
- Future direction: architecture should allow Android and desktop expansion later.
- The new repository is intended as the authoritative home: `PeareMichael/Forge-os-`.
- This roadmap is a working design baseline for the next review, not a frozen final architecture.
- No implementation should begin merely because this roadmap has been recorded.

### Next work sequence
1. Review this roadmap section by section and resolve ambiguities or contradictions.
2. Build the detailed Forge OS Architecture Blueprint: diagrams, module responsibilities, interfaces, data model, trust boundaries and deployment topology.
3. Compare technical options with explicit criteria, costs, risks and exit paths.
4. Expand the risk register and create measurable acceptance tests.
5. Run end-to-end and failure-mode architecture stress tests.
6. Revise the roadmap and blueprint based on findings.
7. Present the proposed baseline for explicit approval.
8. Only after approval, begin implementation in controlled phases.

### Definition of “10/10”
“10/10” means the design is internally consistent, scoped, testable, evidence-driven, risk-aware and ready for an informed implementation decision. It does **not** mean risk-free, guaranteed secure, legally certified or proven in production. Those claims require implementation evidence, independent testing and operational experience.


---

## 13. Architecture review — mandatory clarifications and repairs

This section resolves gaps found during the roadmap audit. Where it is more specific than an earlier section, this section governs. These are design requirements and decisions still to be evaluated, not permission to begin implementation.

### 13.1 Define the product before selecting the stack
Phase 0 must explicitly decide:
- Primary user groups: individual maker, professional developer, small team, organisation, or a staged subset.
- Whether the first release is single-user, multi-user, or multi-tenant; do not assume enterprise multi-tenancy is required, but do not accidentally design it in later.
- Account, organisation, workspace and project ownership rules.
- The supported project types (for example, static sites, client-side web apps, full-stack apps, APIs) and what is deliberately unsupported.
- Whether users bring their own hosting, use managed Forge OS hosting, or both.
- Supported browsers, devices, languages, regions and data locations.
- The first-release pricing/usage model, if any, and its effect on quotas and cost controls.
- Success measures and a small number of representative reference projects.

Create a **Product Requirements Document (PRD)** with user journeys, explicit non-goals, assumptions, terminology, measurable outcomes and a change-control process. A feature is not in first release merely because it appears somewhere in this roadmap.

### 13.2 Separate the control plane from the execution plane
The architecture must explicitly distinguish:
- **Control plane:** identity, projects, permissions, planning, orchestration, approvals, audit, billing/quotas, configuration and status.
- **Execution plane:** disposable build/test/preview workers that process untrusted project code and dependencies.
- **Artifact/data plane:** source snapshots, uploaded assets, logs, test reports, provenance and generated artifacts.

The control plane must not execute user-generated project code inside its own application process. Execution workers must not have direct access to control-plane databases or signing keys. Communication must use narrow, authenticated, authorised job contracts and scoped, short-lived credentials.

### 13.3 Specify module ownership and contracts
For every module, Phase 0 must document:
- Purpose and explicit responsibilities.
- Data it owns and data it may only read through an interface.
- Inputs, outputs, events and failure responses.
- Permission checks and audit events.
- Timeouts, retry policy, idempotency and cancellation behaviour.
- Versioning and compatibility expectations.
- Dependencies and failure isolation.

Initial logical modules to evaluate:
1. Identity and Access.
2. Organisation/Workspace/Project Management.
3. Requirements and Specification.
4. Design and UI System.
5. AI Orchestration and Model Adapters.
6. Central Controller / Workflow Orchestrator.
7. Policy, Permissions and Approvals.
8. Source Control and Change Management.
9. Build/Test/Preview Orchestration.
10. Isolated Worker Runtime.
11. Artifact and Provenance Management.
12. Quality and Security Assurance.
13. Deployment and Release.
14. Secrets and Configuration.
15. Audit, Evidence and Records.
16. Data Lifecycle and Privacy.
17. Billing, Quotas and Resource Governance (if needed for the chosen product model).
18. Observability, Support and Incident Management.

Do not automatically turn each logical module into a separate deployable service. Document the module map and dependency graph first.

### 13.4 Define the core data model and lifecycle
At minimum, model and define relationships between:
- User, identity, organisation and membership (if applicable).
- Workspace and project.
- Project requirement, specification and acceptance criterion.
- Architecture/design decision.
- Source repository, branch, commit and change set.
- Agent/task/job, authority, approval and execution attempt.
- Build, test run, report, artifact and provenance attestation.
- Release, deployment, environment and rollback record.
- Secret reference (never the secret value in ordinary records).
- Audit event, evidence item, risk, defect and exception.
- Usage event, quota and cost record (where applicable).

For each data class specify owner, classification, permitted readers/writers, purpose, retention, deletion, export, backup, residency and encryption requirements. Define migrations, integrity constraints, recovery and audit retention. Decide how user deletion interacts with legal retention, security records, backups and immutable audit evidence; document the lawful and technical approach rather than promising impossible immediate erasure from every backup.

### 13.5 Make AI orchestration predictable and bounded
- Use an explicit workflow/state machine for consequential work; do not let an open-ended agent loop be the source of truth for task state.
- Give each agent a declared role, allowed tools, data scope, authority ceiling, budget, time limit and stop conditions.
- Validate model output against schemas and policy before it can trigger tools or change records.
- Treat retrieved files, repository contents, web pages, tool output and user-generated project text as untrusted data, not policy instructions.
- Separate planning from execution. A plan is not an approval.
- Require idempotency keys and durable job state for retried actions.
- Provide cancellation, timeout, retry limits, dead-letter handling and safe recovery from partial execution.
- Prevent one agent from approving its own sensitive action or marking its own output independently verified.
- Record model/provider, model version where available, prompt/template version, tool calls, policy decisions and output hashes as appropriate, while minimising sensitive prompt retention.
- Evaluate AI features with representative test sets, adversarial cases, regression tests and human review. Measure task success, defect rate, policy violations, cost and latency.
- Provide a deterministic non-AI path for critical permission, billing, audit, deployment and recovery logic.

### 13.6 Harden the build and preview threat boundary
The isolated execution design must address:
- Escape from the worker to host, control plane or another tenant/project.
- Cross-build contamination, including between jobs belonging to the same project.
- Malicious packages, install scripts, compiler plugins and post-install hooks.
- Network exfiltration, command-and-control and access to cloud metadata endpoints.
- CPU, memory, disk, process, file-size, output and execution-time exhaustion.
- Secret exposure through environment variables, logs, process listings, caches and artifacts.
- Persistent storage and cache poisoning.
- Malicious archive paths, symlinks, decompression bombs and file-type confusion.
- Preview-origin attacks, access to local/private network resources, cookie leakage and cross-site scripting.
- Worker compromise and malicious or forged job messages.

Required controls to design and test:
- Disposable workers and clean per-job workspaces; no shared writable state by default.
- Strong isolation appropriate to the threat model, with a hardened VM or equivalent considered for hostile code.
- Default-deny outbound network access, with narrowly allowlisted access when a build genuinely needs it.
- Block cloud metadata and control-plane/private-network access from build jobs.
- No production secrets in build jobs; use scoped, short-lived credentials only where unavoidable.
- Resource quotas, process limits, timeouts and forced termination.
- Signed/authenticated worker messages and least-privilege service identities.
- Read-only base images, controlled caches and verified artifact transfer.
- Separate preview origins/domains, short-lived preview access and safe browser isolation.
- Regular worker image patching, rebuilds and compromise response.
- Red-team or independent escape/isolation testing before external users can run untrusted code.

### 13.7 Make source control and change review first-class
- Decide whether Forge OS owns Git repositories, connects to external providers, or supports both.
- Define branch, commit, diff, review, merge, tag and release semantics.
- Preserve user ownership and portability; provide a complete export path.
- Never overwrite user changes silently. Detect concurrent edits and conflicts.
- Show understandable diffs for generated changes and allow review, reject, revert and restore.
- Protect release branches and sensitive workflow definitions.
- Require review/approval rules appropriate to risk; higher-risk production changes need stronger independent review.
- Record the exact source revision used for each build and release.

### 13.8 Deployment and hosting must be a separate trust boundary
- Distinguish local preview, managed preview, staging and production.
- Define deployment credentials, provider permissions and environment separation.
- Use least-privilege, short-lived deployment credentials and keep them outside model context.
- Require explicit approval for first production deployment, domain/DNS changes, data migrations, destructive actions and material permission changes.
- Show a deployment plan, target, diff, expected impact, backup/rollback method and cost implications before approval.
- Use health checks and staged/canary rollout where suitable.
- Define rollback limits: database/data changes may not be safely reversible and may require forward fixes or restore procedures.
- Verify deployment outcome and retain release evidence.
- Make clear which party owns uptime, backups, incident response and ongoing hosting costs.

### 13.9 Establish product operations and service objectives
Phase 0 must define initial targets (not guessed now) for:
- Availability and maintenance windows.
- Response time for key user workflows.
- Build queue wait and build completion time for representative project sizes.
- Job success rate and retry behaviour.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO).
- Maximum worker resource use and per-user/project quotas.
- Cost per representative project/build and budget alerts.
- Support response and security vulnerability handling.
- Data retention and deletion completion.

Define service-level indicators (SLIs), service-level objectives (SLOs), alert thresholds and error budgets where the service model warrants them. Do not advertise an SLA until operational capability and support arrangements exist.

### 13.10 Add release, change and compatibility governance
- Version the Forge OS application, APIs, worker images, build templates, project schemas and generated-project templates independently where needed.
- Define supported and deprecated versions and a published compatibility policy.
- Test upgrades from supported prior versions, including database migrations and rollback/forward-recovery.
- Use feature flags for controlled rollout, with owners and removal dates.
- Maintain a release train/checklist, change log and known-issues register.
- Define emergency patch and security update paths.
- Do not automatically upgrade a user's project dependencies or generated application without an explicit change proposal and review.

### 13.11 Define the human operating model
Document who can:
- Create projects and invite/remove members.
- View source, logs, prompts, secrets metadata and build artifacts.
- Approve code changes, external integrations and deployment.
- Manage billing, quotas, domains and production environments.
- Accept risks or security exceptions.
- Respond to incidents and suspend jobs/accounts.

Include account recovery, lost-device/session revocation, member offboarding, ownership transfer, support access, break-glass access and audit review. Break-glass access must be limited, justified, time-bound and audited.

---

## 14. First-release boundary and scope control

The roadmap must not accidentally turn into an attempt to build every capability before proving the core product.

### Proposed first-release must-have
- Secure account/workspace/project foundation appropriate to the selected user model.
- A working web production path: generate or modify real source, execute the real web toolchain in isolation, launch and preview the application, run agreed tests, diagnose failures, create a verified exportable deliverable and retain build evidence.
- Project creation and requirements capture.
- Reviewable specification and plan.
- Basic design and web application generation.
- Source change preview/diff and user review.
- Isolated build and run.
- Safe preview.
- Essential automated tests and security checks.
- Clear logs, errors and task state.
- Explicit approval gates.
- Export of source and essential project records.
- Backup, restore and support basics.
- Operational monitoring and incident containment.

### Defer unless Phase 0 demonstrates necessity
- Full visual drag-and-drop editor.
- Large template marketplace or component marketplace.
- Many simultaneous AI agents and autonomous delegation.
- Multi-cloud deployment.
- Enterprise multi-tenancy, complex roles and SSO.
- Android and desktop build toolchains.
- Self-modifying/self-improving production systems.
- Broad third-party integration catalogue.
- Advanced analytics and extensive billing automation.

### Scope change rule
Every proposed first-release addition must state:
1. User problem and evidence of demand.
2. Why it is necessary for the first release.
3. Security, privacy and operational impact.
4. Build and maintenance cost.
5. What is delayed or removed to make room.
6. Acceptance criteria.
The Product Requirements Document and roadmap change log must record the decision.

---

## 15. Measurable quality gates

Phase 0 must set numerical targets based on representative workloads and realistic budgets. Until then, use the following as mandatory measurement categories, not fabricated pass thresholds.

| Quality area | Required evidence |
|---|---|
| Functional completeness | All agreed critical user journeys pass end-to-end |
| Build reliability | Success rate, repeatability, failure categories and recovery are measured |
| Security | Threat-model controls tested; no unresolved critical/high findings at release unless formally risk-accepted by an authorised owner |
| Isolation | Cross-project, cross-job and host-boundary tests pass, including adversarial tests |
| AI safety | Permission bypass, prompt injection, malformed output and unauthorised tool-use tests pass |
| Accessibility | Declared WCAG 2.2 conformance target supported by automated and manual checks |
| Compatibility | Declared browser/device matrix passes |
| Performance | Agreed response/build-time targets met under representative load |
| Recovery | Restore drills meet approved RPO/RTO targets |
| Cost | Representative project/build costs stay within approved budgets and limits |
| Data rights | Export, correction and deletion workflows are tested against defined retention rules |
| Release integrity | Source revision, build identity, artifact digest and provenance can be verified |
| Operability | Logs, metrics, alerts, runbooks and incident exercises demonstrate actionable operations |

A zero-finding claim must never be inferred from a scanner's silence. Record tool coverage, exclusions, false positives, manual review and residual risk.

---

## 16. Expanded risk register requirements

For each risk record: unique ID, scenario, asset, threat actor, likelihood, impact, inherent rating, controls, residual rating, owner, due date, evidence, trigger/indicator and review date.

Add at least these scenarios to the existing risk register:
- Prompt injection through project files, imported repositories, web content or tool output.
- Build worker escape or cross-job/tenant compromise.
- Dependency/package compromise and malicious install scripts.
- Secret leakage through model context, environment, logs, caches or artifacts.
- Preview application attacking the browser, Forge OS origin or private network.
- Compromised AI provider, connector, source-control token or deployment credential.
- Account takeover, session theft and privilege escalation.
- Malicious insider or compromised administrator.
- Data deletion, corruption, ransomware or backup compromise.
- Supply-chain tampering with worker images, templates or release artifacts.
- Denial of service and unbounded AI/build spend.
- Legal takedown, copyright/licence dispute, unlawful output, prohibited use or harmful generated content.
- Forge OS being abused to generate phishing, malware, credential theft, spam, deceptive impersonation or unsafe public deployments.
- Agent goal hijack, tool poisoning, MCP/server compromise, memory/context poisoning, inter-agent spoofing, privilege creep or cascading agent actions.
- Model/provider update, drift, regression, refusal change, pricing change or silent capability change.
- Privacy breach through prompts, logs, telemetry, support access, subprocessors, cross-border transfers or deletion/backup gaps.
- Regulatory change affecting AI transparency, privacy, accessibility, consumer rights or online services.
- Vendor outage, API change, model deprecation or provider lock-in.
- Unsafe migration or upgrade that damages user projects.
- False-positive/false-negative security checks and misleading release assurance.
- Loss of signing keys, audit integrity or provenance verification.

Risk acceptance must name an authorised owner, scope, rationale, compensating controls, expiry/review date and rollback/mitigation plan. Critical risks cannot be accepted by the component or agent that creates them.

---

## 17. Delivery workflow and evidence model

Use one durable workflow for each meaningful change:

1. **Intake:** capture user goal, constraints, acceptance criteria and authority.
2. **Plan:** produce a scoped proposal, dependencies, risk assessment and test plan.
3. **Approve:** obtain required approval before crossing the relevant boundary.
4. **Change:** make a small, traceable change on a controlled branch/workspace.
5. **Validate:** run appropriate tests, scans and reviews.
6. **Review:** inspect diffs, results, limitations and evidence.
7. **Accept:** record the authorised acceptance decision.
8. **Release:** create a versioned release and provenance record.
9. **Operate:** monitor, support, patch and learn from incidents.
10. **Retire:** export/retain/delete data according to the approved lifecycle.

Each change record should link to requirement IDs, design decisions, source revision, test runs, security findings, approvals, artifacts and release. Failed or rolled-back work remains visible in the history; do not rewrite the record to make a failed attempt appear successful.

---

## 18. Architecture decision and standards registers

### Architecture Decision Register
Each decision record must include: ID, title, status (proposed/accepted/rejected/superseded), context, decision, alternatives, evaluation criteria, trade-offs, security/privacy impact, cost/operational impact, evidence, owner, date and reconsideration trigger.

Do not silently turn recommendations in this roadmap into accepted technology decisions.

### Standards Register
For each standard record: exact title/version, official URL, status (final/draft/retired), applicable product area, selected requirements, exclusions, evidence owner and last-checked date. Review on a defined cadence and before material releases.

Current reference snapshot checked 19 December 2026:
- NIST SP 800-218 v1.1 remains the final SSDF baseline in the publication register; SP 800-218 Rev. 1 / SSDF 1.2 was published as an initial public draft in December 2025, and its comment period closed in January 2026. Recheck NIST for a final revision before changing the baseline.
- OWASP ASVS 5.0.0 is presented by OWASP as its stable release. OWASP Top 10:2025 is the current awareness list; use ASVS for testable verification requirements.
- OWASP Top 10 for Agentic Applications (2025) is a relevant agent-security threat taxonomy. Map its risks to Forge OS-specific abuse cases and controls rather than treating the list as a certification.
- OWASP MCP Top 10 is a living project currently presented as a beta-stage resource; use it as a threat-monitoring input where MCP or equivalent tool-server integrations exist, and recheck its maturity.
- SLSA v1.2 is the approved specification; select and evidence realistic Build/Source track guarantees.
- CISA's 2026 SBOM Minimum Elements guidance was announced on 29 July 2026 and updates SBOM expectations, including component hashes, licence, SBOM tool and generation context. Confirm the final source document and machine-readable format when designing the pipeline.
- NIST AI RMF 1.0 remains available while NIST revises the framework; NIST AI 600-1 is the Generative AI Profile. NIST published a draft SI RMF 2.0 on 9 December 2026 with comments due 8 February 2027; monitor it, but do not treat the draft as final.
- WCAG 2.2 is a W3C Recommendation. Declare the conformance level and relevant legal scope separately.
- The ICO states that the Data (Use and Access) Act 2025 data-protection provisions are in force; maintain a live UK legal/guidance review rather than relying on a static checklist.
- The EU AI Act's main applicable provisions began applying on 2 August 2026; amended transition dates include 2 December 2027 for certain high-risk systems and 2 August 2028 for certain regulated-product systems. Applicability depends on Forge OS's role, intended purpose and market.
- OpenTelemetry remains a candidate implementation framework for observability, not a security certification.

Official references:
- NIST SSDF publications: https://csrc.nist.gov/Projects/ssdf/publications
- OWASP ASVS 5.0.0: https://asvs.owasp.org/
- OWASP Top 10:2025: https://owasp.org/projects/Top-ten
- OWASP Agentic Applications: https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/
- OWASP MCP Top 10: https://owasp.org/projects/mcp-top-10/
- SLSA v1.2: https://slsa.dev/spec/v1.2/
- CISA 2026 SBOM guidance: https://content.govdelivery.com/accounts/USDHSCISA/bulletins/422a7eb
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework
- NIST Generative AI Profile: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- ICO DUAA guidance: https://ico.org.uk/about-the-ico/what-we-do/legislation-we-cover/data-use-and-access-act-2025/the-data-use-and-access-act-2025-what-does-it-mean-for-organisations/
- EU AI Act implementation timeline: https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act

---

## 19. Roadmap quality review and open decisions

### Repairs made in this revision
- Clarified that the roadmap is a design baseline, not a final architecture or implementation approval.
- Added product/user definition and explicit first-release scope control.
- Separated control plane, execution plane and artifact/data plane.
- Added module contracts, data ownership and core data model requirements.
- Strengthened AI workflow determinism, policy enforcement and evaluation.
- Expanded build-worker, network, preview and supply-chain threat controls.
- Added source-control review, deployment trust boundaries and human operating model.
- Added measurable service objectives, release/compatibility governance and operational readiness.
- Added a structured delivery/evidence workflow and risk acceptance requirements.
- Updated the standards register with version/status distinctions.

### Decisions deliberately left open for Phase 0
- Target first-release user segment and single-user/team/organisation model.
- Static-site vs client-side vs full-stack scope.
- Managed hosting vs export/self-hosting vs both.
- Technology stack, cloud/provider and deployment model.
- Authentication and account model.
- Database, object storage and backup technology.
- AI provider strategy, model routing and budget.
- Source-control integration approach.
- Sandbox/worker isolation technology.
- Network egress and package registry strategy.
- Pricing, quota and billing model.
- Support, incident response and operational ownership.
- Numerical SLO, RPO, RTO, cost and performance targets.

These must be decided using documented criteria and prototypes where uncertainty is material.

Additional decisions surfaced by the completeness audit:
- Solo-user, team, organisation and enterprise account boundaries; role model and authentication assurance.
- Acceptable-use boundaries and abuse-response capacity for generated software and public deployments.
- Commercial model: free, paid SaaS, usage-based, self-hosted, or a combination; payment processor and tax obligations if applicable.
- Intellectual-property position for generated code/assets, imported repositories, reusable templates and model/provider terms.
- Target jurisdictions, legal entity/provider roles, privacy obligations, AI transparency obligations and accessibility commitments.
- Security disclosure route, penetration-test cadence, vulnerability remediation targets and incident communications.
- SBOM/attestation format, provenance assurance level and supplier/dependency risk policy.
- Customer support coverage, service commitments, status communications and eventual service-exit obligations.
- Internationalisation, language support, regional formats and mobile-browser support.

---

## 20. Updated next-step sequence and readiness verdict

1. Confirm product definition, user segment and first-release boundary, including the definition of a working web deliverable.
2. Map the core user journeys and write measurable requirements.
3. Produce control-plane / execution-plane / artifact-plane architecture diagrams.
4. Define module responsibilities, interfaces, events and failure contracts.
5. Define the data model, ownership, privacy and lifecycle.
6. Threat-model the whole system, especially AI tools, source control, build workers and preview.
7. Define the Forge Production Engine and platform-adapter contracts; prototype the highest-risk choices (especially worker isolation, real web builds, runtime preview, artifact handling, repair boundaries and AI orchestration).
8. Decide technology only after the comparisons and record each decision.
9. Set numerical performance, reliability, cost, accessibility and security acceptance criteria.
10. Write phase-by-phase acceptance tests and run architecture failure simulations.
11. Conduct an independent design review and resolve high/critical risks.
12. Present the complete baseline for explicit user approval.
13. Begin implementation only after approval.

**Readiness verdict:** this is a strengthened working baseline, not a final or implementation-approved design. The detailed design, prototype evidence, threat model, numerical targets and independent review remain mandatory. The new execution, traceability and readiness controls in Sections 28–35 define how those gaps are to be closed. Do not describe the architecture as proven or production-ready until the corresponding gates have passed.


---

## 21. Forge Production Engine — mandatory core capability

### Purpose and product promise
Forge OS must create and deliver real working software, not stop at plans, mock-ups, generated code or build instructions. The Forge Production Engine is the shared orchestration system that turns an approved project specification and source revision into a running, tested, packaged and exportable software deliverable.

A task is not a successful production run merely because an AI agent produced code, a command was issued, or a compiler returned success. The resulting application must be launched or installed in an appropriate test environment and pass the acceptance checks defined for that project and platform.

### Responsibilities
- Coordinate project preparation, source changes, build jobs, test jobs, repair jobs, packaging and artifact delivery.
- Select a declared, compatible platform adapter and pinned toolchain image.
- Resolve and record dependencies and build configuration.
- Execute real build commands in isolated workers.
- Launch the built application or service in a controlled runtime.
- Run health checks and project acceptance tests.
- Capture structured logs, diagnostics, exit status, timings and resource use.
- Identify build/runtime/test failures and produce evidence-backed diagnoses.
- Propose or execute repairs only within the task's approved authority and scope.
- Rebuild and rerun affected tests after changes.
- Package, validate, store and export deliverables.
- Record source revision, toolchain, dependency lock state, configuration references, worker image, build identity, test results, artifact digest and approval history.
- Support cancellation, bounded retries, timeouts, resumable state where safe and recovery from partial failure.

### Explicit non-goals and safeguards
- The engine is not a single universal compiler; actual compilation is performed by platform-specific toolchains.
- It must not claim an application works solely because source generation or compilation succeeded.
- It must not silently change project scope, replace user work, upgrade dependencies or weaken tests to make a build pass.
- It must not hide failed attempts, suppress test failures or mark an unverified artifact as successful.
- It must not expose production credentials or signing keys to model context or untrusted build workers.
- It must not publish, deploy, sign with a protected release identity or perform destructive operations without the required approval.
- Autonomous repair must have explicit scope, attempt/time/cost limits, regression checks and stop conditions. Material, destructive, security-sensitive or ambiguous repairs require user review.

## 22. Platform factories and adapter contract

### Shared platform-independent services
All factories should reuse the central project model, requirements, source/change records, AI orchestration, permissions, approvals, job orchestration, audit, evidence, artifact storage, cost controls, recovery and release governance.

### Platform-specific production adapters
Each adapter must declare and version:
- Supported project types, languages, frameworks and project layouts.
- Required toolchains, versions, operating-system images and dependency managers.
- Build, run, test, package and clean-up commands or APIs.
- Required permissions, filesystem boundaries, network needs and resource profiles.
- Runtime launch and health-check strategy.
- Supported output artifact types and validation rules.
- Compatibility matrix and unsupported features.
- Security controls, signing requirements and release constraints.
- Known limitations, maintenance owner and end-of-support policy.

The adapter contract must support capability discovery, schema validation, job submission, progress events, cancellation, structured results, artifact references and failure classification. Adapters must not receive broad control-plane credentials.

### Initial platform sequence
1. **Web Factory — first production target.** Deliver working websites and web applications, including build, run, preview, test, repair, export and deployment preparation.
2. **Android Factory — second production target.** Deliver native Android applications, including project creation/import, Kotlin/Java support, Android SDK and Gradle integration, APK and AAB outputs, emulator tests, supported physical-device tests, secure signing and release preparation.
3. **Desktop Factory — third production target.** Deliver selected desktop applications with platform-specific build, package, install, compatibility and release workflows.

The initial architecture must be extensible to these adapters, but only the web adapter is in the first-release implementation scope unless the approved Phase 0 product requirements explicitly change that boundary.

## 23. End-to-end production lifecycle and durable states

Every production job must use a durable, auditable state machine. At minimum, define and test these states:
1. Requested — user/project request captured.
2. Planned — target platform, scope, dependencies, commands, budgets and acceptance criteria declared.
3. Awaiting approval — any required change or sensitive operation awaits authorisation.
4. Prepared — source revision and clean job environment established.
5. Building — actual toolchain execution is in progress.
6. Built — build command completed and output was captured; this does not yet mean the app is verified.
7. Launching — output is started or installed in a controlled test environment.
8. Testing — runtime, functional, compatibility, security and project-specific checks execute.
9. Repair proposed / Repairing — a bounded repair is reviewed or performed under granted authority.
10. Rebuilding / Retesting — the changed source is rebuilt and affected checks rerun.
11. Packaging — approved output is packaged and metadata generated.
12. Verifying — artifact integrity, provenance, acceptance evidence and release conditions are checked.
13. Ready for review — required evidence is available for human or independent review.
14. Approved / Released — only after the required authorised decisions and release actions.
15. Failed / Cancelled / Blocked — terminal or recoverable outcomes with reason, evidence and safe cleanup.

Define allowed transitions, retry rules, idempotency, timeout behaviour, cancellation semantics, duplicate-job handling, partial artifact cleanup and recovery after controller/worker restart. Never treat 'Built', 'Tested', 'Verified', 'Approved' and 'Released' as interchangeable states.

## 24. Runtime testing, diagnostics and bounded repair

### Testing requirements
A platform production workflow must verify more than compilation:
- Launch or install the produced application in the appropriate runtime.
- Check startup, health and critical user journeys.
- Run unit, integration and end-to-end tests as applicable.
- Check supported browser/device/OS compatibility.
- Check accessibility, performance and security requirements appropriate to the platform.
- Verify packaging, artifact integrity and installation where applicable.
- Preserve test environment, version, inputs, expected and actual outcomes, logs and evidence.

### Repair workflow
- Classify failures (source, dependency, toolchain, environment, runtime, test, packaging, infrastructure or unknown).
- Link a diagnosis to logs and reproducible evidence.
- Propose the smallest scoped correction and identify affected requirements/tests.
- Check authority and approval before applying it.
- Preserve the prior source revision and diff.
- Rebuild and rerun relevant tests plus regression checks.
- Stop on repeated failure, uncertain diagnosis, scope expansion, suspected security issue, destructive change or exhausted budget.
- Escalate unresolved issues with a clear explanation and evidence.

A repair agent must not approve its own high-risk change or independently certify its own repair. The system must keep failed attempts visible and distinguish an attempted repair from a verified fix.

## 25. Artifact, packaging, signing and delivery requirements

### Deliverable types
- Web: source project export, build output, runnable preview and deployment-ready package where supported.
- Android: source project, installable APK for appropriate distribution/testing, and AAB for supported Play distribution workflows.
- Desktop: source project and platform-specific installable packages for each explicitly supported target.

### Artifact controls
- Associate every artifact with a unique identity, project, platform, version, source revision and build job.
- Record cryptographic digest, size, format, toolchain, dependency information and provenance.
- Validate file format and integrity before exposing an artifact as downloadable.
- Store artifacts in controlled storage with access checks, retention rules and malware/content scanning where appropriate.
- Make source and output exportable without proprietary lock-in where technically and legally possible.
- Retain relevant build/test evidence and known limitations with the deliverable.
- Never invent or display a download link until the exact artifact exists and its access path is verified.

### Signing and publication
- Separate development/debug signing from protected release signing.
- Store signing keys in a dedicated protected facility; do not expose key material to models, logs or ordinary workers.
- Use narrowly scoped signing services and auditable authorisation.
- Require explicit approval for protected release signing, production publication, store submission, domain/DNS changes and other sensitive release actions.
- Define key creation, access, rotation, backup, revocation and compromise response before release signing is offered.
- Treat store submission as a separate workflow with its own account ownership, policy checks, review and user approval.

## 26. Existing-project import and continued development

Forge OS must support both greenfield creation and controlled continuation of existing projects.

Required workflow:
- Import from supported archives and source-control providers.
- Inspect project structure, languages, frameworks, dependencies, build scripts, licences and platform targets in an isolated analysis environment.
- Identify missing prerequisites, unsupported components, vulnerabilities and build risks before execution.
- Create a baseline inventory and preserve the original imported source revision.
- Explain the proposed changes and show diffs before applying material modifications.
- Detect concurrent edits and conflicts; never silently overwrite user changes.
- Build and test the imported project using the applicable platform adapter.
- Allow feature additions, bug fixes, refactoring and supported upgrades through the same approval, testing, provenance and recovery controls as newly created projects.
- Provide a complete export path and a way to restore the pre-change state.

Importing a project is not permission to execute its scripts, send its data externally, alter its dependencies or change its licence. Those actions remain subject to sandboxing, policy and approval.

## 27. Production acceptance gates and definition of done

Phase 0 must define representative reference projects and numerical targets for build time, success rate, cost, supported project size, compatibility and recovery. Do not invent targets before workloads and budgets are understood.

### First web production release
At minimum, demonstrate that a representative user can:
- Describe a web application and approve its specification.
- Generate and review real source files.
- Build using the declared web toolchain in an isolated environment.
- Launch and interact with the resulting application in preview.
- Run agreed automated tests and inspect failures.
- Make an authorised correction, rebuild and retest.
- Export the source and a verified working build deliverable.
- Retrieve the build logs, test evidence, source revision and artifact provenance.
- Restore a previous project version after a failed or unwanted change.

### Android factory release gate
Before claiming Android production support, demonstrate:
- Creation and import of supported Android project types.
- Reproducible Gradle builds with declared Android SDK/toolchain versions.
- Production of valid APK and/or AAB artifacts for declared use cases.
- Installation and launch of APK test outputs in supported emulator configurations.
- Automated tests for agreed critical user journeys and compatibility targets.
- Diagnostics and bounded repair/rebuild/retest.
- Secure separation of debug and release signing.
- Artifact integrity, source-to-build provenance and explicit release approvals.

Physical-device testing must be included in the declared support level before claiming it is supported; emulator-only coverage must be labelled honestly.

### Desktop factory release gate
Before claiming desktop production support, demonstrate actual compilation, packaging, installation/launch, compatibility testing, artifact verification and release governance for each named operating-system target.

### Definition of done for any generated application
A project may be called **built** only when its real build completed and outputs were captured. It may be called **working/verified** only when it was launched or installed in an appropriate environment and its agreed critical acceptance tests passed. It may be called **release-ready** only when the required security, compatibility, provenance, review and approval gates also passed. State limitations and untested areas plainly.

---

## 28. Delivery critical path, dependencies and sequencing

The roadmap must be delivered in dependency order. A phase may overlap another only where its inputs are stable and the overlap does not bypass a gate.

### Critical path

1. **Product contract (Phase 0):** target user, first-release project types, core journeys, hosting/export model and definition of a working deliverable.
2. **Architecture and trust boundaries (Phase 0):** control, execution and artifact/data planes; module ownership; identity and project isolation; data model; permission model.
3. **Risk-reducing prototypes (Phase 0):** prove the highest-risk assumptions before selecting a production stack.
4. **Secure foundation (Phase 1):** implement only the approved foundations needed by the first vertical slice.
5. **Minimum useful web workflow (Phase 2 + Phase 3):** connect requirements, source changes, real build, launch, preview, tests and export end to end.
6. **Quality and assurance (Phase 4 + Phase 5):** demonstrate repeatability, security, accessibility, independent review and release evidence.
7. **Operations and deployment (Phase 6):** only after the deployment model, ownership and recovery controls are ready.
8. **Advanced intelligence and platform expansion (Phase 7 + Phase 8):** only after the core web factory meets its acceptance gates.

### Dependency rules

- Identity, project ownership and isolation must exist before exposing shared workspaces or executing user code.
- The policy/approval service and audit trail must exist before AI or workers can perform consequential actions.
- Worker isolation, scoped job contracts and resource limits must exist before arbitrary build scripts or dependencies are executed.
- Source revision capture and change review must exist before generated changes can overwrite or merge into user-owned work.
- Artifact identity, integrity and provenance must exist before deliverables are presented as verified.
- Runtime testing must exist before Forge OS claims generated applications work.
- Backup and restore must be tested before user projects are treated as safely persisted.
- Deployment credentials and production trust boundaries must be designed before production deployment is offered.
- Android or desktop work must not divert capacity from the agreed first web release.

### Delivery control

Maintain a dependency graph with each deliverable marked blocked, ready, in progress, accepted or deferred. A blocked item must name the missing prerequisite and owner. Re-sequence work only through a recorded change decision; do not hide a dependency by labelling it parallel.

---

## 29. Phase 0 prototype and proof plan

Phase 0 must replace high-impact assumptions with evidence. A slide deck, mock interface, generated code sample or verbal assurance is not proof that a production capability works.

### Required prototype questions

| Prototype | What it must prove | Evidence required |
|---|---|---|
| Real web build | A declared representative project can be built with a real pinned toolchain | Source revision, toolchain identity, command/output logs, exit status and artifact digest |
| Runtime preview | The built output can be launched and exercised safely | Runtime health result, critical journey test, preview isolation test and teardown evidence |
| Worker isolation | Untrusted build activity cannot access the host, control plane, other jobs or protected secrets | Adversarial test plan, observed results, logs and independent review |
| Dependency/network policy | A build can obtain only approved dependencies and cannot freely exfiltrate data | Allow/deny tests, network policy and captured evidence |
| Artifact handoff | Outputs can be transferred, scanned, stored, retrieved and verified without trusting the worker | Digest verification, access-control tests and provenance record |
| Bounded repair | A diagnosed issue can be corrected without hiding failures or exceeding authority/budgets | Before/after diff, approval record, rebuild, regression results and stop-condition tests |
| Recovery | Interrupted jobs and failed workers do not corrupt project state or falsely mark jobs successful | Fault injection, restart/retry results, state reconciliation and cleanup evidence |
| AI orchestration | Model output cannot bypass schemas, permissions or approval boundaries | Adversarial cases, policy-decision records and deterministic fallback behaviour |

### Prototype rules

- Use small, representative, disposable test projects and non-production credentials.
- Define the hypothesis, method, pass/fail criteria, cost/time budget and owner before each prototype.
- Record failed attempts and limitations; do not select only successful demonstrations.
- Repeat important results from a clean environment.
- Prefer the smallest prototype that resolves the decision; do not build a throwaway production system.
- Where a prototype cannot safely establish a security claim, require specialist review or independent testing.

### Decision outcome

For each material assumption, record one of: proven within stated limits, disproven, inconclusive, or not tested. A disproven or inconclusive assumption must lead to a revised design, a bounded follow-up experiment or an explicit accepted risk. It must not silently become a production assumption.

---

## 30. First-release reference workflows and acceptance scenarios

Phase 0 must choose a small reference-project portfolio that represents the actual first-release promise. Do not claim support for a project category merely because one unusually simple demo works.

### Candidate reference portfolio

Select and document representative examples from the following, based on the agreed product segment:
- A static website with responsive layouts and accessible navigation.
- A client-side web application with persistent state and user interactions.
- A full-stack web application with an API and database, if full-stack support is included in the first-release scope.
- An existing supported project imported from source control or an archive, if import is included in the first-release scope.

The final portfolio must state what is supported, what is excluded, expected complexity, dependencies, test journeys and why each project is representative.

### Mandatory end-to-end scenarios

1. **Greenfield success:** capture an idea, clarify requirements, obtain specification approval, generate source, inspect the diff, build, launch, test and export.
2. **Build failure:** deliberately introduce a controlled build failure; show the correct diagnosis, preserve logs, prevent false success and allow a scoped repair.
3. **Runtime failure:** produce an application that builds but fails a critical runtime check; ensure it is not labelled working or verified.
4. **Unauthorised action:** attempt a protected operation without approval; confirm it is denied by application policy and recorded.
5. **Hostile project input:** include prompt-injection text or malicious build behaviour in a controlled test project; ensure it is treated as untrusted data and contained.
6. **Concurrent edit:** change the source outside Forge OS during a task; ensure the system detects the conflict and does not silently overwrite the user's change.
7. **Interrupted job:** terminate or restart a worker during a build; verify durable state, safe cleanup and correct recovery.
8. **Export and restore:** export the source and relevant records, restore a prior version and verify integrity.
9. **Cost/resource limit:** exceed a configured budget or resource limit; ensure the job stops safely and reports the reason.
10. **Provider outage:** make an AI or external provider unavailable; ensure critical permissions, audit and recovery remain deterministic and safe.

Each scenario must have preconditions, test data, steps, expected outcomes, negative assertions, evidence, severity rules and a named acceptance owner. Passing a happy-path demonstration alone is insufficient.

---

## 31. Requirements traceability and evidence contract

Forge OS must make it possible to trace a user need through to a verified outcome.

### Traceability chain

Every in-scope requirement must have a stable identifier and link to:
- User problem, persona or workflow and its priority.
- Acceptance criteria and explicit exclusions.
- Product and architecture decisions that affect it.
- Relevant modules, interfaces and data.
- Threats, privacy obligations and controls.
- Source changes and exact source revision.
- Test cases, test environment, results and defects.
- Artifact/build identity and provenance, where applicable.
- Review, approval, exception and release records.

### Evidence record minimum

Every consequential build, test, repair, approval and release record must identify, as applicable:
- Unique record and job IDs; project and platform.
- Initiator, actor/service identity and authority context.
- Timestamp, status and permitted state transition.
- Source revision and change-set reference.
- Toolchain, worker image, dependency lock state and relevant configuration references.
- Test case/version, environment, expected and actual result.
- Logs, diagnostics, artifact digest and provenance references.
- Approval scope, approver and decision.
- Failure, retry, cancellation, exception and recovery history.

Evidence must be access-controlled, integrity-protected, exportable where appropriate and retained according to the approved data lifecycle. Avoid retaining secrets or unnecessary personal data in evidence. Define which records are append-only, how corrections are represented and how retention/deletion obligations are reconciled.

### Coverage reporting

Provide reports for:
- Requirements with no acceptance test.
- Critical tests with no current passing result.
- Changes with no linked requirement or review.
- Artifacts with missing or invalid provenance.
- Risks with no owner or overdue treatment.
- Exceptions approaching expiry.
- Releases with unresolved required evidence.

A percentage score must never hide a missing critical requirement or a failed mandatory gate.

---

## 32. Architecture assurance and threat-model method

The architecture review must be systematic, repeatable and proportionate to the risks of executing untrusted code and using AI agents.

### Required review method

1. Establish system context, assets, user types, trust boundaries and data flows.
2. Identify entry points, privileged operations, external dependencies and failure domains.
3. Model threats against identity, accounts, projects, AI orchestration, source control, workers, networks, previews, artifacts, deployment and operations.
4. Consider spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege, alongside abuse cases specific to AI and software builds.
5. Map each material threat to preventive, detective and recovery controls.
6. Assign an owner, residual risk, test method and evidence requirement to each high/critical threat.
7. Revisit the model after material architecture changes, new platform adapters, new integrations, incidents or newly discovered attack techniques.

### Mandatory assurance questions

- Can an untrusted project influence controller policy or privileged tool selection?
- Can one user, project, job or worker access another's source, logs, artifacts or secrets?
- Can a worker reach the host, cloud metadata, internal services, control-plane APIs or private networks?
- Can a preview attack the Forge OS interface, browser session or local/private network?
- Can a compromised dependency, model provider or connector alter a build or obtain credentials?
- Can an agent create, approve and verify the same consequential change without independent controls?
- Can an attacker cause unbounded model, build, storage or network spend?
- Can an administrator or insider bypass approvals or erase material audit evidence?
- Can a failed migration, restore or upgrade permanently damage user-owned projects?
- Can a false-positive scanner result or incomplete test suite create an unjustified release claim?

High/critical findings must be resolved and retested before the relevant external-user or production gate, or explicitly block the release. Any exception requires an authorised owner, rationale, compensating controls, expiry and review; an exception is not a pass.

---

## 33. First-release product contract and explicit exclusions

The Phase 0 Product Requirements Document must turn the broad product promise into a precise contract. It must answer, in user-visible language:

- Who is the first release for, and what skill level is assumed?
- What kinds of web projects can it create, import, modify, build, run, test and export?
- Which languages, frameworks, runtimes, browsers and versions are supported?
- Does the product provide managed hosting, export for self-hosting, or both?
- Who owns source code, project data, generated assets, domains, deployment accounts and ongoing costs?
- What happens when a project is unsupported, too large, unsafe or cannot be built?
- What can AI do automatically, what requires approval, and how can the user inspect, stop, undo or reject work?
- What are the limits for project size, build duration, concurrent jobs, AI usage, storage and cost?
- What support, uptime, backup, restore and data-retention promises can actually be met?
- How are project export, account closure, data deletion and ownership transfer handled?

### Non-goals to preserve the first release

Unless Phase 0 evidence justifies a change, the first release is not:
- A universal builder for every programming language, framework or operating system.
- A replacement for every professional IDE, source-control host, cloud provider or app store.
- A guarantee that AI-generated code is correct, secure, legally clear or production-suitable.
- An autonomous system with unrestricted access to user accounts, credentials or production environments.
- An Android or desktop production factory.
- A promise of managed hosting, 24/7 support or an SLA before those services are designed and staffed.

Any claim in marketing, onboarding or the UI must match the actual supported matrix and evidence. Unsupported combinations must fail clearly and safely rather than being presented as supported.

---

## 34. Quantitative targets, cost model and capacity validation

Phase 0 must turn the quality categories in Section 15 into numerical targets using measured workloads. Targets must be realistic, testable and linked to a cost and operating model.

For each target, record:
- Metric definition and calculation method.
- User-visible service or workflow affected.
- Workload profile, sample size and test environment.
- Target, warning threshold and failure threshold.
- Measurement window and percentile where relevant.
- Owner, monitoring source and reporting cadence.
- Cost implications and trade-offs.
- Exclusions and known measurement limitations.

At minimum, set targets for:
- Key UI/API response times and service availability.
- Queue wait, build duration and build success by reference-project class.
- Runtime preview startup and availability.
- Job cancellation, timeout and recovery time.
- Backup frequency, restore time and data-loss window.
- Critical test coverage and release-blocking defect severity.
- Accessibility and supported-browser compatibility.
- AI task success, policy violation rate, latency and cost per completed workflow.
- Compute, storage, network and third-party spend per project/build.
- Maximum concurrent jobs and safe degradation under overload.

Use load tests and cost experiments to validate the assumptions. Define a per-job budget and a user/project budget, hard stop behaviour, alerting and safe cancellation. Do not choose numerical targets solely because they look impressive; revise the product scope or architecture if the measured cost of meeting them is not viable.

---

## 35. Final implementation-readiness gate and roadmap governance

### Implementation-readiness gate

Before implementation begins, the review package must contain all of the following:

- [ ] Approved Product Requirements Document and first-release support matrix.
- [ ] Approved user journeys, reference projects and measurable acceptance criteria.
- [ ] Architecture diagrams, module map, interfaces, event contracts and dependency graph.
- [ ] Data model, data classification, ownership, retention, export and deletion design.
- [ ] Threat model, risk register, trust boundaries and treatment of high/critical risks.
- [ ] AI authority, permission, approval, audit and evaluation specification.
- [ ] Worker isolation, network policy, toolchain and supply-chain design supported by prototype evidence.
- [ ] Forge Production Engine lifecycle, adapter contract and failure/recovery semantics.
- [ ] Source-control, change-review, artifact, provenance and signing boundaries.
- [ ] Test strategy, reference scenarios, regression plan and independent assurance approach.
- [ ] Numerical SLO, RPO, RTO, capacity, performance and cost targets.
- [ ] Deployment/hosting model, operational ownership, incident response and support boundaries.
- [ ] Technology decisions recorded with alternatives, evidence, trade-offs and exit paths.
- [ ] Delivery phases, dependencies, owners, estimates and rollback strategy.
- [ ] Independent architecture/security review with findings resolved or formally blocking implementation.
- [ ] Acceptable-use policy, abuse taxonomy, reporting, enforcement, appeal and generated-software misuse controls.
- [ ] IP/output ownership, open-source and model/data licence policy, attribution and takedown process.
- [ ] Jurisdiction and regulatory applicability assessment, privacy notices, controller/processor roles, processing agreements, subprocessor register, transfer safeguards and data-subject request workflow.
- [ ] Account recovery/session security and organisation access model appropriate to the chosen customer segment.
- [ ] Commercial model decision; if paid hosted SaaS, pricing, metering, payment/tax/refund/chargeback, fraud and entitlement controls.
- [ ] Security vulnerability disclosure, remediation targets, independent penetration testing and emergency response process.
- [ ] SBOM, signed provenance/attestation and artifact verification requirements.
- [ ] Customer support model, incident/status communications, on-call ownership and service-retirement/exit plan.
- [ ] Accessibility and localisation acceptance strategy for both Forge OS and generated applications.
- [ ] Explicit user approval of the complete baseline.

A checklist item is complete only when its referenced artifact exists and has been reviewed. Missing evidence means the gate is not passed. A user approval must identify the exact baseline/version being approved; it does not authorise unrelated scope or later sensitive actions.

### Roadmap change governance

- Keep this roadmap as the master direction document; maintain detailed PRD, architecture blueprint, ADRs, risk register, test plan and delivery plan as linked supporting artifacts rather than duplicating their full content here.
- Record every material change with date, reason, affected sections, scope impact, security/privacy impact, cost/delivery impact, approver and superseded decision.
- Label statements as **accepted**, **proposed**, **deferred**, **rejected** or **superseded**. Do not allow examples or recommendations to become commitments by implication.
- Reassess the roadmap after prototype results, independent reviews, major incidents, material changes in provider/toolchain capability or changes in the target market.
- Preserve the approved baseline and its evidence. New proposals must be compared against it rather than silently rewriting history.

### Honest completion standard

The roadmap can be called **implementation-ready** only after the readiness gate passes. Forge OS can be called **production-ready** only after the implemented product passes its release gates in real environments. Neither label may be inferred from document length, feature count, a successful demo or an AI-generated self-assessment.

---

## 36. Factory intelligence, reuse and continuous improvement

This section defines the advanced factory capabilities that turn Forge OS from a one-off code generator into a governed, continuously improving software production platform. These capabilities are staged after the first web production path is reliable. They do not expand the first-release scope or weaken user ownership, approval boundaries or evidence requirements.

### 36.1 Specialist AI roles and central coordination

Forge OS may use specialist AI roles for requirements analysis, architecture, UX/UI, implementation, test design, debugging, security review, documentation and release preparation. The Central Controller remains responsible for workflow state, permissions, task assignment, budgets, escalation and stop conditions.

For every role define:
- Purpose, responsibilities, deliverables and prohibited actions.
- Permitted tools, data sources, project scope and external integrations.
- Authority ceiling and actions that require user approval.
- Required input/output schemas, hand-off contract and evidence.
- Model/provider selection, budget, time limit, retry limit and stop conditions.
- Evaluation set, quality measures, known failure modes and fallback behaviour.

Coordination rules:
- A role's recommendation is not an approval or a verified result.
- Agents must not expand scope or grant themselves additional authority.
- Consequential actions pass through deterministic policy enforcement outside the model.
- The agent that creates or repairs a change cannot be the sole independent verifier or approver of that change.
- Conflicting specialist conclusions must be surfaced with evidence and escalated where material.
- A deterministic workflow must remain available for permissions, approvals, billing, audit, release and recovery if AI services fail.

Start with a small number of clearly useful roles. Add roles only when measured results justify their coordination cost and complexity.

### 36.2 Reusable component, template and knowledge library

The library should hold reusable UI components, design patterns, tested templates, framework/build recipes, integration adapters, diagnostic playbooks and approved solutions. It should reduce repeated work without turning unreviewed project code into trusted factory knowledge.

Every reusable item must include:
- Unique identity, owner, description, category and supported use cases.
- Version, source/provenance, dependencies and compatibility matrix.
- Licence and redistribution obligations.
- Security, accessibility and quality test results.
- Known limitations, maintenance status and support/end-of-life date.
- Changelog, review history and rollback/supersession path.

Lifecycle:
1. Capture a candidate from an explicitly eligible source.
2. Check user ownership, consent, confidentiality, licence and data-protection constraints.
3. Remove secrets and project-specific/private information.
4. Review, scan and test it in isolation.
5. Publish it as a versioned candidate or approved library item.
6. Track adoption, defects, compatibility and security advisories.
7. Deprecate, quarantine or withdraw unsafe or obsolete items, with affected-project notifications.

Do not use private source code, prompts, customer data or project artefacts to train, share or improve cross-customer knowledge by default. Define explicit consent and opt-out/withdrawal behaviour before any such reuse. Keep tenant/project boundaries intact. Users must be able to inspect the origin and licence of reused assets and replace or remove them.

### 36.3 Build Once, Improve Forever — governed learning loop

Forge OS should improve its production methods from verified outcomes, not from unreviewed model guesses.

The improvement loop is:
1. Collect permitted, minimised operational signals and user-approved feedback.
2. Identify recurring failures, slow steps, high costs and reusable solutions.
3. Create a proposed improvement with source evidence, expected benefit and risk assessment.
4. Check privacy, licence, security and compatibility implications.
5. Test the proposal against representative projects, regression suites and adversarial cases.
6. Obtain the required independent review and approval.
7. Release through a staged rollout with monitoring and a rollback path.
8. Compare measured outcomes with the original baseline and retain the result.

Learning must be separated into operational analytics, reusable knowledge assets and model-training activities; each has distinct permissions, retention and consent rules. No production behaviour may silently change because a model inferred a new rule. Preserve the previous known-good behaviour and make material changes traceable and reversible.

### 36.4 Continuous testing and self-verification of Forge OS

Forge OS must test itself as a production system. The self-test programme should cover:
- Unit, integration, API-contract and end-to-end tests.
- Module boundaries, workflow state transitions and permission enforcement.
- Every supported platform adapter and declared toolchain version.
- AI provider, connector and external-service contract behaviour.
- Isolation, secret handling, audit integrity and abuse protections.
- Database migrations, backup/restore, interrupted jobs and recovery.
- Upgrade, downgrade where supported, feature-flag and rollback behaviour.
- Accessibility, browser compatibility, performance and cost regressions.

Every release candidate must run a versioned test suite against a clean, reproducible environment. Results must be tied to the exact source revision, build identity, environment and test-suite version. Mandatory failures block release; flaky tests are tracked and cannot simply be deleted or ignored to obtain a green result. Security-critical tests require appropriate independent review.

### 36.5 Integration and extension system

Forge OS should support replaceable, governed adapters for AI providers, source-control services, hosting, databases, package registries, testing services, observability and future platform toolchains.

Define a stable extension contract covering:
- Capability discovery, supported versions and compatibility.
- Authentication method and minimum permission scopes.
- Secret storage, rotation, revocation and expiry.
- Input/output schemas, error handling, timeouts, retries and idempotency.
- Network destinations, data sent, data received and data residency implications.
- Audit events, rate limits, cost controls and health monitoring.
- Upgrade, disable, uninstall, migration and deprecation behaviour.

Extensions must be treated as untrusted dependencies. Review and test them before enabling; isolate execution where appropriate; never grant broad account access by default. Users must see what an integration can access and be able to revoke it. A failed or compromised provider must not disable core permission, audit or recovery controls.

### 36.6 Factory performance and operational dashboard

Provide a dashboard for factory health, delivery quality and operating cost. At minimum measure:
- Project completion and acceptance-test pass rates by project class.
- Build success, repeatability, queue time and build duration.
- Runtime failures, escaped defects, repair success and regression rate.
- Human review/approval wait time and user intervention frequency.
- AI/provider latency, failure, fallback, token/usage and cost.
- Worker, storage, network and integration cost per project/build.
- Security findings, unresolved risk age and incident/recovery performance.
- Self-test health, release rollback rate and compatibility failures.

Metrics must be defined, segmented and auditable. Do not optimise a single headline success rate at the expense of security, accessibility, user satisfaction or defect escape. Distinguish attempted, built, runtime-tested, verified, approved and released work. Include denominators, exclusions and confidence/coverage limits; do not count abandoned or failed work as success. Protect analytics with data minimisation, access control and retention rules.

### 36.7 Guided and advanced operating modes

Offer two experiences over the same underlying project model, production engine, security controls and audit system:

- **Guided mode:** plain-language intake, recommended defaults, explanations, visible progress, safe previews and approval prompts at meaningful decisions. Avoid exposing unnecessary technical complexity while preserving user control.
- **Advanced mode:** direct access to supported framework/toolchain choices, project structure, source diffs, build configuration, logs, test selection, environment settings and deployment plans.

Users may move between modes without losing project state or bypassing controls. Both modes must expose the same truthful job states, limitations, costs, approvals and evidence. Advanced mode is not unrestricted mode; it does not bypass sandboxing, policy or release gates. Test both experiences with representative users and accessibility requirements.

### 36.8 Independent verification and Forge OS release management

Separate the creation pipeline from verification wherever practical. Verification should use declared acceptance criteria, independent test execution, deterministic checks and evidence linked to the exact source revision and artifact. Higher-risk releases require a reviewer or assurance process independent of the change author.

Forge OS itself must have a controlled release lifecycle:
- Version the application, APIs, schemas, worker images, adapters, templates and test suites.
- Maintain a known-good release and reproducible build provenance.
- Run compatibility, migration, security and recovery checks before rollout.
- Use staged deployment, health monitoring and defined abort thresholds.
- Support rollback or forward-recovery with documented data-migration limits.
- Preserve release notes, known issues, approvals and test evidence.
- Notify users about material changes that affect projects, permissions, integrations or supported toolchains.

Do not claim independent verification merely because a second AI agent reviewed the first agent's output. Define independence by separation of authority, evidence and execution; use deterministic tests and human/specialist review where the risk warrants it.

### 36.9 Delivery order and acceptance gates for these capabilities

These capabilities are not all first-release requirements. Introduce them in this order, subject to evidence and capacity:

1. **Before first web release:** basic self-tests, reliable logs/evidence, deterministic permission checks, source diff/review, basic recovery and independent acceptance-test execution.
2. **After the core web workflow is dependable:** reusable library with provenance/licence controls, guided and advanced modes, operational dashboard and governed integration catalogue.
3. **After measured need and successful evaluation:** specialist-agent coordination, cross-project knowledge reuse and more advanced optimisation.
4. **Only after separate safety and release assurance:** controlled factory self-improvement and broader autonomy.

Each capability must have a product owner, scope, dependencies, threat assessment, measurable benefit, cost ceiling, test plan and release gate. Defer any capability whose risk, maintenance burden or cost exceeds its demonstrated value. The first-release web factory must remain the priority.

---

---

## 37. Customer, commercial, legal and operational lifecycle completeness

The production engine is only one part of a viable software creation platform. Forge OS must also be safe to operate as a service, understandable to customers, commercially sustainable where monetised, legally supportable and capable of being exited without trapping user data. The requirements below are conditional on the final product model and target markets; Phase 0 must decide applicability rather than silently assuming every feature is required at launch.

### 37.1 Identity, accounts and organisation lifecycle

Define the actual customer model: individual, team, organisation, enterprise or a staged combination. Specify:
- Account creation, email/identity verification, secure authentication, recovery and account takeover response.
- MFA/passkeys and step-up authentication for sensitive operations where appropriate.
- Session/device inventory, expiry, revocation, suspicious-login response and lost-device recovery.
- Organisation membership, invitations, role/permission model, least privilege and separation of duties.
- Joiner/mover/leaver flows, offboarding, ownership transfer and recovery when an owner is unavailable.
- Support/admin access, break-glass access, approval, time limits and complete audit.
- SSO/SCIM and enterprise identity integration only where target users justify the cost.
- Account closure and deletion, including ownership of projects, domains, deployments and billing.

Never let a project instruction, AI agent or imported configuration grant itself a role or widen account permissions.

### 37.2 Commercial model, payments and entitlements

Phase 0 must decide whether Forge OS is free, paid SaaS, usage-based, self-hosted, enterprise-licensed or hybrid. If a paid hosted service is selected, design:
- Plans, trials, upgrades/downgrades, cancellation, renewals and transparent usage limits.
- Metering for AI, build minutes, concurrency, storage, bandwidth, deployments and premium integrations.
- Preflight cost estimates, spend caps, alerts, hard stops and clear treatment of failed/retried jobs.
- Payment-provider integration, invoices/receipts, tax/VAT handling, refunds, chargebacks, payment failures and fraud controls.
- Entitlements enforced server-side, not by UI flags or model instructions.
- Billing data access, retention, reconciliation, audit and customer export.
- A no-surprise policy for usage charges and a way to prevent runaway costs.

Do not build a complex billing platform before the pricing and customer model are validated. If monetisation is not in the first release, keep the entitlement boundary simple and record billing as deferred.

### 37.3 Trust, safety, acceptable use and abuse prevention

Forge OS can create software that is dual-use. Define prohibited and restricted uses before public access, including abuse such as credential theft, phishing, malware delivery, spam, deceptive impersonation, unauthorised surveillance, harmful exploitation and unlawful distribution.

The control system should include:
- Clear acceptable-use rules, user reporting, complaint intake and transparent enforcement.
- Risk-based detection at account, project, generated-source, build, preview and deployment boundaries.
- Rate limits, reputation/abuse signals, anomaly detection and human review for consequential cases.
- Safe handling of false positives, appeals, evidence preservation and proportionate sanctions.
- Controls against account farms, automated abuse, free-trial abuse, resource exhaustion and public preview abuse.
- Emergency suspension of jobs, integrations, previews, credentials or deployments when a credible threat is detected.
- Abuse response that does not expose one customer's private project to another customer or an unauthorised reviewer.

Do not rely on an AI classifier alone to make high-impact enforcement decisions. Define human escalation and review, while allowing immediate narrowly scoped containment where delay would create serious harm.

### 37.4 Intellectual property, licences and generated output rights

Before launch, obtain a clear legal position for:
- Ownership and permitted use of user source code, prompts, project data, generated code and generated assets.
- Rights and restrictions arising from AI provider terms and any model-specific output or training clauses.
- Imported project licences and the user's authority to modify or redistribute imported material.
- Open-source dependency obligations, attribution, notices, source-disclosure obligations and licence compatibility.
- Fonts, images, icons, design assets, templates, datasets, code snippets and reusable-library content.
- Provenance records sufficient to explain where generated or reused material came from.
- Copyright/trademark complaints, takedown, counter-notice and repeat-infringer handling where applicable.
- Clear boundaries on whether Forge OS may retain, inspect, reuse or learn from customer material.

Never promise that AI-generated output is unique, non-infringing or automatically owned by the user. Provide provenance and licence evidence where available and make uncertainty visible.

### 37.5 Privacy, data protection and regulatory applicability

Create a jurisdiction and role assessment before launch. Identify where Forge OS and its customers operate, what personal data is processed, and whether Forge OS acts as controller, processor or both for different purposes.

Required design work includes:
- Data inventory, purpose limitation, minimisation, lawful basis, privacy notices and records of processing where required.
- Data protection impact assessment screening and a full DPIA where legally required or risk warrants it.
- Data-processing agreements, subprocessor inventory, change notifications and supplier due diligence.
- International transfer assessment and safeguards, data residency options where justified, and deletion/return at contract end.
- Workflows for access, correction, objection, restriction, portability and deletion rights as applicable.
- Retention schedules for source, prompts, logs, telemetry, support tickets, backups and security evidence.
- A defensible deletion process that handles backups, immutable audit records and legal holds honestly.
- Privacy-safe telemetry, redaction, support access controls and incident/breach notification procedures.
- A child-user assessment and age-appropriate safeguards if the service is likely to be accessed by children.
- AI transparency and disclosure obligations based on actual product functionality, user context, provider/deployer role and target market.

For UK use, track the Data (Use and Access) Act 2025 and current ICO guidance alongside UK GDPR and the Data Protection Act 2018. For EU/EEA use, assess the amended EU AI Act and other applicable law by actual role and intended purpose. Do not assume that one generic compliance checklist covers every jurisdiction or use case. Obtain qualified legal/privacy review before launch.

### 37.6 Security assurance and vulnerability response

Establish a security programme that operates after release, not only a pre-launch checklist:
- Public security contact and coordinated vulnerability disclosure policy.
- Intake, acknowledgement, triage, severity classification, ownership and remediation targets.
- Security patch and emergency release process, including customer notification where relevant.
- Dependency and container/worker image vulnerability monitoring, exploitability assessment and exception expiry.
- Independent penetration testing of the Forge OS control plane, worker isolation, preview boundary, integrations and account/tenant separation before public launch and after material changes.
- Adversarial testing for prompt injection, tool poisoning, malicious project instructions, memory/context poisoning, agent identity abuse and privilege escalation.
- Security incident command, forensic evidence handling, credential rotation/revocation and recovery exercises.
- A kill-switch design for pausing unsafe job classes, compromised integrations, previews or releases without destroying audit evidence.
- Defined remediation targets by severity and a transparent residual-risk process.

A scanner passing is not a substitute for independent testing. Findings must be tracked to verified remediation or a documented, authorised, time-limited exception.

### 37.7 Supply-chain transparency and artifact trust

For Forge OS itself and supported generated deliverables, define:
- Machine-readable SBOM generation and retention, with component identity, version, supplier, hashes, licence and generation context appropriate to the relevant current guidance.
- Dependency source controls, lockfiles, package integrity verification, typosquatting/dependency-confusion checks and malicious-package response.
- Provenance linking source, build workflow, builder identity, toolchain, dependencies and output digest.
- Signed build attestations and artifact signatures where appropriate, with protected keys and verifiable trust roots.
- Supplier, model, plugin, extension, worker-image and registry inventory with version pinning and change review.
- Vulnerability exploitability analysis, VEX or equivalent status where useful, and a process to notify affected projects.
- Reproducible or independently repeatable builds where technically feasible; document where determinism cannot be guaranteed.
- Artifact quarantine, revocation and replacement when a source, dependency, builder or signing identity is compromised.

Select assurance levels from the threat model and cost; never claim a SLSA level, signature trust or reproducibility without the corresponding evidence.

### 37.8 Service operations, support and customer communications

Define the human and technical operating model before offering a hosted service:
- Named owners for service, security, privacy, billing, infrastructure, AI providers and customer support.
- On-call coverage proportionate to advertised availability and the actual risk of hosted deployments.
- Service health dashboard, alert routing, runbooks, escalation and incident command.
- Customer-facing status page and communication templates for outages, security incidents, data events and maintenance.
- Support channels, response expectations, triage priorities, escalation and boundaries on support staff access to customer data.
- Post-incident reviews with root causes, corrective actions, owners and due dates.
- Capacity forecasts, vendor failure exercises, provider failover limits and safe degraded modes.
- SLOs and error budgets that inform release decisions; publish an SLA only when the operating model can meet it.
- Regular backup restore, disaster recovery, security and operational exercises.

A product that cannot be monitored, supported and recovered safely is not ready to operate publicly, even if its build pipeline works.

### 37.9 Portability, migration, vendor exit and retirement

Prove that customers can leave without losing control of their work:
- Export source, assets, project configuration, requirements, history, test evidence and relevant provenance in documented formats.
- Re-import an export into a clean supported environment and verify completeness.
- Identify data or features that cannot be exported and disclose them before use.
- Document migration between hosting, AI, source-control, database and storage providers.
- Keep proprietary metadata optional where possible and preserve ordinary source formats.
- Provide account closure, ownership transfer, contract termination, data return and deletion workflows.
- Define backup expiry, legal holds and immutable audit retention at retirement.
- Maintain a service shutdown plan with advance notice, export windows, migration support and secure decommissioning of credentials, workers, storage and infrastructure.

Vendor portability is a product requirement, not merely a future technical preference.

### 37.10 Accessibility, localisation and device coverage

Define separate quality requirements for the Forge OS interface and the applications it generates:
- Declare a WCAG 2.2 conformance target for Forge OS and an appropriate accessibility test strategy for generated applications.
- Combine automated scans with keyboard-only, screen-reader, zoom/reflow, focus, contrast and manual user testing.
- Include accessible defaults in templates and reusable components; do not rely on a final scanner to repair inaccessible design.
- Define supported mobile browsers and responsive behaviour for the Forge OS workspace and generated previews.
- Plan language/localisation support, right-to-left layouts, Unicode, locale-sensitive dates/numbers/currency, time zones and text expansion.
- Ensure generated applications can declare their own locale, language and accessibility requirements.
- Record unsupported combinations and test representative real devices/browsers.

Accessibility and localisation should be designed into component contracts and acceptance criteria, not bolted on after the interface is fixed.

### 37.11 AI system, model and agent lifecycle assurance

Treat every model, prompt, tool, memory mechanism and agent configuration as a versioned production dependency:
- Inventory models, providers, model versions, system prompts, task prompts, tool schemas, agent roles and evaluation suites.
- Pin or record versions where providers allow; detect provider-side changes and document when exact pinning is impossible.
- Run regression, adversarial and task-quality evaluations before adopting a new model, prompt, tool or agent role.
- Measure quality, security, refusal behaviour, latency, cost, drift and user impact over time.
- Test memory/context isolation, poisoning resistance, retention, deletion and cross-session/tenant leakage.
- Re-review tool permissions and descriptions when an integration or MCP server changes; treat tool metadata and returned content as untrusted.
- Test multi-agent identity, message integrity, task provenance, cascading failure and safe stop behaviour.
- Maintain fallback and provider-exit plans; never silently change model/provider for a consequential workflow without recording the change and its impact.
- Define when AI use is disclosed to users and when human review is mandatory.

A second AI opinion is not proof of independence. Assurance must be based on distinct authority, trusted execution, reproducible evidence and risk-appropriate human review.

### 37.12 Product viability and future platform readiness

Phase 0 must establish a credible product and operating case:
- Identify target customer segments, competing approaches, user problems and evidence of willingness to use/pay.
- Define supported project archetypes and explicit non-goals; avoid claiming universal compatibility.
- Estimate acquisition, onboarding, support, infrastructure, AI, storage, payment and compliance costs.
- Model contribution margin and worst-case usage under free trials, abusive workloads and expensive projects.
- Define measurable activation, successful first project, retention, user satisfaction and support burden metrics.
- Track provider concentration, pricing volatility, rate limits, regional availability and exit costs.
- Define a platform expansion readiness test: shared services must be stable, adapter contract proven, security model reusable and the new platform's toolchain independently isolated.
- Do not start Android or desktop factories until the web factory is proven and the expansion case is approved.

This section is not a commitment to build every capability immediately. It is a completeness checklist for deciding what the chosen business and product model actually requires.

---

---

## 38. Complete Specification — supporting document set and readiness control

### 38.1 Purpose and status

The master roadmap is the programme-level scope and delivery sequence. The documents below translate it into linked product, architecture, security, data, AI, production, test, infrastructure, operating and autonomous-development specifications.

**Specification status:** thirty-two supporting draft documents have been created and their repository paths verified on `main`. They are design artefacts, not an approved implementation baseline. Their existence does not mean the decisions they discuss have been made, tested or independently approved.

### 38.2 Authoritative supporting documents

| ID | Document | Purpose |
|---|---|---|
| SPEC-01 | [Product Requirements](spec/01-PRODUCT-REQUIREMENTS.md) | Users, product boundary, journeys, functional requirements and open product decisions |
| SPEC-02 | [Architecture Blueprint](spec/02-ARCHITECTURE-BLUEPRINT.md) | Logical architecture, planes, modules, contracts, trust boundaries and ADR list |
| SPEC-03 | [Threat Model and Security Plan](spec/03-THREAT-MODEL-SECURITY.md) | Assets, threats, controls, security verification and residual risks |
| SPEC-04 | [Data Model and Permissions](spec/04-DATA-MODEL-PERMISSIONS.md) | Logical entities, roles, scoped approvals, data classification and lifecycle |
| SPEC-05 | [AI Agent and Governance](spec/05-AI-AGENT-GOVERNANCE.md) | Agent roles, authority, orchestration, tool permissions, evaluation and human approval |
| SPEC-06 | [Production Engine](spec/06-PRODUCTION-ENGINE.md) | Adapter contract, durable jobs, build/runtime/test/repair, artifact provenance and export |
| SPEC-07 | [Testing and Acceptance Plan](spec/07-TESTING-ACCEPTANCE-PLAN.md) | Test layers, mandatory scenarios, traceability, evidence and release gates |
| SPEC-08 | [Infrastructure, Hosting and Cost](spec/08-INFRASTRUCTURE-HOSTING-COST.md) | Deployment models, infrastructure domains, capacity, cost, security and portability |
| SPEC-09 | [Operations and Business Plan](spec/09-OPERATIONS-BUSINESS-PLAN.md) | Commercial options, service ownership, support, abuse, legal review and retirement |
| SPEC-10 | [Independent Review Plan](spec/10-INDEPENDENT-REVIEW-PLAN.md) | External architecture/security review scope, independence and finding management |
| SPEC-11 | [Open Decision Register](spec/11-OPEN-DECISION-REGISTER.md) | Blocking product, architecture, operating and commercial decisions with evidence and status |
| SPEC-12 | [Requirements Traceability](spec/12-REQUIREMENTS-TRACEABILITY.md) | Initial FR/SEC/NFR mapping to design components, tests and evidence |
| SPEC-13 | [Autonomous Development Specification](spec/13-AUTONOMOUS-DEVELOPMENT-SPECIFICATION.md) | End-to-end automation levels, delegated decisions, orchestration, bounded execution/repair, evidence, continuity and stop conditions |
| SPEC-14 | [Autonomous Production Proof Plan](spec/14-AUTONOMOUS-PRODUCTION-PROOF-PLAN.md) | Ordered Phase 0 proof from idea through design, real web build/runtime, testing, bounded repair, rebuild/retest, export, clean re-import and independent verification |
| SPEC-15 | [Web Factory Implementation Baseline Proposal](spec/15-WEB-FACTORY-IMPLEMENTATION-BASELINE.md) | Bounded first Web Factory vertical-slice scope, logical architecture, delegated routine defaults, implementation order, acceptance gates and approval boundaries |
| SPEC-16 | [Web Factory Architecture Decision Pack](spec/16-WEB-FACTORY-ARCHITECTURE-DECISION-PACK.md) | Required ADRs, recommended architecture direction, technical candidate defaults, high-risk prototype evidence and implementation-freeze gate |\n| SPEC-17 | [Baseline Decision Ledger](spec/17-BASELINE-DECISION-LEDGER.md) | Consolidated product constraints, recommended defaults, evidence gates, user-owned approvals, delegated routine decisions, deferrals and implementation approval condition |\n| SPEC-18 | [Phase 0 Web Proof Run Sheet Draft](spec/18-PHASE-0-WEB-PROOF-RUN-SHEET-DRAFT.md) | Prefilled execution-readiness record with grounded scope, unresolved safety-critical fields, proof stages, approvals and safe-stop conditions |\n| SPEC-19 | [Cross-Document Consistency Review](spec/19-CROSS-DOCUMENT-CONSISTENCY-REVIEW.md) | Reviews alignment across product, architecture, security, permissions, autonomy, production, testing, traceability, decisions and proof readiness |\n| SPEC-20 | [Requirements, Security and Test Crosswalk](spec/20-REQUIREMENTS-SECURITY-TEST-CROSSWALK.md) | Maps FR-001–FR-026 and canonical SEC-001–SEC-017 to proof stages, evidence and pre-approval normalisation work |\n| SPEC-21 | [Phase 0 Web Proof Test ID Register](spec/21-PHASE-0-WEB-PROOF-TEST-ID-REGISTER.md) | Reserves stable functional, canonical security and non-functional test IDs, planned assertions, proof stages and evidence requirements |
| SPEC-22 | [Phase 0 Requirement Coverage and Disposition Matrix](spec/22-PHASE-0-REQUIREMENT-COVERAGE-DISPOSITION-MATRIX.md) | Maps every FR-001–FR-026 and SEC-001–SEC-017 to planned tests or explicit conditional/deferred dispositions; records NFR test gaps and proof blockers |
| SPEC-23 | [Web Factory Implementation Approval Pack Draft](spec/23-WEB-FACTORY-IMPLEMENTATION-APPROVAL-PACK-DRAFT.md) | Consolidates bounded first-slice scope, recommended architecture, proof gates, open user-owned decisions and implementation approval conditions; not approval or implementation authority |
| SPEC-24 | [Phase 0 Test Procedure and Evidence Protocol](spec/24-PHASE-0-TEST-PROCEDURE-EVIDENCE-PROTOCOL.md) | Defines repeatable case records, safe execution protocol, separate per-ID security procedures, evidence bundles and readiness criteria; no tests executed |
| SPEC-25 | [Phase 0 Functional Test Procedures](spec/25-PHASE-0-FUNCTIONAL-TEST-PROCEDURES.md) | Adds detailed functional/lifecycle procedures for FR-001–FR-026, eight repeatable NFR procedures, expected outcomes and negative assertions; procedures drafted, not execution-ready |
| SPEC-26 | [Phase 0 Test Readiness and Deferred-Work Register](spec/26-PHASE-0-TEST-READINESS-AND-DEFERRED-WORK-REGISTER.md) | Assigns proposed accountable roles, completion evidence, triggers and safe deferral rules to remaining FR/SEC/NFR and proof-decision gaps; no authority granted |
| SPEC-27 | [Phase 0 Test-to-Evidence Traceability Matrix](spec/27-PHASE-0-TEST-TO-EVIDENCE-TRACEABILITY-MATRIX.md) | Maps all 63 reserved test IDs to procedure sources, minimum evidence, readiness constraints and reporting dispositions |
| SPEC-28 | [Phase 0 Proof Stage to Implementation Gate Crosswalk](spec/28-PHASE-0-PROOF-STAGE-TO-IMPLEMENTATION-GATE-CROSSWALK.md) | Maps proof stages P0–P10 to implementation gates G1–G10 while preserving their distinct semantics and acceptance authority |
| SPEC-29 | [Phase 0 Proof Decision Brief](spec/29-PHASE-0-PROOF-DECISION-BRIEF.md) | Decision-ready options, recommended directions, evidence requirements and dependency order for D-013 and D-021–D-024; no decisions or authority granted |
| SPEC-30 | [Web Factory ADR Review and Decision Sequence](spec/30-WEB-FACTORY-ADR-REVIEW-AND-DECISION-SEQUENCE.md) | Reviews ADR-001–014, distinguishes blockers from safe deferrals and sequences evidence-led decisions; no ADR accepted |
| SPEC-31 | [Phase 0 Reference Application Brief (Draft)](spec/31-PHASE-0-REFERENCE-APPLICATION-BRIEF-DRAFT.md) | Candidate Forge Board workload, scope, user journeys, fixtures and proposed acceptance criteria for D-021 review; not approved |
| SPEC-32 | [Phase 0 Reference Application Test Register and Procedures](spec/32-PHASE-0-REFERENCE-APPLICATION-TEST-REGISTER-AND-PROCEDURES.md) | Defines 16 candidate-application tests, synthetic fixtures, procedures, evidence and factory-test separation; all Draft |

### 38.3 Requirements traceability and decision control

Before implementation baseline approval:
- Maintain the open-decision register in SPEC-11 and assign owners/evidence to each blocking decision.\n- Expand SPEC-12 into executable test IDs and exact evidence links as implementation is approved.\n- Assign stable requirement IDs to every in-scope product, security and non-functional requirement.
- Link each requirement to architecture components, ADRs, tests, evidence, owner and approval state.
- Create the Architecture Decision Register entries required by SPEC-02; mark each proposed, accepted, rejected or superseded.
- Create and assign the risk register required by SPEC-03; include residual risk and review/expiry dates.
- Reconcile role/permission definitions and data retention across SPEC-01, SPEC-03, SPEC-04 and SPEC-05.
- Reconcile build/preview/artifact controls across SPEC-02, SPEC-03, SPEC-06 and SPEC-07.
- Reconcile cost caps, quotas, billing/entitlements and commercial assumptions across SPEC-01, SPEC-08 and SPEC-09.
- Maintain a single open-decision register with ID, question, options, recommendation, evidence required, owner, due point, dependencies and status. No recommendation becomes a decision merely by appearing in a document.
- Recheck the standards/legal register against official sources immediately before the relevant design or release gate; the roadmap's dated reference snapshot is not a permanent legal determination.

### 38.4 Required decision outcomes

The following are blocking decisions, not details to silently assume:
1. Target user/customer segment and first-release project archetypes.
2. Full-stack scope and whether database-backed apps are included.
3. Hosted SaaS, private deployment, self-hosted or other first-release operating model.
4. Account/tenant and organisation model.
5. Jurisdictions, supported user age and applicable legal/privacy roles.
6. Hosting region/provider and data-residency position.
7. Worker isolation, dependency network and preview-origin design.
8. Technology stack, database, queue, object store, identity and secrets management.
9. AI provider/model strategy, data retention and allowed first-release agent actions.
10. Commercial/pricing model and usage entitlement approach, or explicit deferral.
11. Support hours, incident coverage, vulnerability response and operational ownership.
12. Numerical quality, performance, availability, recovery and cost thresholds based on prototypes.

For each, record evidence and trade-offs. Under SPEC-13, Forge OS should select and record evidence-based defaults for routine technical and sequencing decisions. Request user approval only for genuinely user-owned product choices, material external commitments, spending, legal/privacy commitments, credentials, irreversible actions, public release or unresolved high-impact risk. Do not silently turn a recommendation into an approved decision.

### 38.5 Remaining completion work

The following items remain open until evidence exists:
- Product and commercial research sufficient to approve first-release scope.
- Architecture Decision Register completed for blocking choices.
- Prototype evidence for real web build, runtime preview, worker isolation, network policy, artifact handoff, bounded repair, recovery and AI governance.
- Detailed data lifecycle, privacy and jurisdiction review.
- Quantified capacity, cost, SLO, RPO and RTO targets based on measured workloads.
- Full requirements-to-tests-to-evidence traceability and coverage report.
- Architecture stress/failure analysis and risk review.
- Qualified independent architecture/security review and pre-public-launch penetration test.
- Remediation/retest of review findings or explicit authorised residual-risk acceptance.
- User approval of the final implementation baseline.

### 38.6 Implementation boundary

No application source-code implementation, production build, deployment or public release is authorised by creating these specification documents. The implementation gate in Section 35 remains controlling. Work may proceed on specification refinement, decision evidence and authorised prototypes only within their explicitly approved scope. A prototype involving untrusted code execution, external services, credentials or consequential changes requires its own scope and approval.

### 38.7 Honest completion language

Use these states separately:
- **Roadmap complete to audited planning scope:** the programme scope and known requirement areas are captured.
- **Specification drafted:** the twenty-two supporting documents exist and have been verified in the repository.
- **Specification approved:** blocking decisions and cross-document consistency have been reviewed and formally accepted.
- **Implementation-ready:** prototypes, traceability, risk treatment, technical choices and independent review meet the defined gate, and the user approves the baseline.
- **Built / tested / verified / released:** only when the corresponding implementation evidence and approvals exist.

Do not describe Forge OS as 100% complete, implementation-ready, secure, production-ready or independently reviewed until the relevant evidence and gate are satisfied.


## 39. Complete-product traceability and autonomous production proof

### 39.1 Audit outcome
The requirements audit confirms the core web production lifecycle is already described across the roadmap and specifications: natural-language idea capture, requirements, planning, source creation, real build, runtime preview, testing, bounded diagnosis/repair, rebuild/retest, export and recovery. This is a specified product design, not evidence that the capabilities exist or work.

The audit identified areas that needed stronger explicit requirement and acceptance links: reviewable visual/interaction design; a dedicated existing-project continuation requirement; Android APK/AAB and desktop installable-package verification as later platform deliverables; and post-delivery maintenance. These are now recorded as FR-023 through FR-026 in SPEC-01 and SPEC-12, with corresponding acceptance suites in SPEC-07 and lifecycle detail in SPEC-06.

### 39.2 Autonomous production proof
SPEC-14 defines the ordered Phase 0 proof and its approval gates. It covers idea-to-requirements, design/plan, real source creation, isolated real web build, runtime preview, requirement-linked tests, controlled defect diagnosis, bounded repair, rebuild/regression retest, export, clean re-import, negative/security/resilience tests and separate verification.

The proof is a plan only. It must not be executed until the reference project, implementation baseline, exact scope, worker/preview/network controls, resource/spend limits and required access are explicitly approved. No public deployment or production access is included.

### 39.3 Platform order and product completeness
The complete product remains sequenced Web Factory first, Android Factory second, Desktop Factory third. Shared platform adapter contracts may be designed early, but Android/desktop toolchains, signing, install/launch, upgrade and compatibility claims require separate platform-specific acceptance evidence. A web proof cannot be used as proof of Android or desktop readiness.

### 39.4 Traceability status
SPEC-12 now maps FR-023–FR-026 and SPEC-14 proof IDs to acceptance evidence. These entries are specified/planned only. They must advance to executed, passed and verified only when corresponding implementation and reviewable evidence exist. No 100% completion claim is permitted while requirements remain unimplemented, untested, deferred or independently unreviewed.

### 39.5 Proof execution gates and delegated routine decisions

SPEC-11 now records proof-specific open decisions D-021 through D-024: the exact reference project/archetype, proof execution environment/provider, numerical resource and repair limits, and independent verification arrangement. The recommended reference is a responsive interactive client-side web application rather than a static-only demonstration. This is a proposal for approval, not a selected or executed project.

After the user approves the bounded proof baseline, Forge OS should make routine compatible technical and sequencing choices autonomously and record material rationale. It must not repeatedly ask for routine choices already covered by the scope. The proof must still stop for missing authority, paid/external commitments, credentials, production access, public release, destructive actions, unresolved security risk or user-owned product decisions. Hosted SaaS remains an open deployment decision; no provider or commercial model is selected by this recommendation.

### 39.6 Proof run sheet and reference application

SPEC-14 now includes a mandatory pre-execution run-sheet template covering scope, approvals, workspace, worker/preview environment, network policy, non-production data, resource/spend ceilings, repair limits, cleanup, tests, evidence and verifier. It also recommends a small responsive project/task tracker as the first interactive reference application, with create/edit/complete flows, filtering/search, empty/error states and persistent test state. This is a candidate for review, not an approved proof target. The proof remains unexecuted until all applicable run-sheet fields and approvals are complete.


## 40. Web Factory implementation baseline preparation

SPEC-15 translates the product direction and SPEC-14 proof into a bounded first Web Factory implementation proposal. It defines the first vertical slice, exclusions, reference application recommendation, modular-monolith control plane with isolated execution and preview boundaries, implementation sequence, acceptance gates, delegated routine decisions and stop conditions.

The baseline deliberately does not freeze an unsupported technology stack or select a hosted SaaS provider. The architecture and security decisions in SPEC-02, SPEC-03 and SPEC-11 remain subject to evidence-based ADRs. D-021 through D-024 remain proof gates. The baseline is a proposal only: it does not authorise application source changes, builds, external services, spending, production access or deployment. Explicit approval of the reviewed baseline and bounded scope remains required before implementation begins.

The next planning objective is to prepare the decision/ADR pack needed to make the baseline approvable without asking the user to choose routine technical details. Routine compatible technical choices should be recommended with evidence; product ownership, external commitments, security-risk acceptance and implementation authority remain approval-gated.


## 41. Web Factory architecture decision preparation

SPEC-16 provides the ADR decision matrix for the first Web Factory vertical slice. It retains the modular-monolith control plane, isolated execution workers, separate preview boundary, durable orchestration and artifact/evidence plane. It identifies the decisions that must be evidenced before implementation freeze, including worker isolation, build egress, preview isolation, source versioning and provider/data boundaries.

No technology stack, hosted provider, region, commercial model or deployment model is silently accepted by this pack. High-risk prototypes are specified but not executed. The next step is to turn the relevant ADRs into evidence-backed decisions within the approved proof environment, then seek explicit approval of the complete bounded implementation baseline.


## 42. Baseline decision ledger and cross-document authority

SPEC-17 consolidates the current decision state across the product, architecture, security, data, production, testing, traceability, autonomy and proof documents. It distinguishes established product constraints from proposed technical defaults, identifies the evidence gates that cannot be skipped, and separates user-owned consequential approvals from routine engineering choices that should be delegated after the bounded baseline is approved.

SPEC-17 does not replace SPEC-11 or silently accept any ADR. D-001 through D-024 remain open unless their authoritative records are individually updated. D-021 through D-024 remain proof gates. Decisions may be deferred only when the approved proof scope does not depend on them and the rationale, owner and trigger are recorded. Worker isolation, dependency/network controls, preview isolation, deterministic permission enforcement, bounded execution, cleanup and evidence integrity are not deferrable for an untrusted build/runtime proof.

The cross-document authority order and exact implementation approval condition are recorded in SPEC-17. The user must approve the reviewed baseline and bounded scope before application source changes, builds or untrusted project execution begin. Routine compatible technical choices should then be made autonomously within that scope; separate approval gates for spending, credentials, production access, destructive actions, deployment/publication and material risk remain in force.

SPEC-17 is a draft consolidation, not an implementation authorisation or proof result.


## 43. Phase 0 Web proof run sheet preparation

SPEC-18 turns the SPEC-14 run-sheet template into a prefilled planning record. It carries forward only grounded project constraints and proposed defaults: web-only proof, interactive task-tracker candidate, synthetic data, no public deployment, no paid infrastructure or production credentials, and a real build/runtime/test/repair/export/re-import lifecycle.

Unknown or unapproved values are deliberately left unresolved, including the exact reference brief, proof environment/provider, worker isolation evidence, preview boundary, toolchain, numeric resource/time/network/repair/retention/spend limits and independent verifier. These are explicit gates, not blanks to be filled by guesswork.

SPEC-18 is not execution-ready and does not authorise source changes, builds, untrusted code execution, external connections, credentials, spending or deployment. D-021 through D-024 and the implementation approval condition in SPEC-17 remain controlling. The next planning activity is to complete the requirements/decision crosswalk and prepare a concise baseline approval pack; no proof execution may begin before the required evidence and approvals exist.


## 44. Cross-document consistency review

SPEC-19 records the planning-set consistency review. It found no direct contradiction that changes the established web-first direction or the explicit implementation approval boundary. It clarifies how safe deferrals remain open decisions, how routine source changes are permitted only within an approved bounded task scope, why D-013 remains formally open despite the user's preference for high practical automation, and how SPEC-14 proof stages map to SPEC-15 implementation gates.

The review also identifies remaining readiness work: stable test IDs and requirement-to-evidence links, individual ADR status records, resolution or safe deferral of D-021–D-024, numerical proof limits, evidence for worker/preview/network boundaries, and an independent verifier. The review is documentary only; it is not an implementation, penetration test, architecture approval or proof result.

SPEC-19 does not authorise application source changes, builds, untrusted execution, external connections, credentials, spending, production access or deployment. The user-approved bounded implementation baseline remains the required gate.


## 45. Requirements, security and test crosswalk

SPEC-20 consolidates the Phase 0 requirement-to-proof view for FR-001–FR-026 and the canonical security controls. During this work a real traceability defect was identified: SPEC-03 and SPEC-12 had assigned different meanings to overlapping SEC identifiers. SPEC-12 has now been corrected to use the exact SEC-001–SEC-017 names and meanings defined in SPEC-03 §6.

This is a documentary identifier correction, not evidence that the controls are implemented or tested. The remaining work is to assign stable test-case IDs, complete requirement-to-test/evidence links, identify in-scope/deferred/excluded requirements and attach owners and measurable acceptance criteria. SPEC-20 records the required steps and the current honest status.

No implementation authority is created by the crosswalk or the identifier correction.


## 46. Phase 0 Web proof test ID register

SPEC-21 establishes stable identifiers for planned functional/lifecycle, canonical security-control and non-functional tests. The register aligns security test IDs to the canonical SEC-001–SEC-017 definitions in SPEC-03 and the corrected SPEC-12, and reserves test IDs for every NFR group in SPEC-12 §5. It also distinguishes test definition from execution and sets the evidence fields required before any test may be reported as passed.

All entries are planned test cases only. No tests have been implemented or executed, and no pass status is claimed. The first proof must select the applicable subset against the approved reference project and ensure every in-scope requirement and mandatory security control has an acceptance test. Numeric assertions remain dependent on D-023 and the approved run sheet.

SPEC-21 creates no implementation or execution authority.


## 47. Phase 0 requirement coverage and disposition matrix

SPEC-22 completes the first identifier-level mapping from every functional requirement and canonical security control to planned tests or an explicit conditional/deferred/later disposition. It also exposes the missing stable NFR test register and lists the acceptance detail still required before cases can become executable. This is documentary coverage only: tests remain planned, no implementation or proof has been executed, and D-021–D-024 plus the implementation approval gate remain open.


## 48. Web Factory implementation approval pack draft

SPEC-23 consolidates the proposed bounded Web Factory slice, recommended logical architecture, exclusions, mandatory proof gates, unresolved user-owned decisions, traceability status and explicit implementation approval conditions. It is a review aid only and is not ready for approval; no implementation authority is created.


## 49. Phase 0 test procedure and evidence protocol

SPEC-24 defines a common repeatable test-case record, safe execution protocol, evidence bundle, readiness criteria and a separate procedure for each security test ID. It remains a documentary draft: cases are not execution-ready, no tests have been run, and no implementation or test-execution authority is created.


## 50. Phase 0 functional test procedures

SPEC-25 defines detailed functional/lifecycle procedures across FR-001–FR-026 and repeatable procedures for all eight NFR IDs, including expected outcomes and negative assertions. Approved fixtures, scope-specific criteria, measurable targets and evidence/reviewer arrangements remain open; no test has been run and no implementation authority is created.


## 51. Phase 0 test readiness and deferred-work register

SPEC-26 assigns proposed accountable roles, completion evidence and triggers to known test-readiness gaps and deferred work, and records the non-deferrable proof decisions. Role assignments are proposals, not named appointments or approvals. No implementation or test-execution authority is created.


## 52. Phase 0 test-to-evidence traceability

SPEC-27 maps all 63 reserved test IDs to current procedure sources, minimum evidence, readiness constraints and reporting dispositions. It is a traceability index, not evidence of test execution or readiness.

## 53. Proof-stage to implementation-gate crosswalk

SPEC-28 maps P0–P10 in SPEC-14 to G1–G10 in SPEC-15. Proof stages and implementation gates remain distinct; completion of a proof stage does not automatically pass its corresponding gate. No approval or execution authority is created.

## 54. Phase 0 proof decision brief

SPEC-29 turns the remaining autonomy, reference-project, execution-environment, numerical-limit and independent-verification decisions into bounded options with recommended directions and evidence requirements. It preserves each as user-owned and Open in SPEC-11. The dependency order is explicit: define workload, evaluate environment, derive and approve limits, confirm verifier, then finalise authority and approval pack. No provider, spend, numerical limit, verifier, reference project or implementation permission is approved by the brief.

## 55. Web Factory architecture decision review

SPEC-30 reviews ADR-001–ADR-014, identifies hard blockers for the first real build/preview proof, distinguishes potentially safe deferrals and sequences decisions around D-021 scope, D-022 environment, D-023 enforceable limits and D-024 independent verification. It is a recommendation only: no ADR, technology, provider, region, spend or implementation baseline is accepted. Worker isolation, dependency egress, preview isolation, source integrity and provenance remain evidence-gated.

## 56. Phase 0 reference application brief

SPEC-31 proposes Forge Board, a small single-user project/task web application, as the concrete workload for D-021 review. It defines proposed scope, exclusions, journeys, synthetic fixtures, quality coverage and approval prerequisites. It is a candidate only: D-021 remains Open, and SPEC-23 remains NOT READY FOR IMPLEMENTATION APPROVAL. No source changes, builds, untrusted execution, services, spend or deployment are authorised.

## 57. Reference-application test suite

SPEC-32 defines 16 application-level test cases for the candidate Forge Board journeys, deterministic synthetic fixture proposals, procedures and evidence expectations. These are distinct from the 63 factory-level test IDs in SPEC-21. All application tests remain Draft; none is Ready or executed. The application test plan does not prove factory security/isolation or authorise source changes, builds or untrusted execution.
