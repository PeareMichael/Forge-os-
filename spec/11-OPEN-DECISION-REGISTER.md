# Forge OS — Open Decision Register
**Status:** Initial register; no blocking product/technology decisions falsely marked accepted  
**Version:** 0.1  
**Rule:** A recommendation is not an accepted decision. Record evidence, approver, date and reconsideration trigger.

## Decision record format
ID; question; why it matters; options; current recommendation (if evidence supports one); evidence needed; dependencies; decision owner/approver; status; date; reconsideration trigger.

## Blocking decisions

| ID | Decision | Options to evaluate | Evidence needed | Status |
|---|---|---|---|---|
| D-001 | Primary customer and user segment | Individual creators; developers; small teams; staged segment | Interviews, observed task tests, support needs and willingness-to-use evidence | Open |
| D-002 | First-release project archetypes | Static sites; client-side apps; full-stack/database-backed apps; existing-project continuation | Reference-project portfolio and real build/runtime prototypes | Open |
| D-003 | First-release service/deployment model | Hosted SaaS; private single-customer; self-hosted; hybrid | Threat model, cost, privacy, operational capacity and customer evidence | Open |
| D-004 | Account and tenant model | Individual accounts; organisations; staged individual then team | Customer research, access-control design and isolation tests | Open |
| D-005 | Jurisdictions and user-age policy | UK-only initial; UK/EEA; wider regions; age restrictions | Qualified legal/privacy review and support capability | Open |
| D-006 | Hosting region and provider | Candidate cloud/provider/region alternatives | Data residency, isolation, availability, pricing, exit and support comparison | Open |
| D-007 | Worker isolation | Hardened containers; microVMs; dedicated VMs; managed isolated build service | Adversarial prototype, independent security review, performance and cost | Open |
| D-008 | Build network policy | Fully offline; controlled proxy/allowlist; narrowly scoped direct egress | Dependency requirements, exfiltration threat tests and package ecosystem needs | Open |
| D-009 | Preview architecture | Separate origin/runtime; managed preview provider; isolated per-project runtime | Browser-origin, SSRF/private-network and abuse testing | Open |
| D-010 | Application technology stack | Candidate frontend/API/runtime/database/queue/storage combinations | Architecture comparison, prototype, team capability, maintainability and exit cost | Open |
| D-011 | Source workspace model | Git branches/worktrees; immutable snapshots plus patch sets; hybrid | Conflict, rollback, import/export and concurrent-edit prototype | Open |
| D-012 | AI provider/model strategy | One provider with adapter boundary; multi-provider; local/private option later | Quality, safety, data terms, latency, price, availability and fallback tests | Open |
| D-013 | First-release agent autonomy | Human-approved changes only; bounded pre-approved tasks; graduated authority | Threat model, evaluation results and explicit approval matrix | Open |
| D-014 | Customer data use and memory | Project-only; opt-in reuse; no training; provider-specific controls | Contract terms, privacy assessment, user expectation and deletion proof | Open |
| D-015 | Commercial model | Free; subscription; usage-based; self-hosted licence; hybrid | Customer interviews, cost model and willingness-to-pay evidence | Open |
| D-016 | Usage entitlements and spend caps | Fixed tier limits; prepaid credits; metered usage; no billing in initial pilot | Product model, unit economics and no-surprise cost controls | Open |
| D-017 | Support and incident coverage | Best-effort pilot; defined business hours; on-call coverage | Risk, deployment model, user expectations and staffing capacity | Open |
| D-018 | Availability and recovery targets | Targeted SLO/RPO/RTO alternatives | Prototype measurements, cost and operating commitment | Open |
| D-019 | Accessibility conformance | WCAG 2.2 AA candidate; other scoped targets | Legal review, user research and manual/automated assessment | Open |
| D-020 | Public deployment scope | Export-only; user-controlled external deployment; managed hosting later | Threat model, credentials model, operations and customer demand | Open |

