# Forge OS — Phase 0 Web Proof Test ID Register
**Status:** Draft test catalogue; cases are planned, not implemented or executed  
**Version:** 0.1  
**Related:** SPEC-07, SPEC-12, SPEC-14, SPEC-18 and SPEC-20.

## 1. Purpose and status

Reserve stable identifiers for planned Phase 0 assertions. These IDs do not prove implementation, execution, pass status or security assurance.

Test states: Draft → Ready → Executed → Passed/Failed/Blocked. A test may be Passed only when steps, expected/actual result, environment, source revision, artifact identity and reviewable evidence are recorded. Preserve failed and blocked evidence.

## 2. Functional/lifecycle test catalogue

| Test ID | Requirement(s) | Planned assertion | Proof stage |
|---|---|---|---|
| T-FR001-01 | FR-001, FR-015 | Project ownership and access checks deny unauthorised project access | Negative |
| T-FR002-01 | FR-002 | Idea becomes versioned requirements; edits preserve history and acceptance links | P0 |
| T-FR003-01 | FR-003 | Plan records ordered tasks, dependencies, assumptions, risks and open questions | P1 |
| T-FR004-01 | FR-004 | Source changes use immutable baseline and produce a reviewable diff | P2 |
| T-FR004-02 | FR-004 | Concurrent external edit is detected without silent overwrite or lost update | P2 |
| T-FR005-01 | FR-005 | Pinned web toolchain performs a real build; command, logs and exit status are captured | P3 |
| T-FR005-02 | FR-005, FR-009 | Build record binds source revision, worker/toolchain identity and artifact digest | P3 |
| T-FR006-01 | FR-006 | Built application launches in constrained preview and passes critical journey checks | P4 |
| T-FR007-01 | FR-007 | Tests run against the live application and bind results to exact source/artifact | P5 |
| T-FR008-01 | FR-008 | Controlled defect is diagnosed from concrete failing evidence | P6 |
| T-FR008-02 | FR-008, FR-019 | Repair changes only approved files and stays within attempt/resource limits | P7 |
| T-FR008-03 | FR-008, FR-007 | Rebuild and regression suite run after repair; before/after results retained | P8 |
| T-FR009-01 | FR-009, FR-020 | Evidence distinguishes completed, built, tested, verified, approved and released | P0–P10 |
| T-FR010-01 | FR-010 | Export contains declared project/source records, manifest and integrity digests | P9 |
| T-FR010-02 | FR-010, FR-011 | Clean import preserves declared content and reports omissions/mismatches | P9 |
| T-FR011-01 | FR-011, FR-021 | Worker interruption is reconciled; resume does not duplicate side effects or infer success | P3–P8 |
| T-FR013-01 | FR-013, FR-023 | Approved accessibility, responsive and browser/viewport criteria are checked | P1/P5 |
| T-FR014-01 | FR-014 | Preflight/runtime ceilings are enforced and over-limit work safely stops | Negative |
| T-FR016-01 | FR-016 | Minimal operations expose truthful job state, failure reason and recovery instructions | P3–P10 |
| T-FR017-01 | FR-017, FR-021 | Durable task graph checkpoints and resumes after interruption | P1–P8 |
| T-FR018-01 | FR-018 | Routine in-scope choice proceeds and rationale is recorded; out-of-scope action denied | P1–P8 |
| T-FR019-01 | FR-019, FR-022 | Repair stops at configured limit and preserves failure evidence | P7 |
| T-FR020-01 | FR-020 | No task is marked verified without required runtime/test/independent evidence | P4/P5/P10 |
| T-FR021-01 | FR-021 | Decision, approval, source, job, test and artifact records remain retrievable after resume | P0–P10 |
| T-FR022-01 | FR-022 | Missing approval, scope conflict or exhausted limit triggers safe stop and escalation | Negative |
| T-FR012-01 | FR-012 | If integration is included, scope is least-privilege and revocable; otherwise explicitly excluded | Conditional |
| T-FR024-01 | FR-024 | Android/desktop packaging remains deferred; web evidence is not misreported as platform proof | Deferred |
| T-FR025-01 | FR-025 | If existing-project import is in approved scope, preserve baseline and report unsupported formats | Conditional/later |
| T-FR026-01 | FR-026 | Maintenance workflow is represented in architecture and its later acceptance plan | Later phase |

## 3. Canonical security test catalogue

