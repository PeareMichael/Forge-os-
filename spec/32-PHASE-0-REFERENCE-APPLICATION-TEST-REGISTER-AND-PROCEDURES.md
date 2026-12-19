# Forge OS — Phase 0 Reference Application Test Register and Procedures

**Status:** Draft application-level test plan; cases are not Ready, implemented or executed  
**Version:** 0.1  
**Related:** SPEC-07, SPEC-11, SPEC-21, SPEC-24–SPEC-27, SPEC-31

## 1. Purpose and separation

SPEC-21 reserves tests for the Forge OS factory lifecycle and its security/non-functional controls. This document adds a separate set of application-level tests for the candidate application Forge Board described in SPEC-31.

The distinction is mandatory:
- **Factory tests (SPEC-21):** prove Forge OS can plan, build, run, test, repair, export/import and govern a software project safely.
- **Application tests (this document):** prove the specific application produced by Forge OS behaves as specified for its user journeys and data.
- Passing application tests does not prove factory security, worker/preview isolation, provenance, autonomy governance or independent verification.
- Passing factory tests does not prove Forge Board's user-facing functionality unless the relevant application tests also pass.

All test IDs below are new, stable application-level identifiers. They do not replace or renumber SPEC-21 IDs. All cases are Draft. D-021, D-022, D-023 and D-024 remain open; no execution is authorised.

## 2. Test state and mandatory record

States: Draft → Ready → Executed → Passed/Failed/Blocked. A case is Ready only when the exact approved application scope, deterministic fixture, environment, steps, expected results, evidence destination and reviewer are fixed.

Each execution record must contain:
- test ID and procedure version;
- approved brief and requirement revision;
- application source revision and built artifact digest;
- browser, version, operating system, viewport and relevant accessibility technology;
- fixture ID and pre-test state;
- exact steps, expected results and actual results;
- timestamps, logs, screenshots or other proportionate evidence;
- pass/fail/blocked result and deviations;
- cleanup result and post-test state;
- executor and reviewer identity, review decision and evidence reference.

## 3. Application test catalogue

| Test ID | Requirement | SPEC-31 journey / area | Primary assertion | Status |
|---|---|---|---|
| T-APP-001 | AR-001 | J1 — Empty dashboard | First-use empty state is clear; no phantom project is shown | Draft |
| T-APP-002 | AR-002 | J1 — Create project | Valid project creates once, receives stable identity and displays submitted values | Draft |
| T-APP-003 | AR-003 | J1 — Project validation | Blank/whitespace-only project name is rejected; no record is created | Draft |
| T-APP-004 | AR-004 | J1 — Reload persistence | Committed project remains with same identity and values after reload | Draft |
| T-APP-005 | AR-005 | J2 — Create task | Valid task belongs to selected project and appears once | Draft |
| T-APP-006 | AR-006 | J2 — Edit task | Edit changes only the selected task; identity and relationships remain stable | Draft |
| T-APP-007 | AR-007 | J2 — Complete/reopen | Status transitions and project summary are consistent and persist | Draft |
| T-APP-008 | AR-008 | J3 — Search | Exact/partial search returns matching titles and excludes non-matches | Draft |
| T-APP-009 | AR-009 | J3 — Status filters | Each status filter and combined search/filter behave consistently; clear restores all | Draft |
| T-APP-010 | AR-010 | AR-010 | J4 — Storage failure | Failed write is not reported as saved; prior committed state is preserved | Draft |
| T-APP-011 | AR-011 | J5 — Export | Export contains documented version, projects, tasks and valid relationships | Draft |
| T-APP-012 | AR-012 | J5 — Valid import | Valid export imports into clean state with equivalent supported records and relationships | Draft |
| T-APP-013 | AR-013 | J5 — Invalid import | Malformed, unsupported, duplicate-ID or orphan-reference payload is rejected before replacement | Draft |
| T-APP-014 | AR-014 | J5 — Import cancellation/replacement | Cancel leaves current state unchanged; replacement occurs only after explicit confirmation | Draft |
| T-APP-015 | AR-015 | J6 — Keyboard and semantics | Core journeys are operable by keyboard with names, labels and logical visible focus | Draft |
| T-APP-016 | AR-016 | J6 — Responsive and feedback | Approved viewports remain usable; validation, status and error feedback are perceivable | Draft |

## 4. Deterministic fixture set

Fixture IDs are proposals. Freeze exact values and expected records in machine-readable fixture files only after D-021 scope approval.

