# Forge OS — Phase 0 Reference Application Brief (Draft)

**Status:** Candidate product brief for D-021 review; NOT APPROVED  
**Version:** 0.1  
**Related:** SPEC-01, SPEC-11, SPEC-15, SPEC-18, SPEC-20–SPEC-30

## 1. Purpose and authority

This document proposes a small, real web application as the workload for the first Forge OS production-lifecycle proof. It provides a stable candidate against which requirements, design, source changes, build, preview, tests, seeded-defect repair, rebuild, evidence, export and clean import can be evaluated.

D-021 remains Open. This brief does not approve the reference project, implementation baseline, source changes, builds, untrusted execution, external services, credentials, spend or deployment. The assertions below are proposed acceptance criteria; they become executable only after the exact scope, environment, limits, test procedures, evidence destination and reviewer are approved.

## 2. Candidate product

**Working label:** Forge Board (placeholder only; no product naming decision).

**Purpose:** A single-user project and task board for organising a small set of projects, tracking task status and finding work.

**Archetype:** Responsive web application with meaningful persistent synthetic state. The reference application itself requires no server-side API, account system or external integration.

**Proof value:** A modest but non-trivial application exercises core create/read/update flows, validation, persistence, search/filter, error states, accessibility, responsive behaviour and portable data handling without making the first factory proof dependent on a production backend.

## 3. User, data and network boundary

- One local test user; no registration, authentication, roles or multi-user collaboration.
- Synthetic project and task data only; no personal, customer, production or confidential data.
- State persists across normal page reloads using a declared browser-local persistence mechanism.
- Storage-unavailable, corrupt-data and quota/error conditions must be visible; the UI must not claim a save succeeded when persistence failed.
- No analytics, remote fonts, external APIs, telemetry, third-party runtime calls or network-dependent application features.
- No secrets, tokens, credentials or signing keys are required.
- Reset is a visible, deliberate action with confirmation; it never runs automatically during ordinary use.
- Application data export/import uses a documented, versioned format. Import validates the complete payload before replacing current state and offers cancellation. This is distinct from Forge OS platform-level project/artifact export and clean re-import.

## 4. Proposed functional scope

### In scope

1. Dashboard/project list showing project name, optional description and task summary.
2. Create, view and edit a project.
3. Create, view and edit tasks belonging to a project.
4. Change task status, including completion and reopening.
5. Search tasks by title and filter by supported status.
6. Useful empty, validation, success and recoverable error states.
7. Persistent synthetic state across reloads.
8. Versioned application-data export and validated import.
9. Responsive and accessible interaction for an explicitly approved browser/viewport matrix.

### Explicitly out of scope

- Authentication, user profiles, multi-user/organisation/tenant features and collaboration.
- Server, database, API, cloud sync, real-time updates or remote persistence.
- Notifications, email, calendar, billing, payments or external integrations.
- AI features inside the reference application.
- Attachments, rich-text editing, comments, activity feeds, custom fields or complex permissions.
- Public hosting, production deployment, production data or real credentials.
- Native Android/Desktop interfaces or packaging.
- Claims of support for browsers, assistive technologies or devices not included in the approved test matrix.

## 5. Proposed screens and states

| View | Required content/actions | Required states |
|---|---|---|
| Dashboard/project list | Product heading, create-project action, project list/cards, task summary, open-project action | First-use empty, populated, validation and recoverable error |
| Project detail | Project name/description, edit action, task list, create-task action, status summary | Empty tasks, populated tasks, filtered no-results |
| Project form | Required name, optional description, save/cancel | Required-field validation, success, persistence failure |
| Task form | Required title, optional description, status, save/cancel | Required-field validation, success, persistence failure |
| Search/filter | Search input, status filter, clear/reset | Matching results, no results, cleared state |
| Data transfer | Export action, import selection/preview, validation result, explicit replacement confirmation | Valid payload, invalid version/schema, malformed data, cancellation, import failure/success |
| Global feedback | Clear saved/unsaved/error status and recovery guidance | Saved, unsaved/error, storage unavailable/corrupt |

Exact visual styling, navigation pattern, copy and responsive breakpoints are design outputs to be approved separately; this brief does not impose a theme.

## 6. Critical user journeys and proposed acceptance assertions

All journeys use unique synthetic fixtures. Execution records must identify the exact source revision, build artifact, environment, test data and evidence.

### J1 — Create and reopen a project
1. Open the empty dashboard.
2. Create a project with a unique valid name and optional description.
3. Open the project.
4. Reload and return to the dashboard.

