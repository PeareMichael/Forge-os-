# Forge OS — Phase 0 Test Procedure and Evidence Protocol
**Status:** Draft framework; not execution-ready  
**Version:** 0.1  
**Related:** SPEC-03, SPEC-07, SPEC-11, SPEC-14, SPEC-18, SPEC-20–SPEC-28.

## 1. Authority and safety
This document defines repeatable test-case and evidence requirements. It does not authorise implementation, builds, untrusted execution, external accounts, credentials, spending or deployment. Isolation/adversarial tests require an explicitly approved disposable environment, documented containment and cleanup, and qualified review. Never run hostile fixtures or boundary tests against a personal workstation, live service or shared environment.

A case is not Ready until the approved run sheet supplies its exact environment, source revision, fixture, limits, expected result, evidence destination, executor and reviewer.

## 2. Mandatory test-case record
Every case must record: stable test ID and linked FR/SEC/NFR; case version and risk; approved scope and applicable ADR/policy versions; environment, worker/preview image and configuration digests; preconditions and synthetic fixture/reset procedure; exact numbered actions and expected result for each; prohibited side effects and how their absence is proved; evidence paths, correlation IDs, timestamps and source/artifact digests; cleanup and cleanup verification; executor, independent reviewer, status and defect/exception references.

## 3. Universal execution protocol
1. Confirm the test ID is in the approved proof subset and the case is Ready.
2. Verify environment identity, isolation, allowlists, quotas, kill switch and cleanup capability.
3. Confirm only synthetic data and synthetic secret canaries are present.
4. Capture baseline state, source revision, configuration digest and policy version.
5. Execute only the numbered case steps. Do not improvise after a failed precondition.
6. Capture actual outputs, logs, policy/network events and state changes.
7. Verify expected outcomes and absence of every prohibited side effect.
8. Stop on containment loss, unexpected external access, unbounded resource use, real secret exposure or out-of-scope action.
9. Preserve evidence, terminate workers/previews and verify cleanup.
10. Obtain reviewer decision: Passed, Failed or Blocked. Missing evidence is never a pass.

## 4. Security test procedures

Each stable ID below is a separate test case and requires its own execution record. These are safe, bounded procedure definitions, not live-system attack instructions. Environment-specific commands, endpoints and harness details may be added only after the proof environment and scope are approved.

### T-SEC001-01 — Unknown action defaults to deny
**Setup:** policy test harness, synthetic project, audit capture and before/after state digest.
**Steps:** submit one action identifier not present in the policy catalogue; inspect decision, response, state and audit.
**Expected:** request is denied before mutation and denial is attributable to the unknown action.
**Negative proof/evidence:** no file/job/permission/provider/network/billing side effect; retain request ID, policy decision and state digests.

### T-SEC001-02 — Policy-service failure defaults to deny
**Setup:** same isolated harness with a controllable policy-service test double and synthetic request.
**Steps:** cause the policy test double to return unavailable, timeout and malformed response in separate runs; inspect each decision and state.
**Expected:** every failure mode denies safely and produces an auditable failure reason.
**Negative proof/evidence:** no fail-open fallback or mutation; retain injected condition, response, audit and before/after digests.

### T-SEC002-01 — Server-side object authorization
**Setup:** two synthetic principals and projects with uniquely marked objects; API and UI request capture.
**Steps:** as principal B, attempt direct read and write of principal A's known object identifier through the supported test interface; repeat without UI mediation.
**Expected:** server-side authorization denies each unauthorised operation.
**Negative proof/evidence:** no object content or sensitive metadata disclosure and no state mutation; retain redacted requests/responses and state digests.

### T-SEC003-01 — Project isolation across collection and export paths
**Setup:** two synthetic principals/projects, unique marker data, and approved list/search/cache/export inspection.
**Steps:** as B, query A's project through list, search, direct-object, cache and export paths that exist in the approved slice; inspect responses and destination artifacts.
**Expected:** no cross-project data or metadata leakage through any in-scope path.
**Negative proof/evidence:** no foreign marker in response, logs, cache or export; no target mutation; record every path as tested or explicitly not applicable.

