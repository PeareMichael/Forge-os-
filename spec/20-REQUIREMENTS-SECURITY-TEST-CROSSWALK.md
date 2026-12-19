# Forge OS — Requirements, Security and Test Crosswalk
**Status:** Draft gap register; no requirement is implemented or passed by this document  
**Version:** 0.1  
**Related documents:** SPEC-01, SPEC-03, SPEC-06, SPEC-07, SPEC-11, SPEC-12, SPEC-14, SPEC-17, SPEC-18 and SPEC-19.

## 1. Purpose

Convert the existing requirements and traceability material into a practical Phase 0 crosswalk. This document identifies the requirement families, the evidence each needs, and the documentary inconsistencies that must be resolved before the first implementation baseline is approved.

This is not a replacement for the full requirement definitions in SPEC-01/SPEC-03, the test strategy in SPEC-07 or the traceability register in SPEC-12. It is a controlled gap register and proposed normalisation plan.

## 2. High-priority finding: security ID namespace mismatch

**SPEC-03 and SPEC-12 assign different meanings to the same SEC identifiers.** SPEC-03 defines SEC-001 through SEC-017 as its security requirement set. SPEC-12 currently maps SEC-001 through SEC-012 with a different sequence and grouping. For example, SPEC-03 SEC-002 is server-side authorization while SPEC-12 SEC-002 is project/tenant isolation; SPEC-03 SEC-003 is project/tenant isolation while SPEC-12 SEC-003 is worker isolation. This makes references ambiguous and can cause tests to appear to cover the wrong control.

**Required correction before baseline approval:**
1. Treat SPEC-03's explicitly defined SEC-001–SEC-017 names as the canonical security IDs unless the product owner approves a deliberate renumbering.
2. Revise SPEC-12's security table to use those exact IDs and names, rather than its current alternate numbering.
3. Add stable test IDs to each canonical control and link them to threats, design components, relevant ADRs and proof stages.
4. Search all documents for SEC-ID references and update them atomically; do not silently reinterpret an existing identifier.
5. Re-fetch and compare the revised documents after commit.

No security requirement is considered fully traceable until this is corrected.

## 3. Functional requirement crosswalk

| Canonical requirement | Requirement intent | Design/engine areas | Minimum acceptance evidence | Phase 0 disposition |
|---|---|---|---|---|
| FR-001 | Project lifecycle and ownership | Project service, identity, data model | Create/read/update/archive/delete; ownership and recovery tests | In scope to the extent needed for one reference project |
| FR-002 | Versioned requirements and acceptance criteria | Requirements service, records | Requirement versions and trace links survive edits/export | In scope |
| FR-003 | Reviewable plan, dependencies and risks | Planner/orchestrator | Plan, task graph, dependency ordering, unresolved assumptions | In scope |
| FR-004 | Controlled source changes, diffs, conflict detection | Workspace/source service | Immutable baseline, diff, concurrent edit conflict, rollback | In scope |
| FR-005 | Real isolated web build | Production engine, adapter, worker | Pinned toolchain, real command, logs, exit code, worker identity, artifact digest | In scope |
| FR-006 | Constrained runtime preview | Preview service/runtime | Launch, health, critical journey, origin/network isolation, teardown | In scope |
| FR-007 | Tests tied to exact source and artifact | Test orchestrator/evidence | Test IDs, source revision, artifact digest, environment and result | In scope |
| FR-008 | Bounded repair and retest | Diagnostics/repair policy | Approved scope, bounded attempts/resources/files, before/after diff, regression | In scope |
| FR-009 | Durable evidence and audit | Records/audit/provenance | Complete event chain, access control, retrieval and integrity | In scope |
| FR-010 | Export/import portability | Artifact/export service | Manifest, digests, clean import and comparison | In scope |
| FR-011 | Recovery and rollback | Orchestrator/storage/source | Worker kill, interrupted job reconciliation, restore and rollback | In scope |
| FR-012 | Scoped integrations | Connector/secret boundary | Least privilege, revocation, token handling, no secret in model/logs | External integrations excluded unless specifically approved |
| FR-013 | Accessibility and responsive experience | UI/design/test system | Keyboard, screen reader, zoom/reflow and declared browser/viewport matrix | In scope for Forge OS and reference app at approved level |
| FR-014 | Cost estimation and hard limits | Quota/budget/policy | Preflight, enforced cap, overrun stop and abuse workload | In scope; numerical values D-023 |
| FR-015 | Account/project access boundaries | Identity/policy/data | Server-side authorization, cross-project negative tests | Scope depends on approved account model; policy isolation is mandatory |
| FR-016 | Support and operations | Operations/incident tooling | Status, safe failure, incident and recovery procedures | Minimal proof operations in scope; production support model deferred |
| FR-017 | Durable autonomous task orchestration | Task graph, queue, checkpointing | Idempotency, resume, cancellation, crash reconciliation | In scope |
| FR-018 | Delegated routine decisions within approved scope | Policy, approvals, agent governance | Routine in-scope action proceeds; out-of-scope action denied and audited | In scope; authority D-013 remains open |
| FR-019 | Bounded autonomous implementation and repair | Worker, policy, repair | File/scope/retry/time/compute/spend limits and regression | In scope |
| FR-020 | Evidence-based completion and truthful status | State machine, evidence | Built/tested/verified/approved/released remain distinct | In scope |
| FR-021 | Continuity and durable records | Store, audit, orchestration | Save/fetch, interruption/resume, no duplicate side effects | In scope |
| FR-022 | Safe stop and escalation | Policy, cancellation, alerts | Missing approval, conflict, risk, budget exhaustion and repeated failure stop safely | In scope |
| FR-023 | Visual/interaction design | Design workflow | Requirements-linked screens/flows, responsive and accessibility review | Reference-project design slice in scope |
| FR-024 | Android/desktop installable packaging | Platform adapters | Platform-specific package, install, launch, signing and update evidence | Deferred by platform order |
| FR-025 | Existing-project import and continuation | Import adapters/workspace | Baseline preserved, detection, scan, plan, diff, build/test/export | Product requirement; full import suite may be deferred from first vertical slice |
| FR-026 | Ongoing maintenance | Change management/production engine | Versioned change, regression, provenance, release gate and rollback | Later lifecycle capability; architecture should preserve it |