| Fixture | Contents | Used by |
|---|---|---|
| F-APP-EMPTY | No projects or tasks | 001, 002 |
| F-APP-PROJECT-VALID | One project with unique name and description | 002, 004, 005 |
| F-APP-INVALID-NAME | Empty and whitespace-only project names | 003 |
| F-APP-TASK-SET | One project with three uniquely named tasks covering the supported statuses | 005–009 |
| F-APP-MULTI-PROJECT | Two projects with distinct tasks and stable IDs | 006, 011–014 |
| F-APP-SEARCH | Exact, partial, case-variation and no-match search terms | 008, 009 |
| F-APP-STORAGE-FAIL | Deterministic write-failure/storage-unavailable test seam | 010 |
| F-APP-EXPORT-VALID | Known versioned payload with projects and linked tasks | 011, 012 |
| F-APP-IMPORT-INVALID | Malformed payload, unsupported version, duplicate IDs and orphan task reference | 013 |
| F-APP-IMPORT-CANCEL | Existing known state plus valid import payload | 014 |
| F-APP-ACCESSIBILITY | Known populated project/task state and defined keyboard journey | 015, 016 |

Use synthetic values only. The storage-failure seam must be test-only, explicitly controlled and absent from production behaviour. Fixture creation/cleanup must be repeatable and must not depend on live user data.

## 5. Case procedures and pass criteria

### T-APP-001 — Empty dashboard
**Precondition:** Reset to F-APP-EMPTY and verify the persisted store contains no projects/tasks.  
**Steps:** Open the dashboard; inspect the project list, summary and primary action; reload once.  
**Pass:** The empty state is shown without phantom records; create-project action is available; no error or false saved status appears; reload preserves the empty state.

### T-APP-002 — Create project
**Precondition:** F-APP-EMPTY.  
**Steps:** Create a project with the fixture's unique valid name and description; save once; inspect dashboard and detail view.  
**Pass:** Exactly one project exists; stable ID is assigned; displayed values match input; the detail view opens the same record.

### T-APP-003 — Project validation
**Precondition:** F-APP-EMPTY.  
**Steps:** Submit empty and whitespace-only names separately; inspect validation; inspect project collection.  
**Pass:** Each invalid submission is rejected with feedback associated with the name field; no project is created; no success message is shown.

### T-APP-004 — Reload persistence
**Precondition:** Create the project using F-APP-PROJECT-VALID and record its ID and values.  
**Steps:** Reload the page; reopen the dashboard and project.  
**Pass:** Same project ID and values remain; exactly one record exists; UI does not report a save before persistence succeeds.

### T-APP-005 — Create task
**Precondition:** One valid project exists.  
**Steps:** Open that project; create one uniquely titled task; save once; inspect project task list and summary.  
**Pass:** Exactly one task exists; it is related to the selected project; title/status are correct; summary is consistent.

### T-APP-006 — Edit task
**Precondition:** F-APP-TASK-SET.  
**Steps:** Record IDs and values; edit one selected task's title/description; save; inspect all tasks and project relationships.  
**Pass:** Only selected task's intended fields change; task ID and project relationship remain stable; other records are unchanged.

### T-APP-007 — Complete and reopen
**Precondition:** F-APP-TASK-SET with one incomplete task.  
**Steps:** Mark that task complete; inspect status and summary; reopen it; reload.  
**Pass:** Each transition is reflected accurately in task and summary views; final status persists after reload; no duplicate or unrelated task changes occur.

### T-APP-008 — Search
**Precondition:** F-APP-SEARCH.  
**Steps:** Search by exact title, partial substring, case variation and a term with no match; clear search.  
**Pass:** Results follow the approved case/substring semantics; no-match feedback is clear; clearing restores all tasks; search never modifies data.

### T-APP-009 — Status filters
**Precondition:** F-APP-TASK-SET with tasks in each supported status.  
**Steps:** Apply each status filter; combine a filter with a search term; clear both.  
**Pass:** Each result set contains exactly the expected tasks; combined conditions are consistent; clear restores the complete set without data mutation.

### T-APP-010 — Storage failure
**Precondition:** F-APP-STORAGE-FAIL, with a previously committed known record.  
**Steps:** Enable the controlled failure seam; attempt a create or edit; observe feedback; reload; disable seam and verify recovery path.  
**Pass:** UI clearly reports failure/unsaved state; never reports success; previous committed data remains intact; no partial/corrupt record is silently accepted. Record the exact seam activation and cleanup. If no safe deterministic seam is approved, case remains Draft/Blocked rather than simulating a result.

### T-APP-011 — Export
**Precondition:** F-APP-MULTI-PROJECT.  
**Steps:** Export application data; inspect the payload against the documented schema/version; compare record IDs and relationships with source state.  
**Pass:** Export includes supported project/task fields and relationships; schema/version is explicit; payload is parseable; no unrelated browser or user data is included.

### T-APP-012 — Valid import
**Precondition:** Export from T-APP-011 and reset a separate clean application state.  
**Steps:** Import the valid payload; confirm if the UI requires it; inspect project/task records and relationships.  
**Pass:** Imported supported data is equivalent to export; IDs/relationships are preserved as specified; no duplicates or omissions occur; success is reported only after commit.

