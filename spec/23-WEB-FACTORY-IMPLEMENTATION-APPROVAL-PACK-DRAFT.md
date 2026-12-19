# Forge OS — Web Factory Implementation Approval Pack (Draft)
**Status:** Draft — NOT READY FOR IMPLEMENTATION APPROVAL  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-15–SPEC-32.

## 1. Purpose and authority
This is the consolidated review surface for the first bounded Web Factory vertical slice. It does not authorise source-code changes, builds, untrusted code execution, external services, credentials, spending, production access or deployment.

## 2. Product outcome
Forge OS must demonstrate a real software-production workflow, not merely generate source text: idea → versioned requirements and acceptance criteria → design/plan → controlled source changes → real isolated build → constrained runtime preview → requirement-linked tests → seeded defect diagnosis → bounded repair → rebuild/regression retest → export → clean re-import → independent verification.

Platform sequence remains Web Factory first, Android Factory second, Desktop Factory third. Android/desktop toolchains and installable-package claims are excluded from this proof.

## 3. Proposed bounded scope
**Included:** one greenfield responsive web reference application; project and requirements records; reviewable design/task plan; immutable source baseline/diffs and conflict detection; durable orchestration/checkpoints/cancellation/resume/idempotency; deterministic external policy/approval enforcement; disposable isolated build workers; separate constrained preview; real pinned-toolchain build; runtime and critical-journey checks; one seeded defect and bounded repair; rebuild/regression; artifact manifest/digests/provenance; audit/evidence; export and clean re-import; minimal operations and safe stop; synthetic data only.

**Candidate reference app (not approved):** Forge Board, defined in SPEC-31 as a single-user responsive project/task web application with synthetic persistent state, project/task create/edit/complete, search/filter, validation/error states and versioned application-data transfer. SPEC-31 is a proposed brief only; D-021 remains Open.

**Excluded:** Android/desktop implementation and packaging; public deployment/publication; production data; paid infrastructure/accounts without separate approval; real credentials; external integrations unless separately approved; billing/enterprise SSO/production SLOs; arbitrary framework claims; unbounded autonomy/retries; silent policy self-modification.

## 4. Recommended logical architecture
- **Control plane:** modular monolith for projects, requirements, planning, policy, approvals, orchestration and audit.
- **Execution plane:** disposable least-privilege workers isolated from control plane and other jobs.
- **Preview plane:** separate constrained runtime/origin, explicit network restrictions and short lifetime.
- **Artifact/evidence plane:** digest-verified source snapshots, outputs, manifests, logs and test evidence.
- **Policy boundary:** deterministic external enforcement, default deny; approvals bound to action, target, scope and expiry.
- **Orchestration:** durable state machine, idempotency, checkpoints, bounded retries, cancellation and crash reconciliation.

These are logical recommendations, not accepted technology/provider choices. Avoid premature microservices unless prototype evidence justifies them.

## 5. Delegated routine engineering
After explicit approval of the exact bounded baseline, routine compatible choices—framework, libraries, component patterns, task ordering and test tooling—may be made autonomously within scope and recorded with rationale. No repeated approval is needed for routine in-scope choices.

Separate approval remains mandatory for scope expansion, spend beyond an approved cap, credentials/permission expansion, production data, destructive or irreversible actions, weakening controls, legal/privacy commitments, deployment or publication.

## 6. Mandatory proof gates
1. Demonstrate worker isolation in the actual proof environment.
2. Demonstrate dependency egress policy, including blocked unapproved egress.
3. Demonstrate preview isolation from private networks, control plane and other previews.
4. Test server-side authorization and project isolation.
5. Test secret handling with synthetic canaries only.
6. Demonstrate deterministic approval, quota, cancellation and safe-stop enforcement.
7. Bind build/runtime/test/repair/artifact evidence to exact source revisions and digests.
8. Verify evidence integrity, recovery and clean export/import.
9. Obtain independent review of the evidence chain; builder cannot self-approve high-risk exceptions.
10. Provide executable tests and evidence for every in-scope FR, mandatory SEC control and selected NFR.

A design description is not a substitute for live boundary tests.

