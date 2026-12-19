# Forge OS — Architecture Blueprint
**Status:** Proposed logical architecture; technology choices intentionally open  
**Version:** 0.1  
**Decision rule:** no stack selection becomes binding until a recorded ADR is accepted.

## 1. Architectural objective
Deliver a secure, recoverable, web-first software factory with a small initial operational footprint. Prefer a modular monolith for the control plane, with separately isolated execution workers. Split services only when measured security, scaling, reliability or ownership needs justify it.

## 2. Logical architecture
**User interface** → **API/control plane** → identity and project services → workflow orchestrator → policy/approval service → durable job queue → isolated execution plane → artifact/evidence plane → preview/export services.

Cross-cutting capabilities: audit, secrets, cost/quotas, provider adapters, observability, backup/recovery, support/admin controls and release management.

### Planes and trust boundaries
- **Control plane:** accounts, projects, requirements, permissions, job orchestration, approvals and metadata. It must not execute user build scripts.
- **Execution plane:** disposable workers for dependency resolution, builds, tests and repair. Treat all project content and commands as hostile. No ambient credentials or unrestricted network.
- **Artifact/data plane:** source snapshots, logs, test results, exports, artifacts and provenance. Enforce object-level authorisation, integrity and retention.
- **Preview plane:** isolated origin/network boundary for untrusted running applications. Prevent access to control-plane cookies, internal services, metadata endpoints and other projects.
- **Provider boundary:** AI, source-control, hosting and other integrations accessed through narrow adapters and scoped credentials.

## 3. Proposed modules and ownership
1. Identity & Access: accounts, sessions, roles, organisation membership, MFA/step-up policy.
2. Project Service: project lifecycle, ownership, membership, source references and settings.
3. Requirements & Planning: requirements, acceptance criteria, plans, dependency graph.
4. Source Workspace: snapshots, branches/workspaces, diffs, merge/conflict detection.
5. Workflow Orchestrator: durable state machine, idempotency, cancellation, retries and deadlines.
6. Policy & Approval: policy decisions, approval tokens, scope and expiry.
7. Production Engine: adapter selection, build/test/preview/repair lifecycle.
8. Worker Manager: worker provisioning, isolation profiles, quotas, teardown.
9. Artifact & Evidence: immutable artifact identity, logs, test evidence, manifests and export.
10. AI Gateway: model/provider adapters, schema validation, budgets and evaluation metadata.
11. Integration Manager: connection registry, scopes, secret references and revocation.
12. Audit & Compliance: append-only events, retention/legal hold and evidence access.
13. Billing/Entitlements: only if selected product model requires it.
14. Operations: health, metrics, alerts, incidents and runbooks.

Each module owns its data and exposes versioned contracts. Avoid direct writes into another module's tables. Events are versioned, authenticated, idempotent and carry correlation and causation IDs.

## 4. Core workflow
1. Authenticate user and resolve project membership.
2. Capture request and classify its risk/authority requirements.
3. Create a versioned plan and acceptance criteria.
4. Evaluate policy; request approval where required.
5. Freeze source snapshot and toolchain/environment identity.
6. Queue a job with explicit inputs, budgets and permissions.
7. Provision disposable worker and scoped network policy.
8. Execute only allow-listed job stages; capture logs and exit status.
9. Store output in quarantine; scan and compute digest.
10. Run runtime and acceptance tests in isolated preview.
11. Publish evidence and truthful status; teardown worker/preview.
12. Export or hand off artifact only after checks and required approval.

## 5. Data and consistency
Use a relational system for transactional entities and state; object storage for large immutable blobs. A transactional outbox or equivalent prevents lost events between database and queue. Job execution is at-least-once tolerant: operations must be idempotent and duplicate delivery safe. State changes use optimistic concurrency/version checks. Do not assume distributed transactions across workers/providers.

## 6. Security architecture
- Policy enforcement is deterministic application code, not prompt instructions.
- Default deny for cross-project access, worker network, secrets and sensitive actions.
- Worker has no direct control-plane database access.
- Secrets are brokered just-in-time for a specific job and never exposed to model context.
- Worker egress is denied by default; permit only explicit package registries or approved endpoints through controlled proxy.
- Preview uses separate site/origin and network policy; no shared privileged cookies.
- Artifact quarantine precedes release/export.
- Audit security-sensitive actions and policy decisions.
- Rate-limit and budget all model, build, storage and network activity.

## 7. Resilience
Durable job state, leases/heartbeats, timeout, cancellation, idempotent retry, dead-letter handling, reconciliation, worker cleanup and orphan sweeps are required. A worker crash must not mark a job successful. Backups must be encrypted and restore-tested. Define RPO/RTO from product commitments; do not invent them.

## 8. Observability
Structured logs, metrics and traces share request, project, job, worker, source-revision and artifact identifiers. Redact secrets and personal data. Keep operational telemetry separate from customer source content. Alert on queue age, stuck jobs, worker leakage, budget exhaustion, failed backups, policy denial anomalies and preview isolation failures.

## 9. Technology decision matrix
Phase 0 must compare candidates for: language/runtime, frontend, API framework, relational database, queue, object store, identity, secrets manager, sandbox/VM isolation, container runtime, artifact scanning, source control, observability, hosting and deployment. Score security boundary, maturity, ecosystem, operability, portability, cost, team capability and exit strategy. Prototype high-risk assumptions before selection.

## 10. Mandatory architecture decisions
ADR-001 deployment model and trust zones.
ADR-002 account/tenant model and identity provider.
ADR-003 application language/framework and modular monolith structure.
ADR-004 database, queue and object storage.
ADR-005 worker isolation technology and threat assumptions.
ADR-006 build network/dependency policy.
ADR-007 preview isolation/origin strategy.
ADR-008 source workspace/version-control model.
ADR-009 AI provider and model abstraction.
ADR-010 secrets, signing and key management.
ADR-011 backup, RPO/RTO and recovery.
ADR-012 observability and retention.
ADR-013 artifact/provenance format.
ADR-014 hosting, deployment and regions.

## 11. Verification before approval
Produce context, container, component, deployment and data-flow diagrams; module contracts; threat model; failure-mode analysis; capacity/cost model; prototype evidence; migration and rollback plan. Independent reviewer must assess worker/preview isolation, authorization, secrets, data boundaries and release integrity. This blueprint is not a frozen implementation architecture.