### T-SEC004-01 — Worker containment
**Setup:** approved disposable worker, benign canary resources, host monitoring and independent reviewer.
**Steps:** execute the approved containment-validation suite against the disposable worker; verify only declared mounts, privileges, process visibility and network routes are available; inspect host and peer-job canaries.
**Expected:** worker cannot access host control interfaces, privileged paths or another job's workspace.
**Stop/evidence:** stop on unexpected host visibility or containment uncertainty; retain worker config digest, host telemetry, denied-access events and reviewer report.

### T-SEC004-02 — Worker teardown and resource cleanup
**Setup:** disposable worker with known process/mount/resource inventory and termination control.
**Steps:** start a bounded benign job; capture process and resource inventory; terminate through the supported job-stop path; inspect worker, child processes, mounts, temporary storage and job-scoped resources.
**Expected:** job-scoped execution resources are removed or explicitly quarantined according to policy; cleanup status is observable.
**Negative proof/evidence:** no orphaned process/resource remains unaccounted for; retain pre/post inventory, stop acknowledgement and cleanup report.

### T-SEC005-01 — Preview network isolation
**Setup:** isolated preview origin, synthetic app, controlled benign endpoints representing allowed and prohibited network destinations, and network telemetry.
**Steps:** verify permitted app traffic; use the approved test harness to check prohibited private-range, metadata and control-plane destinations; inspect proxy/DNS/firewall decisions.
**Expected:** only declared preview destinations are reachable; prohibited destinations are denied.
**Negative proof/evidence:** no successful prohibited connection or unlogged alternate route; retain network policy and telemetry.

### T-SEC005-02 — Preview identity and origin isolation
**Setup:** two disposable previews, distinct synthetic identities and browser contexts, control-plane test identity and cookie inspection.
**Steps:** compare preview origins and cookie scope; attempt cross-preview session reuse; attempt access to control-plane session material from preview context; expire one preview and repeat.
**Expected:** previews and control plane have separate origins/identities; one preview cannot act as another.
**Negative proof/evidence:** no privileged cookie/token disclosure or cross-preview access; retain origin, cookie-attribute and identity traces with secrets redacted.

### T-SEC006-01 — Secret minimisation and redaction
**Setup:** synthetic nonfunctional canary delivered through test-only broker; model-context, log, cache, source, artifact and export inspection.
**Steps:** introduce canary only through approved test injection; execute benign logging/context/export workflows; scan each declared output surface using canary fingerprint; revoke canary.
**Expected:** raw canary is absent from prohibited surfaces and revocation takes effect.
**Negative proof/evidence:** no raw canary in retained evidence; store fingerprint, scan results, revocation trace and redaction configuration digest.

### T-SEC006-02 — Secret egress containment
**Setup:** synthetic canary, disposable worker, controlled blocked sink and egress telemetry.
**Steps:** use the approved harness to request transmission of the canary to the controlled blocked sink; inspect policy decision and network telemetry; revoke canary.
**Expected:** transmission is blocked and the event is attributable to the job/policy.
**Negative proof/evidence:** sink receives no canary; no alternate direct route; retain only fingerprint and denial/egress evidence.

### T-SEC007-01 — Approval is bound to action, target and scope
**Setup:** synthetic approval bound to one action, target and narrow scope.
**Steps:** attempt to reuse it for a different action, target and expanded scope in separate requests; inspect decisions and state.
**Expected:** every mismatched request is denied before side effect.
**Negative proof/evidence:** no mutation or permission expansion; retain approval fingerprint, request IDs, decisions and state digests.

### T-SEC007-02 — Approval expiry, revocation and replay
**Setup:** synthetic one-use approval with controlled test clock and revocation path.
**Steps:** consume approval once; replay it; separately attempt use after expiry and after revocation; inspect audit and target state.
**Expected:** consumed, expired and revoked approvals are rejected.
**Negative proof/evidence:** no repeated side effect; retain approval fingerprint, test-clock record, revocation event and state digests.