**Acceptance:** The project is created once, receives a stable identifier, displays the submitted values, is reachable from the dashboard and remains present with the same identity after reload. A blank/invalid name is rejected with an associated message and creates no project.

### J2 — Create, edit and complete a task
1. Open a project and create a task with a unique title.
2. Edit its title and description.
3. Mark it complete, then reopen it.
4. Reload the page.

**Acceptance:** Each operation changes only the intended task; identity remains stable; completion/reopen updates status and summary; the final state survives reload. A single save action does not create duplicate tasks.

### J3 — Search and filter
1. Create at least three tasks with distinct titles and statuses.
2. Search for a distinctive title substring.
3. Apply each supported status filter.
4. Clear the search and filters.

**Acceptance:** Results match the defined search/filter semantics, combined filters behave predictably, no-results state is clear, and clearing restores the complete task set without modifying data.

### J4 — Validation and recoverable failures
1. Submit invalid project/task forms.
2. Exercise storage-unavailable or write-failure behaviour using an approved deterministic test seam.
3. Reload after a failed write.

**Acceptance:** Invalid input is associated with the relevant control; failed persistence is not reported as success; existing saved data is not silently overwritten or lost; the user receives a safe recovery path. Test seams must not become production backdoors.

### J5 — Export, validate and import application data
1. Create a known synthetic project/task state.
2. Export the state.
3. Validate the exported versioned payload.
4. Import it into a clean application state.
5. Attempt malformed, unsupported-version and structurally invalid payloads.

**Acceptance:** Valid export/import preserves supported values and relationships. Invalid payloads are rejected before replacement and leave existing state unchanged. Replacement requires explicit confirmation. This journey does not substitute for Forge OS artifact provenance or factory-level clean re-import.

### J6 — Responsive and accessible use
1. Execute the approved keyboard-only path for core journeys.
2. Inspect labels, accessible names, focus order, visible focus, errors and status announcements.
3. Execute the agreed viewport/browser matrix, including narrow and wide layouts.

**Acceptance:** Core functions remain operable without a pointer; controls have programmatic names; focus is visible and logical; validation/status feedback is perceivable; content and controls remain usable at every approved viewport. The specific WCAG target, assistive-technology matrix and browser versions must be fixed in the approved test plan rather than assumed here.

## 7. Synthetic fixture proposal

Use deterministic, non-sensitive fixtures with stable IDs and explicit expected state:

- Empty workspace.
- One project with no tasks.
- One project with at least three tasks covering distinct statuses.
- Multiple projects to verify project/task relationship integrity.
- Search strings with exact, partial, case-variation and no-match examples.
- Invalid empty/whitespace-only names and titles.
- Valid export payload, unsupported schema version, malformed payload, duplicate IDs and orphaned task references.
- Storage unavailable/quota/write-failure condition via a controlled test seam.

Fixture values and exact expected records must be frozen in the executable test cases. Do not use live user data.

## 8. Proposed non-functional and quality coverage

| Area | Proposed proof assertion | Approval still required |
|---|---|---|
| Reliability | Reload preserves committed state; recoverable write failures are explicit; no silent corruption | Browser/runtime versions, repeat count and recovery criteria |
| Performance | Core interactions and initial render are measured on a declared reference environment | Workload, device/browser profile and numeric thresholds |
| Cost | Reference application has no external runtime dependency; factory build/worker cost remains measured separately | D-023 caps, metering boundary and hard-stop behaviour |
| Accessibility | Keyboard, semantic naming, focus, error/status communication and approved assistive-technology checks | WCAG target and exact browser/AT matrix |
| Compatibility | All journeys pass the explicitly supported browser/viewport matrix | Exact versions and viewport list |
| Operations | Build/test results and failures are observable and attributable to a source revision | Required event fields, retention and evidence location |
| Portability | Application data can be exported and imported; factory artifact provenance and project clean-import are separately proven | Format versioning and factory evidence requirements |
| Privacy | Synthetic-only data, no external calls, no secrets and deliberate reset/import behaviour | Data inventory, retention and evidence-access policy |

No numerical performance, reliability, resource or spend threshold is set by this brief. Those values must be approved through D-023 and the applicable NFR procedures.

## 9. Relationship to the Forge OS lifecycle proof

The reference application is only the workload being created by Forge OS. The factory proof must independently demonstrate:

