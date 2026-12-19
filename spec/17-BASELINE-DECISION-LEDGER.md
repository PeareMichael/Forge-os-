# Forge OS — Baseline Decision Ledger
**Status:** Draft consolidation; no product, architecture or implementation decision is accepted by this ledger  
**Version:** 0.1  
**Authority:** Read with SPEC-11 (open decision register), SPEC-13 (autonomous development), SPEC-14 (production proof), SPEC-15 (implementation baseline proposal) and SPEC-16 (architecture decision pack).

## 1. Purpose

This ledger is the single review aid for distinguishing established product constraints, recommended defaults, evidence gates, user-owned decisions, delegated routine engineering choices and deferred decisions. It reduces repeated decision requests without treating a recommendation, draft specification or automation preference as implementation permission.

SPEC-11 remains the detailed register of open decision IDs and their status. SPEC-02 remains the logical architecture blueprint and ADR catalogue. This ledger does not silently accept or supersede either.

## 2. Established product direction and constraints

The following are established programme constraints carried into the first implementation proposal:

1. Forge OS is a software creation platform, not merely a source-code generator. Its intended lifecycle includes idea capture, requirements, planning/design, real source creation, real build/compile, execution/preview, testing, diagnosis, bounded repair, rebuild/retest, verification, export/delivery and ongoing maintenance.
2. Platform sequence is **Web Factory first, Android Factory second, Desktop Factory third**. Android and desktop toolchains are later phases; the initial architecture should preserve replaceable platform adapters without making those toolchains first-release requirements.
3. A web proof must demonstrate a real running application and reviewable artifact. A mock build, generated source alone, model assertion or static-only demonstration is insufficient as the primary production proof.
4. The first proof is bounded to a single supported web archetype and synthetic/non-production data. The project/task tracker described in SPEC-14 and SPEC-15 is a candidate, not an approved reference project.
5. The control plane must not execute untrusted project build scripts. Build/test workers and running previews require separate, defensible isolation boundaries.
6. Permissions are enforced outside model instructions. No agent, model, worker or integration can grant itself authority or silently widen scope.
7. Recommendations remain proposals until recorded with evidence, authorised approval, date and status. Work states (proposed, planned, in progress, completed, tested, verified, approved, released) must not be conflated.
8. Records, checkpoints, audit events, source revision identity, test results and artifact provenance must support continuity and independent review.
9. User preference is high practical automation: routine engineering, sequencing, compatible technology choices, testing and bounded repair should be handled by Forge OS within approved scope, with interruptions reserved for essential decisions and blockers.
10. These constraints do not authorise application source changes, code execution/builds, external service connections, spending, credentials, production access, deployment or publication.

## 3. Recommended technical defaults — not accepted decisions

The following defaults are recommended for evaluation because they align with the current architecture and proof requirements. They are not frozen technology selections or ADR approvals.

| Area | Recommended default | Acceptance evidence / condition |
|---|---|---|
| Control plane | Modular monolith with explicit module contracts | Vertical-slice maintainability, security and operational review |
| Execution | Disposable, strongly isolated workers; no ambient control-plane credentials | Adversarial containment, resource enforcement, teardown and independent review |
| Preview | Separate origin and constrained network boundary | SSRF/private-network, cookie separation, cross-preview and expiry tests |
| Policy | Deterministic central policy/approval enforcement | Negative tests prove prohibited side effects do not occur |
| Orchestration | Durable jobs, idempotency, checkpoints, cancellation, bounded retries and crash reconciliation | Worker/orchestrator interruption and duplicate-side-effect tests |
| Source | Immutable snapshots, isolated workspaces and reviewable diffs | Conflict, rollback, import/export and recovery tests |
| Data | Relational semantics for durable records; object storage semantics for immutable artifacts | Restore, access-control, integrity and operational comparison |
| Network | Default-deny egress with a controlled allowlist/proxy for necessary dependencies | Dependency install and exfiltration-denial tests |
| Provenance | Portable manifest linking source, toolchain, dependencies, job, tests and artifact digests | Tamper, repeatability and clean-import verification |
| AI | Provider-neutral adapter; policy and validation outside the model | Task-quality, safety, data-terms, availability and cost evaluation |
| Tests | Unit/contract tests plus browser-driven acceptance tests against the live preview | Requirement-linked results bound to exact source/artifact revision |
| Service decomposition | Avoid microservices initially; split only when evidence justifies it | Measured security, scaling, reliability or ownership need |

Specific languages, frameworks, database products, queues, storage vendors, AI providers, cloud providers, regions and commercial arrangements remain open unless an ADR is separately accepted.

