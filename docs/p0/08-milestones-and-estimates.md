# P0-08 Milestones and effort estimates

Status: **planning ranges, not commitments** (`IMPLEMENTATION.md:18`). The owner accepted these assumptions on 2026-12-18 until the real team is known (D-14). They will be re-estimated once discovery is complete, because the biggest drivers (OS, Flutter version, reconnect hooks, egress) are unknown today.

## Assumptions
1. **Team**: one senior Rust engineer full-time, plus one Flutter developer who knows the POS/KDS apps at about 50%. The owner reviews within 2 working days. A larger team shortens calendar time only where noted as parallel.
2. Discovery artefacts (01, minimum set) are delivered **before** M0 starts.
3. A staging lab (E-01) exists by the start of M1.
4. The estimates **exclude** client approvals, consent, legal review, procurement, cloud account setup and pilot calendar time (`IMPLEMENTATION.md:24`).
5. Units are engineer-weeks (ew) of effort.

## Milestones
| ID | Milestone | Scope | Effort | Spec estimate | ACs demonstrated | Exit gate |
|---|---|---|---|---|---|---|
| M0 | Grounded P0 | Fill 02/03 from the artefacts, dependency inventory and ADRs, and update this plan | **1–2 ew** | 3–5 d | (A21 inventory) | Owner approves the discovery gate (`HANDOFF.md:6`) |
| M1 | Read-only foundation (P1) | Rust workspace; cross-compile spike for each target; bridge (05); registry; fake clock and probes; TCP probes; IP check; bounded store; manual diagnostic view on one staging device; flags off by default | **2–3 ew** | 1–2 w | A01, A02, A03, A04, A14, A20 (flag), A21–A23 | A01 on staging; baseline measured |
| M2 | Local observation (P2, probe-only) | Dependency graph, scheduler, freshness, correlation and deduplication, dashboard, redacted export | **1.5–2.5 ew** | 1–2 w (v1.2.0 P2 included peer auth) | A05–A08, A12, A13, A15, A16 (where identity exists), A17, A18a (observation only), A36 | Observation-only staging run |
| M2+ | *Deferred past the MVP (D-04)*: authenticated peer channel | Key provisioning, mTLS or signed heartbeat, replay protection, port and firewall work | **+2–3 ew** | (inside P2) | A16 (authenticated-channel cases) | Security review of the peer channel |
| M3 | Remote reporting (P2R) | Edge uploader and persistent queue (1–1.5); nre-server ingestion, enrollment, tenancy, audit (1.5–2.5); read-only console (1–2) | **3.5–6 ew** | 2–3 w | A26–A34, A38, A39, A41–A44 | Remote staging run with WAN cut and restore |
| M4 | Alerts and outage drills (P3R) | Notifier, grouping, resolution, delivery audit, cloud-outage and queue-full simulations | **1–2 ew** | 1–2 w | A29, A30, A35, A38 | Alert storm drill |
| M5 | Recovery (P3) | Host adapter, policy, single-flight, backoff, verification, audit, kill switch | **2–4 ew**, plus an ADR if business code must change (RK-03) | 2–3 w | A09, A10, A11, A18a (with recovery), A37 | Staging fault tests; stays **off** for the first pilot (D-02) |
| M6 | Hardening and pilot (P4) | 24 h soaks, benchmarks, SBOM, security review, staff UX review, canary, rollback drill | **2–4 ew**, plus ≥2 weeks of canary calendar time | 2–3 w | A19, A24, A25, A40a (A40b during the pilot) | Owner sign-off (`ACCEPTANCE.md:29`) |

## Totals
| Scope | Effort | Spec equivalent |
|---|---|---|
| Observation and remote visibility MVP (M0–M4 and M6; no recovery, no peer channel) | **11–19.5 ew** | n/a |
| Plus recovery (M5) | **13–23.5 ew** | P0–P4 + P2R + P3R ≈ 9.6–16 w |
| Plus the authenticated peer channel (M2+, only if reinstated) | **15–26.5 ew** | n/a |

With two engineers, M3 can run in parallel with M2/M5 after the schema ADR (`IMPLEMENTATION.md:24`), which cuts about 3–5 calendar weeks. That doesn't change total effort.

## Why these differ from the spec
- **M0**: there are four repos (or fewer, if roles share a codebase), plus two ADR sets and a threat model update.
- **M1**: cross-compiling the FFI or packaging a sidecar for unverified targets is usually the long pole. Its cost is unknown until DV-2.
- **M2+**: spec v1.2.0 folded LAN PKI into P2 (F05). It is split out here, and v1.2.1 defers it past the MVP (D-04).
- **M3**: enrollment, tenancy, audit and a console are each real work, which 2–3 weeks underestimates.

## Critical path
Artefacts (01) → M0 → D-03 (integration) → M1 → M2 → M3 → M4 → M6. M5 hangs off M2 and is not on the critical path, because D-02 defers recovery.

## AC coverage
All of A01–A44 as scheduled in the table, except A18b, which is deferred with R12.
