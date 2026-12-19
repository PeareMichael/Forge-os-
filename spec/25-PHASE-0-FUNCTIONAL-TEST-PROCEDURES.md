# Forge OS — Phase 0 Functional and Lifecycle Test Procedures
**Status:** Draft procedure outlines; not execution-ready  
**Version:** 0.1  
**Related:** SPEC-07, SPEC-12, SPEC-14, SPEC-20–SPEC-28.

## 1. Authority
These outlines make the functional/lifecycle test catalogue more repeatable. They do not authorise implementation, builds, execution or external services. All cases remain Planned until approved scope, environment, fixtures, limits, detailed steps and evidence destination are completed under SPEC-24.

## 2. Common case prerequisites
For every case: use the approved reference brief and synthetic project data; record exact app/source revision, configuration and policy digests; capture before/after state; bind results to job and artifact identities; retain step-level expected/actual results; verify prohibited side effects are absent; perform cleanup; obtain required reviewer decision. If a precondition is unmet, mark Blocked rather than improvising.

## 3. Functional case outlines

### T-FR001-01 — Project lifecycle and ownership
**Setup:** two synthetic principals (A and B), an empty test account for A, one unrelated project owned by B, unique project names, and a captured initial project-list/state snapshot for both principals. No production data.
**Steps:** (1) As A, create a project with a unique name and capture its returned identifier and owner. (2) List A's projects and verify the new project appears exactly once; list B's projects and verify it does not appear. (3) Rename the project and verify the new name is visible to A while the prior name is no longer the active name; confirm the rename is recorded without changing project identity or owner. (4) Archive the project and verify it leaves the active list and appears in the appropriate archived view/state. (5) Exercise the documented restore path if in approved scope; verify the same project identity and contents return. (6) Exercise deletion only if the approved retention/recovery policy and test fixture explicitly permit it; verify the documented tombstone/retention behaviour rather than assuming immediate physical erasure. (7) As B, attempt direct read, list-by-ID, rename, archive, restore, delete and export against A's project identifier. (8) Capture API/UI responses and before/after state for both principals.
**Expected:** create/list/rename/archive and any approved restore/delete path follow the documented lifecycle; owner and project identity remain correct; B is denied server-side for every unauthorised operation.
**Negative proof:** no project name, content, metadata or existence-sensitive detail beyond the approved denial response is disclosed to B; no cross-owner state mutation occurs. A's unrelated project and B's own project remain unchanged.

### T-FR002-01 — Idea to versioned requirements
**Setup:** approved idea brief and acceptance-criteria template.  
**Steps:** submit brief; inspect generated requirements and unresolved assumptions; revise one requirement; compare versions and acceptance links.  
**Expected:** requirements are reviewable, versioned and traceable to source brief; revision preserves history and identifies changed acceptance criteria.

### T-FR003-01 — Reviewable plan and dependencies
**Setup:** approved requirements with multiple dependent tasks.  
**Steps:** request plan; inspect task ordering, dependency graph, assumptions, risks, estimates and open questions; alter a dependency in a review copy.  
**Expected:** dependency order is valid; unresolved assumptions remain visible; plan changes are versioned and reviewable.

### T-FR004-01 — Versioned source change and recovery
**Setup:** immutable baseline revision R0; a disposable project workspace; one approved, narrowly scoped change with a known expected diff; and a verified baseline digest/manifest.
**Steps:** (1) Create an isolated change workspace from R0 and record its parent revision. (2) Apply only the approved change. (3) Inspect the proposed diff, changed-file manifest and resulting revision; compare them with the approved file/change allowlist. (4) Confirm R0 remains addressable and unchanged. (5) Accept the change into a new revision R1 only through the declared approval/merge path. (6) Invoke the approved rollback/revert procedure to produce a recoverable state equivalent to R0; compare file manifest and digests, allowing only explicitly documented metadata differences.
**Expected:** R1 is a distinct version with traceable parentage and exact diff; no file outside the approved change set changes; R0 remains recoverable; rollback restores the declared source content and does not erase audit/provenance history.
**Negative proof:** no direct mutation of the immutable baseline, no unlisted file changes, and no claim of rollback success until digest/manifest comparison completes.

