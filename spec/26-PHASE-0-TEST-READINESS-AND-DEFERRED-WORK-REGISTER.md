# Forge OS — Phase 0 Test Readiness and Deferred-Work Register
**Status:** Draft control register; no test execution authority  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-18, SPEC-20–SPEC-29, SPEC-31 and SPEC-32.


## Application-level test readiness

SPEC-32 adds 16 Draft application-level tests for the candidate Forge Board workload. Track them separately from the 63 factory-level tests in SPEC-21 and SPEC-27. None is Ready or executed. Each requires D-021 approval of the reference brief, deterministic fixtures, exact browser/accessibility matrix, approved environment, evidence destination, cleanup procedure and reviewer. Storage-failure test seams and import replacement semantics require explicit review. No application test status can be promoted merely because a corresponding factory test passes.

## 1. Purpose
Turn known coverage gaps and deferrals into owned work with triggers and evidence expectations. Role names below are proposed accountable roles, not appointed people. They do not imply approval or implementation authority.

## 2. Test readiness work register

| ID / area | Required completion | Proposed accountable role | Trigger / due gate | Evidence required | Status |
|---|---|---|---|---|---|
| FR-001 positive lifecycle | Detailed create/rename/archive/restore/delete-conditional, ownership and cross-owner denial steps are now in SPEC-25; bind them to the approved reference brief, lifecycle policy and exact state assertions | Product analyst + test engineer | Before reference brief is frozen | Approved fixture, state snapshots, authorization evidence, reviewer disposition | Procedure drafted; fixture and criteria open |
| FR-004 rollback | SPEC-25 now defines immutable baseline, scoped diff, rollback, concurrent stale-edit conflict and safe resolution cases; confirm these against the accepted source-workspace design and fixture | Source-workspace architect + test engineer | Before source workspace ADR accepted | Approved fixture, before/after tree digests, conflict trace, rollback record | Procedure drafted; design/fixture approval open |
| FR-023 design coverage | SPEC-25 now defines requirement-to-screen/flow mapping, state coverage, critical journeys, responsive matrix and deviation review; populate with the approved reference design | Product designer + product analyst | Before D-021 reference brief approval | Approved design trace matrix, reviewed screen/flow/state evidence | Procedure drafted; reference design and matrix open |
| FR-005/006/007 real lifecycle | Specify pinned toolchain, actual build command, preview health checks and exact test-to-artifact binding | Build engineer + test engineer | After D-021 and D-022 | Worker/toolchain identity, logs, runtime checks, digests | Blocked by proof decisions |
| FR-008 repair | Specify allowed file set, attempt count, changed-file ceiling, repair stop and regression policy | Test engineer + security engineer | After D-023 | Policy config digest, before/after diff, stop and regression records | Blocked by D-023 |
| FR-011 recovery | Distinguish job resume, source rollback, artifact recovery and backup/restore; define first-proof subset | Reliability engineer | Before G-stage acceptance baseline | Fault-injection plan, recovery state and integrity comparison | Open |
| FR-013 accessibility | Select conformance target, manual assistive-tech method, keyboard/focus/zoom/reflow assertions | Accessibility specialist | Before D-021 sign-off | Declared target, browser/AT matrix, findings and review | Open |
| FR-014 / NFR-COST | Set metering sources, hard caps, preflight tolerance and stop propagation | Platform engineer + product owner | D-023 | Limits, enforcement map, observed metrics, stop trace | Blocked by D-023 |
| FR-015 identity model | Declare single-user vs multi-tenant proof model and authorization boundary | Identity/security architect | Before D-021/D-022 baseline | Data ownership model, threat mapping, negative test results | Open |
| FR-016 operations | Define minimal truthful job states, log correlation, failure reason and recovery instructions | Operations engineer | Before Phase 0 run sheet Ready | State/event mapping and operator/user runbook | Open |
| FR-017/021 continuity | Define durable checkpoint contents, idempotency key scope, retry and crash reconciliation | Orchestration architect | Before implementation baseline | State machine, replay/recovery case and evidence | Open |
| FR-018 autonomy | Freeze task classes allowed without per-action approval and escalation boundaries | Product owner + security architect | D-013 | Signed authority matrix, policy tests and audit evidence | Blocked by D-013 |
| FR-020/024 completion states | Define exact evidence predicates for built/tested/verified/approved/released and prohibit web-to-native claims | Product analyst + independent verifier | Before acceptance baseline | State-transition table, negative tests and report template | Open |
| FR-025 existing-project continuation | Define supported import formats, read-only inspection, preservation and limitations for later phase | Product architect | Before existing-project phase is scheduled | Format matrix, fixture suite, baseline-preservation evidence | Deferred |
| FR-026 maintenance | Define change intake, version lineage, regression, rollback and handover lifecycle | Product/operations architect | Before maintenance phase planning | Maintenance workflow and later acceptance plan | Later phase |
| SEC-001–003, SEC-006–008, SEC-010–011, SEC-015–017 | SPEC-24 now defines individual procedures for deny-by-default/policy failure, authorization, project isolation, secret handling, approval scope/replay, audit integrity, provenance, quotas/repair bounds, emergency stop, privacy and hostile input/tool output. Bind each to the approved identity, policy, worker, artifact, audit and privacy designs. | Security/platform engineers + independent verifier | Before applicable proof gate; D-013/D-022/D-023 where relevant | Per-ID deterministic fixtures; policy/config digests; denied-action and no-side-effect evidence; audit/provenance traces; independent review | Procedures drafted; designs, fixtures, limits and evidence/reviewer arrangements open |
| SEC-004 worker isolation | SPEC-24 now defines worker containment and teardown procedures; bind host-side tests to the selected worker boundary and telemetry. | Security engineer + independent reviewer | Before D-022 approval | Config, host telemetry, denied-access proof, teardown/resource inventory and independent review | Procedure drafted; blocked on D-022 environment evidence |
| SEC-005 preview isolation | SPEC-24 now defines preview network and identity/origin isolation procedures; bind to the actual preview deployment, network policy and control-plane boundary. | Security engineer + preview architect | Before D-022 approval | Network policy/config digest, denied-route telemetry, origin/cookie checks, cross-preview denial and cleanup proof | Procedure drafted; blocked on D-022 environment evidence |
| SEC-009 dependency egress | SPEC-24 defines separate denied-unapproved-egress and constrained-approved-registry procedures; bind both to the selected environment, allowlist and actual enforcement point. | Platform/security engineer | Before D-022 approval | Approved allowlist/config digest, proxy/firewall/DNS telemetry, pinned registry digest and proof alternate routes are denied | Procedure drafted; blocked on D-022 environment evidence |
| SEC-012 vulnerability process | SPEC-24 defines a per-finding intake, severity, ownership, remediation, retest and exception-expiry procedure; establish the actual operating workflow and accountable role. | Security operations role | Before proof acceptance | Synthetic finding fixture, severity/owner history, remediation and retest evidence, exception-expiry audit | Procedure drafted; operating workflow and owner open |
| SEC-013 backup/restore | SPEC-24 defines backup access/tamper and isolated restore integrity checks. Confirm whether a backup service exists in the approved Phase 0 architecture; if absent, retain a formally owned recovery-phase deferral. | Reliability/security engineer | Before recovery phase approval or any backup capability is introduced | Backup manifest/access evidence, tamper detection, isolated restore comparison; or approved Not Applicable/deferred record | Procedure drafted; applicability and deferral approval open |
| SEC-014 support access | SPEC-24 defines privileged-support access checks. Confirm the support plane is absent from Phase 0; if introduced, require just-in-time approval, least privilege, expiry and audit before use. | Security operations role | Before any support access is introduced | Architecture absence evidence or approved JIT access/expiry/audit test | Conditional exclusion; procedure drafted if introduced |
| NFR-REL | SPEC-25 defines interruption, checkpoint, idempotency and integrity procedure; select workload, recovery objective and measurable acceptance criteria | Reliability engineer | Before D-021 run sheet | Approved workload, recovery objective, raw timing/integrity evidence | Procedure drafted; workload and target open |
| NFR-PERF | SPEC-25 defines workload manifest, cold/warm runs, latency/resource metrics and repeatability method; approve workload and decide thresholds after baseline | Performance/test engineer | After prototype measurement | Versioned workload, raw metrics, baseline and threshold rationale | Procedure drafted; baseline not measured |
| NFR-COST | SPEC-25 defines metering, quota, warning and hard-stop procedures; bind to the approved rate card/metering boundary and D-023 caps before any resource-consuming proof run. | Platform/finance owner + test engineer | Before any metered execution; D-023 | Approved rate card, cap configuration, workload fixture, metering records, stop/audit evidence | Procedure drafted; blocked on D-023 numeric caps and approved metering boundary |
| NFR-ACC | SPEC-25 defines keyboard, assistive-technology, zoom/reflow, contrast and manual/automated review steps; select conformance target and exact matrix | Accessibility specialist | Before D-021 sign-off | Approved target/matrix, manual and automated report | Procedure drafted; target and matrix open |
| NFR-COMP | SPEC-25 defines pinned-version and repeatable critical-journey checks; declare supported browser/OS/runtime/toolchain matrix | Build/test engineer | Before D-021 sign-off | Versioned matrix and per-cell execution results | Procedure drafted; matrix open |
| NFR-OPS | SPEC-25 defines state visibility, correlated failure diagnostics, runbook use and safe-stop verification; select minimal event schema and operational runbook | Operations engineer | Before run sheet Ready | Event traces, stop evidence and reviewed runbook | Procedure drafted; operational design open |
| NFR-PORT | SPEC-25 defines manifest/digest capture, clean-destination import and unsupported-version handling; approve portability contract and supported-content manifest | Artifact architect | Before D-021 sign-off | Approved manifest/schema and round-trip comparison | Procedure drafted; contract open |
| NFR-PRIV | SPEC-25 defines synthetic marker tracing across data flows, access, retention, deletion, backup and export; approve data inventory and lifecycle policy | Privacy/security role | Before D-021/D-022 approval | Approved data map, retention rule, deletion/export evidence | Procedure drafted; policy open |

