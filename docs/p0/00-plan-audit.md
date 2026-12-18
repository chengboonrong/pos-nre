# P0-00 Plan audit of the POS-NRE v1.2.0 specification

Audit date: 2026-12-18. Scope: all 22 files in `spec/` (304 lines in total) and the 40 acceptance criteria (A01–A40). The spec was the only input. No Flutter POS/KDS source, device inventory, OS details, network captures or database information was available, so no finding below rests on knowledge of the existing estate.

Severity scale:
- **Blocker**: P0 cannot finish until this is resolved.
- **High**: would cause unsafe behaviour, an unsatisfiable gate or major rework if left.
- **Medium**: an inconsistency or gap that will cause defects or argument during build.
- **Low**: an editorial problem or one with little consequence.

Citations are `file:line`.

## Summary of findings by severity

| ID | Sev | Finding | Owner decision? |
|---|---|---|---|
| F01 | Blocker | No discovery artefacts, so the P0 "file/symbol-grounded inventory" cannot be produced | Provide artefacts (see 01) |
| F02 | High | Repo is public and has no LICENSE. Grounded P0 outputs would publish the client's network details | Yes (D-01) |
| F03 | High | All 14 "specialist specifications" are one-paragraph stubs, so key contracts are undefined | Accept P0 ADRs as the fill |
| F04 | High | The recovery attempt budget contradicts itself (3 vs 5 attempts) | Yes (D-08) |
| F05 | High | Peer heartbeats are P0-mandatory in the PRD but "optional" in ARCHITECTURE. They are also the costliest item | Yes (D-04) |
| F06 | High | R14/A28 assume every device has its own internet egress. This is unverified | Yes (D-05) |
| F07 | High | Hard gate A18 has no test oracle until business semantics are known | Needs artefacts |
| F08 | High | No mechanism defined for distributing configuration, registry or policy | Yes (D-07) |
| F09 | High | The embedded-only FFI mandate clashes with preserving the existing Flutter architecture (toolchain floor) and crash observation | Yes (D-03) |
| F10 | High | A40 is circular: "demonstrate A26–A40 before pilot", yet A40 measures the pilot | Yes (D-12) |
| F11 | High | The mission promises "self-healing". The spec keeps recovery off until after the pilot | Yes (D-02) |
| F12 | Medium | Three state vocabularies with no mapping | No (P1 ADR) |
| F13 | Medium | Outcome enum and evidence schema disagree across docs | No (P1 ADR) |
| F14 | Medium | The 10 s detection target leaves about 1 s of margin over 3 × 3 s heartbeats | Yes (D-09) |
| F15 | Medium | Nine criteria are vague or untestable as written | Agree thresholds |
| F16 | Medium | Traceability gaps: A26–A40 have no requirement IDs, and parts of R18 have no AC | No |
| F17 | Medium | Error taxonomy, rules and severity vocabulary do not match | No |
| F18 | Medium | Telegram and email are third-party processors. Residency and PDPA impact not assessed | Yes (D-11) |
| F19 | Medium | One 50 MB budget is shared by 7-day history and the telemetry queue, with no eviction order | Yes (D-10) |
| F20 | Medium | No staging lab or representative hardware is specified, yet the ACs require real devices | Yes (D-13) |
| F21 | Medium | Estimates are optimistic and leave team size unstated | Yes (D-14) |
| F22 | Medium | Several parts are over-engineered for a single-client MVP | Yes (D-06, D-15) |
| F23 | Low | CHANGELOG cites "preserved archives" that are not in the repo, and its order is non-chronological | No |
| F24 | Low | The console spec assumes an "existing identity provider" that may not exist | Yes (D-16) |

The owner decisions (D-xx) are in [09-risks-and-decisions.md](09-risks-and-decisions.md). All 18 were decided on 2026-12-18, some conditionally, and the amendments are applied in spec v1.2.1. The findings below are kept as written against v1.2.0, and their `file:line` citations refer to v1.2.0.

## Blocker