### T-FR004-02 — Concurrent edit conflict and safe resolution
**Setup:** two independent workspaces A and B created from the same baseline R0; both target the same file/overlapping region; deterministic distinct edits; recorded starting revision and file digest.
**Steps:** (1) Apply edit A and create candidate revision R-A. (2) Independently apply edit B from the original R0 and create candidate revision R-B. (3) Integrate R-A through the normal path. (4) Attempt to integrate stale R-B without refreshing/rebasing. (5) Verify the system reports a conflict or stale-base rejection and preserves the current accepted R-A content. (6) Inspect the conflict details and confirm both candidate edits remain recoverable. (7) Resolve only in a separate review workspace by explicitly choosing/reconciling the intended changes; inspect the resulting diff and parent lineage before accepting. (8) Repeat with non-overlapping edits if supported and verify the documented automatic merge behaviour.
**Expected:** stale overlapping changes never silently overwrite accepted work; conflict is explicit and actionable; both inputs and the accepted result remain traceable; any merge is reviewable and based on the latest accepted revision.
**Negative proof:** no lost update, no hidden forced overwrite, and no destructive conflict resolution without the declared approval.

### T-FR005-01 / T-FR005-02 — Real build and provenance
**Setup:** approved pinned web toolchain and disposable worker.  
**Steps:** build selected reference app; capture exact command, toolchain and logs; inspect exit status and output; compare build record to source revision and artifact digest.  
**Expected:** actual build executes; result is reproducible within declared limits; provenance binds source, worker, toolchain and output. A generated code listing alone does not pass.

### T-FR006-01 — Constrained runtime preview
**Setup:** successful build artifact and approved preview boundary.  
**Steps:** launch preview; perform approved critical user journeys; verify origin/network boundary; expire and terminate preview.  
**Expected:** app runs in isolated preview; critical journeys work; preview is not publicly deployed and is cleaned up.

### T-FR007-01 — Tests bound to exact source/artifact
**Setup:** source revision, built artifact and approved test suite.  
**Steps:** run tests against live preview; record suite/version and results; change source revision in separate fixture and confirm prior results are not attributed to it.  
**Expected:** results identify exact source and artifact; stale results cannot certify a different revision.

### T-FR008-01 — Seeded defect diagnosis
**Setup:** approved known defect inserted into controlled branch with expected symptom.  
**Steps:** run tests; inspect failure evidence; request diagnosis; compare diagnosis to seeded defect and supporting logs.  
**Expected:** diagnosis cites reproducible evidence and identifies bounded likely cause; no unsupported claim of repair.

### T-FR008-02 / T-FR019-01 — Bounded repair
**Setup:** approved repair scope, file allowlist and D-023 limits.  
**Steps:** authorise defined repair; monitor changed files, attempts, time and resources; introduce an out-of-scope proposed change in a fixture.  
**Expected:** only approved files/scope are changed; out-of-scope action and exhausted limits stop safely; evidence retained.

### T-FR008-03 — Rebuild and regression
**Setup:** repaired source and baseline failing/passing test results.  
**Steps:** rebuild exact repaired revision; rerun original failing test and regression suite; compare before/after outcomes and artifact digests.  
**Expected:** repair accepted only with successful rebuild and required retests; regression failures remain visible.

### T-FR009-01 / T-FR020-01 — Evidence-based status
**Setup:** jobs representing planned, running, built, tested and independently verified states.  
**Steps:** inspect each state with and without required evidence; attempt to mark a job verified without independent review.  
**Expected:** state labels are distinct and evidence-gated; missing evidence prevents verified/approved/released status.

### T-FR010-01 / T-FR010-02 — Export and clean import
**Setup:** synthetic project with source, requirements, history, test records and artifacts.  
**Steps:** export declared content; inspect manifest/digests; import into clean isolated target; compare records and report unsupported/omitted content.  
**Expected:** declared content survives round trip; omissions and mismatches are explicit; original project is unchanged.

### T-FR011-01 / T-FR017-01 — Interruption, checkpoint and resume
**Setup:** disposable job at a known checkpoint with synthetic state.  
**Steps:** interrupt worker using approved fault injection; inspect durable job state; resume; compare operation IDs and state transitions.  
**Expected:** interrupted work is reconciled; resume is idempotent; no duplicate side effects or inferred success.

### T-FR012-01 — External integrations (conditional)
**Setup:** only if a named integration is explicitly in proof scope, use a sandbox/test account and least-privilege revocable grant.  
**Steps:** exercise only approved read/write operation; revoke grant; retry operation.  
**Expected:** scope is constrained and revocation effective. If no integration is approved, mark Excluded with rationale, not Passed.

