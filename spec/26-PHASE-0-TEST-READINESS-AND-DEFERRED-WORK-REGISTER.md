# Forge OS — Phase 0 Test Readiness and Deferred-Work Register
**Status:** Draft control register; no test execution authority  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-18, SPEC-20–SPEC-25.

## 1. Purpose
Turn known coverage gaps and deferrals into owned work with triggers and evidence expectations. Role names below are proposed accountable roles, not appointed people. They do not imply approval or implementation authority.

## 2. Test readiness work register

| ID / area | Required completion | Proposed accountable role | Trigger / due gate | Evidence required | Status |
|---|---|---|---|---|---|
| FR-001 positive lifecycle | Add create/read/update/archive/delete, ownership transfer policy if supported, restore expectations and state assertions | Product analyst + test engineer | Before reference brief is frozen | Step case, state snapshots, authorization evidence | Open |
| FR-004 rollback | Define rollback boundary, concurrent edit fixture and expected baseline restoration | Source-workspace architect + test engineer | Before source workspace ADR accepted | Before/after tree digests, conflict trace, rollback record | Open |
| FR-023 design coverage | Create requirement-to-screen/state/flow inventory including loading, empty, error, responsive and accessibility states | Product designer + product analyst | Before D-021 reference brief approval | Design trace matrix, reviewed screen/flow evidence | Open |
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
| SEC-009 dependency egress | Define allowlist source, registry/mirror integrity and denied egress proof | Platform/security engineer | Before D-022 approval | Proxy/firewall rules, registry digest, telemetry | Open |
| SEC-012 vulnerability process | Define minimal finding intake, severity, owner, remediation, retest and exception expiry | Security operations role | Before proof acceptance | Sample finding lifecycle and audit history | Open |
| SEC-013 backup/restore | Decide whether backup service exists in Phase 0; if not, retain as recovery-phase requirement | Reliability/security engineer | Before recovery phase approval | Backup access/tamper and restore integrity evidence | Deferred from initial slice pending owner approval |
| SEC-014 support access | Keep privileged support plane absent from Phase 0 unless essential; if present define JIT access and audit | Security operations role | Before any support access is introduced | Access justification, expiry, approval and audit test | Excluded unless introduced |
| NFR-REL | Define workload, interruption points, recovery-time and integrity criteria | Reliability engineer | Before D-021 run sheet | Measured recovery evidence | Open |
| NFR-PERF | Define representative workload and measurement method; set thresholds after baseline measurement | Performance/test engineer | After prototype measurement | Raw metrics, workload and agreed threshold rationale | Baseline only |
| NFR-ACC | Align NFR case with selected accessibility target and FR-013 suite | Accessibility specialist | Before D-021 sign-off | Manual and automated report | Open |
| NFR-COMP | Declare browser/runtime/toolchain support matrix | Build/test engineer | Before D-021 sign-off | Versioned matrix and execution results | Open |
| NFR-OPS | Define minimal operational telemetry and recovery guidance | Operations engineer | Before run sheet Ready | Event traces and reviewed runbook | Open |
| NFR-PORT | Specify metadata included/excluded in export and integrity rules | Artifact architect | Before D-021 sign-off | Manifest schema and round-trip comparison | Open |
| NFR-PRIV | Define synthetic data inventory, purposes, access, retention and deletion | Privacy/security role | Before D-021/D-022 approval | Data map, retention rule, deletion/export evidence | Open |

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
- Documentary identifiers and initial procedure outlines exist.
- Several cases still lack exact fixtures, measurable acceptance criteria, evidence destinations and appointed reviewers.
- D-013 and D-021–D-024 remain open.
- No environment, provider, numerical cap, independent verifier or implementation baseline is approved.
- No code, build, untrusted execution or test run is authorised by this register.

## 6. Next action
Use this register to complete case-level acceptance criteria and evidence mappings once the reference brief and proof decisions are resolved. Then produce a final approval pack with exact scope and permitted actions.
