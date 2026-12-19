# Forge OS — Web Factory ADR Review and Decision Sequence
**Status:** Recommendation and sequencing record only; no ADR accepted  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-13–SPEC-18, SPEC-20–SPEC-29

## 1. Purpose and authority

SPEC-16 identifies fourteen architecture decisions and candidate directions. This review makes their dependencies, recommended disposition and evidence gates explicit so that decisions can be taken in the right order. It does not accept an ADR, select a vendor or technology, authorise an account, credential, spend, source change, build, untrusted execution or deployment.

A recommendation below is not a decision. An ADR is accepted only through its own decision record with evidence, owner/approver, date, rationale and reconsideration trigger. Where the user owns a consequential decision, the record remains Open until explicitly approved.

## 2. Recommended disposition summary

| ADR | Topic | Recommended disposition for review | Decision dependency | Minimum evidence / gate |
|---|---|---|---|---|
| ADR-001 | Proof deployment and trust zones | Defer public/hosted deployment choice; decide the concrete isolated Phase 0 trust zones with D-022 | D-021 scope and D-022 environment | Data-flow/trust-boundary map, identity of control plane/worker/preview/artifact zones, teardown and access evidence |
| ADR-002 | Identity and account model | Accept single-owner Phase 0 model only if D-021 scope excludes multi-user access; preserve explicit project/owner boundaries in data contracts | D-021, SEC-002/003 | Ownership model, server-side authorization tests, cross-project negative tests, recovery implications |
| ADR-003 | Control-plane language/framework | Keep open until the implementation baseline review; then choose one mature typed stack based on prototype and maintenance evidence | D-021 requirements, architecture baseline | Thin vertical prototype, schema/API validation, test/observability capability, support/licence/security review |
| ADR-004 | Database, queue and object storage | Prefer relational durable state, idempotent durable jobs and immutable artifact storage semantics; defer physical vendors if a safe local proof substitute exists | D-021 data needs, D-022 environment, D-023 limits | Crash/replay and duplicate-side-effect test, transactional consistency design, restore/integrity proof, operational/cost comparison |
| ADR-005 | Worker isolation | Blocking: require disposable hardened VM/microVM or demonstrably equivalent containment; ordinary application containers alone are insufficient evidence for hostile build execution | D-022, SEC-004, D-023 | Threat-led containment review, host/peer isolation evidence, resource enforcement, teardown inventory, independent review |
| ADR-006 | Dependency and network policy | Blocking: default-deny egress with narrowly approved package routes, pinned dependencies and integrity verification | D-022, D-023, SEC-009 | Actual enforcement-point configuration, denied alternate routes, approved registry retrieval, package digest/provenance evidence |
| ADR-007 | Preview isolation | Blocking: separate origin and constrained network boundary; do not share control-plane authority or ambient credentials | D-022, SEC-005 | Private/metadata/control-plane route denial, origin/cookie separation, cross-preview isolation, expiry and cleanup evidence |
| ADR-008 | Source workspace and versioning | Blocking for source writes: immutable baseline/revision, isolated workspace, reviewable diff, conflict detection and non-destructive rollback | D-021 scope, FR-004, D-023 | Concurrent edit, stale-write rejection, rollback and recovery tests; source/artifact digest binding |
| ADR-009 | AI provider/model adapter | Preserve provider-neutral interface; defer provider selection until a real provider is required and terms/data handling are reviewed | D-021 data classification, D-022, D-013 | Task-quality evaluation, prompt-injection/tool policy tests, data terms, latency/availability/cost and fallback assessment |
| ADR-010 | Secrets and key management | No secrets in model context; scoped references and just-in-time access only if the proof requires secrets; defer signing keys from web proof | D-013, D-022, SEC-006 | Canary non-disclosure, log/artifact redaction, egress denial, revocation and access audit |
| ADR-011 | Backup and recovery | Require durable checkpoint/recovery semantics for the proof; defer production backup service and numeric RPO/RTO unless the approved architecture includes them | D-021, D-022, NFR-REL, SEC-013 | Fault interruption/reconciliation, restore-integrity evidence if backup exists, explicit applicability/deferral if absent |
| ADR-012 | Observability and retention | Require minimal correlated, privacy-safe operational events and evidence binding; defer provider-specific observability and long-term retention choices | D-021, D-022, NFR-OPS/NFR-PRIV | Diagnostic scenario review, redaction/privacy review, access and retention policy, cost/retention rationale |
| ADR-013 | Artifact and provenance | Blocking for proof export/verification: portable manifest binds content digest, source revision, toolchain, environment, command, dependencies and test evidence | FR-005/007/009/010, D-021 | Tamper rejection, repeatable manifest generation, clean import and source/artifact/test linkage |
| ADR-014 | Hosting, deployment and regions | Defer hosted SaaS provider, production region and public deployment; maintain a replaceable deployment adapter boundary | D-022 only if hosted proof is later proposed | Security/privacy/jurisdiction/cost/exit analysis and separate explicit user approval; no public release in Phase 0 |

