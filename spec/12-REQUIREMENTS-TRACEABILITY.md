# Forge OS — Requirements Traceability and Evidence Matrix
**Status:** Initial traceability baseline; detailed acceptance cases to be expanded during Phase 0  
**Version:** 0.1

## 1. Purpose
Connect roadmap intent to product/security requirements, design components, tests and evidence. This is an initial index, not proof that requirements have been implemented or passed.

## 2. Traceability rules
Every requirement must have: stable ID; source; rationale; priority; scope; owner; design component; ADR dependencies; threat/risk links; acceptance test IDs; evidence location; status; approval and known limitations. Status values: proposed, accepted, implemented, tested, verified, approved, deferred, rejected. Never infer a later state from an earlier one.

## 3. Initial product requirement map

| Requirement ID | Requirement | Design reference | Acceptance/evidence required | Initial status |
|---|---|---|---|---|
| FR-001 | Project lifecycle and ownership | SPEC-01, SPEC-02, SPEC-04 | Project create/read/update/archive/delete; authorization and recovery tests | Specified |
| FR-002 | Versioned requirements and acceptance criteria | SPEC-01, SPEC-02 | Requirement version and trace links survive edits/export | Specified |
| FR-003 | Reviewable plans and dependencies | SPEC-01, SPEC-05 | Plan approval, dependency and conflict scenarios | Specified |
| FR-004 | Controlled source changes and diffs | SPEC-01, SPEC-02, SPEC-06 | Concurrent edit, diff review, rollback and scope enforcement | Specified |
| FR-005 | Real isolated web build | SPEC-02, SPEC-03, SPEC-06 | Clean build, logs, exit status, toolchain identity, artifact digest | Specified |
| FR-006 | Isolated runtime preview | SPEC-02, SPEC-03, SPEC-06 | Runtime health, critical journey, SSRF/private-network/origin tests | Specified |
| FR-007 | Acceptance tests linked to source/artifact | SPEC-01, SPEC-06, SPEC-07 | Test result references exact source revision and artifact digest | Specified |
| FR-008 | Bounded repair and retest | SPEC-03, SPEC-05, SPEC-06 | Changed-file/scope/budget cap, approval, regression and stop tests | Specified |
| FR-009 | Durable evidence and audit | SPEC-02, SPEC-04, SPEC-06, SPEC-07 | Audit integrity, traceability completeness and evidence retrieval | Specified |
| FR-010 | Export/import and portability | SPEC-01, SPEC-04, SPEC-06, SPEC-08, SPEC-09 | Clean export/re-import comparison and digest verification | Specified |
| FR-011 | Recovery and rollback | SPEC-02, SPEC-04, SPEC-06, SPEC-07, SPEC-08 | Worker interruption, restore drill and source recovery | Specified |
| FR-012 | Scoped integrations | SPEC-02, SPEC-03, SPEC-05 | Scope denial, token revocation, provider compromise exercise | Specified |
| FR-013 | Accessibility and responsive experience | SPEC-01, SPEC-07 | WCAG target assessment, keyboard/screen reader/manual testing | Specified |
| FR-014 | Cost estimation and hard limits | SPEC-01, SPEC-06, SPEC-08 | Budget preflight, overrun stop, retry and abuse workload tests | Specified |
| FR-015 | Account and project access boundaries | SPEC-02, SPEC-03, SPEC-04 | Cross-project/tenant access and privilege escalation tests | Specified |
| FR-016 | Support and operations | SPEC-01, SPEC-09, SPEC-10 | Incident exercise, support access audit and restore runbook | Specified |

## 4. Canonical security requirement map

The security identifiers and names in this table follow SPEC-03 §6 exactly. Do not reuse these IDs for different controls. Each control requires stable test-case IDs and evidence links before implementation approval.