## 4. Evidence and proof gates

The following gates are mandatory for the bounded Web Factory proof. They are not optional merely because the user prefers automation.

| Gate | Required disposition before proof execution |
|---|---|
| Reference project | D-021 resolved: approved brief, archetype, requirements, critical journeys, data plan and acceptance criteria |
| Environment and trust zones | D-022 resolved: proof environment, worker/preview boundaries, network policy, cleanup and access model approved |
| Worker isolation | ADR-005 has sufficient threat-led prototype evidence for the selected scope; normal containers alone are not assumed safe |
| Dependency egress | ADR-006 policy defined and tested; default-deny with only justified destinations |
| Preview isolation | ADR-007 design and negative tests defined for the selected preview model |
| Source/versioning | ADR-008 model defined, with conflict and recovery behaviour tested |
| Core durable state | ADR-004 choices fixed or explicitly deferred with a safe proof substitute and no loss of required audit/evidence |
| Resource and repair limits | D-023 resolved: exact CPU, memory, disk, concurrency, wall-clock, network, file-change, retry, preview-retention and spend ceilings; enforcement points identified |
| Independent verification | D-024 resolved: named verifier/arrangement, independence boundary, evidence access and review criteria |
| Run sheet | SPEC-14 run sheet complete, with no unknown safety-critical fields |
| Traceability | In-scope requirements link to design/ADR, test IDs, evidence, owner and status in SPEC-12/SPEC-07 |
| Security and residual risk | Threat assumptions, residual risks, owners and stop conditions recorded; required independent review completed |
| Implementation authority | Exact baseline, protected paths, scope, exclusions and approval recorded by the user |

A prototype that executes untrusted code, uses credentials, connects an external service, incurs spend or makes consequential changes requires a separately approved scope. This ledger itself does not authorise such a prototype.

## 5. User-owned decisions and explicit approval boundaries

The user retains authority over product direction and consequential commitments. Approval is required when a choice materially changes the product, creates an external commitment or accepts a material risk.

| Decision class | Required handling |
|---|---|
| Product/customer segment and first-release promise | Present a concise recommendation and material trade-offs; obtain user approval where it changes the product commitment |
| Reference project and proof scope (D-021) | Obtain explicit approval of the proposed brief, requirements and bounded scope |
| Proof environment/provider (D-022) | Obtain approval for the selected environment and any external account, data transfer, credential or spend |
| Numerical limits (D-023) | Propose conservative values with rationale; obtain approval of the bounded proof limits before execution |
| Independent verifier (D-024) | Record and obtain agreement on the independence arrangement and any external review commitment |
| Spend/paid services | Explicit approval of provider, amount/cap and purpose before commitment |
| Credentials, integrations and data sharing | Explicit, scoped permission; least privilege, revocation and data-term review |
| Destructive or irreversible changes | Action-specific approval and recoverability plan |
| Production data, public deployment, publication or customer-visible release | Separate explicit approval and relevant release gates |
| Legal/privacy commitments or acceptance of high residual security risk | Qualified review and explicit authorised decision; never infer acceptance from silence |
| Material scope change or weakening of controls | Stop, explain impact and obtain approval |

Approval of the implementation baseline does not grant blanket approval for these separate actions.

## 6. Routine decisions delegated after baseline approval

Once the user has explicitly approved the exact bounded implementation baseline and task scope, Forge OS should make routine, reversible, in-scope decisions without repeated prompts. These include:

- Compatible language/framework/library choices where the baseline leaves room for selection.
- Internal module structure, code patterns, naming and ordinary implementation details.
- Task ordering and specialist-role allocation within the agreed dependency plan.
- Routine test tooling, additional tests and documentation needed to meet acceptance criteria.
- Bounded diagnosis, repair, rebuild and regression testing within approved retry/file/resource limits.
- Low-impact reversible interface details consistent with the approved design.
- Checkpointing, record updates and evidence collection.

Material choices must be recorded with rationale. Delegation is bounded by the approved scope, budget, risk policy, resource ceilings and stop conditions. If a routine choice would create a new external commitment, materially change the product, weaken a control or exceed a limit, it is no longer routine and must stop for approval.

## 7. Decisions that may be deferred

A decision may remain open only when the approved proof scope does not depend on it. Deferral must record the reason, owner, trigger, consequence and latest safe decision point.

Potentially deferrable for the first local/non-production web proof, subject to scope confirmation:

