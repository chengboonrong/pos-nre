# Product requirements
## Context and goals
Existing Flutter Master POS, Slave POS, Master KDS and multiple Slave KDS devices use static IPs and continue local operations without internet. Build an embedded Rust reliability SDK to reduce diagnosis time, restore safe communication and explain incidents to staff. Preserve existing business logic, data stores and offline semantics.

## Users
Cashier: see operational impact and safe instructions. Manager: view outlet topology, incidents and recovery progress. Support: inspect timestamped evidence and export a redacted report. Developer: integrate typed events and approved recovery callbacks.

## Requirements
| ID | Requirement | Priority |
|---|---|---|
| R01 | Shared Rust engine and Flutter bridge; lifecycle-safe initialization and shutdown | P0 |
| R02 | Persistent device identity, outlet and role registry; configured peers and explicit dependencies | P0 |
| R03 | Compare actual and expected static IP, prefix, interface and route; report unavailable evidence | P0 |
| R04 | Bounded TCP probes of configured service endpoints; distinguish refused, timeout and unreachable | P0 |
| R05 | Peer health from bounded probes of configured service endpoints plus per-device reporting, identity-checked where identity exists; local monitoring survives master outage. Authenticated LAN peer heartbeats are deferred past the MVP (D-04) | P0 |
| R06 | Topology-aware evidence correlation and incident deduplication | P0 |
| R07 | Safe reconnection through existing application callbacks, backoff and verification | P0 |
| R08 | Flutter health dashboard with device status, impact, evidence and manual diagnostics | P0 |
| R09 | Bounded persistent diagnostic history independent of business storage | P0 |
| R10 | Redacted support report export, usable offline | P0 |
| R11 | Feature flags for observation and recovery independently; emergency disable | P0 |
| R12 | Optional business acknowledgement and sync observations when existing semantics are verified | P1 |

## UX requirements
Dashboard separates local operations from internet status; distinguish healthy, suspect, degraded, unavailable, unknown and recovering. Display last observation age and source. Never imply a downstream device is offline merely because its master is unreachable. Manual diagnostic button runs bounded read-only probes and supports cancellation. Cashier sees actionable guidance; manager sees impact; support sees evidence and candidate causes. Use existing Flutter navigation and design system. Export requires explicit user action; automatic upload only for explicitly enrolled, policy-approved telemetry; manual exports remain explicit.

## Non-goals
No new business protocol, database migration, master election, automatic IP changes, router reboot, payment retry, blind order replay, AI dependency, cloud requirement or unrestricted subnet scanning. Do not promise detection of physical cable failure, IP conflicts or Wi-Fi signal on every OS.

## Success metrics (proposed, validate on target hardware)
Detect sustained active dependency failure within 15 seconds at p95 at default settings (3 s interval, three consecutive misses; D-09), until re-set from measurements on staging hardware (E-01); recover within 30 seconds of restored connectivity when existing reconnect API permits; zero duplicate business effects attributable to SDK; zero business data writes by diagnostic core; incremental RSS <=20 MB, idle CPU <=1% of one core averaged over 10 minutes; bounded 50 MB diagnostic storage plus a separate telemetry queue budget (D-10). Measure baseline versus enabled SDK, including order latency and memory; agree tolerances before pilot. Track diagnosis accuracy on labeled faults, false alerts per device-hour, recovery success and median time to recovery. Do not claim measured results until tested.

## Dependency constraint (v1.1.0)
R13: Follow DEPENDENCIES.md; no unapproved runtime dependencies, mandatory third-party services or AI. Preserve offline operation and existing Flutter architecture.

## v1.2 remote reporting requirements (MVP)
R14: Each enrolled device independently sends sanitized heartbeat and incident updates over outbound HTTPS; no inbound ports or master gateway dependency. Direct per-device egress (D-05) holds only if the client's network allows it (N-03); a local relay would need a spec amendment.
R15: Persist bounded telemetry queue offline, retry with jitter, deduplicate at server, expose backlog and loss counters.
R16: Support console shows tenant/outlet/device health, last seen, evidence, recovery outcome and incident timeline; distinguish unreachable from confirmed failure.
R17: Alert on actionable incidents and missing heartbeats, deduplicate and send resolution updates; initial channel is email; Telegram only with client approval of its data flow (D-11).
R18: Tenant isolation, device enrollment/revocation, support RBAC, audit, retention and redaction mandatory before pilot.
R19: Remote commands are NOT MVP; read-only remote viewing only. Local recovery remains policy-controlled.
R20: Cloud outage, queue exhaustion and telemetry errors never block orders, payments or local diagnosis. Remote upload is opt-in per client.
Targets: 60s cloud heartbeat; unreachable after three missed intervals plus grace; critical upload within 15s of local incident creation on healthy WAN (proposed).
