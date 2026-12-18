# Acceptance criteria and fault matrix
Run on isolated staging devices or simulator with synthetic orders, never on live payment flows. Record fixture, OS, build, timestamps, expected/actual, evidence and pass/fail. Use fake clock and network adapters for deterministic unit tests; real devices for platform behavior. Repeat timing tests at least 20 times and report p95 and worst case.

| Test | Requirements | Given / when / then |
|---|---|---|
| A01 | R01 | SDK disabled: existing app behaves as baseline; enable/disable and lifecycle transitions do not crash or leak resources. |
| A02 | R02 | Register one master of each role and multiple slaves; graph matches configured dependencies; duplicate ID rejected; IP change does not change identity. |
| A03 | R03 | Wrong IP/prefix fixture: report mismatch without writing settings; unsupported interface data marked unknown. |
| A04 | R04 | Controlled TCP open/refused/timeout endpoints: distinguish outcomes, respect deadline and concurrency bound. |
| A05 | R05 | Disconnect master: dependent agent remains usable and detects sustained failure within target under normal scheduling; stale peer data marked unknown. |
| A06 | R06 | Disconnect Master KDS: correlate slave dependency failures into one candidate incident, not multiple confirmed device failures. |
| A07 | R06 | Disconnect one Slave KDS: unaffected devices remain healthy; report isolated failure candidate. |
| A08 | R06 | Partition observers: conflicting evidence preserved, no unsupported definitive root cause. |
| A09 | R07 | Restore network: invoke approved host reconnect once per attempt; verify identity and service before closing incident. |
| A10 | R07 | Flapping link: enforce backoff, retry budget, cooldown and no concurrent reconnect. |
| A11 | R07,R11 | Recovery disabled or host rejects: no action executed; audit reason; kill switch stops new actions. |
| A12 | R08 | Internet disabled while local services work: local operational, internet offline; no false critical alert. |
| A13 | R08 | Dashboard shows freshness, impact, evidence, unknown status and cancelable manual checks; accessible on target screen sizes. |
| A14 | R09 | Restart app: incident history retained; storage cap enforced; corrupted diagnostic store does not affect business DB. |
| A15 | R10 | Export offline: report contains topology, versions, timestamps, evidence and actions; synthetic secrets/payment/customer fields absent. |
| A16 | R05,R07 | Wrong identity, cross-outlet peer or replayed health message: reject; do not reconnect to unverified peer. |
| A17 | R01,R05 | Suspend/resume or kill app: no false claim of confirmed crash; resume refreshes stale observations. |
| A18 | R07,R12 | Synthetic orders during outage/recovery: no SDK-caused duplicate effects; no blind replay/payment retry; existing offline behavior preserved. |
| A19 | R01,R09 | 24-hour soak: no unbounded queues/storage or monotonic resource growth; report RSS, CPU, traffic and order latency against baseline. |
| A20 | R11 | Rollback feature flags and SDK build: existing business data and connectivity remain intact. |

## Release gates
All applicable P0 tests pass on each supported OS; unsupported checks are explicitly documented, not silently passed. No critical security defects or known business regression. Resource and timing targets met or exceptions approved with measurements. Recovery remains disabled until staging and canary approval. A12/A18 are hard gates. No production rollout without owner sign-off.

## v1.1.0 dependency acceptance
| ID | Requirement | Pass condition |
|---|---|---|
| A21 | R13 | Every direct runtime dependency has approved inventory and ADR or reuse rationale; resolved graph and licenses reviewed. |
| A22 | R13 | Rust audit/deny and Dart/native review pass or documented time-limited exceptions approved; SBOM and notices retained. |
| A23 | R13 | Default and supported optional feature builds pass on verified targets; disabled probes report unsupported; authenticated channels cannot downgrade. |
| A24 | R13 | Offline runtime passes A12/A18 without external monitoring service; resource deltas measured and within approved budgets. |
| A25 | R13 | Dependency update staging and rollback verified; lockfile diff reviewed; no unapproved source. |
All five gates apply before production release.

## v1.2 remote and diagnosis release gates
| ID | Test | Pass condition |
|---|---|---|
| A26 | WAN disconnected | Local orders and diagnosis continue; telemetry queued |
| A27 | WAN restored | Durable events delivered and deduplicated |
| A28 | Master POS stopped | Other enrolled devices report independently |
| A29 | All heartbeats missing | Console marks unreachable, not confirmed cause |
| A30 | Cloud outage | No business blocking; bounded retry and storage |
| A31 | Duplicate/out-of-order events | One event per ID; state does not regress |
| A32 | Cross-tenant API/export attempts | Denied and audited |
| A33 | Revoked/forged device credential | Rejected; no tenant spoofing |
| A34 | Sensitive fixture payload | Redacted at source or rejected at ingestion |
| A35 | Alert storm | Correlated alerts, resolution and delivery audit |
| A36 | Conflicting/stale evidence | Unknown or qualified diagnosis; no unsafe recovery |
| A37 | Recovery verification fails | Incident remains unresolved or escalated |
| A38 | Queue full/restart | Bounded storage, explicit loss counters, critical priority |
| A39 | MVP command attempt | No execution endpoint or remote action |
| A40 | Pilot performance/rollback | Measure agreed latency/resource targets; disable uploader without affecting local operations |
All tests are specifications, not executed results. Use staging and synthetic data.