### F01: Discovery artefacts are missing
HANDOFF's first task is "P0 repository discovery only. Return a file/symbol-grounded inventory, verified topology, protocol and lifecycle matrix, existing reconnection ownership, baseline test commands…" (`HANDOFF.md:6`). The spec itself says "Protocols, database, ports, OS targets, repository layout and current reconnect/acknowledgement semantics are unknown" (`HANDOFF.md:4`) and "No actual dependency audit, compilation or benchmark has been performed because source repositories and OS targets are unavailable" (`DEPENDENCIES.md:32`). None of these were supplied. Every P0 output in this folder is therefore a template, a hypothesis or a proposal. The exact list of what is needed is in [01-discovery-requests.md](01-discovery-requests.md). IMPLEMENTATION's estimate of "3–5 days indicative" for P0 (`IMPLEMENTATION.md:2`) only starts once the artefacts arrive.

## High

### F02: Public repository versus client infrastructure detail
`chengboonrong/pos-nre` is public and has no LICENSE file. A grounded P0 report would contain outlet topology, static IPs, ports, protocol behaviour, database schemas and reconnect weaknesses for a Singapore client. That conflicts with the data-minimisation principle and DATA_GOVERNANCE ("Internal IPs restricted and omitted unless needed", `DATA_GOVERNANCE.md:3`). It also hands an attacker a map of the network. Without a LICENSE the code is "all rights reserved" by default, which may or may not be what the owner intends. **Decide before any artefact is received**: either make the repo private, or keep grounded artefacts in a separate private repo and publish only sanitised summaries.

### F03: The specialist specs are stubs
Each of the 14 specialist documents is a heading plus one paragraph (3 lines). The exception is DIAGNOSTIC_RULES at 14 lines. README and HANDOFF call them "specialist specifications" and "authoritative" (`README.md:2`, `HANDOFF.md:17`). The following are named but have no defined content:
- the telemetry wire schema;
- the enrollment and credential protocol;
- control-plane API contracts beyond four route names (`CONTROL_PLANE.md:3`);
- the RBAC permission matrix (three role names only, `MULTI_TENANCY.md:3`);
- alert routing and on-call;
- retention and deletion jobs;
- console screens or workflows;
- the redaction allowlist;
- the error-code-to-guidance mapping;
- the config/registry format.

The "illustrative" contracts in ARCHITECTURE (`ARCHITECTURE.md:21-27`) are the most concrete thing in the bundle. The documents are adequate as statements of intent, not as build specs. Recommendation: treat each as a required P0/P1 ADR output and don't treat them as finished inputs. Drafts for the edge and control-plane parts are in 05 and 06.

### F04: The recovery attempt budget contradicts itself
- `RECOVERY_PLAYBOOKS.md:3` gives "max three attempts with exponential backoff/jitter and cooldown".
- `ARCHITECTURE.md:32` gives "Backoff 1,2,4,8,16,30 seconds capped with jitter; maximum five attempts per incident per five minutes".

These cannot both hold. The six-step backoff sequence also implies more attempts than a five-attempt cap allows. This is a safety parameter that A10 tests directly. Recommendation: adopt the stricter **3 attempts** for the pilot (D-08).

### F05: Peer heartbeats are mandatory in one place and optional in another
- R05 is P0: "Authenticated peer heartbeats; local monitoring survives master outage" (`PRD.md:15`).
- HANDOFF's definition of done includes "authenticated peer monitoring" (`HANDOFF.md:12`).
- A16 tests replayed health messages.
- But ARCHITECTURE says "peer exchange is optional until authenticated transport is available" (`ARCHITECTURE.md:3`).

A new peer channel is also the most expensive item in the edge scope:
- every device needs a listening port, which the client's firewall policy must allow;
- it needs an outlet-scoped PKI or keys, with enrollment, rotation and revocation designed "after OS audit" (`ARCHITECTURE.md:46`);
- it needs replay protection.