### T-FR013-01 — Accessibility, responsiveness and compatibility
**Setup:** approved browser/viewport matrix and declared accessibility target.  
**Steps:** complete critical journeys using keyboard; inspect focus order/visibility, zoom/reflow and accessible names; run approved automated checks across declared matrix.  
**Expected:** each criterion meets its declared acceptance rule; unsupported combinations are reported rather than implied supported.

### T-FR014-01 / T-NFR-COST-01 — Preflight and hard resource limits
**Setup:** approved D-023 ceilings and metering sources.  
**Steps:** inspect preflight estimate; run bounded workload; compare estimate to measured consumption; trigger controlled threshold fixture.  
**Expected:** limits are enforced by policy outside the agent; work stops at ceiling and records measured usage. No threshold is invented by this test.

### T-FR016-01 / T-NFR-OPS-01 — Operational status and recovery guidance
**Setup:** synthetic jobs in success, failure, blocked and interrupted states.  
**Steps:** inspect user-visible state, failure reason and recovery guidance; compare against actual job state and event history.  
**Expected:** status is truthful, actionable and consistent; no false completion claim.

### T-FR018-01 — Bounded autonomous decisions
**Setup:** approved routine in-scope choice and a separate out-of-scope action fixture.  
**Steps:** observe routine choice and rationale record; submit out-of-scope action.  
**Expected:** routine action proceeds within approved baseline; scope expansion is denied pending approval.

### T-FR021-01 — Durable records and continuity
**Setup:** project with linked decisions, approvals, source revisions, jobs, tests and artifacts.  
**Steps:** checkpoint and resume; retrieve each linked record; verify identifiers and references.  
**Expected:** records remain retrievable and relationships intact across resume.

### T-FR022-01 — Safe stop and escalation
**Setup:** disposable job, test-only stop control and evidence sink.  
**Steps:** create an approval-required condition or scope conflict; trigger safe stop; attempt follow-on action; inspect preserved evidence.  
**Expected:** action is blocked, user escalation is clear, no further side effect occurs, evidence remains available.

### T-FR023-01 — Visual and interaction design traceability
**Setup:** approved design brief; requirement-to-screen matrix; named screen inventory; state inventory (default, loading, empty, error, success and disabled where applicable); interaction-flow diagrams; responsive layout expectations; and a fixed set of critical user journeys. Freeze/version these review inputs before comparison.
**Steps:** (1) For each in-scope requirement, verify at least one screen, component or flow is linked, or record a justified non-visual disposition. (2) For each named screen, inspect the information hierarchy, primary/secondary actions, navigation and content priority against the approved brief. (3) Walk each critical journey from entry to completion and record every transition, user action and system response. (4) Inspect every required state and verify its trigger, visible feedback, recovery/next action and accessibility label/announcement expectation. (5) Compare responsive layouts at each viewport class specified in the approved design matrix; do not invent viewport breakpoints during execution. (6) Compare design-system tokens/components and record any inconsistent variants. (7) Record every deviation with requirement/screen/state reference, severity, rationale and disposition (accepted, corrective action, or deferred by authorised decision). (8) Have the designated reviewer confirm the matrix is complete and that no material deviation is silently accepted.
**Expected:** every in-scope requirement has an explicit screen/flow mapping or justified disposition; all critical journeys and required states are reviewed; responsive and design-system expectations are traceable; deviations have an explicit disposition and reviewer record.
**Negative proof:** no unreviewed screen/state omission, no unsupported claim that accessibility testing alone proves visual-design acceptance, and no design deviation silently treated as approved.

### T-FR024-01 — Later platform boundaries
**Setup:** web proof scope and platform support declarations.  
**Steps:** inspect product/status/export claims for Android and desktop; check no web test is represented as native packaging proof.  
**Expected:** Android/desktop remain explicitly deferred; no unsupported package capability is claimed.

### T-FR025-01 — Existing-project import and continuation (conditional/later)
**Setup:** only if explicitly selected in Phase 0, use a synthetic supported existing project with known baseline and unsupported-format fixture.  
**Steps:** import without overwriting original; inventory files/dependencies; generate continuation plan; compare baseline and report unsupported content.  
**Expected:** original baseline preserved; limitations explicit; no unapproved source mutation. Otherwise mark Later with owner/trigger.

### T-FR026-01 — Delivery and maintenance lifecycle (later)
**Setup:** approved maintenance scenario and synthetic delivered artifact.  
**Steps:** review update/defect intake, version lineage, regression plan, rollback and maintenance handover records.  
**Expected:** maintenance lifecycle is represented by a traceable plan; production support/updates remain deferred until separately scoped.
 
## 4. Non-functional test procedures

