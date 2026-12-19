# Forge OS — Threat Model and Security Plan
**Status:** Initial threat-model baseline; requires specialist review  
**Version:** 0.1  
**Method:** asset inventory, trust-boundary mapping, abuse cases, mitigations, residual-risk ownership and adversarial validation.

## 1. Security objectives
Protect customer source, credentials, personal data, project isolation, build infrastructure, generated artifacts, preview users, service availability and release integrity. Prevent unauthorised actions, data exfiltration, worker escape, cross-project access, supply-chain compromise and abuse of generated software.

## 2. Assets
A1 identity/session tokens; A2 project source and assets; A3 prompts/requirements/plans; A4 provider credentials and signing keys; A5 database/object store; A6 worker host/control plane; A7 job logs and artifacts; A8 preview origins and network; A9 audit/evidence; A10 model/tool configuration; A11 billing/usage data; A12 backups and recovery keys.

## 3. Trust boundaries
TB1 user/browser to control plane; TB2 tenant/project to tenant/project; TB3 control plane to worker; TB4 worker to host/network; TB5 worker to artifact store; TB6 preview to browser/private network; TB7 AI/model to tools and project data; TB8 Forge OS to external providers; TB9 admin/support to customer data; TB10 production release/signing boundary.

## 4. Threat actors and assumptions
Unauthenticated attacker; malicious authenticated user; compromised customer account; malicious project contributor; malicious dependency/package maintainer; compromised model/provider/integration; malicious or careless insider; compromised worker/host; abusive automated client. Assume prompts, repository files, package scripts, generated source, web pages, model output, tool metadata and external responses can be adversarial. Assume provider availability and model behaviour can change.

## 5. Principal threat scenarios and required controls
- **Prompt injection/tool poisoning:** hostile instructions in README, issue, web page, package output or tool metadata attempt to redirect agents. Treat as data; separate trusted policy from content; tool allowlists; schema validation; per-action authorisation; approval tokens; adversarial evaluations.
- **Worker escape:** build script exploits kernel/runtime or mounted socket. Disposable hardened VM/microVM or equivalent selected by evidence; no privileged mode/host sockets; minimal mounts; patching; egress restrictions; host monitoring; escape testing.
- **Cross-project/tenant leakage:** IDOR, cache collision, shared worker or object-store policy error. Server-side object authorization on every request; tenant-scoped keys; isolated workers; negative tests; no trust in client-supplied IDs.
- **Secret exfiltration:** prompt, logs, env, cache or artifact leak. Broker short-lived scoped credentials only when needed; redact logs; no secrets in model context; secret scanning; deny worker egress except allowlisted proxy; rotate/revoke.
- **Preview compromise:** generated app reaches control plane, local network, metadata service or another user's preview. Separate origin/site; network proxy and deny private ranges; no privileged cookies; CSP and browser isolation; per-preview identity; lifecycle expiry.
- **Malicious dependency:** install lifecycle script or typosquatted package compromises worker. Lockfiles, registry allowlist/proxy, package integrity, malware scanning, network isolation, disposable workers, dependency provenance.
- **Source overwrite/race:** agent overwrites user changes. Immutable source snapshot, optimistic concurrency, diff, branch/worktree, explicit merge and conflict stop.
- **Unauthorized sensitive action:** agent deploys/deletes/changes access without consent. Central policy service, explicit scoped approval, expiry, target binding, audit, deny on ambiguity.
- **Provider/integration compromise:** stolen token or malicious tool response. Least scopes, vault, short-lived tokens, allowlisted actions, output validation, revocation and provider kill switch.
- **Account takeover/privilege escalation:** credential stuffing, session theft, weak recovery. MFA/step-up, rate limits, session inventory/revocation, secure recovery, anomaly alerts and privileged-action reauthentication.
- **Denial of service/cost attack:** infinite loops, parallel builds, model retries, huge uploads. Per-user/project/job quotas, concurrency caps, deadlines, byte limits, spend caps, queue fairness, hard stop and abuse monitoring.
- **Supply-chain/release compromise:** altered worker image, dependency, artifact or signing key. Pinned images, provenance, SBOM, signature, protected CI, key separation, artifact digest, quarantine, release review and revocation.
- **Data loss/ransomware:** deletion, corruption, compromised backup. Versioned encrypted backups, immutable/offline copy where justified, least privilege, restore drills, deletion controls and incident runbooks.
- **Insider/support misuse:** unauthorised inspection. Just-in-time access, reason/ticket, approval, time limit, customer-data minimisation and tamper-evident audit.
- **AI/model drift:** provider silently changes behaviour. Model/config inventory, evaluation gates, version pin where available, canary, rollback and explicit disclosure for consequential changes.
- **Abusive generated output:** phishing, malware, credential theft, deceptive impersonation or unlawful use. Acceptable-use policy, risk-tiered screening, reporting, containment, human escalation and appeals.

## 6. Security requirements
SEC-001 deny by default; SEC-002 server-side authorization; SEC-003 project/tenant isolation; SEC-004 worker isolation; SEC-005 preview isolation; SEC-006 secret broker and redaction; SEC-007 scoped approvals; SEC-008 immutable audit evidence; SEC-009 dependency/network policy; SEC-010 signed/provenance-aware artifacts; SEC-011 quotas and abuse controls; SEC-012 vulnerability management; SEC-013 backup/restore security; SEC-014 admin/support controls; SEC-015 security event response; SEC-016 privacy-by-design; SEC-017 AI/tool adversarial resistance.

## 7. Severity and risk acceptance
Use a documented severity rubric based on exploitability, asset sensitivity, scope, impact and exposure. Critical/high findings block release unless an explicitly authorised risk owner accepts a narrowly scoped, time-limited exception with compensating controls, expiry and rollback. The creator/agent of a control cannot approve its own high-risk exception. Legal obligations cannot be waived by a product risk acceptance.

## 8. Security verification
Threat-led tests: cross-tenant IDOR; malicious project prompt; worker escape attempts; metadata/private-network access from preview; secret-canary exfiltration; dependency confusion; network egress denial; concurrent source mutation; approval replay/expiry/target substitution; quota exhaustion; provider outage; backup compromise/restore; artifact tampering; signing-key revocation; admin access audit. Include penetration test by an independent qualified tester before public launch and after material trust-boundary changes.

## 9. Incident response
Define severity, incident commander, security lead, privacy/legal escalation, containment, evidence preservation, credential revocation, customer/regulator notification decision process, recovery, postmortem and corrective-action tracking. Provide kill switches for job classes, workers, previews, providers and deployment credentials.

## 10. Residual risks and open decisions
Isolation technology and threat assumptions; public preview exposure; account/tenant model; allowed build egress; provider trust; data residency; abuse policy and human review capacity; signing-key custody; vulnerability remediation SLAs. Owners and due dates must be assigned before implementation approval.

## 11. External review
This document is not a penetration test, certification or independent security assessment. Independent security architect and penetration tester must validate threat boundaries, design and implemented controls; all findings must be tracked to verified closure or authorised exception.
