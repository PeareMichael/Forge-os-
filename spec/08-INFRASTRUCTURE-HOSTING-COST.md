# Forge OS — Infrastructure, Hosting and Cost Plan
**Status:** Options and estimation framework; no provider/stack selected  
**Version:** 0.1

## 1. Purpose
Select an infrastructure model that can securely operate the control plane and untrusted execution workloads while keeping the first web release affordable, recoverable and portable. This document intentionally avoids invented prices or premature vendor commitments.

## 2. Deployment models to compare
A. Managed hosted SaaS: fastest onboarding and central operations; increases provider, privacy, tenancy and recurring-cost obligations.
B. Single-customer/private deployment: stronger isolation/control for some customers; higher deployment and support complexity.
C. Self-hosted/community: portability and customer control; increases installation, upgrade and support burden.
D. Hybrid: hosted control plane with customer-controlled workers or storage; complex trust and connectivity design.
Select one primary model for first release; do not support all models initially without evidence.

## 3. Infrastructure domains
- Control-plane compute and API.
- Relational database and backups.
- Durable queue and scheduler.
- Object storage for source snapshots, logs and artifacts.
- Worker pool with disposable hardened execution environments.
- Controlled package/dependency proxy and egress firewall.
- Preview runtime and isolation boundary.
- Secrets manager and key management.
- Identity provider and email delivery.
- AI/model provider APIs.
- Observability, alerting and status page.
- CI/release pipeline, image registry and artifact signing.
- Support/admin access and incident tooling.

## 4. Environment separation
Separate development, test, staging and production accounts/projects, credentials, networks and signing keys. Production customer data must not be copied to developer/test environments by default. Build workers are a separate security zone and must not share privileged control-plane identity.

## 5. Capacity model
Measure by representative project archetype:
- concurrent jobs and queue wait;
- CPU/memory/disk/network per build;
- dependency download/cache hit rate;
- preview concurrency and runtime duration;
- artifact/log storage and retention;
- model calls, tokens/usage, latency and retries;
- test duration and repair iterations;
- peak traffic, abuse and failure overhead.

Model normal, peak, burst, malicious and provider-outage scenarios. Include headroom, quota enforcement and per-project/user fairness.

## 6. Cost model
Monthly cost = fixed control-plane services + database/queue/storage + worker compute + preview runtime + network/egress + AI/provider usage + observability + identity/email + backups + security tools + support/operations + payment/tax/compliance overhead where applicable.

Track unit costs per project, successful build, runtime-tested build, verified export and active user. Include failed/retried jobs and abusive workload. Model gross margin only after pricing and customer segment are chosen. Never hide cost by treating retries or free-tier usage as zero.

## 7. Security and operational controls
Private networking; least-privilege service identities; short-lived credentials; encryption in transit/at rest; key rotation; worker image pinning; patching; egress control; immutable artifact digests; backup isolation; restore drills; logs with redaction; alerts; incident response; capacity quotas and emergency kill switches.

## 8. Portability and exit
Infrastructure-as-code where appropriate; documented environment configuration; portable data exports; avoid proprietary source formats; database/object-store migration plan; provider adapter boundaries; recovery copy outside primary failure domain where justified; vendor exit and credential revocation runbook.

## 9. Required prototypes
Prove worker isolation and cost; real web build and preview; network allowlisting; artifact handoff; job interruption/recovery; backup restore; model/provider outage behaviour. Compare at least two viable options for high-cost/high-lock-in decisions.

## 10. Open decisions
Hosting region/jurisdiction; SaaS/private/self-hosted; cloud/provider; worker isolation technology; database/queue/object storage; preview strategy; AI provider(s); backup region and retention; budget ceiling; availability target; data residency; expected concurrency and pricing.
