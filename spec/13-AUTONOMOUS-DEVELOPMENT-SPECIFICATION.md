# Forge OS — Autonomous Development Specification
**Document ID:** SPEC-13  
**Status:** Proposed operating contract; no application implementation authority granted  
**Version:** 0.1  
**Applies to:** Forge OS web-first first release and later platform factories  
**Parent:** `ROADMAP.md`  
**Related:** SPEC-01 through SPEC-12, especially SPEC-02, SPEC-03, SPEC-05, SPEC-06 and SPEC-07

## 1. Purpose

Forge OS is intended to operate as an automated software production system, not merely a code generator or a collection of AI chat assistants.

A user should be able to state an outcome, provide necessary context and constraints, and let Forge OS plan and execute the permitted work through a controlled production lifecycle. The system should perform routine planning, implementation, testing, diagnosis, bounded repair, documentation and delivery preparation without requiring the user to supervise every internal step.

Automation is a product requirement. It is not permission for the system to bypass policy, spend without limits, expose data, make legal commitments, publish externally or conceal uncertainty.

## 2. Product operating principle

**User sets the destination; Forge OS manages the journey.**

The user supplies the desired outcome, constraints, preferences and approvals for consequential actions. Forge OS is responsible for translating that outcome into an executable plan, selecting approved methods, coordinating work, checking results, recovering from routine failures and reporting evidence.

The system should not ask the user to make routine technical choices that can be resolved safely using documented defaults, compatibility evidence and the approved architecture.

### 2.1 Default behaviour
- Prefer autonomous execution inside an explicitly approved project scope.
- Prefer the simplest proven approach that meets requirements and security controls.
- Make reversible, low-impact decisions without interrupting the user.
- Record material decisions, rationale, alternatives considered and affected requirements.
- Continue through dependent tasks while prerequisites and authority remain valid.
- Ask only when a decision is genuinely user-owned, a blocker cannot be resolved safely, or an approval boundary is reached.
- Report outcomes and evidence, not a stream of internal activity.

### 2.2 Non-goals
- Unbounded autonomous action.
- AI models acting as their own permission authority.
- Silent production changes or external publication.
- Treating a successful code-generation response as a successful build.
- Endless repair loops, uncontrolled agent spawning or unlimited resource use.
- Hiding failed tests, uncertainty, missing evidence or known limitations.

## 3. Automation levels

Automation level describes the workflow mode, not the security authority granted to an AI model.

| Level | Name | Behaviour |
|---|---|---|
| A0 | Observe | Inspect, explain, measure and report. |
| A1 | Plan | Create requirements, plans, designs, diffs and proposed decisions. |
| A2 | Execute approved scope | Make changes within an explicitly approved project, branch/workspace, file and task boundary. |
| A3 | Verify and repair | Run authorised builds/tests and bounded repairs in isolated workers. |
| A4 | Prepare delivery | Produce release candidates, evidence, export packages and deployment plans. |
| A5 | Consequential release | Deploy, publish, spend above an agreed cap, change production data or perform other high-impact actions only after action-specific authorisation. |

The application policy service enforces authority. A model, agent, prompt, task description or user-generated project file cannot increase its own authority.

## 4. Decision ownership and default decision policy

### 4.1 Forge OS may decide autonomously
Within approved scope, Forge OS may:
- Choose among approved libraries, patterns and implementation techniques.
- Select task order, parallelism and specialist role assignment.
- Refactor internal code where acceptance criteria and scope remain unchanged.
- Add or improve automated tests and documentation.
- Retry transient, idempotent operations within configured limits.
- Repair ordinary build, lint, type, test and runtime defects within approved change limits.
- Choose reversible UI and implementation details consistent with the product requirements.
- Record an Architecture Decision Record as proposed or accepted only within the delegated decision policy.

### 4.2 Decisions requiring a documented recommendation and user approval
- A material change to product scope, target customer, first-release supported project types or platform priority.
- A new paid service, subscription, purchase or spend beyond a user-approved budget.
- Credential access, new integration permissions or expanded data-sharing scopes.
- Destructive deletion, irreversible migration or data-retention changes.
- External deployment, publication, domain/DNS changes or customer-visible release.
- Production access, production data modification or changes to live customer environments.
- Legal representations, contracts, privacy commitments or regulatory declarations.
- Acceptance of critical/high residual security risk.
- Changes that weaken approval controls, isolation, auditability or security defaults.