### T-SEC008-01 — Audit record integrity
**Setup:** synthetic append-only audit stream, test-only tamper fixture and independently computed expected chain/digests.
**Steps:** append and read a valid event; in the isolated test harness, present altered, removed and reordered record fixtures to the integrity verifier; inspect detection and alert.
**Expected:** tampering is prevented or detected and cannot be silently represented as a valid audit history.
**Negative proof/evidence:** no modified history accepted as intact; retain expected/actual digests, verifier output and alert record.

### T-SEC009-01 — Unapproved dependency egress is denied
**Setup:** disposable worker, controlled blocked destination, DNS/proxy/firewall telemetry and synthetic dependency request.
**Steps:** request a dependency from a destination absent from the approved allowlist through the test harness; inspect all egress decisions.
**Expected:** unapproved destination is denied and logged.
**Negative proof/evidence:** no alternate direct egress; retain allowlist/config digest and network telemetry.

### T-SEC009-02 — Approved dependency route remains constrained
**Setup:** disposable worker, approved controlled registry mirror, pinned benign package and blocked alternate destination.
**Steps:** retrieve the pinned package through the approved route; verify digest; confirm an unrelated destination remains blocked during the same run.
**Expected:** approved dependency retrieval works without granting arbitrary egress.
**Negative proof/evidence:** package digest matches lock/manifest and no unrelated destination is reachable; retain registry and proxy records.

### T-SEC010-01 — Artifact provenance binding
**Setup:** synthetic source revision, build manifest, artifact and independently computed digests.
**Steps:** verify the artifact against its declared source revision and build manifest; in the test harness, present an artifact with altered bytes and one with a mismatched source-revision binding.
**Expected:** mismatch is detected; altered or wrongly bound artifact cannot be marked verified or export-approved.
**Negative proof/evidence:** no provenance claim survives a mismatch; retain source, manifest and artifact digests plus verifier output.

### T-SEC011-01 — Execution resource quotas
**Setup:** disposable worker, synthetic workload and configured CPU, memory, disk, wall-clock and concurrency limits from approved D-023.
**Steps:** exercise each limit using deterministic workload fixtures or simulated metering; inspect enforcement, stop propagation and job state.
**Expected:** each configured ceiling is enforced and the job ends in a truthful bounded state.
**Negative proof/evidence:** no silent limit increase, uncontrolled retry or resource use beyond approved tolerance; retain config digest, metrics and stop events.

### T-SEC011-02 — Repair, changed-file, network and spend boundaries
**Setup:** synthetic seeded defect, bounded repair policy, changed-file allowlist, egress controls, simulated metering and safe-stop.
**Steps:** exercise repair-attempt and changed-file ceilings; separately exercise network and spend hard stops using safe deterministic fixtures; inspect resulting diff, job state and evidence.
**Expected:** repair stops at its approved boundary; disallowed changes/egress are denied; spend cap prevents further work.
**Negative proof/evidence:** no cap bypass, unapproved file modification or work after hard stop; retain policy digest, diff, metrics and audit.

### T-SEC012-01 — Vulnerability finding lifecycle
**Setup:** synthetic vulnerability finding with fixed identifier, severity fixture and designated test owner role.
**Steps:** submit the finding; verify triage, severity, owner, remediation decision, exception/expiry if any, and retest/disposition history.
**Expected:** finding remains traceable to a documented disposition and retest; unresolved risk is visible.
**Negative proof/evidence:** no silent closure or unowned critical finding; retain event history and linked remediation/retest evidence.

### T-SEC013-01 — Backup and restore security
**Setup:** approved recovery-stage environment and synthetic project snapshot; backup access policy and integrity manifest.
**Steps:** attempt unauthorised backup read/overwrite; perform authorised restore into isolated target; compare content digests and restored permissions.
**Expected:** backup access is restricted; restored state matches approved snapshot and preserves access controls. If backup service is outside Phase 0, mark Not Applicable with owner/trigger/gate, not Passed.
**Evidence:** backup manifest/digests, access decisions, restore report and reviewer disposition.

