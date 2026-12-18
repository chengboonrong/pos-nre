# P0-09 Risk register and unresolved decisions

## Owner decisions
The owner decided all 18 on **2026-12-18**: D-01 as stated below, and D-02 to D-18 by accepting the recommended option. Conditional recommendations stay conditional. Their open preconditions are listed after the table. The amendments are applied in spec v1.2.1 (`spec/CHANGELOG.md`).

| ID | Decision | Options | Status and chosen option | Blocks | From |
|---|---|---|---|---|---|
| D-01 | Where grounded discovery artefacts and reports live, and the repo licence | (a) make `pos-nre` private; (b) keep it public, with a separate private repo for grounded material; (c) keep it public and redact everything | **Accepted 2026-12-18 (owner's own option).** Client-specific material (code, captures, IPs, grounded reports) stays only on the owner's computer, in `~/orca/projects/pos-nre-client`, and never in any GitHub repo. This repo stays public and generic. The licence was not part of this decision (see preconditions) | Receiving any artefact | F02 |
| D-02 | Is recovery ("self-healing") required in the pilot? | (a) observation and remote visibility only, with recovery built but off; (b) one named reconnect action enabled on canary | **Accepted 2026-12-18: (a)** for the first pilot; (b) only after staging evidence | M5 priority | F11 |
| D-03 | Edge integration option | A FRB / B `dart:ffi` / C sidecar / D hybrid (05) | **Accepted 2026-12-18, conditional:** decide when DV-2 and R-01 arrive, using the 05 rules | M1 | F09 |
| D-04 | Authenticated LAN peer heartbeat in the MVP? | (a) yes (R05 as written); (b) defer, and use probes of configured services plus per-device reporting | **Accepted 2026-12-18: (b).** R05 and A16 amended to "identity-checked where identity exists" | M2 scope (+2–3 ew) | F05 |
| D-05 | Device egress | (a) every device gets direct HTTPS egress to the control plane; (b) allow a local relay (amends R14) | **Accepted 2026-12-18, conditional: (a)** only if the client's network allows direct egress (N-03) | M3, A28 | F06 |
| D-06 | Tenancy for the pilot | (a) multi-tenant shared instance; (b) one instance per client, schema multi-tenant-ready | **Accepted 2026-12-18: (b)** | M3 | F22 |
| D-07 | Config, registry and policy distribution | (a) signed file imported locally by an authorised user; (b) pushed from the control plane; (c) built into the app | **Accepted 2026-12-18: (a).** (b) is deferred with remote commands | M1 registry | F08 |
| D-08 | Recovery attempt budget | 3 (RECOVERY_PLAYBOOKS) or 5 per 5 min (ARCHITECTURE) | **Accepted 2026-12-18: 3**, then cooldown and escalate | M5, A10 | F04 |
| D-09 | Detection target versus heartbeat | (a) 3 s × 3 misses, with the target relaxed to 15 s p95; (b) 2 s interval, keeping 10 s; (c) 2 misses plus a corroborating probe | **Accepted 2026-12-18: (a)** until measured on E-01 | M2, A05, A40a | F14 |
| D-10 | Telemetry queue storage | (a) share the 50 MB budget; (b) a separate budget (for example 20 MB) | **Accepted 2026-12-18: (b).** Eviction order: routine heartbeats, then resolved incidents, then unresolved critical last | M3, A38 | F19 |
| D-11 | Alert channels | Email / Telegram / self-hosted (for example a webhook to the support team's existing tool) | **Accepted 2026-12-18:** email first. Telegram only with client approval of its data flow | M4 | F18 |
| D-12 | Accept the AC amendments | A18 → A18a/A18b; A40 → A40a/A40b; thresholds for A05, A13, A19, A22, A30 and A35; new ACs for RBAC, MFA, retention and schema skew | **Accepted 2026-12-18.** New ACs are A41 (RBAC), A42 (MFA), A43 (retention) and A44 (schema skew) | Test plan | F07, F10, F15, F16 |
| D-13 | Staging lab | Provide E-01 hardware, or accept that the device ACs stay untested | **Accepted 2026-12-18: provide.** Open until the owner provides E-01 | M1+ | F20 |
| D-14 | Team and estimates | Accept the 08 assumptions, or give the real team | **Accepted 2026-12-18:** the 08 assumptions stand until the real team is known | Schedule | F21 |
| D-15 | Console technology | (a) server-rendered from nre-server; (b) Flutter Web | **Accepted 2026-12-18: (a)**: one binary, no second Flutter build | M3 | F22 |
| D-16 | Console identity | (a) the support team's existing IdP via OIDC; (b) built-in accounts with TOTP | **Accepted 2026-12-18, conditional: (a)** if an IdP exists, otherwise (b) | M3 | F24 |
| D-17 | Retention and PDPA roles | Approve 30/90/180 d (or other), the backup deletion schedule, whether the operator is a data intermediary (and, if so, the contract terms) and the MY access mechanism | **Accepted 2026-12-18:** the client and DPO decide (06 questions). 30/90/180 d stays a proposal until then | Pilot | `DATA_GOVERNANCE.md:3` |
| D-18 | Hosting and RPO/RTO | VPS / managed cloud / client-hosted (06) | **Accepted 2026-12-18:** a single SG VPS for the pilot, with its availability risk accepted. Set RPO/RTO before production | M3 deploy | `CONTROL_PLANE.md:3` |

### Open preconditions
| Decision | What is still open | Who resolves it |
|---|---|---|
| D-03 | Choose A/B/C/D with the 05 rules once DV-2 (OS per role) and R-01 (Master POS repo and Flutter version) arrive | Client supplies DV-2 and R-01 (P-03, P-01); Eng applies the 05 rules; owner approves the ADR |
| D-05 | Confirm that every POS and KDS device can reach the control plane directly (N-03). If not, a relay design needs an R14 amendment | Client IT (P-03) confirms; owner decides any R14 amendment |
| D-13 | Provide the E-01 staging lab. Until then the device ACs stay untested, and the D-09 target is not measured | Owner |
| D-14 | Give the real team; until then the 08 assumptions stand | Owner |
| D-16 | Confirm whether the support team has an IdP that supports OIDC. If not, use built-in TOTP accounts | Owner, with the support lead (P-05) |
| D-17 | Approve retention periods, backup deletion schedule, data-intermediary status and the MY access mechanism | Client and its DPO (P-04) |
| D-01 | The repo licence was not covered by the 2026-12-18 decision | Owner |
| D-18 | Set RPO/RTO before production (not needed for the pilot) | Owner |

## Risk register
L is likelihood and I is impact (H/M/L).

| ID | Risk | L | I | Mitigation | Owner | AC |
|---|---|---|---|---|---|---|
| RK-01 | Discovery artefacts are late or incomplete, and P0 stalls | H | H | The minimum set in 01; one walkthrough with P-01 | Owner | all |
| RK-02 | The bridge or plugin toolchain floor forces a Flutter upgrade of business apps | M | H | Option B or C (05); pin compatible versions | Eng | A01, A21 |
| RK-03 | No callable reconnect hook exists, so recovery needs business-code changes | M | H | ADR plus approval (`HANDOFF.md:10`), or keep recovery off (off for the first pilot, D-02) | Eng/Owner | A09 |
| RK-04 | Some devices have no WAN egress | M | H | D-05; verify N-03 early | Client IT | A28 |
| RK-05 | TCP probes disturb a fragile existing server | L–M | H | Read the server code first; staging probe test; rate limits | Eng | A04, A18a |
| RK-06 | OS background limits delay timers, giving false or late detection | M | M | Measure on E-01; mark suspended observations unknown (A17) | Eng | A05, A17 |
| RK-07 | The 10 s detection target is infeasible | H | L–M | D-09: target relaxed to 15 s p95 until measured on E-01 | Owner | A05 |
| RK-08 | False alerts erode staff and support trust | M | H | Debounce, three-valued logic, "unknown" over a guess, labelled-fault accuracy tracking (`PRD.md:31`) | Eng | A12, A29, A35 |
| RK-09 | The resource budget is exceeded on low-end devices | M | M | Minimal crate set (04); measure in M1 | Eng | A19, A40a |
| RK-10 | Confidential client topology leaks through the public repo | M | H | D-01: client material stays only on the owner's computer, never in any GitHub repo | Owner | n/a |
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