## Recommended default constraints (not decisions)
- Preserve web-first scope; Android and desktop remain later.
- Start with a modular monolith and separate untrusted execution workers unless evidence contradicts it.
- Default-deny permissions and worker network access.
- Keep deployment/publication outside the first release unless product research demonstrates it is essential and the trust boundary is ready.
- Keep complex billing, enterprise SSO and advanced autonomy deferred until the operating model justifies them.
- Do not expose customer source to cross-project learning by default.
- Use ordinary source formats and documented export to protect portability.

## Decision workflow
1. Identify the exact decision and affected requirement IDs.
2. Record viable options, including a “defer” option where appropriate.
3. Compare security, privacy, accessibility, reliability, cost, complexity, portability and user value.
4. Gather prototype or external evidence where claims are uncertain.
5. State recommendation, trade-offs and consequences.
6. Obtain approval from the authorised decision owner.
7. Record status as proposed, accepted, rejected or superseded.
8. Update affected specifications, tests, roadmap and risk register together.

## Decision freeze gate
No implementation baseline is frozen while a blocking decision remains open. Some decisions may be deferred only if the first-release scope demonstrably does not depend on them and the deferral is recorded with an owner and trigger.


## SPEC-13 automation alignment — recommended position

D-013 remains a blocking decision for the final implementation baseline. Recommended direction: **graduated, bounded autonomy inside a user-approved project/task scope**. The user should not have to approve every routine file edit once the relevant baseline, allowed task classes, workspace, limits and acceptance criteria have been approved. Forge OS may plan, implement, test and perform bounded repair within those limits, recording every material action.

The standing scope must not authorise deployment/publication, paid commitments beyond the agreed cap, credential expansion, destructive/irreversible operations, production-data changes, legal commitments or weakening of security controls. Those remain action-specific approval gates.

This recommendation is aligned to the user's stated preference for Forge OS to be fully automated and for the assistant/factory to make routine technical and sequencing decisions. It is not yet an approved implementation authority grant. Validate the policy in the Phase 0 proof and freeze it only with the final baseline approval.


## SPEC-14 proof-specific decisions

The following decisions must be resolved before the production proof is executed. They are deliberately separated from routine engineering choices that Forge OS can make inside an approved scope.

| ID | Decision | Recommended default for review | Evidence/approval required | Status |
|---|---|---|---|---|
| D-021 | Exact Phase 0 reference project and web archetype | SPEC-31 proposes Forge Board: a single-user responsive project/task web application with synthetic persistent state, core create/edit/complete, search/filter, validation/error handling and versioned data transfer. It is a candidate, not a selected project. | User explicitly approves or amends SPEC-31, including requirements, journeys, browser/accessibility target, data plan and acceptance tests; or chooses an alternative. | Open — proof gate |
| D-022 | Proof execution environment and provider | Prefer a disposable, isolated development environment using existing approved capability; do not assume a hosted SaaS provider or paid service. Compare local/managed isolated worker options against isolation, reproducibility, cost and operability. | Threat review, worker/preview isolation evidence, network policy, cleanup plan and explicit approval of any external account, credential or spend. | Open — proof gate |
| D-023 | Numerical proof limits | Conservative bounded limits for wall-clock, worker resources, concurrency, dependency egress, repair attempts, changed files, preview lifetime and spend. | Exact limits, enforcement points and safe-stop tests recorded in the approved proof run sheet. | Open — proof gate |
| D-024 | Independent proof verification | Separate execution context using fixed acceptance criteria; qualified specialist review for high-risk security claims. | Named verifier, independence boundary, evidence access and review criteria. | Open — proof gate |

### Delegated routine decisions

Once the user approves the proof baseline and bounded scope, routine choices such as implementation language/framework among compatible candidates, component libraries, task order, internal code patterns, ordinary test tooling and bounded repair methods should be delegated to Forge OS. It must record material choices and rationale, avoid repeated approval prompts for in-scope steps, and stop only at the documented authority, budget, security or product-decision boundaries. This is consistent with D-013's recommended graduated autonomy; it does not convert D-013 or D-021–D-024 into approved decisions.