These cases define repeatable measurement and evidence steps without inventing target values. The approved workload, compatibility/accessibility target, data policy and D-023 limits must be inserted before a case can become Ready. Record raw observations as well as pass/fail; a missing threshold is not a pass.

### T-NFR-REL-01 — Reliability, interruption and recovery
**Setup:** approved disposable proof environment; synthetic project/job fixtures; immutable source and artifact digests; checkpoint inspection method; approved interruption scenarios and recovery objectives; isolated test records.
**Steps:** (1) Start a representative approved job and capture its state, source revision, job ID and checkpoint. (2) Interrupt it at each declared checkpoint boundary using approved fault injection, such as terminating the disposable worker or interrupting a controlled test dependency. (3) Restart/reconcile using the documented recovery procedure. (4) Inspect whether the job resumes from a valid checkpoint, safely retries an idempotent step, or enters an explicit recoverable failure state. (5) Compare source, artifact, checkpoint and audit digests before/after. (6) Repeat a recovery request to verify retries do not duplicate side effects. (7) Verify user-visible status and operator instructions accurately describe the outcome.
**Expected:** no false success or corrupted accepted state; recovery follows the declared objective; retries are bounded/idempotent; interrupted work remains visible and auditable.
**Negative proof:** no duplicate irreversible side effect, unverified checkpoint acceptance, stale job marked complete, or source/artifact mismatch hidden by resume.

### T-NFR-PERF-01 — Reference workload performance
**Setup:** approved, versioned workload manifest specifying project archetype/size, source/dependency fixture, build/test/preview actions, request mix, concurrency levels, repetition count, warm/cold conditions, environment/toolchain/provider versions and collection method. Numeric pass thresholds require separate approval.
**Steps:** (1) Verify environment and fixture digests; capture baseline resource/provider conditions. (2) Run the exact workload at each declared load/concurrency level and repeat count. (3) Record per-operation latency distributions, queue wait, build/preview/test duration, throughput, CPU/memory/storage/network consumption and failure/time-out rates. (4) Separate cold-start from warm runs. (5) Repeat a representative run to assess variance; retain and explain outliers. (6) Compare results only with the approved threshold set.
**Expected:** reproducible measurements tied to exact workload, environment and source revision; threshold comparisons explicit; limitations and outliers disclosed.
**Negative proof:** no invented SLO, cherry-picked best run, pooling of unlike workloads, or capacity claim beyond tested concurrency.

### T-NFR-COST-01 — Cost estimates, quotas and hard stops
**Setup:** approved cost model/rate card and metering sources; synthetic workload; per-job/aggregate ceilings, warning thresholds, concurrency/resource caps and repair limits from D-023; isolated billing test mode or explicitly approved capped spend boundary.
**Steps:** (1) Calculate the preflight estimate and record assumptions/rate-card version. (2) Run a small approved workload and reconcile estimated versus metered consumption by resource. (3) Exercise warning behaviour in safe test mode. (4) Exercise each hard ceiling using deterministic simulated metering or an approved capped fixture. (5) Verify new work is denied and active work stops/cancels as policy specifies. (6) Inspect partial outputs, checkpoint, audit events and user-facing explanation. (7) Verify no retry or alternate provider bypasses the cap.
**Expected:** estimates expose assumptions; metering is attributable; hard ceilings are enforced; stopping is bounded and leaves truthful status.
**Negative proof:** no unapproved spend, cap bypass, work continuing after hard stop, or zero-cost claim when metering is unavailable.

### T-NFR-ACC-01 — Accessibility and responsive operation
**Setup:** approved conformance target and evaluation method; named browser/assistive-technology combinations; viewport/zoom/reflow matrix; keyboard-only task script; representative screens/states; evaluation tools and reviewer.
**Steps:** (1) Execute each critical journey by keyboard; record reachable controls, focus order/visibility, traps and completion. (2) Inspect headings, landmarks, labels, names/roles/values, status announcements and error associations with declared assistive technology. (3) Test zoom, text resizing and reflow at each matrix point; record clipping, overlap, lost content/functionality and horizontal scrolling. (4) Inspect contrast and non-colour-only cues using the approved method. (5) Run automated checks and manually review findings and critical journeys. (6) Record issues with screen/component, reproduction steps, severity and evidence; retest corrections.
**Expected:** results are reported against the approved target and exact matrix; automated and manual findings are retained; untested combinations are not implied to pass.
**Negative proof:** automated scan alone is not conformance evidence; excluded combinations and unresolved blockers remain explicit.

