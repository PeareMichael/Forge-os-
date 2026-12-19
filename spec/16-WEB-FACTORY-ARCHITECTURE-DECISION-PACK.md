# Forge OS — Web Factory Architecture Decision Pack
**Status:** Proposed decision pack; no ADR is accepted by this document  
**Version:** 0.1  
**Purpose:** Make the first Web Factory implementation baseline reviewable without prematurely freezing unsupported choices.

## 1. Decision policy

This pack narrows the decisions required for the first Web Factory vertical slice. It records recommended defaults, evidence needed and explicit stop conditions. A recommendation is not an accepted decision. An ADR becomes accepted only when the decision owner, evidence, approval, date and reconsideration trigger are recorded.

Forge OS should choose routine technical details autonomously after the bounded implementation baseline is approved. Before that point, the user must approve the baseline and any consequential external commitments. No choice in this pack authorises paid infrastructure, credential use, source changes, code execution, production access or deployment.

## 2. Recommended architecture direction

Retain the SPEC-02 architecture:
- Modular monolith for the trusted control plane.
- Separate disposable execution workers for project builds and tests.
- Separate constrained preview boundary for generated applications.
- Artifact/evidence storage with immutable digests and source-revision linkage.
- Central deterministic policy/approval enforcement.
- Durable orchestration with idempotency, cancellation, checkpoint and recovery.
- Narrow adapters for AI providers, source control and platform-specific toolchains.

Do not start with microservices or a broad multi-agent distributed system. Logical specialist roles may initially be workflows coordinated by one orchestrator.

## 3. ADR decision matrix

| ADR | Decision | Recommended starting position | Evidence required before acceptance | Can be deferred? |
|---|---|---|---|---|
| ADR-001 | Proof deployment/trust zones | Disposable isolated development environment; no public service or customer data | Data-flow and trust-boundary review; isolation and teardown tests | Deployment model can remain open; proof environment cannot |
| ADR-002 | Identity/account model | Single-owner development workspace for Phase 0; design interfaces to support scoped identities later | Permission tests, account recovery/security needs | Yes, if no multi-user access in proof |
| ADR-003 | Control-plane language/framework | Choose one mature typed stack with strong API, validation, test and observability ecosystem; prefer consistency over multiple languages | Small vertical prototype, maintenance and security review | No for implementation freeze |
| ADR-004 | Database/queue/object storage | Relational source of truth; durable queue semantics; object storage for immutable large artifacts | Crash/replay prototype, transactional outbox or equivalent, restore test, cost/ops comparison | Physical service choices can be deferred for local proof if interfaces are fixed |
| ADR-005 | Worker isolation | Disposable hardened VM/microVM or equivalently strong isolation; never assume a normal app container alone defeats hostile build scripts | Adversarial escape test, host hardening, resource enforcement, cleanup and independent review | No for any untrusted build execution |
| ADR-006 | Dependency/network policy | Default-deny egress; controlled proxy/allowlist for necessary package registries; lockfiles and integrity verification | Dependency install prototype, exfiltration tests, package provenance | No for dependency resolution |
| ADR-007 | Preview isolation | Separate origin and constrained network boundary; deny private ranges, metadata and control plane | SSRF/private-network tests, cookie separation, expiry and cleanup | No for runtime preview |
| ADR-008 | Source workspace/versioning | Immutable snapshots plus isolated workspaces and reviewable patch/diff; optimistic concurrency | Concurrent-edit, rollback, import/export and recovery tests | No for source writes |
| ADR-009 | AI provider/model adapter | Provider-neutral interface; one provider selected only for approved proof; deterministic validation and policy outside model | Task quality, data terms, latency, cost, availability, prompt-injection and fallback evaluation | Provider selection may be deferred until proof execution |
| ADR-010 | Secrets/key management | No secrets in model context; secret references and just-in-time scoped access; no signing keys in first web proof | Secret-canary, log redaction, revocation and access audit | Signing-key decisions deferred until platform signing phase |
| ADR-011 | Backup/recovery | Versioned backup and restore-tested durable records; numerical RPO/RTO not promised until measured | Crash recovery, restore drill and data-loss analysis | Numeric service targets may be deferred |
| ADR-012 | Observability/retention | Structured correlated logs/metrics/traces; redact secrets and bind evidence to job/source/artifact | Diagnostic usefulness, privacy review, storage/retention cost | Provider-specific observability may be deferred |
| ADR-013 | Artifact/provenance | Content digest, source revision, toolchain/environment, build command, dependency lock and test evidence in a portable manifest | Tamper test, reproducibility and clean-import verification | No for proof export |
| ADR-014 | Hosting/deployment/regions | Do not select hosted SaaS provider or region during Phase 0; keep deployment adapter boundary | Security/privacy/cost/exit analysis and customer evidence | Yes; public deployment is excluded from first slice |

