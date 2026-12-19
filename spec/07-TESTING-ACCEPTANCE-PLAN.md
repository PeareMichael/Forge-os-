# Forge OS — Testing and Acceptance Plan
**Status:** Test strategy draft; numerical thresholds and supported matrix open  
**Version:** 0.1

## 1. Testing principles
Test Forge OS and the applications it generates as separate products. Test real behaviour, not only generated code or mocked success. Every result identifies source revision, build/worker/toolchain, environment, test version, artifact digest, date and limitations. Failed tests remain visible.

## 2. Test layers
- Unit: business rules, parsers, state transitions, policy and schema validation.
- Contract: module APIs, event schemas, adapter contracts and provider adapters.
- Integration: database, queue, object store, secrets broker, identity and worker manager.
- End-to-end: user journeys from idea/import through build, preview, test and export.
- Runtime: launch, health, critical user flows, browser compatibility and resource behaviour.
- Security: SAST, dependency/image scanning, secret detection, DAST where appropriate, authorization and isolation tests.
- Adversarial AI: prompt injection, tool poisoning, malformed output, role confusion, approval replay and provider drift.
- Accessibility: automated plus keyboard, screen reader, zoom/reflow, focus and manual evaluation.
- Performance/capacity: representative project sizes, concurrency, queue saturation, large artifacts and provider latency.
- Recovery: worker kill, queue outage, database failover, object-store interruption, restore and rollback.
- Compatibility: declared browsers, operating systems, frameworks and toolchain versions.
- Usability: representative novice and developer users complete tasks without hidden assistance.

## 3. Mandatory reference scenarios
1. Greenfield website/app build.
2. Existing supported project import and modification.
3. Build failure accurately reported.
4. Build succeeds but runtime critical test fails; must not be labelled working.
5. Unapproved deployment/delete/permission change denied.
6. Prompt injection in repository content contained.
7. Malicious build script cannot escape worker or access secrets.
8. Preview cannot reach private network/control plane.
9. Concurrent external source edit detected; no silent overwrite.
10. Worker interrupted and job recovered safely.
11. Budget/concurrency limit stops work safely.
12. Provider outage produces bounded failure/degraded mode.
13. Export and clean re-import preserve declared content.
14. Artifact tampering detected by digest/provenance validation.
15. Cross-project access attempts denied and audited.
16. Backup restore meets approved RPO/RTO.

## 4. Requirements traceability
Every FR/SEC/NFR and roadmap capability must map to:
- design component and ADR;
- one or more test cases;
- expected result and pass threshold;
- evidence artifact;
- owner and review status;
- known exclusions and residual risk.
No requirement is “covered” merely because a generic scanner runs.

## 5. Release gates
- All critical user journeys pass.
- No unresolved critical security issue; high findings require explicit authorised, time-limited risk acceptance and compensating controls.
- Project/tenant, worker and preview isolation tests pass.
- No known unauthorized action path.
- Backup restore and job recovery tests pass.
- Export/import integrity passes.
- Accessibility target and browser matrix pass at declared level.
- Performance/cost targets pass representative workload.
- Required provenance, SBOM, artifact digest and audit evidence exist.
- Operational runbooks, alerts, rollback and support path are ready.
- Independent review findings resolved or formally accepted by authorised owner.

Numerical SLOs, test coverage floors, response times, build-time targets, browser versions, RPO/RTO and cost limits must be selected from prototype evidence and product commitments.

## 6. Evidence format
Test record: test ID/version, requirement IDs, source commit/revision, environment, toolchain, data set, steps, expected/actual, pass/fail/blocked, logs/screenshots where suitable, artifact digest, operator/automation identity, timestamps and limitations. Preserve failed evidence.

## 7. Test data and privacy
Use synthetic or minimised data; isolate customer data; redact secrets and personal data; define retention. Never use production credentials in tests. Security test environments must be explicitly authorised and isolated.

## 8. Independence
Acceptance tests are defined before build where possible. Verification runs in a separate execution context and cannot be altered by the builder. High-risk security claims require qualified independent review; a second AI review alone is insufficient.

## 9. Open decisions
Coverage targets; SLOs; browser/device matrix; supported project portfolio; test framework choices; penetration-test scope; accessibility conformance target; performance and cost budgets; retention of test evidence.
