# Forge OS — Phase 0 Proof Decision Brief
**Status:** Decision support only; no decisions made or execution authority granted  
**Version:** 0.1  
**Related:** SPEC-11, SPEC-14, SPEC-15, SPEC-16, SPEC-18, SPEC-23–SPEC-30

## Reference application candidate

SPEC-31 now contains the proposed Forge Board reference-application brief for D-021 review. It is a candidate only and does not close D-021 or authorise implementation. Review or amend the scope, journeys, synthetic fixtures, browser/accessibility target and acceptance criteria before selecting the Phase 0 workload.

## 1. Purpose and authority

This brief turns the remaining user-owned proof decisions into bounded, comparable choices. It records recommended defaults and the evidence needed to make each decision. It does not approve a reference project, provider, spend, credentials, numerical limits, verifier or implementation baseline. D-013 and D-021–D-024 remain Open in SPEC-11 until explicitly decided by the user.

## 2. Decision summary

| Decision | Recommended direction for review | What remains user-owned |
|---|---|---|
| D-013 — First-release agent autonomy | Graduated authority: autonomous planning and bounded execution only inside a reviewed, approved scope; separate approval for consequential actions | Approve the authority matrix and exact boundaries |
| D-021 — Reference project/archetype | One responsive, client-side project/task tracker with persistent synthetic state and several meaningful journeys; no backend unless essential to demonstrate the approved requirement | Approve the reference brief, journeys, design/accessibility target and acceptance scope |
| D-022 — Execution environment | First evaluate an already available, approved disposable environment; compare local and managed isolation only where evidence exists; no paid/external provider by default | Approve actual trust boundary, provider/account, credentials or spend if required |
| D-023 — Numerical limits | Set measurable hard ceilings for each resource and action; derive values from the selected environment's verified capacity and the reference workload, then test enforcement | Approve exact numbers and any spend ceiling |
| D-024 — Independent verification | Separate verifier context with fixed criteria and read-only evidence access; independent qualified security review for high-risk boundary claims | Name/approve verifier and independence arrangement |

## 3. D-013 — First-release agent autonomy

### Options
- **A. Human approval for every source change:** simplest authority model, but slows the proof and fails to demonstrate bounded autonomous production.
- **B. Bounded pre-approved tasks:** permit the system to plan and execute a specifically approved task graph within fixed files, tools, resources and acceptance criteria; require approval for scope expansion or consequential actions.
- **C. Graduated authority:** combine B with explicit levels for observe, plan, execute approved scope, verify/repair and prepare delivery; release/publication remains a separate approval.

### Recommended direction
Option C, implemented conservatively. The approved baseline should define what can be done without another prompt, the maximum repair/retry and resource limits, and stop conditions. No autonomous policy self-expansion. No spend, credential expansion, destructive/irreversible operation, production-data access, legal commitment or public deployment without separate approval.

### Required evidence before decision
Threat-model review; action/approval matrix; source-change boundary; safe-stop and replay tests; audit/checkpoint proof; cost/resource caps; clear user-visible states.

## 4. D-021 — Reference project and web archetype

### Options
- **A. Static marketing page:** low effort, but does not prove meaningful application state, CRUD journeys, recovery or substantial testing.
- **B. Responsive client-side project/task tracker:** meaningful create/edit/complete/filter/search flows, persistent synthetic state, empty/loading/error states and responsive screens; avoids introducing backend infrastructure unless explicitly needed.
- **C. Full-stack project tracker:** adds API, database, authentication and migration concerns; stronger production breadth but substantially expands the first proof's security and operational boundary.

### Recommended direction
Option B. It is a useful minimum vertical slice for the full lifecycle while keeping the initial trust boundary narrow. A candidate journey set is create project/task, edit, complete/reopen, filter/search, recover after interruption and export/import. This is a proposal, not an approved application specification.

### Required evidence before decision
Approved product brief; screen/state/flow inventory; supported browser and accessibility target; synthetic data plan; acceptance assertions; explicit exclusions; link to FR and test IDs.

## 5. D-022 — Proof execution environment and provider

