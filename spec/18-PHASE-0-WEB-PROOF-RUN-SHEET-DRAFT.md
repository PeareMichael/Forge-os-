# Forge OS — Phase 0 Web Proof Run Sheet (Draft)
**Status:** Draft planning record; not approved, not executable and not evidence of a proof run  
**Version:** 0.1  
**Related documents:** SPEC-11, SPEC-14, SPEC-15, SPEC-16 and SPEC-17  
**Prepared against:** `main` planning baseline after SPEC-17 was added; exact implementation baseline commit remains to be approved.

## 1. Run disposition

**NOT AUTHORISED TO EXECUTE**

This is a prefilled planning draft. It does not authorise source changes, builds, untrusted code execution, external service connections, credential use, spending, production access, deployment or publication. It is not an approval record and no proof stage has been run.

**Current disposition:** Blocked — user approval of the reviewed implementation/proof baseline and resolution of safety-critical run-sheet fields are outstanding.

## 2. Known scope and proposed defaults

| Field | Current grounded position | Status |
|---|---|---|
| Product | Forge OS — software creation platform | Established project direction |
| Platform | Web Factory only for this first proof | Established sequence |
| Later platforms | Android second; Desktop third | Established sequence; excluded from this proof |
| Proof outcome | Real idea-to-working-web-application lifecycle, not code-only or mocked build | Established requirement |
| Architecture direction | Modular-monolith control plane; separate isolated execution workers; separate constrained preview; durable orchestration; artifact/evidence plane | Recommended, not ADR-frozen |
| Reference application | Forge Board — single-user responsive project/task web app with synthetic persistent state; proposed scope and journeys in SPEC-31 | Candidate only; D-021 remains Open |
| Candidate interactions | Project dashboard/detail; project/task create/edit; complete/reopen; search/status filters; validation and recoverable storage errors; reload persistence; versioned application-data import/export | Proposed SPEC-31 journeys J1–J6; requires user approval and executable case mapping |
| Data | Synthetic/non-production records only | Required constraint |
| Authentication | Exclude from first slice unless approved requirements prove it essential | Recommended scope reduction |
| External integrations | Exclude unless separately approved and essential | Proposed exclusion |
| Public deployment | Excluded | Established proof boundary |
| Paid infrastructure | No spend authorised | Approval boundary |
| Production data/credentials | Excluded | Established proof boundary |
| Android/Desktop toolchains | Excluded | Established proof boundary |
| Build outcome | Actual pinned web toolchain, real runtime preview, requirement-linked tests, bounded seeded-defect repair, rebuild/retest, export and clean re-import | Required proof outcome |
| Independent verification | Separate from builder; qualified specialist review for high-risk security claims | Required, verifier not yet selected |

## 3. Unresolved run-sheet fields

The following values must not be guessed. They remain blocked until selected, evidenced and approved.

| Field | Required value | Current status |
|---|---|---|
| Proof run ID | Unique ID created for the actual authorised run | Not assigned |
| Proof owner | Named accountable owner | Not formally assigned |
| Acceptance owner | Named person authorised to accept result | Not recorded |
| Independent verifier | Named verifier, independence boundary and review criteria | D-024 open |
| Approved reference brief | SPEC-31 Forge Board candidate or user-amended alternative; exact requirements, journeys, design, exclusions and test matrix | D-021 open; SPEC-31 is not approved |
| Supported archetype | Exact framework/runtime/toolchain and supported version | Not selected |
| Browser/viewport matrix | Exact supported browsers, versions and viewport coverage | Not selected |
| Accessibility target | Exact target and manual/automated evidence plan | Proposed baseline requires approval |
| Proof environment/provider | Exact local or managed environment, location, account and ownership | D-022 open |
| Worker isolation | Exact isolation technology, host assumptions, image identity and containment evidence | ADR-005 open; no prototype evidence recorded |
| Preview boundary | Exact origin, egress policy, identity and teardown | ADR-007 open |
| Dependency egress | Exact allowlist/proxy, package sources and transfer limits | ADR-006 open |
| Source workspace | Exact repository/branch/workspace, snapshot model and protected paths | ADR-008 open |
| Control-plane stack | Exact language/framework and versions | ADR-003 open |
| Durable state | Database/queue/artifact implementation or safe local proof substitute | ADR-004 open |
| AI provider/model | Exact provider/model, data terms and allowed task actions if required | ADR-009 and D-012 open |
| Secrets boundary | Secret broker/reference model; confirm no secrets in model context or logs | ADR-010 open |
| CPU/memory/disk | Numeric worker ceilings and enforcement points | D-023 open |
| Concurrency | Numeric worker/job ceiling | D-023 open |
| Wall-clock | Overall and per-stage timeout values | D-023 open |
| Network transfer | Numeric upload/download and destination limits | D-023 open |
| Repair | Maximum attempts and changed-file limits | D-023 open |
| Preview lifetime | Numeric TTL and cleanup deadline | D-023 open |
| Spend | Explicit currency/amount cap or confirmed zero-spend execution path | D-023 open; no spend authorised |
| Retention | Numeric log/artifact retention and deletion process | Not selected |
| Cancellation | Exact stop mechanism, responsible operator and response target | Not recorded |
| Emergency stop | Exact authority, mechanism, safe state and evidence retention | Not recorded |
| Evidence location | Durable approved location, access controls and retention | Not selected |
| Risk owners | Named owners for residual security and operational risks | Not recorded |