## 3. Proof decisions and accountable ownership

| Decision | Proposed decision owner | Evidence package needed | Safe deferral rule |
|---|---|---|---|
| D-013 autonomy | Product owner, with security review | Authority matrix, abuse cases, enforcement tests | Cannot defer if agent can mutate source in Phase 0 |
| D-021 reference project | Product owner | Exact brief, journeys, requirements, screen states, acceptance criteria | Cannot defer; proof has no stable target without it |
| D-022 environment/provider | Product owner with security approval | Isolation, egress, preview, cleanup, cost and provider terms | Cannot defer if any untrusted code/build/preview is executed |
| D-023 numerical limits | Product owner/platform owner | Metering, proposed caps, enforcement points and safe-stop test | Cannot defer if resource-consuming work is executed |
| D-024 independent verifier | Product owner | Named reviewer, qualifications, independence and evidence access | Cannot claim independent verification without it |

## 4. Deferral governance
Every deferred/excluded requirement must retain: canonical requirement/test IDs; rationale; proposed owner role; trigger for re-entry; consequence if left deferred; target phase/gate; and approval reference. “Later” is not a permanent disposition. The product owner must explicitly accept the final deferral set in the implementation baseline.

## 5. Gate status
- Stable identifiers, per-ID security procedures, detailed FR-001/FR-004/FR-023 cases and all eight NFR procedures are documented; all remain unexecuted.
- All 25 individual security test procedures are now defined in SPEC-24 and their per-case minimum evidence is mapped in SPEC-27. They remain unexecuted; environment-specific fixtures, accepted design/configuration, D-023 limits, evidence destination and appointed independent review are still prerequisites.
- All eight NFR procedures are documented in SPEC-25; approved workload/matrix, measurable targets, evidence destination and reviewer remain open.
- D-013 and D-021–D-024 remain open.
- No environment, provider, numerical cap, independent verifier or implementation baseline is approved.
- No code, build, untrusted execution or test run is authorised by this register.

## 6. Next action
Use this register to bind the now-documented procedures to the approved reference brief, deterministic fixtures, measurable criteria, environment and evidence destination. Resolve D-013 and D-021–D-024, appoint the verifier, then refresh the final approval pack.
