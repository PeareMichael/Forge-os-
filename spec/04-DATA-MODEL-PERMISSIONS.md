# Forge OS — Data Model and Permissions Specification
**Status:** Proposed logical schema and access model; physical schema open  
**Version:** 0.1

## 1. Design rules
- Every record has a stable ID, creation/update time, version and owning scope.
- Every project-scoped record carries an explicit project ID and tenant/account scope where applicable.
- Authorisation is checked server-side on every read/write/action; UI hiding is not security.
- Ownership and membership are distinct; system support access is separate from customer roles.
- Large immutable content belongs in object storage with digest and metadata in the relational store.
- State transitions are validated, versioned and audited.
- Deletion, retention, backups and legal holds are explicit lifecycle states, not ad hoc row deletion.

## 2. Core entities
**Account/User:** identity, status, verified contacts, security settings, recovery metadata.  
**Organisation/Tenant:** legal/customer boundary, plan/entitlement if relevant, status and owner.  
**Membership/Role/Permission:** subject, scope, role, permission set, grantor, expiry and revocation.  
**Project:** owner scope, name, status, visibility, settings, supported project type.  
**ProjectMember:** user/service identity, project role, grant and expiry.  
**Requirement:** versioned statement, priority, source, acceptance criteria and status.  
**Plan/Task/Dependency:** scope, owner/agent, dependencies, risk, authority and estimate.  
**Approval:** approver, action, target, exact scope, digest, expiry, one-time token, decision and reason.  
**SourceRevision/ChangeSet:** immutable revision, parent, author/agent, diff, status and merge relationship.  
**Job/JobAttempt:** idempotency key, state, input snapshot, worker profile, budget, lease, retry and outcome.  
**Worker/ExecutionProfile:** image/toolchain identity, isolation profile, resource/network policy, lifecycle.  
**Artifact:** digest, media type, source revision, build provenance, scan status, quarantine/release state.  
**TestRun/TestCase/Evidence:** criteria, environment, source/artifact refs, result, logs and limitations.  
**Integration/SecretReference:** provider, granted scopes, secret vault reference, expiry, last use and revocation.  
**AuditEvent:** actor, action, object, scope, policy decision, approval, timestamp, correlation/causation and integrity metadata.  
**Usage/Entitlement:** measured resource event and server-side entitlement; only if commercial model requires.  
**Incident/Finding/Risk:** severity, owner, status, evidence, due date and closure/acceptance.
**Export/RestoreOperation:** manifest, digest, included/excluded items, requester, approval and verification result.

## 3. Logical relationships
Organisation 1—N memberships and projects; user 1—N memberships; project 1—N requirements, plans, revisions, jobs, artifacts, tests, approvals and exports; job 1—N attempts and evidence; source revision 1—N builds; artifact 1—N test runs; integration 1—N scoped secret references; audit events reference actor and target but do not depend on target remaining live.

## 4. Role model — provisional
- **Account owner:** account lifecycle, ownership transfer and billing settings if applicable.
- **Organisation admin:** membership and organisation settings, not automatic access to every secret or project.
- **Project owner:** project configuration, member grants and project deletion/export.
- **Project editor:** propose/approve source changes only within separately granted scope.
- **Project viewer:** read permitted project records and artifacts.
- **Automation/agent identity:** non-human principal with explicit, narrow scopes and expiry; never inherits a user's unrestricted rights.
- **Support operator:** no standing project access; just-in-time, approved, time-limited and audited access.
- **Platform operator:** infrastructure access separated from customer-content access; break-glass audited.

Roles are bundles of permissions, not sole authority. Sensitive actions additionally require action-specific policy and approval.

## 5. Permission model
Represent an action decision as: subject + action + resource + scope + context + policy version + approval. Default deny. Scope includes exact project, revision, artifact, environment, operation and limits. Approval binds to target digest and expires; it cannot be replayed for a different target. Separate read, propose, write, build, test, export, integrate, deploy, publish, delete, manage-members and administer-platform permissions.

## 6. Data classification
- Public: intentionally published product information.
- Internal: non-sensitive operational metadata.
- Confidential: project source, plans, logs, customer metadata.
- Restricted: credentials, signing keys, sensitive personal data, security incident evidence.
Classification determines encryption, access, logging, export and retention. Never log secrets. Minimise personal data in telemetry.

## 7. State and lifecycle
Projects: active → archived → deletion-pending → deleted, with recovery window determined by policy.
Jobs: created → queued → leased → running → succeeded/failed/cancelled/timed-out; attempts recorded separately; terminal state cannot be silently rewritten.
Artifacts: staging → quarantined → scanned → accepted/rejected → retained/expired; released artifacts immutable by digest.
Approvals: requested → approved/denied/expired/revoked/consumed.
Secrets: active → rotation-pending → revoked/expired.
Audit records are append-only; corrections are compensating events.

## 8. Retention and deletion
Create a data inventory and per-class schedule covering source, prompts, logs, traces, artifacts, backups, support records, billing and security evidence. Define user deletion, legal hold, backup expiry and immutable audit exceptions. Deletion must propagate to derived copies where required; disclose backup purge delay. Export before account closure where requested and lawful.

## 9. Integrity and concurrency
Use immutable blob digests; optimistic concurrency for mutable records; idempotency keys for jobs/actions; unique constraints for external event IDs; transactional outbox for events. Preserve source snapshots and diff. Reject stale approvals and stale writes.

## 10. Required access tests
Cross-tenant and cross-project object access; role escalation; expired/revoked membership; agent permission escalation; support access without ticket/approval; approval target substitution/replay; artifact URL guessing; export leakage; deleted-project resurrection; concurrent edit conflict; audit tampering attempt; secret read via logs/cache.

## 11. Open decisions
Physical database and partition strategy; tenant model; retention durations; recovery window; audit immutability mechanism; legal holds; account deletion semantics; support access model; organisation roles; data residency and encryption key ownership. Finalise only after product, privacy and threat reviews.