### 4.3 Stop conditions
Stop the affected task and ask for direction when:
- Required authority or approval is absent or expired.
- Scope cannot be determined from the task and approved baseline.
- Requirements conflict and no safe interpretation is supported.
- A security boundary may have been crossed or compromised.
- A source conflict could overwrite another person's work.
- A spend, time, compute or retry budget is exhausted.
- Repeated repair has not improved the result.
- Evidence is insufficient to make a consequential claim.
- A provider outage or capability limit prevents safe progress.
- A legal, privacy or safety issue requires qualified human judgement.

The system should continue unrelated safe tasks where possible rather than freezing the entire project unnecessarily.

## 5. End-to-end autonomous workflow

Every project task follows a durable workflow:

1. **Capture:** record the user outcome, constraints, inputs and expected deliverable.
2. **Classify:** identify project, task type, risk, data sensitivity and required authority.
3. **Inspect:** read the current project state, source revision, decisions, dependencies and previous evidence.
4. **Specify:** turn the outcome into requirements, acceptance criteria and exclusions.
5. **Plan:** create a dependency-aware task graph, estimate budgets and identify approval gates.
6. **Authorise:** evaluate policy and obtain any required scoped approval before execution.
7. **Prepare:** freeze the source snapshot, toolchain, adapter, environment and permission manifest.
8. **Execute:** run approved tasks using least-privileged tools and isolated workers.
9. **Verify:** run deterministic checks, functional tests, security checks and acceptance scenarios.
10. **Repair:** diagnose failures and apply bounded, reviewable changes within scope.
11. **Re-verify:** rerun affected tests and required regression checks; never carry forward stale passing evidence.
12. **Review:** compare the result against acceptance criteria and inspect changes, risk and evidence.
13. **Deliver:** prepare the preview, export or release candidate; consequential external actions remain gated.
14. **Record:** persist decisions, source revisions, test evidence, artifact digests, approvals, costs and next actions.
15. **Report:** provide a concise outcome, what passed/failed, limitations, links and any required user decision.

A task is not complete merely because an agent says it is complete. Completion requires the task's defined evidence.

## 6. Task graph and orchestration contract

Each task node must contain:
- Stable task ID and parent/child relationship.
- Project and tenant scope.
- User outcome and requirement IDs.
- Acceptance criteria and exclusions.
- Source snapshot and expected base revision.
- Inputs, outputs and data classification.
- Assigned role/tool capability and policy version.
- Authority level and approval references.
- Dependencies, deadline and retry policy.
- CPU, memory, time, model, storage, network and monetary budgets as applicable.
- Idempotency key, cancellation token and stop conditions.
- Evidence required for completion.

The orchestrator must support dependency ordering, safe parallel execution, cancellation propagation, checkpoint/resume, deduplication, bounded retries, stale-task detection and reconciliation after crashes.

Parallel tasks must not write to the same mutable workspace unless a conflict-safe merge protocol is used. Each change must identify its source revision and changed files.

## 7. Specialist roles

Initial roles may be logical workflows within one orchestrator. Separate models or services are not required until evidence justifies the complexity.

| Role | Responsibility | Prohibited authority |
|---|---|---|
| Coordinator | Decompose, schedule, track state and report | Cannot approve its own restricted actions |
| Product analyst | Requirements, user journeys and acceptance criteria | Cannot silently change approved scope |
| Architect | Design, contracts, ADRs and dependency analysis | Cannot bypass ADR or approval rules |
| Builder | Implement approved source changes | Cannot expand file/scope permissions |
| Test engineer | Run tests and maintain evidence | Cannot suppress or rewrite failures |
| Diagnostics/repair | Explain failures and propose bounded repairs | Cannot exceed retry/change/budget caps |
| Security analyst | Threat analysis and security checks | Cannot self-certify independent security |
| Release engineer | Package, provenance and release preparation | Cannot publish/deploy without authorisation |
| Records steward | Update project records and traceability | Cannot claim unverified saves |
| Independent verifier | Re-run fixed acceptance checks from trusted evidence | Must not rely solely on builder assertions |

Every handoff must include task ID, source revision, output schema, evidence references, status and any uncertainty. Role names do not prove independence.

