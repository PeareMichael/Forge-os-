# Forge OS — Web Factory Implementation Baseline Proposal
**Status:** Draft for review; not an implementation authorisation  
**Version:** 0.1  
**Scope:** First Web Factory implementation slice and Phase 0 production proof  
**Sequence:** Web first; Android second; Desktop third  
**Related records:** ROADMAP.md; SPEC-01 through SPEC-14; especially SPEC-06, SPEC-07, SPEC-11, SPEC-13 and SPEC-14

## 1. Purpose and decision status

This proposal converts the product requirements and production proof into a bounded first implementation baseline. It identifies what the first Web Factory slice must contain, what is deliberately excluded, which defaults can be delegated to the factory, and which consequential decisions still require approval.

This is a reviewable proposal. It does not authorise application source changes, builds, code execution, external service connections, spending, production access or deployment. Those actions require explicit approval of this baseline and any separate action-specific gates.

## 2. Product outcome

Forge OS is a software creation platform. A user describes the software they want in ordinary language; Forge OS translates that intent into requirements, design and a task plan, creates real source files, builds and runs the software, tests it, diagnoses and repairs bounded defects, then produces a verifiable export and records.

The first implementation slice must prove a real web application lifecycle, not merely generate code or display a simulated build result.

## 3. First implementation objective

Deliver a controlled Web Factory vertical slice capable of:
1. Accepting an ordinary-language project idea.
2. Producing versioned requirements and acceptance criteria.
3. Producing a reviewable design and dependency-aware task plan.
4. Creating a real web project in an isolated workspace.
5. Recording source revisions and diffs.
6. Running an actual pinned web build toolchain in a disposable worker.
7. Launching the built application in an isolated preview.
8. Running requirement-linked tests against the live preview.
9. Diagnosing a seeded defect and applying a bounded repair.
10. Rebuilding and rerunning relevant regression tests.
11. Exporting source, project records, evidence and artifact provenance.
12. Re-importing the export into a clean environment and verifying it.

The slice is complete only when the exact exported revision passes its agreed critical tests and the evidence is independently reviewable.

## 4. Initial scope

### Included
- Web Factory only.
- One supported interactive web application archetype for the first proof.
- Greenfield project creation.
- Natural-language idea capture and structured requirements.
- Design/interaction plan and task graph.
- Source workspace, immutable snapshots and reviewable diffs.
- Durable orchestration states, checkpoints, cancellation and resume.
- Central policy/approval boundary and bounded task scopes.
- Real build, isolated runtime preview and automated tests.
- Bounded diagnostics and repair.
- Export/import with digest and provenance.
- Audit/evidence records and truthful status reporting.
- One controlled seeded-defect repair scenario and negative policy/security tests.

### Excluded from this first slice
- Android SDK/Gradle build, APK/AAB generation and signing.
- Desktop native toolchains, installers and signing/notarisation.
- Public deployment, hosting customer projects or managed production release.
- Production data, production credentials or customer secrets.
- Billing, subscription management and complex entitlements.
- Enterprise SSO, multi-region availability and advanced organisation administration.
- Arbitrary project/framework compatibility claims.
- Unbounded autonomy, unrestricted internet access or unrestricted agent delegation.
- Automatic adoption of a hosted SaaS/commercial model.

These exclusions preserve the platform sequence and keep the first proof bounded. They do not remove Android, Desktop, import-existing-project support or maintenance from the longer-term product requirements.

## 5. Reference proof application

**Recommendation:** use a small responsive project/task tracker web application as the reference application. It should include:
- Dashboard/list view.
- Create, edit and complete task flows.
- Status filtering and search.
- Empty, validation and error states.
- Persistent test state.
- Responsive layout and basic accessibility expectations.

Use synthetic data. Avoid authentication, external integrations and a full-stack database in the first slice unless the approved reference requirements demonstrate that one is essential. A static landing page may be a smoke test but is not sufficient as the primary production proof.

This is a proposed test fixture, not a decision about Forge OS's eventual customer segment or the types of software it can create.

## 6. Logical architecture baseline

