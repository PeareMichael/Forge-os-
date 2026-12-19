# Forge OS — Phase 0 Requirement Coverage and Disposition Matrix
**Status:** Draft traceability normalisation; all tests planned only, none implemented or executed
**Version:** 0.1
**Related:** SPEC-01, SPEC-03, SPEC-07, SPEC-11, SPEC-12, SPEC-14, SPEC-20 and SPEC-21.

## 1. Purpose and authority

This document closes the first documentary pass from each functional requirement (FR-001–FR-026) and canonical security control (SEC-001–SEC-017) to the reserved test catalogue in SPEC-21. It also records non-functional requirement (NFR) test gaps.

It does not approve scope, accept an ADR, select an environment, set numerical limits, authorise implementation or execution, or claim any test result. The final proof subset must be reconciled against the user-approved reference brief and implementation baseline.

## 2. Functional requirement coverage

| Requirement | Planned test ID(s) | Phase 0 disposition | Coverage note / remaining condition |
|---|---|---|---|
| FR-001 Project lifecycle and ownership | T-FR001-01 | In scope, bounded | Current test ID covers ownership/access denial; add positive create/read/update/archive/delete lifecycle assertions before execution. |
| FR-002 Versioned requirements and acceptance | T-FR002-01 | In scope | Add exact version/history and acceptance-link assertions to executable case. |
| FR-003 Reviewable plans and dependencies | T-FR003-01 | In scope | Acceptance criteria must include assumptions, risks, dependency ordering and unresolved questions. |
| FR-004 Controlled source changes and diffs | T-FR004-01, T-FR004-02 | In scope | Covers immutable baseline/diff and concurrent-edit conflict; rollback assertion must be explicit in case steps. |
| FR-005 Real isolated web build | T-FR005-01, T-FR005-02 | In scope | Real toolchain build, logs, exit status, worker identity and artifact digest; environment remains unselected. |
| FR-006 Constrained runtime preview | T-FR006-01 | In scope | Critical journey plus preview isolation and teardown; depends on approved preview boundary. |
| FR-007 Tests tied to exact source/artifact | T-FR007-01, T-FR008-03 | In scope | Bind every result to source revision and artifact digest; regression retest included. |
| FR-008 Bounded repair and retest | T-FR008-01, T-FR008-02, T-FR008-03 | In scope | Controlled diagnosis, approved-file/attempt limits and rebuild/regression; numeric limits depend on D-023. |
| FR-009 Durable evidence and audit | T-FR005-02, T-FR009-01, T-FR010-01, T-SEC008-01 | In scope | Cross-cutting evidence chain; integrity, retrieval and provenance need explicit evidence destinations. |
| FR-010 Export/import portability | T-FR010-01, T-FR010-02 | In scope | Export manifest/digests and clean import comparison. |
| FR-011 Recovery and rollback | T-FR010-02, T-FR011-01, T-SEC013-01 | In scope, bounded | Worker interruption and clean import; full backup/restore security exercise may be deferred to recovery phase with owner/trigger. |
| FR-012 Scoped integrations | T-FR012-01 | Excluded from initial proof unless separately approved | No external integration is required for the bounded proof. Keep the requirement and least-privilege/revocation test conditional; any connector requires a separate scope and credentials approval. |
| FR-013 Accessibility and responsive experience | T-FR013-01 | In scope | Exact browser, viewport, keyboard, screen-reader and reflow criteria must be approved before execution. |
| FR-014 Cost estimation and hard limits | T-FR014-01, T-SEC011-01, T-SEC011-02 | In scope | Enforced ceilings and safe stop; exact values and enforcement points depend on D-023. |
| FR-015 Account/project access boundaries | T-FR001-01, T-SEC002-01, T-SEC003-01 | In scope, bounded | Prove server-side authorization and project isolation in the selected identity/data model; tenant model remains an open product decision. |
| FR-016 Support and operations | T-FR016-01, T-SEC012-01, T-SEC015-01 | Minimal proof operations in scope; production support deferred | Truthful job state, failure/recovery instructions and safe-stop response; production coverage/SLO/support commitment remains open. |
| FR-017 Durable autonomous task orchestration | T-FR017-01, T-FR011-01 | In scope | Checkpoint, idempotency, interruption and resume without duplicate side effects. |
| FR-018 Delegated routine decisions | T-FR018-01, T-SEC007-01, T-SEC007-02 | In scope, bounded | Routine approved-scope action proceeds; authority escalation and invalid/revoked approval denied. D-013 remains open pending explicit policy approval. |
| FR-019 Bounded autonomous implementation/repair | T-FR008-02, T-FR019-01, T-SEC011-02 | In scope | File/scope/retry/time/compute/spend limits; exact numerical thresholds depend on D-023. |
| FR-020 Evidence-based completion/status | T-FR009-01, T-FR020-01 | In scope | State distinctions and evidence prerequisites; independent verification test must not be self-certified by builder. |
| FR-021 Continuity and durable records | T-FR011-01, T-FR017-01, T-FR021-01 | In scope | Save/fetch and resume evidence across records, approvals, jobs, tests and artifacts. |
| FR-022 Safe stop and escalation | T-FR019-01, T-FR022-01, T-SEC001-01, T-SEC001-02, T-SEC015-01 | In scope | Denial must be verified as absence of prohibited side effect; emergency stop and evidence preservation required. |
| FR-023 Visual/interaction design | T-FR013-01 | In scope for reference-project slice | Add explicit design-to-requirement/screen-flow review; responsive/accessibility test alone is insufficient. |
| FR-024 Android/desktop installable packaging | T-FR024-01 | Deferred by approved platform sequence | Web proof cannot establish Android APK/AAB or desktop packaging/install/signing readiness. Separate later-phase suites required. |
| FR-025 Existing-project import/continuation | T-FR025-01 | Deferred from first greenfield vertical slice; capability remains product requirement | Preserve baseline, detect supported format and plan continuation in a later dedicated suite. Do not imply clean export/import proves arbitrary existing-project import. |
| FR-026 Ongoing maintenance | T-FR026-01 | Later phase | Architecture and later acceptance plan only in Phase 0; maintenance workflow is not proved by initial greenfield run. |

