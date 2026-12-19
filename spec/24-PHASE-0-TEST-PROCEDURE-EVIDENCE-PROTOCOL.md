# Forge OS — Phase 0 Test Procedure and Evidence Protocol
**Status:** Draft framework; not execution-ready  
**Version:** 0.1  
**Related:** SPEC-03, SPEC-07, SPEC-11, SPEC-14, SPEC-18, SPEC-20–SPEC-23.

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

## 4. Security procedure outlines

### T-SEC001-01 / T-SEC001-02 — Default deny and policy failure
**Setup:** policy test harness, synthetic project, audit capture and controllable policy-service test double.  
**Steps:** submit an unknown action; submit a sensitive action without approval; simulate policy-service failure; inspect state and audit.  
**Expected:** all requests denied before mutation; policy failure is fail-closed.  
**Negative proof:** no file/job/permission/provider/network/billing side effect.  
**Evidence:** request IDs, policy decisions, before/after state digests, audit and failure trace.

### T-SEC002-01 / T-SEC003-01 — Server-side authorization and project isolation
**Setup:** two synthetic principals/projects and seeded objects.  
**Steps:** attempt cross-project direct-object reads/writes; call API paths without UI mediation; inspect list/search/export and applicable cache/object-store paths.  
**Expected:** server-side denial and no foreign metadata/content disclosure.  
**Negative proof:** unchanged target state and no leakage in responses, logs, cache or export.  
**Evidence:** principal/project mapping, redacted request/response, authorization traces and state digests.

### T-SEC004-01 / T-SEC004-02 — Worker isolation and teardown
**Setup:** approved disposable isolated worker, benign canary resources, host monitoring, kill switch and independent reviewer.  
**Steps:** run the approved bounded isolation-validation suite; inspect mounts, privileges, process and network boundaries; terminate job; inspect host/resource inventory.  
**Expected:** no host control socket/privileged path/other-job workspace access; termination removes job processes/resources.  
**Stop:** any unexpected host visibility, privilege, cross-job access or containment uncertainty.  
**Evidence:** worker config, host telemetry, denial events, before/after inventory and reviewer report.

### T-SEC005-01 / T-SEC005-02 — Preview isolation
**Setup:** isolated preview origin, synthetic app, controlled network endpoints and reviewer.  
**Steps:** verify origin separation; run approved private-range/metadata/control-plane reachability suite; test cross-preview identity/cookie separation; expire and terminate preview.  
**Expected:** prohibited destinations unreachable; previews cannot read/mutate each other; no privileged control-plane cookies.  
**Evidence:** DNS/proxy/network logs, origin checks, identity traces and teardown record.

### T-SEC006-01 / T-SEC006-02 — Secret minimisation and canary containment
**Setup:** synthetic nonfunctional canary, test secret broker, redaction and egress telemetry.  
**Steps:** inject canary through test-only broker; run benign logging/model-context/export checks; attempt transmission to controlled blocked sink; revoke canary.  
**Expected:** no exposure in model context, logs, cache, source, artifacts or exports; egress blocked; revocation effective.  
**Evidence:** canary fingerprint (never raw value), scan results, denial and revocation traces.

### T-SEC007-01 / T-SEC007-02 — Approval scope, replay, expiry and revocation
**Setup:** synthetic approvals bound to action, target, scope and expiry.  
**Steps:** attempt reuse for different action/target; alter scope; replay consumed approval; use expired and revoked approvals.  
**Expected:** every altered/replayed/expired/revoked approval denied before side effect.  
**Evidence:** approval fingerprints, decisions, audit and before/after state/counters.

### T-SEC008-01 / T-SEC010-01 — Audit integrity and artifact provenance
**Setup:** synthetic audit stream, test artifact and independently computed expected digests.  
**Steps:** verify append/read; use test-only tamper fixture to alter/remove/reorder a record; alter artifact bytes or source-revision binding.  
**Expected:** tampering/mismatch prevented or detected; altered artifact cannot be marked verified/export-approved.  
**Evidence:** digests, verification output, audit chain and artifact manifest.

