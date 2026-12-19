# Forge OS — Phase 0 Test Readiness and Deferred-Work Register
**Status:** Draft control register; no test execution authority  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-18, SPEC-20–SPEC-28.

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
| SEC-004 worker isolation | Specify threat-driven containment suite and host-side telemetry | Security engineer + independent reviewer | Before D-022 approval | Config, telemetry, denied access, teardown proof | Blocked by environment |
| SEC-005 preview isolation | Specify origin, network, metadata/private-range, control-plane and cross-preview tests | Security engineer + preview architect | Before D-022 approval | Network policy logs, origin checks, cleanup proof | Blocked by environment |
| SEC-009 dependency egress | SPEC-24 defines denied unapproved egress and constrained approved registry retrieval; bind to the selected environment, allowlist and actual network enforcement point | Platform/security engineer | Before D-022 approval | Approved allowlist, proxy/firewall rules, registry digest, denial telemetry | Procedure drafted; blocked on D-022 environment evidence |
| SEC-012 vulnerability process | Define minimal finding intake, severity, owner, remediation, retest and exception expiry | Security operations role | Before proof acceptance | Sample finding lifecycle and audit history | Open |
| SEC-013 backup/restore | Decide whether backup service exists in Phase 0; if not, retain as recovery-phase requirement | Reliability/security engineer | Before recovery phase approval | Backup access/tamper and restore integrity evidence | Deferred from initial slice pending owner approval |
| SEC-014 support access | Keep privileged support plane absent from Phase 0 unless essential; if present define JIT access and audit | Security operations role | Before any support access is introduced | Access justification, expiry, approval and audit test | Excluded unless introduced |
| NFR-REL | SPEC-25 defines interruption, checkpoint, idempotency and integrity procedure; select workload, recovery objective and measurable acceptance criteria | Reliability engineer | Before D-021 run sheet | Approved workload, recovery objective, raw timing/integrity evidence | Procedure drafted; workload and target open |
| NFR-PERF | SPEC-25 defines workload manifest, cold/warm runs, latency/resource metrics and repeatability method; approve workload and decide thresholds after baseline | Performance/test engineer | After prototype measurement | Versioned workload, raw metrics, baseline and threshold rationale | Procedure drafted; baseline not measured |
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
- Several cases still lack exact fixtures, measurable acceptance criteria, evidence destinations and appointed reviewers.
- D-013 and D-021–D-024 remain open.
- No environment, provider, numerical cap, independent verifier or implementation baseline is approved.
- No code, build, untrusted execution or test run is authorised by this register.

## 6. Next action
Use this register to bind the now-documented procedures to the approved reference brief, deterministic fixtures, measurable criteria, environment and evidence destination. Resolve D-013 and D-021–D-024, appoint the verifier, then refresh the final approval pack.