## 3. Dependency sequence

The ADRs should not be accepted as one undifferentiated batch. Use this order:

1. **Define proof scope:** resolve D-021 sufficiently to establish user journeys, data classes, ownership model and in-scope requirements.
2. **Map trust zones:** prepare ADR-001 data-flow and boundary model, then evaluate actual D-022 environment candidates. Do not select a provider by assumption.
3. **Prove mandatory execution boundaries:** ADR-005 worker isolation, ADR-006 dependency egress and ADR-007 preview isolation. These are hard prerequisites before any untrusted build or runtime execution.
4. **Define source integrity:** ADR-008 immutable revision/workspace/conflict/rollback model before source writes.
5. **Define durable state and evidence:** ADR-004 data/job/artifact semantics and ADR-013 provenance; use a local proof substitute only if it preserves the required guarantees.
6. **Set bounded operations:** derive D-023 numerical limits from the approved workload and environment; map each limit to an enforcement point and stop test.
7. **Resolve agent and secret boundaries:** finalise D-013 authority matrix and ADR-009 provider/data terms; ADR-010 only to the extent secrets are required.
8. **Complete recovery and operations:** ADR-011 and ADR-012 at the minimum scope required for reliable checkpoints, diagnostics, privacy and evidence.
9. **Defer production infrastructure:** ADR-014 and any hosted commercial choices remain deferred unless separately proposed and explicitly approved.
10. **Independent review and freeze:** arrange D-024; update SPEC-18, SPEC-23 and SPEC-26; then present the complete bounded implementation baseline for explicit user approval.

## 4. Hard blockers versus safe deferrals

### Hard blockers for the first real build/preview proof
- ADR-005: credible worker isolation and cleanup.
- ADR-006: enforceable dependency egress policy.
- ADR-007: enforceable preview isolation.
- ADR-008: source revision integrity and non-destructive conflict handling before source writes.
- ADR-013: artifact/source/test provenance before proof export or verified status.
- D-021 scope, D-022 environment, D-023 enforceable limits and D-024 review arrangement.
- Deterministic policy/approval enforcement and a functioning safe stop.

A design document alone is not evidence that these controls work. If the approved environment cannot demonstrate a boundary, the related proof stage must remain blocked; do not weaken the requirement to make the run appear successful.

### Potentially safe deferrals
- ADR-002 multi-user/organisation identity features, only if Phase 0 is explicitly single-owner and object boundaries are still designed/tested.
- ADR-003 exact stack until baseline review, but not beyond implementation freeze.
- ADR-004 physical vendor choices if a local substitute demonstrates durable state, idempotency and artifact integrity.
- ADR-009 specific model provider until needed; provider-neutral interface and deterministic policy remain.
- ADR-010 signing keys, if no signing operation is in the approved web proof.
- ADR-011 production backup service and numeric RPO/RTO if absent from the proof; checkpoint/recovery remains required.
- ADR-012 vendor-specific telemetry and long-term retention, while minimal privacy-safe logs/evidence remain required.
- ADR-014 hosted provider, region and public deployment.

Every deferral must name an owner role, trigger, consequence, target gate and latest safe decision point. "Not needed yet" alone is not a sufficient deferral.

## 5. ADR-to-requirement and test traceability

The following links make the review auditable against the existing requirement and test registers. A linked test ID is a planned case, not evidence of implementation or execution.