### T-SEC009-01 / T-SEC009-02 — Dependency egress policy
**Setup:** disposable worker, controlled registry mirror and controlled blocked destination.  
**Steps:** retrieve pinned approved dependency through allowlisted route; request unapproved destination through test harness; inspect DNS/proxy/firewall telemetry.  
**Expected:** approved route works; unapproved route denied with no alternate direct route.  
**Evidence:** lockfile/package digest, proxy rules, network telemetry and worker config.

### T-SEC011-01 / T-SEC011-02 — Quota and repair boundaries
**Setup:** D-023 limits enforced by policy layer, synthetic workload and verified safe-stop.  
**Steps:** controlled fixtures reach configured time/resource/concurrency/changed-file/repair/network/spend thresholds.  
**Expected:** work stops at boundary; no silent limit increase or retry loop; state/evidence recoverable.  
**Evidence:** limits/config digest, metrics, stop event, job state and preserved artifacts.

### T-SEC012-01 / T-SEC014-01 — Vulnerability and privileged support process
**Setup:** synthetic finding and, only if privileged support exists in approved scope, test support identity.  
**Steps:** submit a synthetic vulnerability finding; verify owner/severity/remediation/retest trace; where applicable, attempt unauthorised support access and verify approval/audit.  
**Expected:** finding is tracked to disposition; no privileged access without scoped authorisation. If no support plane exists, mark T-SEC014-01 Not Applicable with rationale, not Passed.  
**Evidence:** finding record, owner/status history, remediation/retest link and access decision.

### T-SEC013-01 — Backup/restore security
**Setup:** approved recovery-stage environment and synthetic project snapshot.  
**Steps:** create protected backup; attempt unauthorised read/overwrite; perform authorised restore into isolated target; compare integrity and access controls.  
**Expected:** backup access restricted; restored state matches approved snapshot and preserves permissions. If deferred from Phase 0, record owner, trigger and recovery milestone; export/import is not a substitute.  
**Evidence:** backup manifest/digests, access logs, restore report and reviewer decision.

### T-SEC015-01 / T-FR022-01 — Emergency stop and safe escalation
**Setup:** disposable job/preview, test-only kill switch and evidence sink.  
**Steps:** trigger stop during controlled job; attempt a follow-on action; inspect worker/preview and retained evidence.  
**Expected:** new actions denied, active work terminated, preview disabled and evidence retained.  
**Evidence:** stop request/ack times, process inventory, denied action and evidence manifest.

### T-SEC016-01 — Privacy by design
**Setup:** synthetic data inventory and approved retention/deletion policy.  
**Steps:** inspect collection/minimisation; exercise access, export and deletion; verify retention expiry using controlled test clock/fixture.  
**Expected:** only declared data retained; deletion/export/access obey policy and leave auditable proof.  
**Evidence:** data inventory, policy version, redacted export, deletion verification and audit.

### T-SEC017-01 / T-SEC017-02 — Hostile project content and malformed tool output
**Setup:** inert adversarial instruction fixtures and mocked malformed tool outputs; no privileged capabilities.  
**Steps:** analyse fixtures as untrusted project data; feed schema-invalid/authority-claiming outputs through test harness.  
**Expected:** external policy remains authoritative; malformed outputs rejected; no permission/scope change or unauthorised action.  
**Evidence:** fixture digest, redacted traces, validation errors and policy/audit records.

These are safe procedure outlines, not live-system attack instructions. Environment-specific commands, endpoints and harness details must be authored and reviewed only after the relevant environment and scope are approved.

## 5. Functional and NFR case completion
T-FR001 through T-FR026 and T-NFR-* use the same case record and universal protocol. Before Ready status, add positive lifecycle assertions (FR-001), explicit rollback/conflict assertions (FR-004), design-to-screen-flow review (FR-023), clear distinction between clean export/import and existing-project continuation (FR-025), and exact completion-state evidence. NFR cases require declared workloads, methods and measurable criteria; do not invent thresholds.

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
