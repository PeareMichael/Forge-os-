# Forge OS — Cross-Document Consistency Review
**Status:** Draft planning review; not implementation or security assurance  
**Version:** 0.1  
**Review baseline:** `main` after SPEC-18  
**Documents in scope:** ROADMAP.md and SPEC-02 through SPEC-18; focused checks of SPEC-03, SPEC-04, SPEC-05, SPEC-06, SPEC-07, SPEC-11 and SPEC-12.

## 1. Purpose and overall finding

This review checks whether the planning set describes one coherent Web Factory proof and whether authority, security, data, production, testing and traceability requirements align. It does not execute code, validate an implementation, perform penetration testing or independently approve architecture.

**Finding:** No direct contradiction was found that changes the established web-first product direction or explicit implementation approval boundary. The documents broadly align on:
- Web first, Android second, Desktop third.
- A real source/build/runtime/test/repair/export lifecycle, not code-generation-only claims.
- A modular-monolith control plane separated from untrusted execution workers, constrained preview and artifact/evidence storage.
- Deterministic server-side permissions and action-specific approvals.
- Immutable source revisions, reviewable diffs, durable orchestration and evidence bound to exact revisions/artifacts.
- Bounded repair, cancellation/recovery, export/re-import and independent verification.
- Routine engineering choices delegated only inside an explicitly approved baseline and task scope.

The following are clarifications and readiness gaps, not accepted decisions.

## 2. Cross-document alignment matrix

| Concern | Primary documents | Result | Remaining work |
|---|---|---|---|
| Product scope/platform order | ROADMAP; SPEC-01; SPEC-06; SPEC-15 | Aligned: web-first, full lifecycle, later Android/Desktop | Approve first supported web archetype; do not imply universal framework support |
| Architecture/trust zones | SPEC-02; SPEC-03; SPEC-15; SPEC-16 | Aligned: control plane separated from workers, preview and artifacts | Accept relevant ADRs with evidence; no technology stack frozen |
| Threats/data permissions | SPEC-03; SPEC-04; SPEC-05; SPEC-12 | Aligned: server-side authorisation, default deny, scoped approvals, secret isolation, audit | Assign risk owners; finalise physical schema, tenancy, retention and support access |
| AI autonomy/approvals | SPEC-05; SPEC-11 D-013; SPEC-13; SPEC-15; SPEC-17 | Aligned on bounded autonomy and external policy enforcement | D-013 remains formally open; validate and record the final policy |
| Build/runtime/repair | SPEC-06; SPEC-14; SPEC-15; SPEC-16 | Aligned on real build, isolated runtime, bounded repair and provenance | Choose supported archetype/toolchain; prove worker and preview boundaries |
| Testing/acceptance | SPEC-07; SPEC-12; SPEC-14; SPEC-15 | Aligned on requirement-linked tests, revision identity and independent verification | Expand planned test IDs into executable cases and evidence references |
| Decision control | SPEC-02 ADR-001–014; SPEC-11 D-001–024; SPEC-16; SPEC-17 | Aligned if proposals remain distinct from accepted decisions | Record ADR status individually; resolve or safely defer blocking choices |
| Proof readiness | SPEC-14; SPEC-15; SPEC-16; SPEC-17; SPEC-18 | Aligned: proof is planned, not run or authorised | Resolve D-021–D-024, numerical limits, environment, verifier and approval |

## 3. Clarifications to preserve

### 3.1 Open decisions and deferrals
SPEC-11 requires blocking decisions to be addressed before baseline freeze, while allowing safe deferral when the bounded first proof does not depend on a decision. Read together:
- A blocking decision must be resolved or explicitly deferred for the exact proof scope.
- A deferral records rationale, owner, trigger, consequence and latest safe decision point.
- A deferred decision remains open in SPEC-11; it is not accepted.
- No deferral may bypass a safety-critical control required by the proof.

SPEC-17 records this interpretation. SPEC-11 should be updated only when an actual decision or deferral is approved.

### 3.2 Source changes after baseline approval
SPEC-05 requires approval for source changes outside a pre-approved task scope. SPEC-13 defines bounded task scope; SPEC-15 and SPEC-17 permit routine changes inside the explicitly approved scope. These are compatible:
- Before approval: no application source changes or builds.
- After approval: source changes only within the approved project, branch/workspace, paths/actions, limits and acceptance criteria.
- Out-of-scope, protected-path, destructive, security-control or consequential changes still require separate approval.

