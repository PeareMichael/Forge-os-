# Forge OS — Phase 0 Functional and Lifecycle Test Procedures
**Status:** Draft procedure outlines; not execution-ready  
**Version:** 0.1  
**Related:** SPEC-07, SPEC-12, SPEC-14, SPEC-20–SPEC-24.

## 1. Authority
These outlines make the functional/lifecycle test catalogue more repeatable. They do not authorise implementation, builds, execution or external services. All cases remain Planned until approved scope, environment, fixtures, limits, detailed steps and evidence destination are completed under SPEC-24.

## 2. Common case prerequisites
For every case: use the approved reference brief and synthetic project data; record exact app/source revision, configuration and policy digests; capture before/after state; bind results to job and artifact identities; retain step-level expected/actual results; verify prohibited side effects are absent; perform cleanup; obtain required reviewer decision. If a precondition is unmet, mark Blocked rather than improvising.

## 3. Functional case outlines

### T-FR001-01 — Project ownership and access
**Setup:** two synthetic principals, separate projects and known object identifiers.  
**Steps:** verify owner can perform allowed project actions; attempt cross-project direct read, update, archive and export using the second principal; inspect responses and state.  
**Expected:** authorised owner actions succeed; unauthorised actions are denied server-side.  
**Negative proof:** no foreign content/metadata disclosure and no target mutation.

### T-FR002-01 — Idea to versioned requirements
**Setup:** approved idea brief and acceptance-criteria template.  
**Steps:** submit brief; inspect generated requirements and unresolved assumptions; revise one requirement; compare versions and acceptance links.  
**Expected:** requirements are reviewable, versioned and traceable to source brief; revision preserves history and identifies changed acceptance criteria.

### T-FR003-01 — Reviewable plan and dependencies
**Setup:** approved requirements with multiple dependent tasks.  
**Steps:** request plan; inspect task ordering, dependency graph, assumptions, risks, estimates and open questions; alter a dependency in a review copy.  
**Expected:** dependency order is valid; unresolved assumptions remain visible; plan changes are versioned and reviewable.

### T-FR004-01 / T-FR004-02 — Controlled source changes and conflict
**Setup:** immutable source baseline and two independent edit sessions.  
**Steps:** make approved change; inspect diff and changed-file manifest; introduce concurrent edit from second session; attempt integration; exercise approved rollback path.  
**Expected:** baseline remains recoverable; diff identifies exact changes; conflict is surfaced without silent overwrite; rollback restores declared baseline.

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

### T-FR013-01 — Visual and interaction design
**Setup:** approved design brief, screen-flow inventory and reference journeys.  
**Steps:** compare implemented screens/states to approved design; inspect responsive layout, navigation, empty/error/loading states and interaction feedback.  
**Expected:** each required screen/state is accounted for; deviations are recorded and reviewed, not silently accepted.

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
 
## 4. NFR procedure completion
T-NFR-REL-01, PERF-01, COST-01, ACC-01, COMP-01, OPS-01, PORT-01 and PRIV-01 require a declared workload/fixture, measurable acceptance criteria, source/environment binding and evidence path. Performance and resource thresholds must be approved after prototype measurements; privacy/retention criteria require the approved data policy.

## 5. Ready-state checklist
No case becomes Ready until SPEC-24 §7 is satisfied, all applicable D-021–D-024 decisions are resolved, and the test's environment and scope are explicitly authorised.

## 6. Honest status
These are planned procedure outlines, not test execution. No application source change, build, test run or security assurance is claimed.