## 4. Phase 0 technical default candidates

These are candidate defaults to evaluate, not stack selections:
- **User interface:** a mainstream component-based web framework with TypeScript support and accessible component/testing ecosystem.
- **Control plane:** a single-language modular backend with schema validation, typed contracts, structured logs and mature test tooling.
- **State:** relational database semantics for durable project/job/approval state; object storage semantics for immutable artifacts.
- **Queue:** durable jobs with leases, idempotency keys, bounded retries and dead-letter/reconciliation handling.
- **Worker:** disposable isolated execution environment with hard CPU/memory/disk/time limits, no privileged host access and deny-by-default network.
- **Preview:** separate site/origin and egress boundary with short-lived preview identity and automatic teardown.
- **Source:** Git-compatible immutable revisions and reviewable diffs; no direct overwrite of a user's working tree.
- **Tests:** deterministic unit/contract tests plus browser-driven acceptance tests against the actual running preview.
- **AI:** provider adapter with structured outputs and evaluation; policy and permissions remain deterministic code.

The selected technologies must be recorded in ADRs with exact versions, support lifecycle, security posture, license, migration/exit strategy and operational ownership.

## 5. Required high-risk prototypes

Before accepting the corresponding ADRs, run these small, isolated experiments under a separately approved proof scope:

1. **Worker containment:** attempt host socket, filesystem, metadata and private-network access from a deliberately hostile test build; all prohibited paths must be denied.
2. **Preview containment:** run a test application attempting to reach control-plane endpoints, private IP ranges, metadata services and another preview; deny and audit.
3. **Durable orchestration:** kill a worker and interrupt the orchestrator at defined points; reconcile job state and resume without duplicate side effects.
4. **Source conflict:** mutate the base revision during an agent task; detect conflict and preserve both versions without silent overwrite.
5. **Build reproducibility:** repeat a pinned build from the same snapshot and compare outputs/manifest, documenting nondeterminism.
6. **Secret protection:** seed a canary secret in the approved secret broker and verify it never appears in model context, logs, artifacts or unapproved network traffic.
7. **Artifact integrity:** tamper with an exported artifact or manifest; integrity verification must fail.
8. **Cost stop:** exhaust the configured job budget; stop new work, preserve checkpoint and produce an accurate blocked status.

No prototype may use production credentials, real customer data, unapproved external services or public deployment.

## 6. ADR acceptance record template

Each ADR must include:
- ID and title.
- Context and linked requirement IDs.
- Options considered, including defer/no-change.
- Security, privacy, reliability, accessibility, portability, cost and complexity analysis.
- Prototype or external evidence.
- Selected option and rationale.
- Rejected alternatives and consequences.
- Implementation and migration implications.
- Owner/approver, approval date and status.
- Reconsideration trigger.
- Tests/evidence required to verify implementation.

## 7. Implementation-freeze gate

The Web Factory baseline is not ready to freeze until:
- The exact reference application and supported web archetype are approved.
- The proof environment and isolation model are approved.
- ADR-003, ADR-005, ADR-006, ADR-007 and ADR-008 have sufficient evidence for the selected proof scope.
- The data/queue/artifact choices needed for durable records are fixed or explicitly deferred with a safe local proof substitute.
- AI provider selection and terms are approved if a real provider is needed.
- Resource, retry, network and spend limits are measurable and enforced.
- Security threat assumptions and residual risks have named owners.
- SPEC-14 run sheet is complete.
- Independent verification arrangement is recorded.
- User explicitly approves the implementation baseline and bounded scope.

## 8. Decision status

No ADR is accepted by this document. The hosted SaaS model, provider, region, jurisdiction, commercial model and public deployment remain open. Android and Desktop implementation decisions remain later-phase work, although their adapter interfaces and evidence requirements remain in the roadmap.

This pack is intended to reduce routine decision burden while preserving the user's authority over product direction, external commitments, security-risk acceptance and implementation approval.
