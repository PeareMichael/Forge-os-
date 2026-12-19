# Forge OS — Product Requirements Document
**Status:** Draft specification for review; not approved for implementation  
**Version:** 0.1  
**Scope baseline:** Web-first; websites and web applications first. Android and desktop are later platform extensions.

## 1. Purpose
Forge OS is a software-creation platform intended to take a user from an idea or existing project to a working, tested, reviewable and exportable software deliverable. The first product promise is deliberately narrower than “build anything”: support a declared set of web-project types through a real build and runtime-verification path.

This document converts the master roadmap into testable product requirements. It does not approve a technology stack, commercial model, hosting model or implementation.

## 2. Product principles
1. Real software outcomes, not code-generation theatre.
2. User authority over scope, source changes, sensitive access and release.
3. Secure-by-default treatment of prompts, imported projects, dependencies, generated code and tool output as untrusted.
4. Transparent progress, cost, limitations, failures and evidence.
5. Exportability and recoverability; avoid trapping user work.
6. One dependable web workflow before platform expansion or advanced autonomy.
7. Accessibility and responsive use are core quality attributes.
8. No unsupported claim of build, test, verification, approval or release.

## 3. Users and customer model — decisions open
Candidate users: individuals creating a first website/app; experienced developers accelerating an existing project; small teams collaborating on projects. The initial target segment, age policy, organisation model and support expectations must be validated in Phase 0. Do not assume enterprise, child-user or public multi-tenant support.

**Open decisions:** primary user segment; individual/team account model; public SaaS vs private/self-hosted vs local-first; supported jurisdictions; monetisation; whether full-stack/database-backed applications are in first release.

## 4. First-release product boundary
### Must prove
- Create a project and preserve its ownership and history.
- Capture an idea, requirements, constraints and success criteria.
- Produce a structured specification and implementation plan for user review.
- Generate or modify source in a controlled workspace.
- Show a source diff and identify files changed.
- Run a real web toolchain build in an isolated worker.
- Launch the built application in a controlled preview.
- Execute declared tests against the running application.
- Report logs, failures, limitations, source revision and artifact identity.
- Permit bounded, authorised correction followed by rebuild and retest.
- Export source and relevant project records; verify the export.
- Recover a prior accepted project version.
- Enforce approvals and record consequential actions.

### Explicitly not first-release commitments
Android/desktop toolchains, unrestricted autonomous development, public one-click deployment, large integration catalogues, multi-cloud orchestration, complex enterprise identity, complex billing, cross-customer learning, self-modifying production systems. Each requires a separate decision and gate.

## 5. User journeys and acceptance
**J1 Greenfield:** create project → describe idea → clarify requirements → review specification → approve scoped source work → inspect diff → build → launch preview → run tests → inspect evidence → export.
**J2 Existing project:** import supported repository/archive → scan and classify → identify toolchain and risks → produce change plan → approve → change in isolated branch/workspace → diff/review → build/test → export or return changes.
**J3 Failure recovery:** build/runtime failure → preserve logs and failed state → explain cause and confidence → propose bounded repair → obtain required approval → apply patch → rebuild/retest → show before/after evidence.
**J4 Protected action:** request an action outside granted scope → policy service denies it → no side effect occurs → denial and attempted action are audited.
**J5 Portability:** export project and metadata → import into a clean environment → compare files, configuration, history/evidence and integrity manifest → report omissions.

Every journey must define preconditions, actor, authority, steps, expected state transitions, error paths, test data and evidence.

## 6. Functional requirements
- **FR-001 Projects:** create, list, rename, archive and delete projects subject to retention and recovery policy.
- **FR-002 Requirements:** version requirements and link each to acceptance criteria.
- **FR-003 Planning:** produce a reviewable plan with dependencies, risks, estimates and unresolved questions.
- **FR-004 Source changes:** use versioned changes, branch/workspace isolation, diffs and conflict detection; never silently overwrite concurrent user edits.
- **FR-005 Build:** execute actual pinned toolchain commands in disposable workers; capture exit status and logs.
- **FR-006 Runtime:** launch build output in a constrained preview with network/origin isolation and teardown.
- **FR-007 Tests:** execute declared automated checks and associate results with exact source revision and artifact digest.
- **FR-008 Repair:** bound attempts, time, compute, network and authority; stop on policy, budget, confidence or repeated-failure threshold.
- **FR-009 Evidence:** preserve traceable requirement, decision, source, job, test, approval and artifact records.
- **FR-010 Export/import:** provide documented formats and integrity verification.
- **FR-011 Recovery:** restore accepted source state and reconcile interrupted jobs without false success.
- **FR-012 Integrations:** use scoped, revocable provider connections; no credentials in model prompts or logs.
- **FR-013 Accessibility:** accessible Forge OS workflows and accessibility-aware generated templates.
- **FR-014 Cost control:** show estimates and enforce hard budgets before and during expensive jobs.
- **FR-015 Account/security:** account and project boundaries must be enforced server-side.
- **FR-016 Support/operations:** user-visible status, failure explanation and support path appropriate to selected service model.

