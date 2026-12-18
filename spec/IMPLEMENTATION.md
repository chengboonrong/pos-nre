# Implementation plan
## P0 — discovery gate (3–5 days indicative)
Read repository instructions and inspect Flutter app entry points, platform targets, network settings, master/slave registration, communication clients/servers, reconnect ownership, message acknowledgement, storage, tests and offline behavior. Produce architecture inventory with file paths and symbols, actual dependency graph, protocol/port table, lifecycle matrix, baseline measurements, risk register and proposed integration diff. Unknowns remain explicit. Obtain approval before adding dependencies or changing business paths. No production probing.

## P1 — read-only foundation (1–2 weeks)
Create Rust workspace and typed schema; implement registry, clock, event queue, network probe traits and fakes; add bounded static IP and TCP checks. Add Flutter bridge and lifecycle handling behind disabled feature flag. Unit test state transitions and malformed input. Integrate one device in staging, benchmark baseline. Deliver manual diagnostic view and local storage abstraction.

## P2 — distributed observation (1–2 weeks)
Implement verified dependency graph, heartbeat scheduler, probe-based peer observation (authenticated peer exchange deferred past the MVP, D-04), freshness tracking, evidence correlation and deduplication. Add dashboard and redacted export. Validate partition and master outage behavior. Ship observation-only pilot if accepted.

## P3 — recovery (2–3 weeks)
Map existing reconnect functions to host adapter. Implement policy, single-flight, backoff, cooldown, verification, audit trail and kill switch. Run staging fault tests. Enable recovery per device/role only after approval; default off. Never introduce a second competing reconnect loop.

## P4 — hardening and rollout (2–3 weeks)
Run acceptance matrix, platform tests, security review, soak tests, resource benchmarks and staff UX review. Canary one outlet, then expand only after incident review. Roll back by disabling recovery then observation or reverting SDK release; business data unchanged. Optional acknowledgement audit is separate gated work; no replay unless durable idempotency is proven.

## Agent workflow and deliverables
For every phase: plan, implement small reviewable changes, run tests, record commands/results, document decisions and unresolved issues. Produce architecture inventory, ADRs, SDK API docs, threat model, integration guide, test report, benchmark report, release notes and rollback runbook. Use repository-native CI; proposed Rust checks cargo fmt --check, cargo clippy, cargo test; Flutter analyze and test. Cross-compile only for verified targets. Never claim a test passed if not run. Do not change unrelated code. Estimates are planning assumptions, not commitments.

## Dependency gates
P0: deliver dependency inventory and candidate ADRs per DEPENDENCIES.md. P1: approve minimal graph, lockfiles and CI checks. P2–P3: approve security/storage additions only when needed. P4: deliver target SBOM, notices, advisory checks, feature matrix and measured resource delta.

## v1.2 additional workstreams
P0: confirm client enrollment consent, target platforms, egress, support roles, hosting and retention; threat model and dependency ADRs. P1–P2: implement evidence model and incident schema locally, contract tests and redaction. P2R (parallel after schema approval, indicative 2–3 weeks): implement bounded uploader, ingestion, device enrollment, tenant isolation and dashboard. P3R (1–2 weeks): alerts, offline replay, outage simulations, cross-tenant tests. P4: integrate pilot with recovery disabled initially (first pilot is observation and remote visibility only; one named reconnect action on canary only after staging evidence, D-02), verify A26–A39, A40a and A41–A44 and rollback uploader independently; measure A40b during the pilot. P5 (post-MVP): remote commands only after separate security review and explicit approval. Estimates exclude procurement and client approvals.