### T-APP-013 — Invalid import
**Precondition:** F-APP-IMPORT-INVALID plus a known existing application state.  
**Steps:** Attempt each malformed, unsupported-version, duplicate-ID and orphan-reference payload; inspect existing state after each attempt.  
**Pass:** Every invalid payload is rejected before replacement; actionable error is shown; existing records remain byte-for-byte/logically unchanged as applicable; no partial import occurs.

### T-APP-014 — Import cancellation and replacement
**Precondition:** F-APP-IMPORT-CANCEL.  
**Steps:** Select valid payload and cancel; verify existing state; repeat and explicitly confirm replacement; inspect final state.  
**Pass:** Cancellation leaves current state unchanged; replacement happens only after explicit confirmation; final state matches validated import; operation outcome is accurately reported.

### T-APP-015 — Keyboard and semantics
**Precondition:** F-APP-ACCESSIBILITY and approved browser/accessibility matrix.  
**Steps:** Execute create/open/edit/complete/search/filter flows using keyboard only; inspect accessible names/labels, focus order, visible focus, validation associations and status announcements with approved tools.  
**Pass:** All in-scope core actions are keyboard-operable; focus order is logical and visible; controls have programmatic names; errors/status are perceivable. WCAG target and assistive-technology versions must be approved before Ready.

### T-APP-016 — Responsive and feedback
**Precondition:** F-APP-ACCESSIBILITY and approved viewport/browser matrix.  
**Steps:** Execute core journeys at each approved viewport; inspect overflow, clipping, target usability, text reflow, validation and success/error feedback.  
**Pass:** No critical action is inaccessible due to layout; content remains usable at all approved viewports; feedback is visible and understandable. Exact viewport sizes and browser versions must be fixed before Ready.

## 6. Application test-to-factory traceability

| Application tests | Candidate requirements | SPEC-31 journey | Factory-level supporting tests | Boundary |
|---|---|---|---|
| T-APP-001–004 | AR-001–004 | J1 | T-FR006-01, T-FR007-01, T-FR009-01 | Factory preview/test lifecycle does not replace application behaviour assertions |
| T-APP-005–007 | AR-005–007 | J2 | T-FR006-01, T-FR007-01 | Application CRUD/status behaviour must be asserted directly |
| T-APP-008–009 | AR-008–009 | J3 | T-FR007-01 | Factory must run tests; application suite defines search/filter correctness |
| T-APP-010 | J4 | T-FR007-01, T-FR014-01, T-SEC001-01 | Application persistence failure is distinct from factory quota/policy stop |
| T-APP-011–014 | AR-011–014 | J5 | T-FR010-01, T-FR010-02, T-NFR-PORT-01 | App data transfer is not factory project/artifact export/import |
| T-APP-015–016 | AR-015–016 | J6 | T-FR013-01, T-NFR-ACC-01, T-NFR-COMP-01 | Application UI conformance is measured separately from factory UI/accessibility |

## 7. Evidence bundle

For each case retain the common execution record plus:
- **001–004:** dashboard/project views, validation evidence, stable project ID and before/after persisted state.
- **005–007:** task IDs, selected project ID, before/after records and task-summary evidence.
- **008–009:** fixture mapping, query/filter inputs and exact returned record IDs.
- **010:** controlled seam configuration, attempted operation, error/status evidence, pre/post persisted state and cleanup proof.
- **011–014:** original/export/import payload digests, schema version, validation result, confirmation/cancellation action and before/after record comparison.
- **015–016:** approved matrix, keyboard/focus/semantic findings, viewport captures and accessibility tool output where applicable.

Evidence must be stored only in a D-024-approved destination with defined access and retention. Do not place secrets or personal data in evidence.

## 8. Readiness blockers

No application test may be marked Ready until:
1. D-021 approves or amends SPEC-31 and its user journeys, data format and exclusions.
2. D-022 approves the environment and relevant browser/runtime boundary.
3. D-023 establishes enforceable resource, time, egress, repair, preview and spend limits for factory execution; application-specific performance thresholds are separately defined where applicable.
4. D-024 names an appropriately qualified independent verifier and approves evidence access.
5. The exact application source/build revision, deterministic fixtures, browser/viewport/assistive-technology matrix, measurable criteria, evidence destination and cleanup process are frozen.
6. The storage-failure seam and import replacement semantics are reviewed and approved.
7. Factory-level security and isolation prerequisites are satisfied before any untrusted build or preview execution.

## 9. Honest status

- 16 application-level tests are specified as Draft.
- No application source code has been created or changed by this test plan.
- No application build, test, runtime execution, accessibility audit or security test has been run.
- Test IDs and proposed procedures are not evidence of successful behaviour.
- SPEC-31 remains a candidate; D-021 remains Open.
- SPEC-23 remains NOT READY FOR IMPLEMENTATION APPROVAL.