## 4. Candidate proof stages and required evidence

Use the stage definitions and pass criteria in SPEC-14. The run must record the actual source revision and artifact identity at every applicable stage.

| Stage | Required outcome | Current state |
|---|---|---|
| P0 | Idea to versioned requirements and acceptance criteria | Not run |
| P1 | Design, architecture and bounded task plan | Not run |
| P2 | Real project/source creation with diff and immutable revision | Not run |
| P3 | Real dependency resolution and isolated build | Not run |
| P4 | Running application in constrained preview | Not run |
| P5 | Requirement-linked functional and quality tests | Not run |
| P6 | Controlled seeded defect detected and diagnosed | Not run |
| P7 | Bounded repair within approved limits | Not run |
| P8 | Rebuild and regression retest | Not run |
| P9 | Export, clean re-import and reproducibility checks | Not run |
| P10 | Independent verification | Not run |
| Negative/security/resilience suite | Scope denial, hostile instructions, isolation, egress, conflicts, budget stop, cancellation, worker termination, revocation and artifact tamper | Not run |

## 5. Mandatory pre-execution approvals and evidence

Before changing any state from draft/not authorised:

- [ ] User reviews and explicitly approves or amends SPEC-31 (or selects an alternative), including requirements, journeys, design, exclusions, browser/accessibility matrix and acceptance tests (D-021).
- [ ] User approves the proof environment and any external account, provider, data transfer or spend (D-022).
- [ ] Worker isolation and host threat assumptions have sufficient prototype and independent review evidence (ADR-005).
- [ ] Dependency/network policy is defined and tested (ADR-006).
- [ ] Preview isolation and negative tests are defined (ADR-007).
- [ ] Source workspace/versioning and conflict/recovery behaviour are defined (ADR-008).
- [ ] Required durable-state choices are fixed or safely deferred with rationale (ADR-004).
- [ ] Numeric resource, time, network, repair, preview, retention and spend ceilings are set and enforceable (D-023).
- [ ] Cancellation, emergency stop, cleanup and revocation behaviour are defined and tested.
- [ ] Independent verifier and independence arrangement are recorded (D-024).
- [ ] Requirements, tests and evidence are cross-linked in SPEC-07 and SPEC-12.
- [ ] Residual risks have named owners and required specialist review.
- [ ] User explicitly approves the implementation baseline and bounded proof scope.
- [ ] Separate approvals exist for any credentials, external service, paid resource or consequential operation that the proof actually needs.

An unchecked item blocks the affected execution. A deferral must identify the exact scope that does not need the decision, the safe substitute, owner and trigger. No critical isolation or permission control may be waived by deferral.

## 6. Safe-stop conditions

Stop the affected action, preserve checkpoint/evidence and request a decision if:
- The task would exceed approved scope, protected paths or numerical limits.
- A required permission, approval, provider term or data boundary is missing or expired.
- Worker or preview isolation cannot be demonstrated.
- A secret, production dataset or unauthorised external endpoint is encountered.
- A critical/high security issue appears or a control would need weakening.
- Source conflict, worker failure, cancellation or revocation cannot be reconciled safely.
- The spend cap, retry cap, time limit or resource ceiling is reached.
- Evidence is missing, inconsistent or cannot be bound to the exact source/artifact revision.

## 7. Approval record (leave blank until a real decision)

| Approval item | Record |
|---|---|
| Baseline document/version | Pending |
| Baseline repository commit | Pending |
| Exact approved scope | Pending |
| Approved exclusions/protected paths | Pending |
| D-021 reference project approval | Pending |
| D-022 environment approval | Pending |
| D-023 quantitative limits approval | Pending |
| D-024 verifier approval | Pending |
| Separate spend/provider/credential approvals | Pending / not authorised |
| User approval statement and date | Pending |
| Approval expiry/review trigger | Pending |

## 8. Readiness conclusion

This run sheet is useful for review but is **not execution-ready**. The most important unresolved items are the approved reference brief, proof environment, worker/preview isolation evidence, numerical limits and independent verifier. No proof run ID, environment, numeric limit, provider or verifier has been invented.

Next action: complete the crosswalk and baseline approval pack, then present the user with the exact bounded decision required. Until explicit approval is recorded, continue documentation and non-consequential planning only.