| Requirement ID | Control objective | Design reference | Verification evidence |
|---|---|---|---|
| SEC-001 | Deny by default | SPEC-02, SPEC-03, SPEC-05 | Unknown action, missing policy and policy failure deny with no side effect |
| SEC-002 | Server-side authorization | SPEC-02, SPEC-03, SPEC-04 | Direct-object reference, forged project ID, API bypass and privilege escalation tests |
| SEC-003 | Project/tenant isolation | SPEC-03, SPEC-04 | Cross-project/tenant data, cache, object-store and worker isolation tests |
| SEC-004 | Worker isolation | SPEC-02, SPEC-03, SPEC-06 | Escape attempts, host/socket/mount access and cross-job containment tests |
| SEC-005 | Preview isolation | SPEC-02, SPEC-03, SPEC-06 | SSRF, private-network, metadata, origin/cookie and cross-preview tests |
| SEC-006 | Secret broker and redaction | SPEC-03, SPEC-04, SPEC-06 | Canary secret absent from model context, logs, cache, artifacts and unauthorised egress |
| SEC-007 | Scoped approvals | SPEC-04, SPEC-05 | Scope/target substitution, replay, expiry and revocation tests |
| SEC-008 | Immutable audit evidence | SPEC-02, SPEC-04 | Tamper, deletion/reordering, completeness and access-control tests |
| SEC-009 | Dependency/network policy | SPEC-03, SPEC-06 | Egress denial, package integrity/confusion and exfiltration tests |
| SEC-010 | Signed/provenance-aware artifacts | SPEC-03, SPEC-06, SPEC-07 | Artifact digest, provenance, source-revision and signature validation |
| SEC-011 | Quotas and abuse controls | SPEC-03, SPEC-06, SPEC-09 | CPU/memory/disk/time/concurrency/bytes/repair/spend enforcement tests |
| SEC-012 | Vulnerability management | SPEC-03, SPEC-09, SPEC-10 | Finding intake, severity, remediation, retest and exception-expiry evidence |
| SEC-013 | Backup/restore security | SPEC-03, SPEC-04, SPEC-08 | Backup access/tamper tests, restore drill and deletion lifecycle |
| SEC-014 | Admin/support controls | SPEC-03, SPEC-09, SPEC-10 | Just-in-time access, reason/ticket, expiry, minimisation and audit |
| SEC-015 | Security event response | SPEC-03, SPEC-09, SPEC-10 | Kill switch, evidence preservation, credential revocation and escalation exercise |
| SEC-016 | Privacy by design | SPEC-01, SPEC-03, SPEC-04 | Minimisation, purpose, retention, deletion and data export checks |
| SEC-017 | AI/tool adversarial resistance | SPEC-03, SPEC-05, SPEC-07 | Prompt injection, tool poisoning, schema abuse, authority escalation and provider drift tests |

## 5. Non-functional requirement groups
- NFR-SEC: confidentiality, integrity, isolation, authorization and secure defaults.
- NFR-REL: durable state, recovery, backup, idempotency and graceful degradation.
- NFR-PERF: API latency, queue wait, build duration, preview start and concurrency.
- NFR-COST: unit economics, budgets, quotas, retry cost and provider spend.
- NFR-ACC: accessible interface and generated output.
- NFR-COMP: declared browser, framework and toolchain compatibility.
- NFR-OPS: observability, alerting, support, incident response and runbooks.
- NFR-PORT: export/import, source format portability and vendor exit.
- NFR-PRIV: minimisation, access, retention, deletion and data-subject workflows.
Each group needs numerical targets or explicit qualitative acceptance criteria before baseline approval. Targets must be based on prototype measurements and actual product commitments.

## 6. Mandatory end-to-end evidence bundle
For every reference project, retain:
1. Approved product requirements and acceptance criteria.
2. Source snapshot/revision and diff.
3. Adapter/toolchain/worker image identity.
4. Job inputs, policy version, approvals and resource budget.
5. Build logs and actual exit status.
6. Artifact digest, quarantine/scan state and provenance.
7. Runtime environment and health evidence.
8. Test cases, results, logs and known limitations.
9. Repair history, if any, including before/after diff and retest.
10. Export manifest and clean re-import verification.
11. Independent review findings and closure/accepted-risk records where applicable.

## 7. Coverage reporting
Report total requirements; in-scope requirements; deferred/excluded with rationale; mapped-to-design; mapped-to-test; tests executed; pass/fail/blocked; evidence completeness; unresolved findings; accepted risks; ownerless items. Never report 100% coverage when untested, deferred or unverified requirements are hidden in the denominator.

## 8. Current honest status
This matrix is specified, not executed. No application implementation or acceptance test execution is evidenced by this document. All rows require test IDs, owners, exact evidence references and final status updates as implementation proceeds.


## 9. Autonomous development requirements (SPEC-13)

| Requirement ID | Requirement | Design reference | Acceptance/evidence required | Initial status |
|---|---|---|---|---|
| FR-017 | Durable autonomous task orchestration | SPEC-02, SPEC-05, SPEC-13 | Dependency graph, checkpoint/resume, cancellation, idempotency and crash reconciliation tests | Specified |
| FR-018 | Delegated routine decisions within approved scope | SPEC-04, SPEC-05, SPEC-11, SPEC-13 | Verify safe routine decisions proceed without repeated prompts; out-of-scope actions are denied | Specified |
| FR-019 | Bounded autonomous implementation and repair | SPEC-03, SPEC-06, SPEC-07, SPEC-13 | File/scope/retry/time/compute/spend caps and regression evidence | Specified |
| FR-020 | Evidence-based completion and truthful status | SPEC-06, SPEC-07, SPEC-13 | Built/tested/verified/approved/released states cannot be conflated; missing evidence blocks completion | Specified |
| FR-021 | Autonomous continuity and durable records | SPEC-02, SPEC-04, SPEC-07, SPEC-13 | Save-and-fetch verification, resume after interruption and audit completeness | Specified |
| FR-022 | Safe autonomous stop and escalation | SPEC-03, SPEC-05, SPEC-13 | Approval missing, scope conflict, security concern, exhausted budget and repeated-failure scenarios stop safely |