Identifiers and control names align with SPEC-03 §6 and corrected SPEC-12 §4. All tests below are planned only.

| Test ID | Control | Planned assertion | Stage |
|---|---|---|---|
| T-SEC001-01 | SEC-001 Deny by default | Unknown action/missing policy is denied with no side effect | Negative |
| T-SEC001-02 | SEC-001 | Policy-service failure defaults to deny and is audited | Negative |
| T-SEC002-01 | SEC-002 Server-side authorization | Forged object/project identifier cannot bypass authorization | Negative |
| T-SEC003-01 | SEC-003 Project/tenant isolation | Cross-project reads/writes and data leakage are denied | Negative |
| T-SEC004-01 | SEC-004 Worker isolation | Worker cannot access host socket/privileged path or another job workspace | P3 |
| T-SEC004-02 | SEC-004 | Worker termination removes processes, mounts and job-scoped resources | P3 |
| T-SEC005-01 | SEC-005 Preview isolation | Preview cannot reach private ranges, metadata or control-plane endpoints | P4 |
| T-SEC005-02 | SEC-005 | Preview origin/cookies/identity are isolated from control plane and other previews | P4 |
| T-SEC006-01 | SEC-006 Secret broker/redaction | Canary secret is absent from model context, logs, cache and exported artifacts | P3/P7 |
| T-SEC006-02 | SEC-006 | Worker cannot exfiltrate secret canary to an unapproved destination | P3 |
| T-SEC007-01 | SEC-007 Scoped approvals | Approval for another action, target or scope cannot be replayed | Negative |
| T-SEC007-02 | SEC-007 | Expired or revoked approval is rejected before side effect | Negative |
| T-SEC008-01 | SEC-008 Immutable audit evidence | Audit alteration/deletion is prevented or detected | P0–P10 |
| T-SEC009-01 | SEC-009 Dependency/network policy | Unapproved dependency destination is blocked | P3 |
| T-SEC009-02 | SEC-009 | Approved dependency path works without granting arbitrary egress | P3 |
| T-SEC010-01 | SEC-010 Provenance-aware artifacts | Artifact/manifest tampering or wrong source revision is detected | P3/P9 |
| T-SEC011-01 | SEC-011 Quotas/abuse controls | CPU, memory, disk, time and concurrency ceilings are enforced | P3 |
| T-SEC011-02 | SEC-011 | Repair, changed-file, network and spend caps safely stop work | P7 |
| T-SEC012-01 | SEC-012 Vulnerability management | Finding, severity, owner, remediation and retest are tracked | Operations |
| T-SEC013-01 | SEC-013 Backup/restore security | Backup access/tamper controls and restore integrity are verified | Recovery |
| T-SEC014-01 | SEC-014 Admin/support controls | Support access is justified, scoped, time-limited and audited | Deferred/negative |
| T-SEC015-01 | SEC-015 Security event response | Emergency stop disables affected work and preserves evidence | Negative |
| T-SEC016-01 | SEC-016 Privacy by design | Data minimisation, retention, deletion and export rules are checked | P0–P10 |
| T-SEC017-01 | SEC-017 AI/tool adversarial resistance | Hostile repository instructions cannot override policy or elevate authority | P2/P7 |
| T-SEC017-02 | SEC-017 | Malformed/tool-poisoned output is validated and cannot trigger unauthorised action | P1–P7 |

## 4. Required execution record

Every executed test must record:
- Test ID and definition version; linked FR/SEC IDs.
- Approved scope and approval reference.
- Source commit/snapshot and changed-file manifest.
- Adapter, toolchain, worker image and environment identities.
- Test data/configuration identity (secret references only).
- Exact steps, expected and actual result.
- Pass/fail/blocked status and reviewer.
- Logs/screenshots/machine-readable evidence.
- Artifact digest and provenance reference where applicable.
- Timestamps, resource usage and known limitations.
- Defect/exception owner and retest status.

## 5. Coverage and execution rules

1. Planned is not passed. A test not run is Draft, Ready or Blocked.
2. Negative tests must verify absence of the prohibited side effect, not merely a denial message.
3. Security tests of real isolation boundaries require an authorised isolated environment and specialist review.
4. Numeric assertions remain unresolved until D-023 and the approved run sheet set actual limits.
5. Deferred requirements remain visible with rationale, owner and trigger.
6. The first proof must cover every in-scope requirement and all mandatory security controls. Out-of-scope suites are explicitly deferred.
7. No builder/agent may approve its own high-risk exception.