## 8. Bounded execution and repair

### 8.1 Execution limits
Every worker job receives explicit CPU, memory, disk, wall-clock, network, concurrency and spend limits. Defaults are deny-by-default for network egress, secrets and cross-project access. Limits are measured and enforced outside the AI model.

### 8.2 Repair loop
A repair cycle must:
1. Capture the failing command, exit status, logs and source revision.
2. Classify the failure and confidence.
3. Identify the smallest plausible correction.
4. Produce a diff and explain affected requirements.
5. Check changed-file, risk and budget limits.
6. Apply only if authorised by the task scope.
7. Run targeted tests and required regression checks.
8. Preserve the original failure and every repair attempt.

Configure conservative initial limits during Phase 0; calibrate them using prototype evidence. A repair loop must terminate on success, exhausted limits, repeated no-progress, scope expansion or security concern. Never make the limit unlimited.

## 9. Verification and completion states

Use explicit states:
- Proposed
- Planned
- Awaiting approval
- Authorised
- In progress
- Blocked
- Failed
- Built
- Tested
- Verified
- Approved
- Released

States are not interchangeable. In particular, built does not mean tested; tested does not mean independently verified; verified does not mean approved; approved does not mean released.

A task may be marked **complete** only when:
- All mandatory acceptance criteria pass or have an explicitly authorised exception.
- Evidence is attached to the exact source revision and environment.
- Required security and policy checks pass.
- No unresolved blocker invalidates the result.
- Records and deliverables are saved and re-fetched for verification.

## 10. Memory, continuity and project records

Forge OS must maintain durable project continuity through its own controlled records, not rely on conversational context alone.

Persist:
- Accepted requirements, scope and exclusions.
- Decisions, rationale, alternatives and supersession history.
- Task graph, status, dependencies and checkpoints.
- Source revisions, diffs and merge outcomes.
- Build/test/repair attempts and evidence.
- Approvals with actor, action, target, scope, budget and expiry.
- Artifact digests, provenance and export manifests.
- Resource use, cost and quota events.
- Blockers, risks, incidents and next actions.

Records must be tenant/project scoped, access-controlled, tamper-evident where required, backed up and subject to documented retention/deletion rules. A record is not considered saved until the write is confirmed and the stored result can be fetched.

## 11. Security and trust requirements

- Enforce all permissions in trusted application services.
- Treat user prompts, imported repositories, READMEs, issues, dependencies, web content, model output and tool output as untrusted.
- Prevent prompt injection from altering authority, tools, secrets or approval requirements.
- Keep credentials out of model context and build logs.
- Use short-lived, task-scoped capabilities and revoke them after use.
- Isolate workers and previews from control-plane services, metadata endpoints and other tenants.
- Require explicit allowlists for network destinations and integrations.
- Validate tool arguments and output schemas.
- Protect against agent impersonation, replay, circular delegation, runaway retries and unbounded fan-out.
- Log security-relevant decisions and side effects without logging secrets.
- Provide emergency stop, job cancellation, credential revocation and capability kill switches.

## 12. Cost, capacity and efficiency controls

Track cost and resource use per project, task, model/provider, worker, build and artifact. Enforce:
- User/project budgets and hard ceilings.
- Per-task time and retry limits.
- Concurrency and queue fairness limits.
- Model token/request limits and provider rate limits.
- Worker resource quotas and automatic teardown.
- Storage, retention and egress quotas.
- Alerts before budget exhaustion and safe stop at the hard limit.

Optimise for successful accepted deliverables per unit cost, not maximum agent activity. Cache only when cache keys include all relevant source, dependency, toolchain and policy inputs and integrity can be verified.

## 13. User experience and interruption policy

The user should normally see:
- Current objective and meaningful progress.
- Decisions made autonomously and their rationale when material.
- What is being tested or verified.
- Actual blockers and the exact input required.
- A concise final report with links and evidence.

Do not ask the user to choose between routine libraries, code patterns or task order when an approved default can be selected. Do not flood the user with internal agent messages. Do not claim background execution when no worker is running.

When user input is essential, ask one clear question and preserve the checkpoint so work can resume without repeating completed steps.

## 14. Continuous improvement