### Options
- **A. Existing local/disposable capability:** potentially lowest external dependency and spend; must prove isolation, reproducibility, cleanup, network restriction and operability.
- **B. Managed isolated worker:** may improve repeatability and operations; introduces provider trust, account, region, credentials, network and possible spend decisions.
- **C. Hybrid:** control plane remains separate while jobs run in disposable workers; only appropriate if the actual trust boundary and lifecycle can be demonstrated end to end.

### Recommended direction
Do not select a provider on marketing claims. Inventory currently available approved capability first. Choose the simplest environment that can demonstrate disposable worker isolation, constrained preview, dependency egress control, artifact integrity, cleanup and repeatable recovery. If no existing capability meets the evidence threshold, present a provider comparison and stop for explicit approval before external account creation, credential use or spend.

### Required evidence before decision
Architecture and data-flow diagram; isolation configuration and independent review; preview-origin/network policy; dependency allowlist; secret handling; teardown proof; data region/retention terms if managed; cost estimate and approval boundary.

## 6. D-023 — Numerical proof limits

### Limit categories
The approved run sheet must contain an explicit value, unit, enforcement point, measurement source, stop behaviour and evidence reference for each applicable category:

- Maximum wall-clock per job and total proof run.
- CPU, memory, disk and process ceilings per worker.
- Maximum concurrent jobs/workers.
- Dependency egress destinations, bytes and time window.
- Maximum repair attempts per defect and total.
- Maximum files and diff size per autonomous change.
- Preview lifetime, idle timeout and maximum simultaneous previews.
- Maximum per-job and aggregate spend; warning threshold and hard stop.
- Maximum queue wait/retry count and bounded cleanup window.

### Selection method
1. Resolve D-021 workload and D-022 environment first.
2. Measure a small, explicitly approved baseline without exceeding a separately approved cap.
3. Derive conservative ceilings with margin below verified capacity.
4. Choose spend caps before any metered execution; default to zero paid spend until approved.
5. Map each limit to an enforcement point and a deterministic negative test.
6. Record the owner and action when a limit is reached.

No numeric values are proposed here because the provider, environment, workload and spend authority are not established. Invented values would create false safety assurance.

## 7. D-024 — Independent proof verification

### Options
- **A. Internal second-pass review:** different execution context and reviewer, fixed criteria and read-only evidence; efficient for functional traceability, but may not be independent enough for security assurance.
- **B. External specialist review:** stronger independence for worker/preview isolation, secrets, egress and audit integrity; adds coordination and potentially cost.
- **C. Hybrid:** internal independent verification for functional/lifecycle and evidence completeness, plus qualified external security review for high-risk boundary claims.

### Recommended direction
Option C where feasible. If external review is unavailable, do not label high-risk security claims independently verified; explicitly record the limitation and keep the related gate blocked or deferred under an approved disposition.

### Required evidence before decision
Named verifier(s); conflict/independence statement; access limited to approved evidence; fixed acceptance criteria; reviewer report format; finding severity and closure rules; approval for any external cost or disclosure.

## 8. Dependency order

1. Decide D-021 scope sufficiently to define the reference brief and deterministic workload.
2. Inventory and evaluate candidate D-022 environments against the threat model; approve none until evidence is reviewed.
3. Derive D-023 limits from the approved workload/environment and approve the spend ceiling before metered work.
4. Confirm D-024 verifier and evidence access before proof execution.
5. Finalise D-013 authority matrix against the approved scope, limits, stop controls and review plan.
6. Update SPEC-18 run sheet, SPEC-23 approval pack and SPEC-26 readiness register; then present the complete bounded implementation baseline for explicit approval.

Some preparatory review can run in parallel, but the numerical limits cannot be finalised credibly before the workload and environment are known.

## 9. Decision record template

For each decision, record:
- Chosen option and any tailored conditions.
- Rejected alternatives and rationale.
- Evidence reviewed and unresolved assumptions.
- Owner and approval date.
- Consequences, exclusions and review trigger.
- Related ADRs, requirements, tests and proof gates.

## 10. Current status

All five decisions remain Open. No reference project, provider, numerical limit, verifier or autonomy authority has been approved by this brief. No implementation, source change, build, untrusted execution, external connection, paid service or deployment is authorised.