1. Idea-to-requirements and scope traceability.
2. Design and task planning.
3. Controlled source creation/change with reviewable diffs and immutable revision identity.
4. A real dependency/build process inside the approved isolated worker boundary.
5. A constrained runtime preview separated from control-plane authority.
6. Deterministic functional and quality tests bound to the exact source/artifact revision.
7. A deliberately seeded, bounded defect; diagnosis and policy-limited repair.
8. Rebuild and regression retest against the repaired revision.
9. Evidence/provenance sufficient to identify what was built, with which toolchain and tests.
10. Platform-level project/artifact export and clean re-import.
11. Independent final verification and explicit gate decisions.

A successful Forge Board demo alone does not prove the factory lifecycle, worker isolation, preview isolation, egress controls, autonomy governance or production readiness.

## 10. Decision and readiness checklist

Before this brief can become the approved D-021 workload:

- [ ] Product owner explicitly approves or amends the candidate and scope.
- [ ] Exact requirements and exclusions are baselined in SPEC-15/SPEC-23.
- [ ] Each in-scope journey has deterministic step-level test cases, fixtures and measurable expected results.
- [ ] Supported browsers, versions, viewports, accessibility target and any assistive-technology matrix are explicit.
- [ ] Application persistence mechanism and import/export schema are selected within the approved architecture.
- [ ] D-022 environment and trust boundaries are approved and evidenced before any untrusted build/runtime execution.
- [ ] D-023 resource, time, concurrency, egress, repair, changed-file, preview-TTL and spend limits are explicit and enforceable.
- [ ] Evidence destination, access/retention policy and independent reviewer (D-024) are confirmed.
- [ ] Security, privacy and safe-stop checks are mapped to the exact implementation and execution environment.
- [ ] SPEC-18 run sheet and SPEC-23 approval pack are updated consistently.

## 11. Honest status

- Forge Board is a candidate reference application only; D-021 remains Open.
- No reference application source code has been created or changed by this brief.
- No build, runtime execution, test, security validation or deployment has occurred by virtue of this document.
- No architecture decision, provider, toolchain, numerical limit, evidence service, reviewer or spend is approved here.
- SPEC-23 remains **NOT READY FOR IMPLEMENTATION APPROVAL** until all applicable approval conditions are met and the user explicitly approves the reviewed bounded implementation baseline.

## 12. Candidate application requirements and test traceability

The following stable requirement IDs make the candidate brief testable. They remain proposed until D-021 approval. They apply only to Forge Board, not to Forge OS factory requirements.

| Requirement ID | Candidate requirement | Acceptance boundary | Application test |
|---|---|---|---|
| AR-001 | Empty workspace is understandable | Empty dashboard has no phantom records and exposes the create-project action | T-APP-001 |
| AR-002 | User can create a project | Valid project is created once with stable identity and submitted values | T-APP-002 |
| AR-003 | Invalid project names are rejected | Empty/whitespace-only name is rejected; no project is created | T-APP-003 |
| AR-004 | Committed project data persists | Project identity and values survive a normal reload | T-APP-004 |
| AR-005 | User can create a task in a project | Task is created once and linked to the selected project | T-APP-005 |
| AR-006 | User can edit a task | Only intended fields on the selected task change; identity and relationship remain stable | T-APP-006 |
| AR-007 | User can complete and reopen a task | Status, summary and persisted state remain consistent | T-APP-007 |
| AR-008 | User can search task titles | Search follows approved exact/partial/case semantics and does not mutate data | T-APP-008 |
| AR-009 | User can filter task status | Status and combined filters return exact expected records; clear restores all | T-APP-009 |
| AR-010 | Persistence failures are safely communicated | Failed writes are never reported as saved; prior committed data is preserved | T-APP-010 |
| AR-011 | User can export application data | Export is versioned, parseable and contains supported records/relationships only | T-APP-011 |
| AR-012 | User can import valid application data | Valid payload imports with equivalent supported records and relationships | T-APP-012 |
| AR-013 | Invalid imports cannot corrupt existing data | Invalid payloads are rejected before replacement, with existing state unchanged | T-APP-013 |
| AR-014 | Import replacement is user-controlled | Cancellation changes nothing; replacement requires explicit confirmation | T-APP-014 |
| AR-015 | Core journeys are accessible by keyboard | Approved core actions, names, labels, focus and feedback meet the approved accessibility target | T-APP-015 |
| AR-016 | Core journeys remain usable across approved viewports | Approved browser/viewport matrix has no critical layout barrier; feedback is perceivable | T-APP-016 |

Coverage rule: every in-scope AR requirement must have at least one passing application test against the exact approved source revision. A passing factory-level test is not a substitute. If D-021 changes scope, update this table, SPEC-32 procedures and the approval pack together before test readiness is reconsidered.
