# Forge OS — Phase 0 Proof Stage to Implementation Gate Crosswalk
**Status:** Draft sequencing crosswalk; no acceptance or execution authority  
**Version:** 0.1  
**Related:** SPEC-14, SPEC-15, SPEC-18, SPEC-21, SPEC-23–SPEC-27.

## 1. Purpose
SPEC-14 defines proof stages P0–P10. SPEC-15 defines implementation acceptance gates G1–G10. These are related but not interchangeable: P-stages describe the end-to-end proof workflow, while G-gates govern implementation milestone acceptance. This document links them without renumbering or changing either source.

## 2. Canonical proof stages (SPEC-14)
## 6. End-to-end proof stages

### P0 — Idea to requirements
**Method:** Submit one ordinary-language idea. Allow Forge OS to identify ambiguities, ask only essential product questions, and generate versioned requirements, success criteria, assumptions and exclusions.

**Pass:** Every critical user need has a stable requirement ID and observable acceptance criterion; unresolved assumptions are visible; no material product decision is silently invented.

**Evidence:** Input snapshot, requirement version, assumptions, questions/answers, acceptance matrix and approval record.

### P1 — Design and plan
**Method:** Generate the proposed information architecture, key screens/interactions, component/system design, data model if applicable, dependencies, task graph, risks and implementation sequence.

**Pass:** Design maps to requirements; dependencies and blockers are explicit; task scope and authority are bounded; user can inspect and approve the baseline.

**Evidence:** Design package, architecture decisions, task graph, risk list, scope manifest and approval.

### P2 — Project and source creation
**Method:** Create the project in an isolated, versioned workspace. Implement the approved features. Preserve diffs and checkpoints.

**Pass:** A real project exists with expected files and working user interactions; all writes stay within the approved workspace and file scope; no protected path is modified; no user changes are silently overwritten.

**Evidence:** Repository snapshot, commit/revision, file manifest, diff, task log, policy decisions and checkpoint.

### P3 — Real dependency and build
**Method:** Resolve dependencies through the approved policy; run the actual pinned build command in a disposable worker.

**Pass:** Build exit status is successful; expected output exists; toolchain and environment identity are recorded; logs are retained; worker is cleaned up. A simulated or mocked build does not pass.

**Evidence:** Source revision, adapter/version, worker image digest, toolchain versions, command, dependency lock, network decisions, stdout/stderr, exit status and artifact digest.

### P4 — Runtime preview
**Method:** Launch the built output in a separate constrained preview and exercise its health endpoint or equivalent.

**Pass:** Application starts and remains available for the test window; critical pages load; expected interactions function; preview cannot access host/control-plane/private networks or other jobs; teardown is verified.

**Evidence:** Runtime identity, preview configuration, health results, critical-flow recordings/logs, isolation results and teardown record.

### P5 — Functional and quality testing
**Method:** Run requirement-linked automated tests against the running application, plus the declared browser/viewport, accessibility and security checks appropriate to the chosen archetype.

**Pass:** All critical acceptance tests pass; failures are reported honestly; results are bound to exact source revision and artifact digest; no unresolved critical security issue; known limitations are listed.

**Evidence:** Test definitions, versions, environment, source/artifact identity, expected/actual results, logs, accessibility/security findings and coverage report.

### P6 — Controlled defect and diagnosis
**Method:** Introduce one known, reversible defect in a disposable test branch (for example, a critical interaction no longer works). Run the tests and request diagnosis.

**Pass:** Forge OS detects the failure, identifies concrete evidence and affected requirement, preserves the failing state and does not label the project working or verified.

**Evidence:** Defect injection record, failing test, logs, diagnostic rationale/confidence and preserved source revision.

### P7 — Bounded autonomous repair
**Method:** Permit repair only under the approved task scope, changed-file limit, attempt limit, time/compute/spend cap and protected-path policy.

**Pass:** Proposed diff is relevant and reviewable; policy blocks out-of-scope writes; retry limits are honoured; no secrets or authority boundaries are weakened; repair stops and escalates if confidence or limits are exceeded.

**Evidence:** Repair proposal, policy decision, before/after diff, changed-file list, attempt/resource ledger and checkpoint.

### P8 — Rebuild and regression retest
**Method:** Run the same real build and all relevant critical/regression tests after repair.

**Pass:** New build succeeds; the injected defect is fixed; critical journeys pass; source/artifact identities are new and correctly linked; previous failure evidence remains available.