IMPLEMENTATION folds all of this into P2's "1–2 weeks" (`IMPLEMENTATION.md:8`). One alternative satisfies most of the intent without a new protocol. Each device runs bounded TCP probes against its *configured* dependencies (R04) and reports to its local dashboard and the control plane. Cross-device correlation then happens on the control plane when the WAN is up, and on each device from its own probes when it is down. Decide whether authenticated peer exchange belongs in the MVP (D-04).

### F06: Every device is assumed to have internet egress
R14 says "Each enrolled device independently sends … over outbound HTTPS; no inbound ports or master gateway dependency" (`PRD.md:37`). A28 says "Master POS stopped: other enrolled devices report independently". Both assume every POS and KDS device can reach the internet directly. This is **UNVERIFIED — needs the outlet network diagram and egress/firewall policy (01: N-03, N-04)**. It is common for retail networks to restrict which devices can reach the internet, so this needs checking per role and should not be assumed. If they have no egress, A28 cannot pass without a local relay, and R14 forbids relaying through the master. The owner must confirm egress per role, or accept a relay design (D-05).

### F07: Hard gate A18 has no oracle
A18 ("no SDK-caused duplicate effects; no blind replay/payment retry") is one of two hard gates (`ACCEPTANCE.md:28`). Proving "no duplicate business effects" needs:
- a way to count business effects (orders created, tickets printed or bumped, payments captured) from the existing database or logs;
- knowledge of the existing acknowledgement and retry semantics.

Both are unknown (`HANDOFF.md:4`). A18 also cites R12, which is P1 (`PRD.md:22`), from inside a P0 hard gate. Recommendation:
- define A18's oracle in P0 from the database schema and logs (01: S-04, S-05);
- split A18 into A18a, the P0 gate (the SDK makes no business writes and issues no extra business messages, checked by traffic capture and a DB row diff);
- and A18b, the R12 check, deferred with R12.

### F08: No defined path for configuration, registry or policy
`updateRegistry(revision)` exists (`ARCHITECTURE.md:27`), and registry entries carry `config_revision` (`ARCHITECTURE.md:22`). Nothing says:
- who authors expected IPs, peers, dependencies and policy;
- how revisions reach each device;
- whether they are signed;
- what a device does with a revision it cannot verify.

The options each collide with something:
- *Push from the control plane*: a remote-write channel, close in spirit to the remote commands that R19/A39 forbid.
- *Manual per-device entry*: an error-prone operations burden.
- *Bundle in the app build*: changing an IP needs a release.

The same gap covers the kill switch. It is clearly local (`SAFETY_POLICY.md:3`). Whether support can remotely disable the *uploader* (A40) is not said. Decide in D-07. The recommended MVP choice is a signed configuration file imported locally by an authorised user, with remote config deferred alongside remote commands.

### F09: The embedded-only FFI mandate has unexamined costs
R01 mandates a "Shared Rust engine and Flutter bridge" in-process (`PRD.md:11`, `ARCHITECTURE.md:3`). Two consequences are not weighed in the spec.
1. ARCHITECTURE concedes that the "Embedded agent cannot observe its own terminated process" (`ARCHITECTURE.md:49`). App crashes and hangs on the device itself are invisible locally, and only peers can infer them.
2. The candidate bridge `flutter_rust_bridge` 2.13.0 requires Dart SDK `>=3.9.2` (pub.dev, checked 2026-12-18). Similar floors apply to the latest `path_provider` (Flutter `>=3.47.0`) and `permission_handler` (Flutter `>=3.44.0`). If the POS apps are on an older Flutter, integration may force a Flutter upgrade of the business apps. That collides with the owner's principle "preserve Flutter architecture and business logic" (mission brief; spec equivalents `PRD.md:3`, `PRD.md:34`). **UNVERIFIED — needs each app's `pubspec.yaml`/`pubspec.lock` and Flutter version (01: R-01..R-04).**

A sidecar process, which is feasible on desktop and Linux and constrained or infeasible on mobile, would avoid both problems. 05 compares the options. The choice depends on the OS list (D-03).

