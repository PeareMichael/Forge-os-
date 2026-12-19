# Forge OS — Production Engine Technical Specification
**Status:** Proposed lifecycle and contracts; toolchain/implementation choices open  
**Version:** 0.1

## 1. Mission
The Forge Production Engine turns a reviewed project snapshot into a real, tested, inspectable and exportable application. It orchestrates actual toolchains; it is not itself a compiler and code generation alone is not a successful build.

## 2. Core entities
ProjectSnapshot, BuildPlan, AdapterDescriptor, Job, JobAttempt, WorkerProfile, EnvironmentManifest, BuildLog, RuntimeInstance, TestRun, Diagnostic, RepairProposal, Artifact, ProvenanceAttestation, Approval and ExportManifest.

## 3. Adapter contract
Each platform adapter declares:
- Adapter ID/version and supported project archetypes.
- Supported source layouts, languages, frameworks and toolchain versions.
- Detect/validate, dependency, build, launch, test, package and export capabilities.
- Required resources and permitted network destinations.
- Environment variables/configuration schema (secret references only).
- Output artifact types and validation rules.
- Known limitations and compatibility matrix.
- Deterministic health checks and teardown method.
Adapters cannot define their own permission policy or obtain arbitrary credentials.

## 4. Web-first adapter
Initial adapter should support a small declared matrix, selected in Phase 0. Candidate categories: static site, client-side app, and full-stack app only if explicitly in scope. Pin toolchain images and dependency resolution; use lockfiles where ecosystem supports them. Detect unsupported projects early rather than guessing.

## 5. Durable job lifecycle
created → validated → awaiting-approval (if required) → queued → leased → preparing → dependency-resolution → building → artifact-staging → launching → runtime-checking → testing → completed/failed/cancelled/timed-out.
Each attempt has its own logs and exit status. State transitions are server-validated and monotonic except explicit retry/recovery transitions. Persist heartbeats and lease expiry. A worker crash results in reconciliation, never success by inference.

## 6. Execution contract
Job input includes immutable source snapshot, adapter/version, toolchain image digest, build command profile, environment schema, secret references, network allowlist, CPU/memory/disk/time budgets, cancellation token and policy version. Worker receives only minimum necessary inputs. Worker has no direct access to control database or broad cloud credentials. Default-deny egress and controlled dependency proxy. Teardown and cleanup are mandatory even on failure.

## 7. Runtime and preview
Run the built app in a separate preview boundary with unique origin/identity and expiry. Deny access to control plane, host, metadata services, private address ranges and other previews. Enforce resource limits, request limits and safe headers. Capture health and critical journey tests; stop and delete preview when job ends or TTL expires.

## 8. Diagnostics and bounded repair
Diagnostics must reference concrete logs, failing command, source revision and confidence. Repair proposal includes expected files, diff, risk, rationale and tests. Apply only within approved scope; no direct write to protected files/secrets. Bound number of attempts, elapsed time, compute, spend and changed-file scope. Preserve failed attempts and original source. Every repair triggers full relevant regression checks; repeated failure escalates to user.

## 9. Artifact and provenance
Artifact enters quarantine; compute cryptographic digest; record source snapshot, adapter/toolchain, dependency lock, build command profile, worker image, job/attempt, timestamps, test results and policy/approval references. Scan and validate before release/export. Never claim reproducible build unless independently reproduced. Signing keys remain outside worker and model context.

## 10. Export
Export source, assets, project manifest, dependency locks, requirements, relevant history, test evidence, artifact digest and provenance metadata in documented formats. Produce manifest of included/excluded data and verify digest after transfer. Re-import into clean environment is an acceptance test.

## 11. Failure/recovery
Support timeout, cancellation, worker loss, queue redelivery, provider outage, artifact-store outage, source conflict, budget exhaustion and partial upload. Use idempotency keys, attempt IDs, leases, retry limits, dead-letter handling, orphan cleanup and state reconciliation. Do not automatically retry non-idempotent external side effects.

## 12. Performance and cost
Measure queue wait, build duration, runtime start, test duration, resource peak, storage/network usage, retry and repair cost per project archetype. Set caps after representative prototypes. Reject or defer jobs exceeding declared capability or budget.

## 13. Acceptance proof
For each supported archetype: clean build, repeat build, runtime launch, critical test, controlled failure, bounded repair, cancellation, worker crash/recovery, hostile dependency/input containment, artifact integrity, export/re-import and cross-project isolation. Include source revision and artifact digest in evidence.

## 14. Open decisions
Sandbox/VM technology; worker hosting; supported frameworks/toolchains; package proxy; network policy; preview provider/origin; job queue; artifact registry; signing model; repair limits; cost ceilings. Decide from prototypes and threat review, not preference alone.