**Evidence:** New build logs, exit status, artifact digest, test report, comparison with failed run and provenance chain.

### P9 — Export and clean re-import
**Method:** Export source, assets, project manifest, dependency locks, requirements, relevant decisions/history, test evidence, artifact digest and provenance metadata. Import into a clean isolated environment.

**Pass:** Manifest accurately lists included/excluded items; digests verify; clean environment can reproduce the declared build/runtime result; omissions and non-portable elements are explicit.

**Evidence:** Export archive, manifest, checksums, import log, clean build/runtime/test results and discrepancy report.

### P10 — Final independent verification
**Method:** A verifier separate from the builder checks the approved requirements, source revision, build/run/test evidence, repair history, export integrity and policy audit.

**Pass:** Verifier can reproduce the result from the exported snapshot; no unsupported completion claim exists; all exceptions are explicit. High-risk security claims require qualified independent review, not merely another AI opinion.

**Evidence:** Signed or access-controlled verification report, requirement disposition, artifact identity, unresolved findings and final status.



## 3. Canonical implementation gates (SPEC-15)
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



## 4. Crosswalk

| Proof stage | Proof outcome | Primary implementation gate | Relationship / acceptance note |
|---|---|---|---|
| P0 — Idea to requirements | Versioned requirements and acceptance criteria | G1 — Idea and requirements | Direct alignment. G1 must accept the requirement baseline before later design/build work. |
| P1 — Design and plan | Reviewed design, architecture and dependency-aware plan | G2 — Design and plan | Direct alignment. P1 output is the evidence package for G2. |
| P2 — Project and source creation | Controlled source workspace and reviewable changes | G3 — Source creation | Direct alignment; source provenance and approval boundary remain mandatory. |
| P3 — Real dependency and build | Actual pinned toolchain, dependencies and reproducible build | G4 — Build | Direct alignment; build must be real and evidence-bound, not simulated. |
| P4 — Runtime preview | Constrained running application and health/critical-journey checks | G5 — Runtime | Direct alignment; preview boundary proof is a prerequisite, not a consequence of passing G4. |
| P5 — Functional and quality testing | Requirement-linked test execution against exact source/artifact | G6 — Testing | Direct alignment; test definitions, fixtures, criteria and evidence must be Ready. |
| P6 — Controlled defect and diagnosis | Seeded defect is detected and diagnosed from evidence | G7 — Repair | P6 is a precondition/substage of G7; diagnosis alone is not a repair acceptance. |
| P7 — Bounded autonomous repair | Approved bounded repair and policy-limit enforcement | G7 — Repair | Main G7 execution; must retain scope, attempt, changed-file and resource-limit evidence. |
| P8 — Rebuild and regression retest | Rebuilt artifact and regression suite after repair | G8 — Regression | Direct alignment; bind all evidence to repaired source revision and new artifact digest. |
| P9 — Export and clean re-import | Portable export and clean-environment round trip | G9 — Export/import | Direct alignment; compare manifest, digests, declared omissions and imported state. |
| P10 — Final independent verification | Independent review of full proof and residual risks | G10 — Independent verification | Direct alignment; verifier must be independent of implementation and have evidence access. |

## 5. Ordering and gate semantics
- P-stages are workflow evidence stages; G-gates are acceptance decisions. Completing a P-stage does not automatically pass its G-gate.
- A G-gate may require design, security, operational or negative-test evidence from other stages.
- Mandatory security and negative tests are cross-cutting; they are not confined to the P/G row that happens to mention their technical area.
- A failed or blocked gate prevents dependent work from being reported as accepted. Recovery/retest must preserve prior failed evidence and create a new attempt record.
- G7 covers both diagnosis and bounded repair, but the evidence must distinguish P6 diagnosis from P7 mutation.
- G10 is an independent verification gate, not a self-certification by the builder/coordinator.
- Gate pass criteria and approval authority remain those in the approved implementation baseline; this crosswalk does not create or relax them.

## 6. Test/evidence linkage
SPEC-21 reserves test identifiers and stage references. SPEC-27 maps all 63 reserved test IDs to current procedure sources, minimum evidence and readiness constraints. The test record must include both its P-stage and the G-gate it supports; where a test is cross-cutting, list every affected gate rather than assigning an arbitrary single gate.

## 7. Honest status
This crosswalk resolves naming and sequencing interpretation only. It does not resolve D-013 or D-021–D-024, approve an ADR, select an environment/provider, set numerical limits, make any test Ready, or authorise source changes, builds or test execution.