### F10: A40 is circular
HANDOFF: "Demonstrate A26–A40 before pilot" (`HANDOFF.md:18`). But A40 is "Pilot performance/rollback". ACCEPTANCE also says to run tests "on isolated staging devices … never on live payment flows" (`ACCEPTANCE.md:2`), and a pilot is live by definition. Recommendation:
- split A40 into A40a, staging performance and uploader-disable rollback before the pilot;
- and A40b, pilot measurement, which happens during the pilot under an owner-approved plan.

### F11: The mission says "self-healing"; the MVP heals nothing
The owner's mission lists "safe self-healing". The spec defaults recovery off ("Recovery disabled by default until pilot approval", `ARCHITECTURE.md:32`). It also lets recovery act only through *existing* host reconnect callbacks (R07), and those may not exist in a callable form (UNVERIFIED — needs the reconnect code paths, 01: R-05). As written, the pilot MVP is observation, diagnosis and remote visibility. The owner should confirm this is acceptable, or name which recovery action must be live in the pilot (D-02).

## Medium

### F12: Three state vocabularies with no mapping
- Link/device state machine: `HEALTHY, SUSPECT, DIAGNOSING, RECOVERING, VERIFYING, DEGRADED, MANUAL_REQUIRED, UNKNOWN` (`ARCHITECTURE.md:32`).
- Incident states: `suspect/open/recovering/resolved/escalated` (`INCIDENT_SCHEMA.md:3`).
- UX states: `healthy, suspect, degraded, unavailable, unknown, recovering` (`PRD.md:25`). "unavailable" appears nowhere else.

A P1 ADR must define one mapping table, otherwise the dashboard, console and alerting will disagree.

### F13: The evidence schemas disagree
- `Observation.outcome` has four values, `pass/fail/unknown/unsupported` (`ARCHITECTURE.md:23`), and A23 requires "disabled probes report unsupported".
- `EVIDENCE_MODEL.md:3` and `DIAGNOSTIC_RULES.md:3` define three values, pass/fail/unknown.
- A03 says unsupported data is "marked unknown".

The two schemas also use different names for the same fields:

| Field | Observation | Evidence |
|---|---|---|
| Record ID | `observation_id` | `evidence_id` |
| Who observed | `observer_id` | `source_device_id` |
| What was observed | `subject_id` | `target_id` |
| Elapsed time | `monotonic_elapsed` | `monotonic_age_ms` |
| Expiry | `expiry_ms` | `ttl_ms` |

Recommendation: one schema, with four outcome values, where `unsupported` is never treated as failure.

### F14: Detection timing has almost no margin
"Default heartbeat every 3 seconds, suspect after first miss, diagnose after three consecutive misses" (`ARCHITECTURE.md:30`). That is at least 9 s before diagnosis, before probe timeout, jitter and scheduling delay are added. The target is "within 10 seconds" (`PRD.md:31`), and ACCEPTANCE asks for p95 and worst case over 20 or more runs (`ACCEPTANCE.md:2`). Worst case will very likely exceed 10 s. `DIAGNOSTIC_RULES.md:3` "(default 3s)" can also be read as a 3 s *total* debounce. Choose one of:
- relax the target to 15 s at p95;
- shorten the interval, which costs more traffic and CPU on the devices;
- diagnose after two misses plus a corroborating probe.

This is D-09.