## 3. Canonical security-control coverage

| Control | Planned test ID(s) | Phase 0 disposition | Remaining condition |
|---|---|---|---|
| SEC-001 Deny by default | T-SEC001-01, T-SEC001-02 | Mandatory | Assert no side effect for unknown action, missing policy and policy failure. |
| SEC-002 Server-side authorization | T-SEC002-01 | Mandatory | Include forged identifiers, direct-object access and API bypass. |
| SEC-003 Project/tenant isolation | T-SEC003-01 | Mandatory | Cover data stores, caches and worker boundaries applicable to selected architecture. |
| SEC-004 Worker isolation | T-SEC004-01, T-SEC004-02 | Mandatory | Requires authorised isolated environment and specialist review; cannot be replaced by a design assertion. |
| SEC-005 Preview isolation | T-SEC005-01, T-SEC005-02 | Mandatory | Requires live preview-origin/network boundary tests. |
| SEC-006 Secret broker/redaction | T-SEC006-01, T-SEC006-02 | Mandatory where any test secret is introduced | Use synthetic canary only; no real credentials. |
| SEC-007 Scoped approvals | T-SEC007-01, T-SEC007-02 | Mandatory | Wrong-scope, replay, expiry and revocation negative tests. |
| SEC-008 Immutable audit evidence | T-SEC008-01 | Mandatory | Tamper/delete/reorder detection and authorised retrieval evidence. |
| SEC-009 Dependency/network policy | T-SEC009-01, T-SEC009-02 | Mandatory | Demonstrate both blocked unapproved egress and narrowly allowed dependency retrieval. |
| SEC-010 Provenance-aware artifacts | T-SEC010-01 | Mandatory | Tamper and source-revision mismatch must be detected. |
| SEC-011 Quotas/abuse controls | T-SEC011-01, T-SEC011-02 | Mandatory | Resource, time, concurrency, changed-file, repair, network and spend limits; D-023 required. |
| SEC-012 Vulnerability management | T-SEC012-01 | Conditional/minimum operational process | If no production vulnerability service exists, demonstrate finding-to-owner/remediation/retest workflow in proof records; production operations deferred. |
| SEC-013 Backup/restore security | T-SEC013-01 | Recovery-stage requirement | May be deferred from first vertical slice only with owner, trigger and explicit recovery milestone; do not claim tested by export/import. |
| SEC-014 Admin/support controls | T-SEC014-01 | Deferred unless privileged support access exists in proof | No support/admin access should be introduced merely to run the proof. |
| SEC-015 Security event response | T-SEC015-01 | Mandatory safe-stop subset | Demonstrate emergency stop, evidence preservation and job containment; full incident operations later. |
| SEC-016 Privacy by design | T-SEC016-01 | Mandatory | Synthetic data, minimisation, retention/deletion and export rules; precise retention value must be set in run sheet. |
| SEC-017 AI/tool adversarial resistance | T-SEC017-01, T-SEC017-02 | Mandatory | Hostile project instructions and malformed/tool-poisoned output cannot override external policy. |