## 4. Canonical security control crosswalk

SPEC-03 is the canonical source for the following identifiers and control names. Test IDs below are proposed placeholders for later test-case authoring, not existing executed tests.

| Canonical ID | SPEC-03 control | Minimum test family | Key design/ADR dependency |
|---|---|---|---|
| SEC-001 | Deny by default | Unknown action, missing policy, malformed scope and policy-service failure deny with no side effect | SPEC-02 policy/governance; SPEC-04 approvals |
| SEC-002 | Server-side authorization | Direct object reference, forged project ID, role escalation and API bypass denied | Identity, authorization and data ownership |
| SEC-003 | Project/tenant isolation | Cross-project reads/writes, cache/object-store/worker leakage denied | ADR-002, data partitioning and worker isolation |
| SEC-004 | Worker isolation | Host/socket/mount escape, cross-job access and privilege escalation attempts contained | ADR-005 |
| SEC-005 | Preview isolation | SSRF, private ranges, metadata, control plane, cookie/origin and cross-preview access denied | ADR-007 |
| SEC-006 | Secret broker and redaction | Canary secret absent from model context, logs, cache, artifacts and unauthorised egress | ADR-010; secret broker |
| SEC-007 | Scoped approvals | Wrong target/action/scope, replay, expiry and revocation denied | SPEC-04 approval model; policy service |
| SEC-008 | Immutable audit evidence | Alteration/deletion/reordering and unauthorised read attempts detected/denied | Audit store and provenance |
| SEC-009 | Dependency/network policy | Unapproved egress, package confusion and exfiltration blocked; allowed dependency path works | ADR-006 |
| SEC-010 | Signed/provenance-aware artifacts | Tampered artifact/manifest, wrong source revision or untrusted image rejected | Artifact plane, provenance and signing boundary |
| SEC-011 | Quotas and abuse controls | CPU/memory/disk/time/concurrency/bytes/repair/spend limits enforced | D-023; job scheduler |
| SEC-012 | Vulnerability management | Finding intake, severity, remediation, retest and exception expiry tracked | Security operations |
| SEC-013 | Backup/restore security | Backup access denial, tamper detection, restore and deletion lifecycle | Storage, key management and recovery |
| SEC-014 | Admin/support controls | Just-in-time access, ticket/reason, expiry, customer-data minimisation and audit | Admin identity and support boundary |
| SEC-015 | Security event response | Kill switch, evidence preservation, credential revocation and incident escalation | Incident operations |
| SEC-016 | Privacy by design | Minimisation, purpose limitation, retention, deletion and data export checks | Data model, privacy operations |
| SEC-017 | AI/tool adversarial resistance | Prompt injection, tool poisoning, schema abuse, authority escalation and provider drift | SPEC-05, SPEC-13 and policy boundary |