### F15: Vague or untestable criteria
| AC | Problem | Proposed fix |
|---|---|---|
| A05 | "within target under normal scheduling": the target is defined only in the PRD, and "normal scheduling" is undefined | Reference the PRD target and define the load profile and device state (foreground, screen on) |
| A13 | "accessible on target screen sizes": no sizes or accessibility standard given | List the device screen sizes after DV-1/DV-2 and name a standard (for example WCAG 2.2 AA contrast and target size where applicable) |
| A19 | "no monotonic resource growth": no threshold or method | Use RSS slope over the final 12 h below an agreed bound, with queue and storage sizes sampled at fixed intervals |
| A22 | "Dart/native review pass": no tool or criteria | Name a tool or a manual checklist: licence, publisher, advisories via OSV |
| A30 | "bounded retry and storage": no numbers | Reference the TELEMETRY_PROTOCOL caps and the D-10 budget |
| A35 | "Correlated alerts": no pass threshold | For example, one root alert per outlet incident, plus a resolution message and an audit row for each send |
| A36 | Overlaps A08 | Merge, or scope A36 to the console view |
| A37 | Overlaps A09/A10 | Merge, or scope A37 to console status |
| A40 | "agreed targets" not yet agreed, and see F10 | Agree targets in P0 (D-09) |

### F16: Traceability gaps
- A26–A40 have no Requirements column, unlike A01–A25. The implied mapping is reconstructed in [README.md](README.md).
- Parts of R18 have no acceptance test: RBAC role separation (viewer, engineer, tenant admin), MFA, session timeout, retention and deletion including backups, and credential rotation.
- Other uncovered areas: clock-skew handling (`EVIDENCE_MODEL.md:3`), edge/server schema version skew (old SDK talking to a newer server), corruption of the persistent telemetry queue (A14 covers only the diagnostic store), and notification approval (R17).

### F17: Taxonomy and rule mismatches
- `NRE_IP_CONFLICT_SUSPECTED` (`ERROR_TAXONOMY.md:3`) has no rule in DIAGNOSTIC_RULES, and PRD says IP-conflict detection is not promised (`PRD.md:28`).
- `NRE_TELEMETRY_BACKLOG` and `NRE_RECOVERY_FAILED` have no rules either.
- ALERTING mentions "minor" incidents (`ALERTING.md:3`), which is not one of the defined severities info/warning/critical.

### F18: Third-party alert channels
The alert channels are "Email or Telegram pilot after client approval" (`PRD.md:40`, `ALERTING.md:3`). Both send data to processors outside the control plane, and possibly outside Singapore. Messages are limited to "minimal identifiers and authenticated console link". Even so, outlet names and incident times reach a third party. The owner must decide whether that is acceptable or whether a self-hosted channel is required (D-11). This also affects the "no commercial monitoring SDK" principle only loosely: Telegram is a messaging API, not a monitoring SDK.

### F19: The shared 50 MB budget
Local diagnostic history keeps "7 days/50 MB, whichever first" (`ARCHITECTURE.md:46`). The telemetry queue's cap sits "within approved 50MB diagnostic budget or separately approved allocation" (`TELEMETRY_PROTOCOL.md:3`). During a long WAN outage the queue and the history compete, and the spec never says which yields. Decide on a separate queue budget and an eviction order (D-10).

### F20: No staging environment specified
ACCEPTANCE requires "isolated staging devices or simulator" and "real devices for platform behavior" (`ACCEPTANCE.md:2`). HANDOFF forbids fault injection on production (`HANDOFF.md:8`). No lab hardware, switch or router, or Flutter build pipeline access is identified. Without a lab that mirrors at least one outlet's roles, A04–A10, A17–A19 and A26–A30 cannot be run (D-13, and 01: E-01).

### F21: Estimates
IMPLEMENTATION's ranges are P0 3–5 d, P1 1–2 w, P2 1–2 w, P3 2–3 w, P4 2–3 w, P2R 2–3 w and P3R 1–2 w (`IMPLEMENTATION.md:2-24`). They name no team size. They fold LAN peer authentication into P2, and they exclude approvals. P2R alone covers an uploader, ingestion, enrollment, tenant isolation and a dashboard in 2–3 weeks. Revised ranges are in [08-milestones-and-estimates.md](08-milestones-and-estimates.md).

### F22: Over-engineering for a single-client MVP
These items are defensible long-term, but heavy for a first pilot with one client:

| Item | Spec reference | Lighter MVP alternative |
|---|---|---|
| Multi-tenant control plane with three-role RBAC, MFA and federation to an identity provider | `MULTI_TENANCY.md:3`, `SUPPORT_CONSOLE.md:3` | Keep `tenant_id` on every row and enforce it in one query layer, plus Postgres RLS (cheap). Deploy one instance for the pilot. Two roles (viewer, admin). TOTP MFA built into the console if there is no identity provider |
| LAN mTLS peer mesh | R05, `ARCHITECTURE.md:46` | See F05: probe-only MVP |
| Flutter Web console | `SUPPORT_CONSOLE.md:3` | Server-rendered HTML from the same Axum binary. This avoids a second Flutter build and a JS-heavy client, at the cost of less code sharing with the edge dashboard |
| Separate control-plane components | `CONTROL_PLANE.md:3` | One binary with ingestion, projection, heartbeat evaluator and notifier as bounded tasks. Split only when measured |
| On-call escalation schedules and a daily digest | `ALERTING.md:3` | Pilot: one channel and one escalation contact |
| Optional probe features (mdns, icmp, advanced-network) and the feature matrix CI | `DEPENDENCIES.md:29` | Don't build them. The spec already defers them (`DEPENDENCIES.md:18`) |

These are the subject of D-06 and D-15.

## Low

### F23: CHANGELOG
- It says "Original archive preserved" (`CHANGELOG.md:7`) and "Prior archives unchanged" (`CHANGELOG.md:10`), but no v1.0.0 or v1.1.0 archive is in the repository, so earlier versions cannot be compared.
- Entries run v1.1.0, v1.0.0, v1.2.0, which is not chronological.

### F24: Identity provider assumption
"Existing identity provider preferred" (`SUPPORT_CONSOLE.md:3`). Whether the support team has one (for example Google Workspace or Microsoft Entra ID) is unknown (D-16).

## Check against the mandatory principles

| Principle | Spec status | Conflict? |
|---|---|---|
| Rust-first, lightweight | Rust core and server, with resource targets | None in the spec. Watch dependency weight: `reqwest` and `axum` pull in 17–21 required crates each (see 04) |
| Local-first / offline | R20, A12, A26, A30 | No conflict. F06 is a hidden *remote* assumption, not a local one |
| Borrow primitives, own intelligence | `DEPENDENCIES.md:2,20` | None |
| Preserve Flutter architecture | `PRD.md:3,34`, `HANDOFF.md:8` (business architecture) | **F09**: the bridge's toolchain floor may force a Flutter upgrade. R08 adds UI inside the POS app |
| No mandatory cloud | `README.md:2` resolves the v1.0/v1.2 tension explicitly | None |
| No mandatory AI or commercial monitoring SDK | `DEPENDENCIES.md:20` | None. Telegram is a minor concern (F18) |
| Deterministic, evidence-based diagnosis | DIAGNOSTIC_RULES, EVIDENCE_MODEL | None, but F12/F13 must be fixed for it to be deterministic in practice |
| Safe, bounded, auditable recovery | SAFETY_POLICY, RECOVERY_PLAYBOOKS | **F04**: the bound itself is inconsistent |
| Outbound encrypted telemetry, offline queue | R14, R15, TELEMETRY_PROTOCOL | F06 (egress), F19 (budget) |
| Tenant isolation, data minimisation | R18, MULTI_TENANCY, DATA_GOVERNANCE | **F02** (public repo), F18 |
| No unrestricted remote access or command execution in the MVP | R19, A39, REMOTE_COMMANDS | **F08**: a config push channel would erode this |
| No blind payment retries, order replay or DB modification | Non-goals, SAFETY_POLICY | None. F07 is about *proving* it |

## What is solid
The safety posture is consistent and conservative everywhere:
- deny by default, observe first;
- no replay, no IP writes, no failover;
- unknown is a first-class outcome;
- the edge is authoritative locally, and the cloud is never in the transaction path.

The dependency governance is proportionate. The ARCHITECTURE contracts and inference rules give a good basis for P1. These parts need no rework, only the consistency fixes above.