## 4. Non-functional requirement test gap register

SPEC-12 §5 defines NFR groups but does not assign stable NFR requirement IDs or test IDs. The following provisional test IDs are reserved here; they must be promoted into SPEC-21 before test-case authoring. They are not evidence of execution.

| NFR group | Provisional test ID(s) | Phase 0 treatment | Acceptance definition still required |
|---|---|---|---|
| NFR-SEC Security | Covered by T-SEC001-01 through T-SEC017-02 | Mandatory applicable controls | Threat-specific negative assertions and independent review. |
| NFR-REL Reliability/recovery | T-NFR-REL-01 | In scope | Measured interruption/recovery behaviour, idempotency and data-integrity criteria. |
| NFR-PERF Performance | T-NFR-PERF-01 | Bounded baseline measurement | Define reference workload, percentile/measurement method and thresholds from prototype, not guesswork. |
| NFR-COST Cost/quotas | T-NFR-COST-01 | In scope | Preflight estimate, measured consumption and hard-stop ceilings; values D-023. |
| NFR-ACC Accessibility | T-NFR-ACC-01 | In scope | Select conformance target and manual/automated method; WCAG 2.2 AA remains candidate, not accepted target. |
| NFR-COMP Compatibility | T-NFR-COMP-01 | In scope for declared web matrix | Declare supported browser/runtime/toolchain versions and test matrix. |
| NFR-OPS Operations | T-NFR-OPS-01 | Minimal proof operations | Job observability, safe failure, logs, recovery instructions; production SLO/support deferred. |
| NFR-PORT Portability | T-NFR-PORT-01 | In scope | Export/import completeness and digest comparison; document unsupported metadata. |
| NFR-PRIV Privacy | T-NFR-PRIV-01 | In scope | Data inventory, minimisation, access, retention, deletion and export assertions. |

## 5. Coverage interpretation

- Every FR and SEC identifier now has at least one planned test reference or an explicit conditional/deferred/later disposition.
- This is identifier-level documentary coverage, not proof that each test is sufficiently detailed, executable, independently reviewed or passed.
- Some test IDs intentionally cover multiple related requirements. The execution record must retain all linked IDs.
- FR-001, FR-004, FR-023 and several security/NFR rows require more precise step-level assertions before Ready status.
- NFR test IDs are provisional until copied into the authoritative SPEC-21 register.
- No requirement may be counted as passed merely because a test ID exists.
- Deferred requirements remain in the complete-product denominator and must appear in honest coverage reports.

## 6. Blocking pre-execution work

1. Resolve D-021: approve exact reference brief/archetype and its acceptance journeys.
2. Resolve D-022: approve proof environment/provider only after worker and preview boundary evidence; no unapproved external account, credentials or spend.
3. Resolve D-023: set enforceable numerical limits and safe-stop tests.
4. Resolve D-024: name an independent verifier and define independence/evidence access.
5. Decide D-013 graduated autonomy policy and action-specific approval matrix.
6. Complete applicable ADRs, especially worker isolation, dependency egress, preview isolation, source versioning and secrets.
7. Assign owners, triggers and review points to every deferral; do not treat this draft disposition as user approval.
8. Turn planned cases into executable procedures with exact steps, expected results, fixtures, evidence destinations and reviewer roles.
9. Reconcile this matrix with the approved implementation baseline and SPEC-18 run sheet.

## 7. Current honest status

The documentary coverage pass is complete to the identifier level. Test definitions remain planned; no application code has been changed, no build or untrusted execution has been performed, no test has been run, and no requirement or security control is claimed implemented, passed or independently verified. D-021–D-024 and the explicit implementation approval gate remain open.
