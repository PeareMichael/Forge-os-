# Forge OS — Master Roadmap
**Product:** Forge OS — The Software Creation Platform (tagline proposed, not yet approved)  
**Roadmap status:** Working baseline for review; not yet frozen or approved as the final architecture  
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

`User Interface → Central Controller → Governance and Project Services → Build/Quality Services → Isolated Workers → Preview/Export/Deployment`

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
- Assess privacy, legal, licensing and data-protection obligations.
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

### Phase 3 — Complete end-to-end build pipeline
Build:
- Build orchestration and job queue.
- Secure, disposable execution environments.
- Dependency installation and management.
- Build, run and preview workflows.
- Environment configuration without exposing secrets.
- Build logs and actionable error reporting.
- Repeatable build outputs.
- Artefact storage and export.
- Recovery from interrupted or failed jobs.

**Gate:** a representative web project can be generated, built, run, previewed, stopped and rebuilt reliably without compromising the host or other projects.

### Phase 4 — Quality and security assurance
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

**Gate:** advanced autonomy must demonstrate measurable benefit without weakening security, traceability, user control or reliability.

### Phase 8 — Platform expansion
Add platform targets in a controlled order after the web factory is proven:
- Android application creation.
- Desktop/computer software creation.
- Additional runtimes and deployment targets as justified.

Each platform must have its own build workers, toolchains, compatibility rules, security model, test matrix and release gates. Platform expansion must not destabilise the web-first product.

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
- Define data classification, purpose, retention, deletion, export, residency and access rules.
- Minimise personal data and sensitive information collected.
- Assess UK GDPR, the Data Protection Act 2018, the Data (Use and Access) Act 2025 and other applicable legal requirements before launch; obtain specialist advice where required.
- Review open-source and third-party licence obligations.
- Maintain vulnerability reporting, patching and incident response processes.
- Keep security exceptions documented, time-limited and approved.
- Test tenant/project isolation and hostile cross-project access explicitly.

Candidate reference frameworks and standards to evaluate during Phase 0:
- NIST Secure Software Development Framework (SSDF).
- OWASP Application Security Verification Standard (ASVS).
- SLSA supply-chain provenance concepts.
- WCAG 2.2 accessibility guidance.
- OpenTelemetry for vendor-neutral observability.
- Hardened sandbox approaches such as gVisor, subject to threat-model evaluation.

Standards versions and applicability must be checked at the time each design or release decision is made; this list is a reference register, not a claim of certification or automatic compliance.

---

## 8. Reliability, testing and recovery

Forge OS must be tested as a product in its own right, not only by testing applications it generates.

Required test areas:
- Module and API contract tests.
- End-to-end user workflows.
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