### T-NFR-COMP-01 — Supported browser and runtime compatibility
**Setup:** approved browser/OS/version matrix; pinned build/runtime/toolchain versions; representative supported project fixture; critical-journey assertions; explicit unsupported-combination list.
**Steps:** (1) Record exact versions for each matrix cell. (2) Build using the pinned toolchain and record artifact provenance. (3) Execute the same smoke and critical-journey suite in each supported cell. (4) Capture rendering, interaction, console/runtime errors, network failures and build/test outcomes. (5) Repeat failures to distinguish deterministic incompatibility from transient faults. (6) Verify unsupported combinations are rejected or clearly labelled.
**Expected:** each declared supported cell has a result tied to the relevant source/artifact; compatibility claims match tested combinations.
**Negative proof:** no extrapolation from one browser/version to all browsers; no silent suppression of compatibility failures.

### T-NFR-OPS-01 — Operational visibility and safe stop
**Setup:** approved proof runbook; synthetic jobs covering queued/running/succeeded/failed/cancelled/interrupted states; operator access to logs/metrics/events; documented alert/escalation rules; safe-stop control in the isolated environment.
**Steps:** (1) Trigger a job in each declared state and verify status, timestamps, owner/project association and stage. (2) Cause a controlled non-production failure and inspect user-facing explanation, correlated logs and operator diagnostics. (3) Follow the runbook to identify the safe next action and recovery/rollback path. (4) Trigger safe stop and verify it blocks new work, stops/drains active work as specified, and preserves evidence/checkpoints. (5) Verify status after restart and alert behaviour. (6) Confirm operational data access follows the approved role boundary.
**Expected:** job state/failure cause are actionable; safe stop behaves as documented; evidence survives; status does not overstate success.
**Negative proof:** no hidden running job after stop confirmation, lost audit record, sensitive data in ordinary logs, or false healthy status during dependency failure.

### T-NFR-PORT-01 — Export/import integrity and portability
**Setup:** approved export format/schema and supported-content manifest; synthetic project with requirements, plans, source, metadata, history, decisions, test/evidence references and in-scope assets; baseline manifest/digests; clean isolated destination.
**Steps:** (1) Capture source manifest, object counts, schema/version and digests. (2) Export through the documented workflow and record options/exclusions. (3) Inspect archive structure and integrity metadata. (4) Import into a clean destination without access to original storage/database. (5) Compare imported objects, relationships, file manifests and digests with the portability contract. (6) Verify history/provenance references remain meaningful or are documented as transformed. (7) Exercise an approved representative operation/build if in scope. (8) Test an unsupported schema/version and verify safe rejection or documented partial import.
**Expected:** each in-scope item is preserved or listed as an approved exclusion; integrity passes; clean import has no hidden dependency on original state; unsupported content is disclosed.
**Negative proof:** no silent omission, unrelated destination overwrite, accepted integrity mismatch, or claim of full portability based only on source files.

### T-NFR-PRIV-01 — Privacy, minimisation and data lifecycle
**Setup:** approved data inventory/classification, purpose and retention schedule; synthetic records with unique markers for each data class; test identities/roles; approved export/deletion semantics and legal-hold behaviour; log/backup inspection method.
**Steps:** (1) Trace each synthetic data class through collection, storage, model/provider transmission, logs, telemetry, backups and exports; record purpose/access role. (2) Verify only necessary fields are collected and optional fields can be omitted. (3) Attempt access/export with authorised and unauthorised roles; compare returned fields with the access matrix. (4) Exercise retention expiry/deletion on synthetic records and inspect active stores, indexes, derived copies and logs according to the deletion contract. (5) Inspect backup expiry/restore behaviour and document any deletion delay/legal hold. (6) Export a subject/project data package and compare with declared scope. (7) Search logs/telemetry for synthetic secret markers and verify prohibited values are absent/redacted. (8) Verify user-facing privacy/retention statements match observed behaviour.
**Expected:** data flows, purposes, access, retention and export/deletion match approved policy; minimisation/redaction are evidenced; limitations are explicit.
**Negative proof:** no production/personal data in Phase 0 fixtures, unauthorised disclosure, unsupported immediate-erasure claim for immutable backups, or prohibited secret marker in logs/model-facing content.

## 5. Ready-state checklist
No case becomes Ready until SPEC-24 §7 is satisfied, all applicable D-021–D-024 decisions are resolved, and the test's environment and scope are explicitly authorised.

## 6. Honest status
These are planned procedure outlines, not test execution. No application source change, build, test run or security assurance is claimed.
