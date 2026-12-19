# Forge OS — AI Agent and Governance Specification
**Status:** Proposed governance contract; no autonomous implementation authority granted  
**Version:** 0.1

## 1. Purpose
AI components assist with requirements, planning, design, source changes, diagnosis and documentation. They are untrusted decision-support components operating inside a deterministic application permission system. They do not own user projects, grant permissions, approve their own work or bypass safety controls.

## 2. Authority model
Use the roadmap's L0–L4 conceptual levels:
- L0 read/analyse permitted data.
- L1 prepare proposals, plans and changes without consequential execution.
- L2 make only explicitly approved scoped changes.
- L3 execute approved builds/tests in isolated environments.
- L4 sensitive actions such as deployment, publication, destructive operations or privileged access require action-specific authorisation.
The application policy service is authoritative. Model instructions are not enforcement.

## 3. Role contracts
Initial roles may be logical prompts/workflows inside one orchestrator, not separate agents/services:
- **Coordinator:** decomposes tasks, maintains state, routes work; cannot self-approve.
- **Requirements analyst:** clarifies needs and acceptance criteria; no source writes.
- **Architect/planner:** proposes design, dependencies and ADRs; no stack decision authority.
- **Builder:** prepares source changes within approved workspace and file/scope limits.
- **Test/diagnostics analyst:** interprets deterministic test/build evidence; cannot suppress failures.
- **Security reviewer:** identifies risks and maps controls; cannot certify its own generated work.
- **Documentation/records role:** updates approved project records and links evidence.
- **Independent verifier:** distinct execution context/authority where practical; must use test criteria fixed independently of builder.
A role is a responsibility boundary, not proof of independence.

## 4. Orchestration contract
Every task carries task ID, project scope, user goal, acceptance criteria, source snapshot, allowed tools, allowed files/actions, authority level, budget, deadline, dependencies, policy version and stop conditions. Every agent output is structured, schema-validated and attributed to model/provider/version/configuration. Orchestrator records handoffs, retries, failures and decisions.

## 5. Tool governance
- Tools are allow-listed per task and least-privileged.
- Validate arguments against schemas and resource scope before execution.
- Treat tool descriptions, external content and tool outputs as untrusted.
- Do not let project text or model output alter tool permissions.
- High-impact actions require user approval outside the model's own reasoning.
- Credentials are held by trusted services and passed as narrowly scoped capabilities, never pasted into prompts.
- Revoke tools/provider access promptly when compromised or no longer needed.
- Record tool call, target, authority, approval, result and side effects.

## 6. Human approval matrix
No approval needed for read-only analysis within granted scope.
Approval normally required for source changes outside a pre-approved task scope, destructive changes, external data sharing, new integrations/scopes, deployment, publication, production data access, account/role changes, spend beyond cap, irreversible migration and project deletion.
Approval must state exact action, target, scope, budget, environment and expiry. A broad “continue” instruction is not blanket approval for sensitive actions.

## 7. Safety and failure behaviour
Stop and ask when requirements conflict, approval is missing, scope is ambiguous, policy denies, source changed concurrently, budget is exhausted, confidence is inadequate for a consequential action, repeated repair fails, or a security concern is detected. Never conceal a failure, invent test evidence, silently switch providers for consequential tasks or mark a proposed action complete.

## 8. Evaluation and model lifecycle
Maintain model/provider, prompt, tool-schema and agent-role inventory. Evaluate functional quality, hallucination, prompt injection, tool misuse, permission bypass, privacy leakage, bias where relevant, refusal behaviour, latency, cost and regression. Pin versions where possible; when providers do not allow pinning, record observed version/metadata and run canary/regression checks. Roll back or disable a model/config on material regression.

## 9. Memory and cross-project learning
Default to project-scoped context. Cross-customer or cross-project learning/reuse is opt-in, purpose-limited, provenance-aware and must not expose one customer's source, secrets or private data to another. Provide deletion/retention behaviour consistent with the data lifecycle. Never use customer material to train or improve shared systems without a clear lawful basis, contract and user choice.

## 10. Multi-agent integrity
Use authenticated service identities, signed/validated task envelopes, correlation IDs, provenance, replay protection and bounded delegation. An agent cannot create a more privileged child agent. Prevent circular delegation, unbounded fan-out and cascading retries. Define cancellation propagation and safe shutdown.

## 11. Verification independence
A second model reading first-model output is not independent assurance. Independence requires separate authority, trusted execution, fixed acceptance criteria, evidence not controlled by the builder and, for high-risk claims, qualified human/specialist review.

## 12. Open decisions
Model/provider candidates; first-release AI capabilities; agent count vs single orchestrator; allowed model data retention; memory policy; evaluation thresholds; human review staffing; disclosure obligations; cross-project learning policy. All remain open pending product, legal and security review.


## 13. Standing task scopes and delegated autonomy (SPEC-13)

The system should support a user-approved standing task scope so routine work does not require repeated per-file or per-step approval. A scope must specify project, branch/workspace, allowed task classes, permitted files/resources, source baseline, acceptance criteria, time/budget limits, expiry and prohibited actions. The policy service enforces it for every tool call and state transition.

Within a valid scope, the coordinator may select routine implementation methods and sequence work; the builder may make changes within the approved workspace; test and diagnostics roles may execute permitted checks; repair may apply bounded fixes. All changes remain diffable, attributable and reversible where feasible.

The standing scope never grants permission to deploy, publish, incur unapproved spend, access production data, expand credentials/integrations, delete important data, make legal commitments or weaken security controls. Those require separate action-specific approval. The user may revoke the scope at any time; revocation must stop new actions and safely cancel or checkpoint running work.