Use the architecture already described in SPEC-02:

**Control plane (modular monolith)**  
User interface, project/requirements service, source revision metadata, workflow orchestrator, policy/approval service, audit/evidence metadata and provider adapters.

**Execution plane (separate isolated workers)**  
Disposable workers perform dependency resolution, source operations, builds and tests. They receive a frozen source snapshot, explicit task manifest, toolchain identity, resource limits and narrowly scoped capabilities. They have no ambient control-plane credentials or unrestricted network access.

**Preview plane (separate isolation boundary)**  
Run the generated application separately from the control plane. Deny access to private networks, metadata services, control-plane cookies and other projects. Enforce expiry and teardown.

**Artifact/evidence plane**  
Store source snapshots, build outputs, logs, tests, manifests and provenance with immutable digests, object-level access controls and explicit retention.

Do not split the control plane into microservices for the first slice. Split modules only when evidence shows a real isolation, scaling, reliability or ownership need.

## 7. Default technology selection method

No specific programming language, framework, database, queue, cloud provider, worker isolation technology or AI provider is frozen by this proposal. SPEC-02 correctly requires evidence and ADRs before those choices become binding.

For the first implementation baseline, compare only a small number of mature candidates against:
- Security and worker/preview isolation.
- Ability to produce real builds and runtime previews.
- Ecosystem maturity and compatibility.
- Testability and reproducibility.
- Portability and exportability.
- Operational complexity and maintenance burden.
- Cost at proof scale and credible growth path.
- Developer/tooling availability.
- Recovery, observability and exit strategy.

Select the simplest mature stack that passes the proof requirements. Prefer boring, well-supported components over novelty. Keep platform-specific build tooling behind adapters. Do not choose a paid provider or incur spend as part of this proposal.

Required ADRs before implementation freeze:
- Deployment/trust-zone model for the approved proof environment.
- Control-plane language/framework.
- Database, queue and artifact storage approach if required by selected architecture.
- Worker isolation and host threat assumptions.
- Build dependency/network policy.
- Preview isolation/origin strategy.
- Source workspace and version-control model.
- AI provider/model adapter and data terms.
- Secrets handling and key-management boundary.
- Backup, recovery, observability and retention.

Some decisions may be deferred if the first slice does not depend on them; record the rationale, owner and trigger.

## 8. Core module implementation order

1. **Project and requirements foundation:** project identity, idea intake, requirement versions and acceptance criteria.
2. **Policy and authority foundation:** action classification, task scope, approval references, policy decisions and audit.
3. **Source workspace:** immutable snapshots, isolated workspace, diffs and conflict detection.
4. **Durable orchestration:** task graph, job states, idempotency, budgets, checkpoint, cancellation and recovery.
5. **Execution adapter:** pinned toolchain, disposable worker, resource controls, controlled dependency access and teardown.
6. **Build/runtime pipeline:** actual build, artifact quarantine, isolated preview and health checks.
7. **Verification:** requirement-linked functional tests, test evidence, artifact/source binding and failure reporting.
8. **Diagnostics/repair:** bounded diagnosis, proposed diff, scope enforcement, retry caps and regression retest.
9. **Export/import:** portable source and manifest, digests, project records and clean-environment verification.
10. **Independent verification and reporting:** separate verifier, proof disposition, final report and traceable limitations.

Do not begin by building a broad menu of unfinished modules. Deliver the vertical slice in dependency order and keep each milestone demonstrably usable.

## 9. Autonomy and operating defaults

After this baseline and task scope are explicitly approved, Forge OS should autonomously:
- Select routine compatible libraries, internal patterns and implementation details.
- Decide task order and logical specialist-role assignment.
- Add tests and documentation required to meet acceptance criteria.
- Perform bounded repairs and retries within recorded limits.
- Make reversible low-impact UI decisions consistent with the approved design.
- Record material decisions, rationale, diffs and evidence.
- Continue through eligible dependent tasks without asking for routine approvals.