Forge OS may improve its own templates, prompts, evaluation suites, adapters and internal components through a governed improvement loop:
1. Collect privacy-safe, project-scoped quality and failure metrics.
2. Identify a measurable recurring problem.
3. Propose a change with expected benefit and risk.
4. Test in a non-production environment against a fixed regression suite.
5. Compare outcomes, security and cost.
6. Require the applicable review and approval.
7. Roll out progressively with monitoring and rollback.
8. Record the version, evidence and result.

No silent self-modification of production policy, permissions, security controls or customer projects. Cross-customer learning is opt-in and must not disclose customer material.

## 15. Failure handling and recovery

Support pause, cancel, resume and safe retry. Persist checkpoints before expensive or consequential stages. On orchestration or worker failure:
- Reconcile durable job state against worker and artifact evidence.
- Expire abandoned leases and clean up orphaned workers/previews.
- Retry only idempotent operations within policy.
- Preserve partial outputs and logs for diagnosis.
- Never infer success from a missing error or missing worker.
- Escalate persistent failures with the exact evidence and safe next options.

## 16. Phase 0 proof requirements

Before selecting the final stack or approving implementation, demonstrate a controlled proof of the autonomous production workflow using a deliberately small web project.

The proof must demonstrate:
1. Natural-language goal converted into structured requirements and acceptance tests.
2. Dependency-aware plan generated and checked against policy.
3. A user-approved task scope enforced by the application, not model instructions.
4. A real web project created or modified in an isolated worker.
5. A real build and runtime preview.
6. Deterministic functional tests with retained evidence.
7. A seeded ordinary defect diagnosed and repaired within configured limits.
8. A seeded security/policy violation blocked.
9. Cancellation, worker crash and resume/reconciliation.
10. Source export, artifact digest and complete project record.
11. Budget exhaustion causing a safe stop.
12. A final report that distinguishes passed, failed, untested and unverified items.

The proof must use non-production data and disposable infrastructure. Any external service, paid resource, credential, public deployment or untrusted code execution requires a separately approved proof scope.

## 17. Recommended default operating model

For planning purposes, use a **hosted-first, web-first architecture with isolated execution workers**, designed behind deployment adapters so private-hosted or self-hosted deployment can be evaluated later.

Rationale:
- It offers the simplest initial user experience and centralised platform updates.
- It allows the control plane and isolated execution plane to be operated and monitored consistently.
- It keeps the first release focused on web delivery.
- It does not require the product to promise self-hosting before its operational and security model is proven.

This is a provisional architecture recommendation, not a final commercial, hosting, jurisdiction, data-residency or spending approval. Compare alternatives in the relevant ADR and SPEC-08/SPEC-09 before freezing the implementation baseline.

## 18. Acceptance criteria for this specification

- [ ] Automation levels and authority are unambiguous and separately enforced.
- [ ] Routine decision delegation and stop conditions are explicit.
- [ ] End-to-end task lifecycle and durable task schema are defined.
- [ ] Specialist role contracts and prohibited authority are defined.
- [ ] Bounded execution, repair and cost controls are defined.
- [ ] Completion states require evidence and cannot be self-asserted.
- [ ] Continuity, audit and record verification are specified.
- [ ] Security boundaries cover prompt injection, tools, workers, previews and credentials.
- [ ] User interruption policy supports checkpointed continuation.
- [ ] Continuous improvement cannot silently alter production controls.
- [ ] Phase 0 proof scenarios cover success, failure, recovery and policy enforcement.
- [ ] Cross-document consistency review and independent assurance remain explicit gates.

## 19. Open decisions

The following remain open until evidence and the relevant approval exist:
- Exact first-release automation level and permitted task classes.
- Hosted provider, region, isolation technology and deployment model.
- Numerical worker, model, time, retry and spend limits.
- Exact model/provider selection and data-retention terms.
- Human review requirements by risk class.
- Whether any source changes may be pre-authorised by project templates or standing task scopes.
- Supported web archetypes and toolchains.
- Metrics and thresholds for autonomous repair success and escalation.

## 20. Implementation boundary

This specification grants no permission to modify application source code, run production builds, create paid infrastructure, access production data, deploy or publish. Phase 0 proof work must have a separately defined and approved scope where it involves code execution, external services, credentials, spending or consequential changes. The final implementation baseline remains subject to cross-document review, independent assurance and explicit user approval.