AUTO or CONTINUE does not replace the bounded implementation approval.

### 3.3 D-013 and automation
High practical automation is an established user preference. SPEC-11 D-013 remains formally open because operational autonomy must be a bounded, testable authority grant. SPEC-17 records intended delegated behaviour but does not accept D-013. The approved baseline must define scope, allowed task classes, limits, expiry, revocation, audit and stop conditions.

### 3.4 Architecture recommendations and ADR status
SPEC-02 defines ADR-001–014. SPEC-16 recommends starting positions and evidence for high-risk decisions, but accepts no ADR. SPEC-17 does not change that status. Relevant ADRs must be recorded as accepted, rejected, superseded or explicitly deferred with rationale and approval. Worker isolation (ADR-005), dependency egress (ADR-006), preview isolation (ADR-007) and source versioning (ADR-008) require evidence for the chosen proof; they cannot be waved through.

### 3.5 Proof stages and implementation gates
SPEC-14 uses P0–P10; SPEC-15 uses G1–G10. They are compatible but differently grouped. Use P-stage IDs as proof execution identifiers and G-stage IDs as implementation milestone acceptance gates. In broad terms: P0/P1 requirements and design; P2 source creation; P3/P4 build and runtime; P5 tests; P6/P7 diagnosis and repair; P8 rebuild/regression; P9 export/re-import; P10 independent verification. Cross-reference them in run evidence to avoid double-counting.

## 4. Traceability and evidence gaps

The current traceability matrix is an initial map, not an execution-ready coverage report. Before implementation approval:
1. Assign stable test IDs to every in-scope FR, SEC and NFR requirement.
2. Map each test to design component, ADR, threat/risk, proof stage and exact evidence record.
3. Define negative tests and the prohibited side effect each must demonstrate did not occur.
4. Bind test data, environment, toolchain, source revision and artifact identity to each run.
5. Report uncovered, deferred and blocked requirements separately; generic scanner execution is not coverage.
6. Define acceptance severity and the authorised owner for any exception.

SPEC-07 and SPEC-12 remain drafts until links and measurable thresholds are completed. SPEC-18 captures many still-unknown run-sheet fields.

## 5. Decision and evidence dependencies

Minimum dependency order for the first proof:
1. Review and approve the reference project brief and bounded requirements (D-021).
2. Select and approve proof environment and trust-zone design (D-022).
3. Evidence worker isolation, dependency egress, preview isolation and source conflict/recovery for the chosen environment (ADR-005–008 as applicable).
4. Fix or safely defer durable-state/storage choices required by the proof (ADR-004).
5. Select compatible toolchain/provider choices only to the extent the approved proof needs them (ADR-003/009 and D-012).
6. Set and enforce numerical ceilings (D-023).
7. Name the independent verifier and agree the independence/evidence model (D-024).
8. Complete requirements-to-tests/evidence mapping and the run sheet.
9. Record residual risks, scope, protected paths, allowed operations and separate action gates.
10. Obtain explicit user approval of the exact baseline and bounded proof scope.

This is a planning dependency, not permission to run prototypes or incur commitments.

## 6. No-go conditions

Do not begin application implementation or proof execution while any of these apply:
- No explicit user approval of the reviewed implementation baseline and bounded scope.
- Reference project, proof environment or verifier is not approved/recorded.
- Worker or preview isolation is unproven for intended untrusted execution.
- Dependency/network policy is undefined or unenforceable.
- Numerical resource, repair, time and spend limits are missing.
- Cancellation, revocation, cleanup or evidence integrity cannot be demonstrated.
- Critical/high residual security risk lacks an authorised disposition.
- Required credentials, external services or spend lack separate approval.

## 7. Review conclusion and next actions

The specifications are directionally coherent, but the planning package is not implementation-ready. The most important remaining work is to complete the requirements/decision/test crosswalk, resolve or safely defer applicable ADRs and D-021–D-024, set numerical proof limits, evidence the worker/preview boundaries, select an independent verifier, and assemble a concise approval pack.

No application source has been changed and no build or proof execution has been started by this review. This review itself grants no authority.