Forge OS must stop the affected action for:
- Scope expansion or material product changes.
- Missing/expired authority or unclear ownership.
- New paid service, spending beyond an approved cap or external commitment.
- Credentials, integration permissions or expanded data sharing.
- Destructive/irreversible actions or production data.
- Deployment, publication or customer-visible release.
- Critical/high residual security risk or weakened security controls.
- Exhausted resource/repair limits, unresolved conflicts or insufficient evidence.

Policy enforcement must be deterministic application logic, not model instructions. The model cannot grant itself authority.

## 10. Acceptance gates for implementation milestones

| Gate | Minimum acceptance evidence |
|---|---|
| G1 Idea and requirements | Versioned idea input, requirement IDs, acceptance criteria and assumptions |
| G2 Design and plan | Traceable design, task graph, exclusions, risks and scope manifest |
| G3 Source creation | Real project, immutable revision, file manifest and reviewable diff |
| G4 Build | Real pinned toolchain, isolated worker, logs, exit status and artifact digest |
| G5 Runtime | Live preview, health and critical journey results, isolation and teardown evidence |
| G6 Testing | Requirement-linked tests bound to source/artifact identity |
| G7 Repair | Seeded failure diagnosed, bounded repair diff and policy audit |
| G8 Regression | Rebuild and relevant regression tests pass on repaired revision |
| G9 Export/import | Manifest/digests, clean import and repeatable build/runtime/test result |
| G10 Independent verification | Separate verifier report, limitations and unresolved findings |

A gate cannot be passed by a mock, a model assertion or evidence from a different source revision.

## 11. Required measurable limits

Before proof execution, set and enforce explicit:
- Worker CPU, memory, disk and concurrency ceilings.
- Per-stage and overall wall-clock limits.
- Dependency registry and network destination allowlist.
- Upload/download and artifact size limits.
- Repair attempt and changed-file limits.
- Preview lifetime and cleanup deadlines.
- Model/provider usage and monetary spend caps.
- Log, artifact and project-record retention.

Do not invent values before the candidate toolchain, reference project and execution environment are known. Record selected values and their enforcement points in the SPEC-14 run sheet.

## 12. Implementation readiness checklist

The baseline is ready for approval only when:
- [ ] Reference project brief and acceptance criteria are reviewed.
- [ ] First-release supported web archetype and toolchain are identified.
- [ ] Logical architecture and trust boundaries are reviewed.
- [ ] Required ADRs are accepted or explicitly deferred with rationale.
- [ ] Worker and preview isolation design has threat-led evidence.
- [ ] Source workspace, diff and recovery behaviour are defined.
- [ ] Task authority, permissions and approval policy are explicit.
- [ ] Test strategy and evidence model are versioned.
- [ ] Numerical resource, repair, time and spend limits are set.
- [ ] Proof environment, cleanup, cancellation and emergency stop are defined.
- [ ] Independent verifier and review criteria are identified.
- [ ] Exact implementation scope, protected paths and exclusions are recorded.
- [ ] User explicitly approves this implementation baseline and bounded scope.

## 13. Remaining decisions and approval boundaries

The open decisions in SPEC-11 remain authoritative. In particular:
- Customer segment, first-release archetype and deployment model remain open.
- Hosted SaaS is not selected by this proposal.
- Provider, region, account/tenant model and jurisdiction are not approved.
- Worker isolation and network policy require prototype/security evidence.
- Numerical limits must be chosen and enforced before execution.
- D-021 through D-024 must be resolved for the production proof.

This proposal narrows the work but does not silently close those decisions. A decision is accepted only when its owner, evidence, approval and date are recorded.

## 14. Next action after approval

Once the implementation baseline and bounded proof scope are explicitly approved:
1. Freeze the relevant ADRs and requirements/design versions.
2. Create the isolated development workspace and approved execution environment.
3. Implement the vertical slice in milestone order.
4. Execute the SPEC-14 production proof.
5. Preserve all source, build, runtime, test, repair, export and verification evidence.
6. Reconcile failures and update the roadmap before any broader release decision.

Until then, continue specification alignment and readiness work only. No application implementation, build, paid infrastructure, production access or deployment is authorised by this proposal.
