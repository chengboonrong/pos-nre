# Changelog

## v1.1.0
Added dependency strategy, approval gates, feature policy, security and license governance, SBOM, CI checks, acceptance A21–A25 and agent instructions. No implementation or dependency installation.

## v1.0.0
Initial PRD, architecture, implementation, acceptance and handoff. Original archive preserved.

## v1.2.0
Added 14 specialist specifications, remote reporting MVP, offline telemetry, multi-tenant control plane, alerting and support console. Deferred remote commands; extended acceptance tests A26–A40. Prior archives unchanged.

## v1.2.1 (2026-12-18)
Applies the owner decisions of 2026-12-18 from the P0 audit (`docs/p0/09-risks-and-decisions.md`). Specification and acceptance text only; no implementation.
- D-04: R05 and A16 now say "identity-checked where identity exists". The MVP uses probes of configured services plus per-device reporting; authenticated LAN peer heartbeats are deferred (PRD, ARCHITECTURE, HANDOFF, IMPLEMENTATION).
- D-08: recovery budget is three attempts per incident, then cooldown and escalation (ARCHITECTURE now matches RECOVERY_PLAYBOOKS).
- D-09: detection target is 15 s at p95 with a 3 s interval and three misses, until measured on staging hardware (PRD, ARCHITECTURE, DIAGNOSTIC_RULES, A05).
- D-10: the telemetry queue has its own budget (proposed 20 MB), separate from the 50 MB history. Eviction order is routine heartbeats, then resolved incidents, with unresolved critical events last (TELEMETRY_PROTOCOL, ARCHITECTURE, PRD, A30, A38).
- D-11: alerts go by email first; Telegram only with client approval of its data flow (ALERTING, PRD R17).
- D-06: the pilot runs one instance per client; the schema stays multi-tenant-ready (MULTI_TENANCY, CONTROL_PLANE).
- D-07: config, registry and policy arrive as a signed file that an authorised user imports locally; remote config push is deferred with remote commands (ARCHITECTURE).
- D-15: the support console is server-rendered by nre-server, not Flutter Web (SUPPORT_CONSOLE, CONTROL_PLANE, DEPENDENCIES).
- D-16: console identity uses OIDC with the support team's IdP if one exists, otherwise built-in accounts with TOTP (SUPPORT_CONSOLE, MULTI_TENANCY).
- D-18: the pilot is hosted on a single Singapore VPS with its availability risk accepted; RPO/RTO must be set before production (CONTROL_PLANE).
- D-02: the first pilot is observation and remote visibility only, with recovery built but off (IMPLEMENTATION).
- D-05: R14 notes that direct per-device egress depends on N-03 (PRD).
- D-12: acceptance changes:

| Old ID | New ID | Change |
|---|---|---|
| A18 | A18a | P0 hard gate: no business writes or extra business messages (traffic capture and DB row diff); requirement R07 |
| A18 | A18b | R12 part, deferred with R12 |
| A40 | A40a | Staging performance and uploader-disable rollback, before the pilot |
| A40 | A40b | Pilot measurement during the pilot, under an owner-approved plan |
| A05, A13, A19, A22, A30, A35 | same | Thresholds added |
| A16, A38 | same | Wording per D-04 and D-10 |
| (new) | A41 | RBAC role separation (R18) |
| (new) | A42 | Console MFA and session timeout (R18) |
| (new) | A43 | Retention and deletion, including backups (R18) |
| (new) | A44 | Edge/server schema version skew (R15) |

Release gate: the hard gates are now A12 and A18a, and A24 refers to A12/A18a. HANDOFF and IMPLEMENTATION: demonstrate A26–A39, A40a and A41–A44 before the pilot; measure A40b during it.
