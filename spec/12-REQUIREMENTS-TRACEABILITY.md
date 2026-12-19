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

## 4. Initial security requirement map

| Requirement ID | Control objective | Design reference | Verification evidence |
|---|---|---|---|
| SEC-001 | Default deny and server-side policy | SPEC-02, SPEC-03, SPEC-05 | Unauthorized-action and policy bypass tests |
| SEC-002 | Project/tenant isolation | SPEC-03, SPEC-04 | Cross-scope negative tests |
| SEC-003 | Untrusted worker isolation | SPEC-02, SPEC-03, SPEC-06 | Escape attempts, host access and cross-job tests |
| SEC-004 | Preview isolation | SPEC-02, SPEC-03, SPEC-06 | SSRF, private-network, origin and cross-preview tests |
| SEC-005 | Secret protection | SPEC-03, SPEC-04, SPEC-06 | Canary secret exfiltration, log/cache/artifact scans |
| SEC-006 | Scoped, non-replayable approvals | SPEC-04, SPEC-05 | Expiry, target substitution, replay and revocation tests |
| SEC-007 | Supply-chain and artifact integrity | SPEC-03, SPEC-06, SPEC-07 | SBOM/provenance/signature/digest verification |
| SEC-008 | Abuse and resource controls | SPEC-03, SPEC-06, SPEC-09 | Quota exhaustion, cost abuse and containment tests |
| SEC-009 | Audit integrity | SPEC-02, SPEC-04 | Tamper attempt, completeness and access-control tests |
| SEC-010 | Recovery and backup security | SPEC-03, SPEC-04, SPEC-08 | Restore, backup compromise and deletion lifecycle tests |
| SEC-011 | AI/tool adversarial resilience | SPEC-03, SPEC-05, SPEC-07 | Prompt injection, tool poisoning and privilege-boundary tests |
| SEC-012 | Vulnerability and incident response | SPEC-03, SPEC-09, SPEC-10 | Tabletop exercise, disclosure workflow and remediation retest |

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
