# Forge OS — Master Roadmap
**Product:** Forge OS — The Software Creation Platform (tagline proposed, not yet approved)  
**Roadmap status:** Strengthened working baseline; design review remains open; not frozen or approved as the final architecture  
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

Reference frameworks and standards (verify versions again at each release):
- **NIST SSDF:** use SP 800-218 v1.1 as the current final baseline; track SP 800-218 Rev. 1 / SSDF 1.2 as a draft until NIST publishes a final version. Consider NIST SP 800-218A for generative-AI-specific secure-development practices.
- **OWASP ASVS:** use version 5.0.0 as the current stable web-application security verification reference; select applicable requirements and verification depth rather than claiming blanket compliance.
- **SLSA:** use the approved v1.2 specification as the supply-chain reference. Select realistic Build/Source track targets based on threat model and platform maturity; do not claim a level without satisfying and evidencing its requirements.
- **WCAG:** use WCAG 2.2 as the target accessibility baseline, with a declared conformance level and manual plus automated evidence.
- **OpenTelemetry:** evaluate for vendor-neutral traces, metrics and logs.
- **Sandboxing:** evaluate gVisor and alternatives against the threat model, operational constraints and independent security evidence.

Standards are reference frameworks, not automatic compliance or certification. Record exact version, selected requirements, exclusions, evidence and review date in the Standards Register.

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
- Legal takedown, copyright/licence dispute or harmful generated content.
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
- NIST SP 800-218 v1.1 is final; SP 800-218 Rev. 1 / SSDF 1.2 was listed by NIST as a draft in the available publication register. Recheck before adopting it as a baseline.
- OWASP ASVS 5.0.0 is presented by OWASP as its stable release.
- SLSA v1.2 is the approved specification; it includes Build and Source tracks.
- WCAG 2.2 is a W3C Recommendation. Declare the conformance level and relevant legal scope separately.
- OpenTelemetry remains a candidate implementation framework, not a security certification.

Official references:
- NIST SSDF publications: https://csrc.nist.gov/Projects/ssdf/publications
- OWASP ASVS: https://asvs.owasp.org/
- SLSA v1.2: https://slsa.dev/spec/v1.2/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/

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

---

## 20. Updated next-step sequence and readiness verdict

1. Confirm product definition, user segment and first-release boundary.
2. Map the core user journeys and write measurable requirements.
3. Produce control-plane / execution-plane / artifact-plane architecture diagrams.
4. Define module responsibilities, interfaces, events and failure contracts.
5. Define the data model, ownership, privacy and lifecycle.
6. Threat-model the whole system, especially AI tools, source control, build workers and preview.
7. Prototype and compare the highest-risk architecture choices (especially worker isolation, build workflow and AI orchestration).
8. Decide technology only after the comparisons and record each decision.
9. Set numerical performance, reliability, cost, accessibility and security acceptance criteria.
10. Write phase-by-phase acceptance tests and run architecture failure simulations.
11. Conduct an independent design review and resolve high/critical risks.
12. Present the complete baseline for explicit user approval.
13. Begin implementation only after approval.

**Readiness verdict:** the roadmap is now substantially more complete and internally controlled, but it is not honestly possible to certify it as “10/10” or airtight before product decisions, prototypes, threat modelling and independent review are completed. It is ready for the next detailed design/review cycle, not for an unreviewed production build.