| ADR | Primary requirement/security links | Planned test links |
|---|---|---|
| ADR-001 — Trust zones | FR-006, FR-007; SEC-004, SEC-005, SEC-009 | T-SEC004-01, T-SEC004-02, T-SEC005-01, T-SEC005-02, T-SEC009-01, T-SEC009-02 |
| ADR-002 — Identity and account model | FR-001, FR-002; SEC-002, SEC-003 | T-FR001-01, T-FR002-01, T-SEC002-01, T-SEC003-01 |
| ADR-003 — Control-plane stack | FR-002, FR-013, FR-016; NFR-PERF, NFR-COMP, NFR-OPS | T-FR002-01, T-FR013-01, T-FR016-01, T-NFR-PERF-01, T-NFR-COMP-01, T-NFR-OPS-01 |
| ADR-004 — Durable state, queue and artifacts | FR-011, FR-012, FR-014; SEC-013; NFR-REL, NFR-PORT | T-FR011-01, T-FR012-01, T-FR014-01, T-SEC013-01, T-NFR-REL-01, T-NFR-PORT-01 |
| ADR-005 — Worker isolation | FR-006, FR-007; SEC-004, SEC-011, SEC-015 | T-SEC004-01, T-SEC004-02, T-SEC011-01, T-SEC015-01 |
| ADR-006 — Dependency egress | FR-006, FR-007; SEC-009, SEC-006 | T-SEC009-01, T-SEC009-02, T-SEC006-02 |
| ADR-007 — Preview isolation | FR-007; SEC-005, SEC-006 | T-SEC005-01, T-SEC005-02, T-SEC006-02 |
| ADR-008 — Source workspace/versioning | FR-004, FR-005, FR-014; SEC-010 | T-FR004-01, T-FR005-01, T-FR014-01, T-SEC010-01 |
| ADR-009 — AI provider/model adapter | FR-002, FR-003, FR-019; SEC-017; NFR-COST, NFR-PRIV | T-FR002-01, T-FR003-01, T-FR019-01, T-SEC017-01, T-SEC017-02, T-NFR-COST-01, T-NFR-PRIV-01 |
| ADR-010 — Secrets/key management | SEC-006, SEC-016 | T-SEC006-01, T-SEC006-02, T-SEC016-01 |
| ADR-011 — Backup/recovery | FR-014, FR-015; SEC-013; NFR-REL | T-FR014-01, T-FR015-01, T-SEC013-01, T-NFR-REL-01 |
| ADR-012 — Observability/retention | FR-016, FR-017; SEC-008, SEC-016; NFR-OPS, NFR-PRIV | T-FR016-01, T-FR017-01, T-SEC008-01, T-SEC016-01, T-NFR-OPS-01, T-NFR-PRIV-01 |
| ADR-013 — Artifact/provenance | FR-005, FR-009, FR-010; SEC-010 | T-FR005-01, T-FR009-01, T-FR010-01, T-SEC010-01, T-NFR-PORT-01 |
| ADR-014 — Hosting/deployment/region | FR-016, FR-017; SEC-016; NFR-COST, NFR-PRIV, NFR-OPS | T-FR016-01, T-FR017-01, T-SEC016-01, T-NFR-COST-01, T-NFR-PRIV-01, T-NFR-OPS-01 |

## 6. ADR acceptance record requirements


For each ADR, record:
- Exact decision and scope, including what is not being decided.
- Options considered, including no-change/defer.
- Linked requirements, threats, tests and proof gates.
- Evidence reviewed, limitations and unresolved assumptions.
- Selected option and rejected alternatives with rationale.
- Operational, security, privacy, accessibility, portability, cost and exit consequences.
- Decision owner/approver, approval date and status.
- Implementation verification tests and reconsideration trigger.
- Explicit deferral owner, trigger, consequence and target gate where applicable.

## 6. Current status

- ADR-001–ADR-014 remain proposed/open; none is accepted by this review.
- The recommendations above do not select a language, framework, database, queue, storage product, AI provider, cloud provider, region or commercial model.
- No worker or preview environment has been approved or tested.
- No source code, build, untrusted execution, external service, paid commitment or deployment is authorised.
- SPEC-23 remains **NOT READY FOR IMPLEMENTATION APPROVAL**.
- The next legitimate milestone is a decision-ready D-021/D-022 evidence pack, followed by D-023 limits and D-024 verification arrangements; then the blocking ADRs can be accepted on evidence.
