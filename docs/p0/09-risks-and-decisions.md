# P0-09 Risk register and unresolved decisions

## Owner decisions
These are ordered by how soon they block work. Each recommendation is a default the owner can override.

| ID | Decision | Options | Recommendation | Blocks | From |
|---|---|---|---|---|---|
| D-01 | Where grounded discovery artefacts and reports live, and the repo licence | (a) make `pos-nre` private; (b) keep it public, with a separate private repo for grounded material; (c) keep it public and redact everything | **(b)**, and add a LICENSE that matches intent | Receiving any artefact | F02 |
| D-02 | Is recovery ("self-healing") required in the pilot? | (a) observation and remote visibility only, with recovery built but off; (b) one named reconnect action enabled on canary | **(a)** for the first pilot; (b) after staging evidence | M5 priority | F11 |
| D-03 | Edge integration option | A FRB / B `dart:ffi` / C sidecar / D hybrid (05) | Decide when DV-2 and R-01 arrive, using the 05 rules | M1 | F09 |
| D-04 | Authenticated LAN peer heartbeat in the MVP? | (a) yes (R05 as written); (b) defer, and use probes of configured services plus per-device reporting | **(b)**: amend R05 and A16 to "identity-checked where identity exists" | M2 scope (+2–3 ew) | F05 |
| D-05 | Device egress | (a) every device gets direct HTTPS egress to the control plane; (b) allow a local relay (amends R14) | **(a)** if the client's network allows it | M3, A28 | F06 |
| D-06 | Tenancy for the pilot | (a) multi-tenant shared instance; (b) one instance per client, schema multi-tenant-ready | **(b)** | M3 | F22 |
| D-07 | Config, registry and policy distribution | (a) signed file imported locally by an authorised user; (b) pushed from the control plane; (c) built into the app | **(a)**. (b) is deferred with remote commands | M1 registry | F08 |
| D-08 | Recovery attempt budget | 3 (RECOVERY_PLAYBOOKS) or 5 per 5 min (ARCHITECTURE) | **3**, then cooldown and escalate | M5, A10 | F04 |
| D-09 | Detection target versus heartbeat | (a) 3 s × 3 misses, with the target relaxed to 15 s p95; (b) 2 s interval, keeping 10 s; (c) 2 misses plus a corroborating probe | **(a)** until measured on E-01 | M2, A05, A40 | F14 |
| D-10 | Telemetry queue storage | (a) share the 50 MB budget; (b) a separate budget (for example 20 MB) | **(b)**. Eviction order: routine heartbeats, then resolved incidents, then unresolved critical last | M3, A38 | F19 |
| D-11 | Alert channels | Email / Telegram / self-hosted (for example a webhook to the support team's existing tool) | Email first. Telegram only with client approval of its data flow | M4 | F18 |
| D-12 | Accept the AC amendments | A18 → A18a/A18b; A40 → A40a/A40b; thresholds for A05, A13, A19, A22, A30 and A35; new ACs for RBAC, MFA, retention and schema skew | Accept | Test plan | F07, F10, F15, F16 |
| D-13 | Staging lab | Provide E-01 hardware, or accept that the device ACs stay untested | Provide | M1+ | F20 |
| D-14 | Team and estimates | Accept the 08 assumptions, or give the real team | n/a | Schedule | F21 |
| D-15 | Console technology | (a) server-rendered from nre-server; (b) Flutter Web | **(a)**: one binary, no second Flutter build | M3 | F22 |
| D-16 | Console identity | (a) the support team's existing IdP via OIDC; (b) built-in accounts with TOTP | (a) if an IdP exists | M3 | F24 |
| D-17 | Retention and PDPA roles | Approve 30/90/180 d (or other), the backup deletion schedule, whether the operator is a data intermediary (and, if so, the contract terms) and the MY access mechanism | Client and DPO decide (06 questions) | Pilot | `DATA_GOVERNANCE.md:3` |
| D-18 | Hosting and RPO/RTO | VPS / managed cloud / client-hosted (06) | Single SG VPS for the pilot, if availability risk is accepted. Set RPO/RTO before production | M3 deploy | `CONTROL_PLANE.md:3` |

## Risk register
L is likelihood and I is impact (H/M/L).

| ID | Risk | L | I | Mitigation | Owner | AC |
|---|---|---|---|---|---|---|
| RK-01 | Discovery artefacts are late or incomplete, and P0 stalls | H | H | The minimum set in 01; one walkthrough with P-01 | Owner | all |
| RK-02 | The bridge or plugin toolchain floor forces a Flutter upgrade of business apps | M | H | Option B or C (05); pin compatible versions | Eng | A01, A21 |
| RK-03 | No callable reconnect hook exists, so recovery needs business-code changes | M | H | ADR plus approval (`HANDOFF.md:10`), or keep recovery off | Eng/Owner | A09 |
| RK-04 | Some devices have no WAN egress | M | H | D-05; verify N-03 early | Client IT | A28 |
| RK-05 | TCP probes disturb a fragile existing server | L–M | H | Read the server code first; staging probe test; rate limits | Eng | A04, A18 |
| RK-06 | OS background limits delay timers, giving false or late detection | M | M | Measure on E-01; mark suspended observations unknown (A17) | Eng | A05, A17 |
| RK-07 | The 10 s detection target is infeasible | H | L–M | D-09 | Owner | A05 |
| RK-08 | False alerts erode staff and support trust | M | H | Debounce, three-valued logic, "unknown" over a guess, labelled-fault accuracy tracking (`PRD.md:31`) | Eng | A12, A29, A35 |
| RK-09 | The resource budget is exceeded on low-end devices | M | M | Minimal crate set (04); measure in M1 | Eng | A19, A40 |
| RK-10 | Confidential client topology leaks through the public repo | M | H | D-01 | Owner | n/a |
| RK-11 | PDPA or cross-border questions delay the pilot | M | M | Raise them now (06); minimise data | Owner/Client | A34 |
| RK-12 | A control-plane outage loses remote visibility | M | L | Local operation unaffected (A30); edge queue; RPO/RTO in D-18 | Ops | A30 |
| RK-13 | A supply-chain advisory hits a core crate | L | M | cargo-audit/deny weekly, small graph, pinned lockfile | Eng | A22, A25 |
| RK-14 | Scope creeps toward remote commands or config push | M | H | A39 route test; D-07 (a); separate P5 gate | Owner | A39 |
| RK-15 | The stub specs are read differently by different people | H | M | P1 ADRs for state mapping, evidence schema and taxonomy (F12, F13, F17) | Eng | A06–A08 |
| RK-16 | Existing business traffic is unauthenticated, so NRE's identity checks have limited reach | ? | M | Verify (N-05). Document the limitation; don't overclaim | Eng | A16 |

## Assumptions made in P0 (and where I was unsure)
- I took "Master POS, Slave POS, Master KDS, multiple Slave KDS" at face value from the owner and HANDOFF. Whether there are multiple Slave POS per outlet is unclear (`HANDOFF.md:4` lists "Slave POS" without "multiple"; `ARCHITECTURE.md:3` says "multiple devices per slave role").
- The crate and package figures are a snapshot from 2026-12-18 API responses. I did not run cargo or any build, so footprint is source size and dependency count only.
- The PDPA points are framed as questions, not conclusions. I am not giving a legal determination, and the spec disclaims one too (`DATA_GOVERNANCE.md:3`).
- The effort ranges assume the team in 08. That is the least certain part of this P0.
- The SG/MY time-zone match (both UTC+8) is general knowledge, not from the spec.