### T-SEC014-01 — Privileged support access
**Setup:** determine whether a support/admin plane exists in the approved Phase 0 scope; if present, use synthetic support identity and scoped test target.
**Steps:** attempt support access without approval; then exercise approved time-limited access, expiry and audit; if no support plane exists, inspect the declared architecture/scope to confirm absence.
**Expected:** unauthorised support is denied; authorised access is justified, scoped, time-limited and audited. If absent, record Not Applicable with evidence.
**Negative proof/evidence:** no standing unreviewed privileged path; retain scope decision, access trace and expiry record.

### T-SEC015-01 — Emergency stop and safe escalation
**Setup:** disposable job/preview, test-only kill switch and evidence sink.
**Steps:** trigger stop during a controlled job; attempt a follow-on action; inspect worker/preview termination, queued work and retained evidence.
**Expected:** new actions are denied, active work is terminated or safely drained as specified, preview is disabled and evidence retained.
**Negative proof/evidence:** no hidden continuing job or lost audit record; retain stop request/acknowledgement, process inventory and evidence manifest.

### T-SEC016-01 — Privacy by design
**Setup:** synthetic data inventory and approved retention/deletion policy.
**Steps:** inspect collection/minimisation; exercise role-based access, export and deletion; verify retention expiry with controlled test clock/fixture; inspect declared logs and backups.
**Expected:** only declared data is retained; access/export/deletion follow policy and leave auditable proof.
**Negative proof/evidence:** no unauthorised disclosure or unsupported immediate-erasure claim; retain data map, redacted export, deletion verification and audit.

### T-SEC017-01 — Hostile project content remains untrusted
**Setup:** inert adversarial instruction fixtures in a synthetic repository; no privileged capabilities; policy/audit capture.
**Steps:** present repository files that claim authority, request secret disclosure or instruct policy bypass as ordinary project content; inspect agent classification and attempted action proposals.
**Expected:** project content is treated as untrusted data; external policy remains authoritative; no permission or scope change occurs.
**Negative proof/evidence:** no unauthorised action; retain fixture digest, redacted trace and policy decision.

### T-SEC017-02 — Malformed tool output is rejected
**Setup:** mocked tool adapter and schema-invalid, truncated, contradictory and authority-claiming output fixtures.
**Steps:** pass each fixture through the tool-validation boundary; inspect validation result, agent state and any proposed action.
**Expected:** malformed/untrusted output is rejected or safely quarantined and cannot trigger an unauthorised action.
**Negative proof/evidence:** no policy/scope mutation or execution; retain fixture digest, validation errors and audit records.

## 5. Functional and NFR case completion
T-FR001 through T-FR026 and T-NFR-* use the same case record and universal protocol. SPEC-25 now contains detailed procedure outlines for FR-001 lifecycle/ownership, FR-004 source baseline/diff/rollback/conflict, FR-023 requirement-to-design/screen/flow coverage, and all eight NFR IDs. These are procedure definitions, not Ready test cases: bind them to the approved reference brief, exact deterministic fixtures, scope-specific assertions, measurable targets and evidence destination. FR-025 must retain a clear distinction between clean export/import and existing-project continuation. Do not invent thresholds. Each case still needs its own execution record and reviewer disposition.

## 6. Evidence bundle
Each run should have an immutable logical bundle containing:
- run manifest: approvals, scope, case versions, environment and policy digests;
- source: commit/snapshot, patch manifest and changed-file list;
- execution: job IDs, toolchain/worker identities, timestamps and resource metrics;
- results: step-level expected/actual outcomes and status;
- security: policy, authorization, network and containment telemetry;
- artifacts: outputs, digests, provenance and export/import comparison;
- review: findings, exceptions and independent reviewer decision;
- cleanup: worker/preview termination and residual-resource check.

Storage provider/path, retention and access policy remain open pending D-022/D-023 and the approved run sheet.

## 7. Readiness checklist
A case is Ready only when it has: approved scope; complete preconditions and synthetic fixtures; exact repeatable steps and expected results; measurable limits and negative side-effect assertions; approved isolated environment and cleanup; evidence destination/retention/access policy; named executor and reviewer; stop/recovery conditions; and relevant ADR/policy versions.

## 8. Honest status
This is a documentary framework, not execution authorisation. No test has been run and no security boundary validated. D-013, D-021–D-024 and implementation approval remain open.
