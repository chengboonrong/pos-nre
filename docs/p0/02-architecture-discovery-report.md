# P0-02 Architecture discovery report (skeleton)

Status: **structure ready, content blocked** on [01-discovery-requests.md](01-discovery-requests.md). This report follows the inventory HANDOFF asks for (`HANDOFF.md:6`, `IMPLEMENTATION.md:3`). Each section names the artefact that will fill it. Nothing below describes the real code.

## 0. What is known, and from where
| # | Statement | Source | Verified? |
|---|---|---|---|
| K1 | Roles: Master POS, Slave POS, Master KDS, multiple Slave KDS | Owner mission, `HANDOFF.md:4`, `PRD.md:3` | Stated, not verified. Count of Slave POS per outlet: **UNVERIFIED — needs DV-1** |
| K2 | Apps are Flutter | Owner mission, `HANDOFF.md:4` | Stated, not verified. Flutter/Dart version **UNVERIFIED — needs R-01..R-04** |
| K3 | Devices use static IPs | `HANDOFF.md:4` ("confirmed") | Stated by the spec author, not verified by P0. How they are set: **UNVERIFIED — needs N-02** |
| K4 | Local operations continue without internet | `HANDOFF.md:4` ("confirmed") | Stated, not verified. Which features degrade offline: **UNVERIFIED — needs R-05, P-01** |
| K5 | Support team in Malaysia; client outlets in Singapore | Owner mission, `README.md:2` | Stated |
| K6 | Protocols, database, ports, OS targets, repo layout, reconnect/ack semantics | `HANDOFF.md:4` | Explicitly **unknown** |

## 1. Repository inventory
Template, one row per repo:

| Repo | Role(s) | Flutter / Dart | Targets (android/ios/windows/linux/macos) | Entry point (`lib/main.dart` symbol) | State management | Native code / plugins | Test command | Notes |
|---|---|---|---|---|---|---|---|---|
| UNVERIFIED — needs R-01 | | | | | | | | |
| UNVERIFIED — needs R-02 | | | | | | | | |
| UNVERIFIED — needs R-03 | | | | | | | | |
| UNVERIFIED — needs R-04 | | | | | | | | |

## 2. Communication components (file and symbol grounded)
| Component | File:symbol | Client/server | Transport | Port | Initiator | Reconnect owner | Ack handling | Offline queue |
|---|---|---|---|---|---|---|---|---|
| UNVERIFIED — needs R-05, N-05 | | | | | | | | |

The matrix it feeds is in [03-topology-and-communication-matrix.md](03-topology-and-communication-matrix.md).

## 3. Lifecycle matrix
The rows are what the SDK must handle (A01, A17). The columns are each role × OS.

| Event | Master POS | Slave POS | Master KDS | Slave KDS |
|---|---|---|---|---|
| Cold start / init order | UNVERIFIED — needs R-01, DV-2 | R-02 | R-03 | R-04 |
| Background / screen off | DV-2 | DV-2 | DV-2 | DV-2 |
| Resume | | | | |
| OS kill / crash | | | | |
| App update | R-07 | R-07 | R-07 | R-07 |
| Network interface change | N-01 | | | |

## 4. Reconnection ownership
For each link: which code reconnects, when it triggers, and whether a callable hook exists for R07's `requestReconnect` and `verifyConnection`. **UNVERIFIED — needs R-05, P-01.** If no callable hook exists, R07 recovery is not possible without changing business code. That needs an ADR and approval (`HANDOFF.md:10`), and it bears on D-02 (accepted: recovery built but off for the first pilot).

## 5. Storage
Business DB engine and path per role, and whether NRE's store can sit in a separate file or directory with no shared locks. **UNVERIFIED — needs S-01, S-02.**

## 6. Baseline measurements (planned, not taken)
On E-01 hardware, with the SDK absent:
- idle RSS and CPU over 10 minutes;
- order-to-KDS latency (p50, p95);
- LAN traffic per device-hour;
- app binary size.

These are the baseline for `PRD.md:31` and A19/A40a. **Not measured. Needs E-01, E-02.**

## 7. Proposed integration points
To be filled from sections 2–4. Candidate seams, all hypothetical:
- app start: initialise the SDK behind a disabled flag (A01);
- the existing connection-state callbacks: `observeConnection`;
- the existing reconnect function: `requestReconnect` adapter;
- the settings screen: the dashboard entry point (R08).

The options are in [05-edge-integration-proposal.md](05-edge-integration-proposal.md).

## 8. Smallest safe implementation plan
Pending sections 1–7. The plan shape is fixed already: an observation-only SDK behind a flag, on one staging device, with no business-path changes. See [08-milestones-and-estimates.md](08-milestones-and-estimates.md).

## 9. Risks found during discovery
Seeded from [09-risks-and-decisions.md](09-risks-and-decisions.md). New risks get added here as artefacts arrive.

## AC coverage
This report grounds A01, A02, A09, A10, A14, A17, A18a and A20. Until it is filled, none of these can be designed in detail.