## 7. User-owned decisions still open
| Decision | State | Required resolution |
|---|---|---|
| D-013 autonomy policy | Open | Approve graduated autonomy and action-specific approval matrix. |
| D-021 reference project | Open | Review and explicitly approve or amend SPEC-31, including scope, journeys, synthetic data, browser/accessibility target and acceptance criteria. |
| D-022 proof environment | Open | Approve only after isolation/network/preview/cleanup evidence; no assumed provider, account or spend. |
| D-023 numerical limits | Open | Set wall-clock, CPU/memory/disk, concurrency, egress, repair attempts/files, preview TTL, retention and spend caps plus enforcement points. |
| D-024 independent verifier | Open | Name verifier, independence boundary, evidence access and review criteria. |
| Relevant ADRs | Not frozen | Evidence-backed accepted/rejected/deferred status, especially worker isolation, egress, preview, source versioning, identity, secrets and provider boundary. |

Other product, legal, commercial, jurisdiction, tenant, support and hosting decisions remain in SPEC-11. Deferrals require owner, trigger, consequence and safe decision point.

## 8. Traceability and test readiness
- SPEC-20 maps FR-001–FR-026 and SEC-001–SEC-017 to planned tests/dispositions.
- SPEC-21 reserves stable functional, security and NFR test identifiers.
- SPEC-22 records identifier-level coverage and in-scope/conditional/excluded/deferred/later dispositions.
- SPEC-24 defines the common execution/evidence protocol and separate procedure steps for each security test ID; approved environment, fixtures and review remain open.
- SPEC-25 provides detailed procedure outlines for FR-001 ownership/lifecycle, FR-004 source revision/conflict/rollback, FR-023 visual/interaction design traceability and all eight NFR IDs. Canonical test IDs remain T-FR013-01 for FR-013 accessibility/responsiveness and T-FR023-01 for FR-023 visual/interaction design, matching SPEC-21.
- SPEC-26 assigns proposed accountable roles, triggers and completion evidence to remaining readiness gaps and proof decisions.
- SPEC-27 maps all 63 reserved test IDs to procedure sources, minimum evidence and readiness constraints.
- SPEC-28 maps P0–P10 proof stages to G1–G10 implementation gates without conflating their meanings.
- SPEC-29 provides decision-ready options and dependency order for D-013 and D-021–D-024; all remain user-owned and Open.
- SPEC-30 reviews ADR-001–ADR-014, identifies mandatory evidence blockers and safe deferrals, and sequences architecture decisions; no ADR is accepted.
- SPEC-31 defines the Forge Board candidate reference-application brief, proposed journeys, fixtures and acceptance assertions; it is not approved and creates no implementation authority.
- SPEC-32 defines 16 separate application-level test cases for Forge Board. They complement, but do not replace or merge with, the 63 factory-level test IDs in SPEC-21; all application cases remain Draft and unexecuted.
- All factory-level and application-level tests remain planned; none is Ready for execution. SPEC-21/SPEC-27 cover factory tests; SPEC-32 covers the candidate application's own behaviour. Exact fixtures, deterministic steps, measurable criteria, approved evidence destination and reviewers remain incomplete.
- Performance, cost, recovery, accessibility, compatibility, operations, portability and privacy thresholds must be evidence-based.
- FR-001, FR-004, FR-023 and the NFR cases now have substantially more detailed procedures. Remaining work is to bind all cases to the approved brief, deterministic fixtures, exact acceptance criteria, evidence destination and reviewer; security cases likewise require approved environment-specific fixtures and independent review.
- Deferred requirements remain visible in complete-product coverage reporting.

## 9. Conditions before implementation approval
This pack is not ready for approval until D-013 and D-021–D-024 are resolved or safely deferred; the reference brief and exact in-scope subset are agreed; relevant ADRs are evidenced and status-recorded; worker/egress/preview boundaries have credible proof; numerical limits and enforcement points are specified; independent verification is arranged; and the final baseline names exact repository/branch, permitted paths/actions, acceptance gates, test/evidence destinations, stop conditions and review trigger.

Only explicit user approval of that exact bounded baseline can authorise implementation. AUTO, document creation or a general desire to continue does not imply approval.

## 10. Honest status and next action
Identifier-level FR/SEC/NFR coverage and a consolidated approval-pack draft exist. No application source code has been changed, no build or untrusted execution has occurred, no test has been executed, no ADR is accepted by this pack, and no proof result or security assurance is claimed.

Next: complete case-level criteria/fixtures and evidence-store decisions, resolve D-013 and D-021–D-024, obtain environment boundary evidence and independent-verifier arrangements, then revise this pack to review-ready status.