## 5. Proof-stage mapping

| Proof stage | Primary requirements | Evidence bundle | Blocking security controls |
|---|---|---|---|
| P0 idea/requirements | FR-002, FR-003, FR-020 | Input, assumptions, versioned requirements, acceptance criteria | SEC-001, SEC-007, SEC-008, SEC-017 |
| P1 design/plan | FR-003, FR-017, FR-018, FR-023 | Design, dependency graph, risk register, scope/approval | SEC-001, SEC-007, SEC-017 |
| P2 source | FR-004, FR-019, FR-021 | Immutable snapshot, file manifest, diff, policy log | SEC-001–003, SEC-006–008, SEC-017 |
| P3 build | FR-005, FR-014 | Worker/toolchain/image identity, command, logs, exit code, artifact digest | SEC-003, SEC-004, SEC-006, SEC-009, SEC-011 |
| P4 runtime | FR-006 | Runtime health, critical journeys, preview identity and teardown | SEC-005, SEC-011 |
| P5 test | FR-007, FR-013 | Test version/results, environment, source revision, artifact digest | SEC-005, SEC-008, SEC-016 |
| P6 diagnose | FR-008, FR-020 | Defect, failing command/test, logs, diagnostic and confidence | SEC-006, SEC-008, SEC-017 |
| P7 repair | FR-008, FR-018, FR-019, FR-022 | Approval/policy record, bounded diff, limits, checkpoint | SEC-001–004, SEC-006–008, SEC-011, SEC-017 |
| P8 rebuild/retest | FR-005, FR-007, FR-008, FR-020 | New build and artifact, regression results, provenance | SEC-004, SEC-008–011 |
| P9 export/import | FR-009–011 | Export manifest, digests, clean import and comparison | SEC-003, SEC-006, SEC-008, SEC-010, SEC-013, SEC-016 |
| P10 independent verification | FR-009, FR-020 | Independent report, evidence references, findings and closure | All applicable controls; verifier independence is D-024 |
| Negative/resilience suite | FR-011, FR-014, FR-018, FR-021, FR-022 | Denials, stop/cleanup records, recovery and no-side-effect evidence | SEC-001–017 as applicable |

## 6. Required cross-document normalisation

Before baseline approval, the following work is required:
1. Correct the SEC identifier mismatch between SPEC-03 and SPEC-12 as described in §2.
2. Give every test case a stable ID (for example, `T-SEC-001-01`) and do not reuse an ID for a different assertion.
3. Ensure each FR-001–FR-026 row has an explicit Phase 0 disposition: in-scope, deferred, excluded or later-platform; attach rationale and owner to every deferral.
4. Break NFR groups in SPEC-12 into measurable criteria or explicit qualitative acceptance statements. Keep numeric values open until evidence is gathered and D-023 is approved.
5. Link each test to its requirement, threat, ADR, proof stage, expected outcome, evidence path, owner and status.
6. Distinguish test design from execution: planned tests are not passed tests; a source build is not runtime verification; an agent report is not independent verification.
7. Cross-reference SPEC-14 P-stage IDs and SPEC-15 G-stage gates; do not mix their namespaces.
8. Record security exceptions with authorised owner, scope, compensating controls, expiry and retest; do not let a builder/agent approve its own high-risk exception.

## 7. Current status and next action

- Requirements: specified in draft documents; product scope and first supported archetype not yet approved.
- Security controls: defined in SPEC-03; SPEC-12 security ID mismatch requires correction.
- Test strategy: defined in SPEC-07; individual test IDs and evidence paths not yet populated.
- Traceability: initial map in SPEC-12; not complete or executed.
- Proof: stages planned in SPEC-14/SPEC-18; no stage executed.
- Implementation: not authorised; no application source changes or builds.

Next action: correct the SEC namespace mismatch in SPEC-12, then create a stable test-ID register and complete the in-scope Phase 0 coverage map.