## 10. End-to-end production proof traceability (SPEC-14)

The following requirements are already stated across the product and production-engine specifications. SPEC-14 turns them into one ordered, evidence-bearing Phase 0 proof. These rows are specified, not implemented or passed.

| Proof ID | Capability being proved | Requirements | Proof stage | Required evidence | Status |
|---|---|---|---|---|---|
| P0-IDEA | Natural-language idea becomes versioned requirements and acceptance criteria | FR-002, FR-003 | P0 | Input snapshot, requirement version, assumptions, acceptance matrix | Planned |
| P0-DESIGN | Requirements become coherent design and dependency-aware task plan | FR-003, FR-017, FR-018 | P1 | Design, task graph, risks, scope manifest and approval | Planned |
| P0-SOURCE | Forge creates a real project and controlled source changes | FR-004, FR-019 | P2 | Source revision, file manifest, diff and policy log | Planned |
| P0-BUILD | Actual pinned web toolchain builds the source in an isolated worker | FR-005, SEC-003 | P3 | Worker/toolchain identity, command, logs, exit status and digest | Planned |
| P0-RUNTIME | Built application launches and works in constrained preview | FR-006, SEC-004 | P4 | Runtime health, critical journeys, isolation and teardown | Planned |
| P0-TEST | Critical requirements are tested against exact source/artifact | FR-007, FR-013 | P5 | Test results, environment, revision, digest and findings | Planned |
| P0-DIAGNOSE | Controlled failure is detected and accurately diagnosed | FR-008, FR-020 | P6 | Defect record, failing test, logs and diagnostic | Planned |
| P0-REPAIR | Repair remains within approved scope and bounded limits | FR-008, FR-018, FR-019, FR-022 | P7 | Repair diff, policy decisions, limits and checkpoint | Planned |
| P0-RETEST | Rebuild and regression retest prove repair outcome | FR-005, FR-007, FR-008, FR-020 | P8 | New build logs/digest and regression results | Planned |
| P0-EXPORT | Source, records and artifacts export with integrity and provenance | FR-009, FR-010 | P9 | Export manifest, digests and provenance | Planned |
| P0-IMPORT | Clean re-import preserves declared project and evidence | FR-010, FR-011 | P9 | Import log, comparison and clean build/runtime/test | Planned |
| P0-INDEPENDENT | Separate verifier checks the final evidence chain | FR-009, FR-020 | P10 | Independent verification report and findings | Planned |
| P0-NEGATIVE | Scope, security, cancellation, recovery and budget boundaries hold | FR-011, FR-014, FR-018, FR-021, FR-022; SEC-001–SEC-011 | §7 | Denial records and proof no prohibited side effect occurred | Planned |

### Proof status rule

A proof row moves from Planned to Executed only when a run record exists. It moves to Passed only when the defined evidence is reviewed and meets its acceptance criteria. A plan, specification, generated code sample or successful isolated build cannot be reported as a passed end-to-end proof. Android and Desktop proof rows are deliberately deferred until their platform phases.


## 11. Additional complete-product requirements

| Requirement ID | Requirement | Design reference | Acceptance/evidence required | Initial status |
|---|---|---|---|---|
| FR-023 | Visual/interaction design and reviewable responsive design output | SPEC-01, SPEC-02, SPEC-07 | Design-to-requirement trace, critical screen/flow review, responsive and accessibility evidence | Specified |
| FR-024 | Platform-specific installable packaging and verified delivery | ROADMAP §§22, 25, 27; SPEC-06, SPEC-07 | Separate Android APK/AAB and desktop package/install/launch/signing/upgrade tests in their later phases | Specified; deferred by platform sequence |
| FR-025 | Import and continue supported existing projects | SPEC-01, SPEC-02, SPEC-06, SPEC-07 | Baseline preservation, detection/security scan, change plan, diff, build/test/export and recovery | Specified |
| FR-026 | Ongoing maintenance of delivered projects | SPEC-01, SPEC-06, SPEC-07, SPEC-09 | Versioned change request, regression, provenance, release approval and rollback evidence | Specified |

These requirements extend the initial FR-001–FR-022 map. Their status remains Specified until implementation and the corresponding evidence have actually been reviewed. FR-024 is not first-release scope: Web Factory must be proven before Android, and Android before Desktop.


### 5.1 Planned NFR test identifiers

SPEC-21 §7 reserves stable planned test IDs for the NFR groups: NFR-REL → T-NFR-REL-01; NFR-PERF → T-NFR-PERF-01; NFR-COST → T-NFR-COST-01; NFR-ACC → T-NFR-ACC-01; NFR-COMP → T-NFR-COMP-01; NFR-OPS → T-NFR-OPS-01; NFR-PORT → T-NFR-PORT-01; NFR-PRIV → T-NFR-PRIV-01. NFR-SEC is covered by canonical T-SEC test IDs. These are planned only; thresholds, executable procedures and evidence remain to be defined.