## 7. Non-functional requirements
Security, tenant/project isolation, availability, performance, recoverability, compatibility, accessibility, portability, observability, maintainability, privacy, cost predictability and auditability must have measurable targets. Numerical thresholds remain open until prototypes and target workloads are measured; no arbitrary “99.9%” or build success promise is adopted here.

## 8. Product states and wording
Use distinct states: proposed, queued, running, completed, failed, cancelled, tested, verified, approved, released, rolled back. “Built” requires a real successful build; “working/verified” requires runtime execution and agreed critical tests; “release-ready” requires all release gates and authorised approval.

## 9. Success measures
Measure successful first project, end-to-end journey completion, build/runtime/test success separately, repeatability, escaped defects, time to useful preview, user intervention, recovery, export/import integrity, accessibility findings, security findings, unit cost and user satisfaction. Define denominator, exclusions and time window for every metric.

## 10. Open decisions and evidence required
D-PRD-01 target segment and primary user. Evidence: interviews and observed prototype tasks.
D-PRD-02 first supported web archetypes and full-stack boundary. Evidence: reference-project proof.
D-PRD-03 hosting/deployment and data-residency model. Evidence: threat, cost and legal assessment.
D-PRD-04 customer/account/tenant model. Evidence: user research and security architecture.
D-PRD-05 pricing and entitlements. Evidence: willingness-to-pay and unit economics.
D-PRD-06 supported age/jurisdictions. Evidence: legal and safeguarding review.
D-PRD-07 first-release feature exclusions. Evidence: scope/value/dependency review.

## 11. Approval gate
Product owner must approve the target user, first-release scope, supported project archetypes, exclusions, key journeys and success measures. Legal/privacy and security reviewers must approve their respective applicability assessments. This draft is not an implementation approval.


## 12. Autonomous operation requirement (SPEC-13)

Forge OS must support a user-directed autonomous workflow. After the user approves the project baseline and a bounded task scope, Forge OS should independently decompose work, choose routine technical methods, execute permitted source changes, build, test, diagnose, repair within limits, maintain records and prepare the deliverable.

The product must avoid repeatedly asking the user to approve routine internal steps already covered by the approved scope. It must instead interrupt for user-owned product decisions, material external commitments, paid spend beyond the approved cap, credential/permission expansion, destructive or irreversible actions, production changes, legal/privacy commitments, publication/deployment or genuine blockers.

Acceptance requires a visible task plan and progress state, recoverable checkpoints, complete audit/evidence records, bounded budgets and a clear stop/escalation reason. This requirement does not authorise unbounded autonomy or remove the implementation-baseline approval gate.


## 13. Complete product lifecycle and platform-extension requirements

The first release is web-first, but the product's longer-term outcome includes specialist Android and desktop factories. These requirements are part of the product direction and must remain visible in the traceability register; they are not permission to include those toolchains in the first release.

- **FR-023 Visual and interaction design:** Forge OS must turn approved requirements into reviewable information architecture, responsive screen layouts, interaction flows and design-system decisions, and provide a usable preview for review before implementation where the chosen project workflow supports it. Acceptance: critical screens and flows map to requirement IDs; responsive and accessibility expectations are documented; material design deviations are flagged.
- **FR-024 Platform-specific packaging and installable delivery:** after the Web Factory is proven, Android Factory must produce and verify appropriate installable packages (including APK and/or AAB as selected for the release model); Desktop Factory must produce and verify platform-appropriate application packages/installers. Acceptance: each platform has a declared compatibility matrix, reproducible packaging procedure, signing/key custody model, installation/launch tests, update/rollback plan and artifact provenance. Platform-specific tests are separate from web acceptance.
- **FR-025 Existing-project import and continuation:** users must be able to bring supported existing projects into Forge OS, inspect their structure and risks, receive a change plan, preserve original state, make authorised changes and continue development through the same build/test/repair/export lifecycle. Acceptance: imported baseline is preserved; supported formats/toolchains are detected accurately; unsupported or unsafe projects are rejected or clearly limited; changes are diffed and recoverable.
- **FR-026 End-to-end delivery and maintenance:** Forge OS must maintain the project after initial delivery through versioned change requests, regression testing, dependency/security updates, compatibility checks, issue diagnosis, rollback and exportable maintenance history. Acceptance: a post-delivery change can be planned, authorised, built, tested, released only with required approval, and rolled back with traceable evidence.

FR-024 is explicitly deferred by platform sequence: Web Factory first, Android Factory second, Desktop Factory third. Shared interfaces may be designed earlier, but platform toolchains and release claims require their own gates.