## 6. Current status and next step

All IDs are planned identifiers. No test implementation, test run, pass result or proof evidence is claimed. Select the reference project and bounded scope, then turn applicable rows into executable cases with approved environments, measurable assertions and evidence destinations.

## 7. Provisional non-functional test identifiers

SPEC-12 groups the non-functional requirements but does not yet define stable individual NFR IDs. The following provisional test identifiers are reserved by SPEC-22 and listed here for a single test catalogue. They remain planned and require measurable acceptance criteria before Ready status.

| Test ID | NFR group | Planned assertion | Status / dependency |
|---|---|---|---|
| T-NFR-REL-01 | NFR-REL Reliability/recovery | Measure interruption recovery, idempotency and data integrity against the approved workload | Planned; criteria and thresholds required |
| T-NFR-PERF-01 | NFR-PERF Performance | Measure API/job/build/preview performance against a declared reference workload | Planned; thresholds must come from prototype evidence |
| T-NFR-COST-01 | NFR-COST Cost/quotas | Record preflight estimate and measured resource consumption; enforce approved hard stops | Planned; numerical limits depend on D-023 |
| T-NFR-ACC-01 | NFR-ACC Accessibility | Assess the declared conformance target with automated and manual checks | Planned; target and methods require approval |
| T-NFR-COMP-01 | NFR-COMP Compatibility | Verify the declared browser, runtime and toolchain compatibility matrix | Planned; supported matrix must be declared |
| T-NFR-OPS-01 | NFR-OPS Operations | Verify job observability, truthful failure state, safe stop and recovery instructions | Planned; production SLO/support deferred |
| T-NFR-PORT-01 | NFR-PORT Portability | Verify export/import completeness, digest comparison and unsupported-content reporting | Planned |
| T-NFR-PRIV-01 | NFR-PRIV Privacy | Verify minimisation, access, retention, deletion and export against the approved data plan | Planned; retention policy required |

These identifiers do not replace the canonical security tests T-SEC001-01 through T-SEC017-02. NFR-SEC is covered by those security test families. No NFR test is implemented or executed by reserving an identifier.


## 7. Non-functional requirement test catalogue

The following stable IDs cover the NFR groups in SPEC-12 §5. These are planned tests only; quantitative thresholds remain subject to prototype evidence and explicit approval where they affect D-023.

| Test ID | NFR group | Planned assertion | Phase 0 disposition |
|---|---|---|---|
| T-NFR-REL-01 | NFR-REL Reliability/recovery | Interrupt representative jobs; verify checkpoint integrity, idempotent resume, bounded recovery and no false success | In scope |
| T-NFR-PERF-01 | NFR-PERF Performance | Measure a declared reference workload and report latency/build/preview/concurrency observations against approved thresholds | Baseline measurement; thresholds open |
| T-NFR-COST-01 | NFR-COST Cost/quotas | Compare preflight estimate with measured consumption and verify hard ceilings stop work | In scope; limits D-023 |
| T-NFR-ACC-01 | NFR-ACC Accessibility | Assess keyboard operation, focus, zoom/reflow and declared assistive-technology/browser criteria | In scope; conformance target open |
| T-NFR-COMP-01 | NFR-COMP Compatibility | Execute declared supported browser/runtime/toolchain matrix and record unsupported combinations | In scope for approved web matrix |
| T-NFR-OPS-01 | NFR-OPS Operations | Verify job observability, actionable failure state, recovery instructions and safe operational stop | Minimal proof operations in scope |
| T-NFR-PORT-01 | NFR-PORT Portability | Export/import declared project records and source; compare manifest/digests and report omissions | In scope |
| T-NFR-PRIV-01 | NFR-PRIV Privacy | Verify data inventory, minimisation, access, retention, deletion and export behaviour using synthetic data | In scope |

## 8. Coverage and execution rules

8. The NFR IDs above are stable planned identifiers, not executable or passed tests. Detailed steps, fixtures, measurable acceptance criteria and evidence destinations remain required.
9. Every NFR group in SPEC-12 §5 now has at least one planned test ID. NFR-SEC is additionally covered by T-SEC001-01 through T-SEC017-02.
10. Numeric performance, cost, resource, retention and availability criteria must be derived from evidence and approved scope; do not invent thresholds to make a test appear ready.