- Hosted SaaS provider, production region and public deployment model (ADR-014 / D-003 / D-006).
- Multi-user organisation/tenant features if the proof is genuinely single-owner and the data model preserves future boundaries (ADR-002 / D-004).
- Commercial model, billing and customer entitlements (D-015 / D-016).
- Production SLO, availability, RPO/RTO and on-call commitments, provided no public service is offered and proof recovery tests still have explicit pass criteria (D-017 / D-018).
- Android and desktop toolchain, signing and package details until their platform phases.
- Signing-key infrastructure for the web-only proof if no signing operation is in scope.
- Provider-specific production observability and long-term retention values, provided proof logs/evidence and privacy-safe retention are defined.
- Full-stack/database-backed archetypes if the approved reference project does not require them; this must not be represented as proof of full-stack capability.

Not deferrable for untrusted build/runtime proof: worker isolation, dependency network controls, preview isolation, source revision integrity, deterministic permission enforcement, bounded execution/repair, cleanup, evidence binding, and safe-stop behaviour.

## 8. Authority and document precedence

Use this precedence to resolve apparent differences:

1. **User-approved product direction and action-specific approvals** govern user-owned choices and permission boundaries.
2. **ROADMAP.md** governs programme scope, platform sequence and phase order.
3. **SPEC-11** is the detailed register of open decisions and their status; it is not superseded by recommendations elsewhere.
4. **SPEC-02** defines the logical architecture and required ADR catalogue.
5. **SPEC-03 and SPEC-04** define security threats, trust boundaries, data and permission controls; SPEC-05 defines agent governance. Security/policy constraints cannot be weakened by implementation convenience.
6. **SPEC-06 and SPEC-07** define production-engine behaviour and acceptance/testing evidence; **SPEC-12** maps requirements to tests/evidence.
7. **SPEC-13** defines autonomy and approval boundaries; **SPEC-14** defines the ordered production proof; **SPEC-15** defines the proposed bounded implementation slice; **SPEC-16** supplies candidate ADR directions and evidence requirements.
8. **This SPEC-17** consolidates status and decision handling but cannot change the authority or status of the documents above.

Where a document says a decision is open, proposed or unapproved, it remains so until the authoritative decision record is updated. A deferral is not acceptance. A recommendation is not approval. A proof plan is not proof evidence.

## 9. Implementation approval condition

Application implementation may begin only after all of the following are true:

1. The exact first Web Factory vertical-slice scope, reference project, supported archetype, requirements and exclusions are reviewed.
2. Required architecture/security decisions for that scope are accepted or explicitly deferred with a safe, documented substitute; critical worker, dependency and preview boundaries have sufficient evidence.
3. D-021 through D-024 are resolved for the proof.
4. Resource, network, repair, time, storage and spend limits are numerical, enforced and included in the approved run sheet.
5. The data, permissions, task authority, audit, source revision and recovery models are coherent across the relevant specifications.
6. Acceptance criteria, requirement-linked tests, evidence binding and independent verification are defined.
7. Residual risks have owners and required specialist review; no unresolved critical/high risk is silently accepted.
8. The implementation scope, protected paths, permitted operations, exclusions and separate approval gates are written down.
9. The user explicitly approves that reviewed baseline and bounded scope.

The approval should identify the baseline document/version (and repository commit when available), the exact scope and any approved limits. Until then, continue documentation, analysis and non-consequential planning only. Do not change application source, run builds or execute untrusted project code.

## 10. Current consolidated status

- Product direction: web-first, Android second, desktop third; full real software lifecycle required.
- Architecture direction: recommended, not technology-frozen.
- SPEC-11 decisions D-001–D-024: open unless individually updated through the decision workflow.
- ADR-001–ADR-014: no ADR accepted by SPEC-16; status must be recorded individually before freeze.
- D-021–D-024: unresolved proof gates.
- Reference project: candidate only.
- Numerical proof limits: not selected.
- Proof environment/provider: not selected.
- Independent verifier: not appointed/confirmed.
- Implementation baseline: proposal only; user approval outstanding.
- Application source changes/builds: not authorised and not started.

## 11. Next work sequence

1. Complete a requirement/decision crosswalk between SPEC-11, SPEC-12, SPEC-02, SPEC-03, SPEC-04, SPEC-06 and SPEC-07; record any exact gaps or contradictions.
2. Prepare the SPEC-14 proof run sheet as a draft with known fields filled and unresolved values clearly marked; do not invent limits or environment details.
3. Prepare a concise baseline approval pack containing the reference-project brief, scope, evidence-backed ADR recommendations, proposed bounded limits and explicit approval statement.
4. Request user approval only when the pack is complete enough to make the decision meaningful.
