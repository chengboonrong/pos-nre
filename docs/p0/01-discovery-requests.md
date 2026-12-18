# P0-01 Discovery requests

Status: **open**. P0 is blocked on these items (audit F01). Nothing about the existing Flutter POS/KDS estate has been verified. Every statement about it in docs/p0 is marked **UNVERIFIED — needs <ID>**, and the IDs refer to this list.

## Handling rules (read first)
1. **Do not commit any of these artefacts to `chengboonrong/pos-nre`.** The repo is public and stays generic (audit F02, decision D-01). Share them through a private channel. They are kept only on the owner's computer, never in any GitHub repo.
2. Redact before sharing: customer names and contacts, order bodies, payment data, credentials, staff PINs, API keys and certificates/private keys. Packet captures should come from **staging or synthetic orders only**, never live payment traffic (`ACCEPTANCE.md:2`).
3. Read-only access is enough. No production probing (`IMPLEMENTATION.md:3`).
4. Client consent is needed before anything from a client outlet is shared or captured (`HANDOFF.md:18`).

Priority:
- **P0-A** blocks the discovery report outright.
- **P0-B** blocks a specific ADR or gate.
- **P1** is needed before P1 build.

## R: source repositories and builds
| ID | Request | Specifically | Unblocks | AC | Pri |
|---|---|---|---|---|---|
| R-01 | Master POS Flutter repo (read access) | Full history; `pubspec.yaml`/`pubspec.lock`; `android/`, `ios/`, `windows/`, `linux/`, `macos/` folders as present; README and build docs | Inventory, integration points, Flutter/Dart version floor (F09), dependency inventory | A01, A21 | P0-A |
| R-02 | Slave POS repo, or confirmation it is the same codebase with a role flag | Same as R-01; how the role is selected (build flavour, config, runtime setting) | Role registry design (R02) | A02 | P0-A |
| R-03 | Master KDS repo | Same as R-01 | Same as R-01 | A01, A06 | P0-A |
| R-04 | Slave KDS repo, or same-codebase confirmation | Same as R-02 | Same as R-02 | A07 | P0-A |
| R-05 | Pointers to the networking code in each repo, if known | Socket, HTTP or WebSocket clients and servers; where reconnect and retry live; message acknowledgement handling; offline queueing | Reconnect ownership, R07 host adapter, A18a oracle (F07) | A09, A10, A18a | P0-A |
| R-06 | Any shared packages or native plugins (private pub packages, platform channels, existing Rust or C code) | Repo links or paths | Bridge choice (05), dependency reuse | A21 | P0-B |
| R-07 | CI/CD and release process | Pipeline config, signing, how builds reach devices (store, MDM, sideload, USB), release cadence | SDK delivery and rollback path (A20, A25) | A20, A25 | P0-B |
| R-08 | Existing test suites and baseline commands | How to run `flutter test` and integration tests; current pass state | Baseline for A01 and A19 | A01, A19 | P0-B |

## DV: devices and operating systems (not to be confused with owner decisions D-01..D-18 in 09)
| ID | Request | Specifically | Unblocks | AC | Pri |
|---|---|---|---|---|---|
| DV-1 | Device inventory per outlet | Role, hardware model, CPU/RAM/storage, count per role, peripherals (printers, cash drawers, payment terminals) | Topology, resource budget (RSS ≤20 MB, `PRD.md:31`), A13 screen sizes (WCAG 2.2 AA where applicable) | A02, A13, A19 | P0-A |
| DV-2 | OS and version per role | For example Android version and vendor ROM, Windows build, Linux distro. Kiosk or MDM mode. Whether the app runs in the foreground permanently | Bridge or sidecar choice (D-03), background execution limits | A17, A23 | P0-A |
| DV-3 | Device management | MDM in use? Remote access tools already installed? Who has admin rights? | Enrollment key storage, deployment path, threat model | A33 | P0-B |
| DV-4 | Clock and time source | NTP availability offline, observed clock drift | Evidence timestamps, clock-skew handling | A08, A36 | P1 |

## N: network
| ID | Request | Specifically | Unblocks | AC | Pri |
|---|---|---|---|---|---|
| N-01 | Outlet network diagram | Switches, router or firewall, Wi-Fi versus wired per device, VLANs, subnet and prefix, gateway | Topology matrix (03), A03 fixtures | A02, A03 | P0-A |
| N-02 | Static IP plan | Expected IP, prefix and gateway per device. Who assigns them, and how they are set (device UI, DHCP reservation, MDM) | Registry contents, IP_MISMATCH rule | A03 | P0-A |
| N-03 | Internet egress per role | Does **each** POS and KDS device reach the internet directly? Proxy? Firewall allowlist process? ISP and failover link? | R14/A28 feasibility (F06, D-05) | A26, A28, A30 | P0-A |
| N-04 | Firewall and port policy on the LAN | Can a device open a new listening port to peers? Host firewall on devices? | Peer heartbeat feasibility if it is reinstated after the MVP (F05; D-04 deferred it) | A05, A16 | P0-B |
| N-05 | Packet captures (staging, synthetic orders) | pcap of: order Slave POS → Master POS; Master POS → Master KDS; Master KDS ↔ Slave KDS; bump/ack back; startup and reconnect after cable pull. About 5 minutes each | Protocol and port matrix, socket initiator direction, keepalive behaviour, ack semantics | A04–A10, A18a | P0-A |
| N-06 | Other LAN services the apps depend on | Printers (protocol, port), payment terminals, a cloud backend if any, licence server, time server | Dependency graph, "configured service endpoints" (R04) | A04, A12 | P0-B |

## S: data stores and logs
| ID | Request | Specifically | Unblocks | AC | Pri |
|---|---|---|---|---|---|
| S-01 | Business database type and location per role | Engine (for example SQLite, Hive, Isar, ObjectBox, server DB), file path, who writes it, sync between master and slave | Proof that NRE storage is isolated (A14), A18a oracle | A14, A18a | P0-A |
| S-02 | Schema, without data | Table and collection definitions for orders, tickets, payments, sync and ack status | A18a oracle: how to count business effects and detect duplicates | A18a | P0-A |
| S-03 | Idempotency and ack semantics | Do orders carry unique IDs end to end? What happens on resend? Is there a "sent", "received" or "bumped" status? | R12 feasibility, A18a/A18b, SYNC_UNKNOWN rule | A18a, A18b | P0-A |
| S-04 | Application logs | Sample logs (redacted) from a normal day and from a known outage; log locations and rotation | Evidence sources, existing error categories | A15 | P0-B |
| S-05 | Incident history | The last 3–6 months of support tickets about connectivity (redacted): symptom, cause, fix, time to resolve | Diagnosis rules priority, success metrics baseline, labelled faults for diagnosis accuracy (`PRD.md:31`) | A06–A08 | P0-B |

## P: people and decisions
| ID | Who | Why | Unblocks |
|---|---|---|---|
| P-01 | Flutter POS/KDS lead developer (1–2 h walkthrough, then async questions) | Architecture, reconnect ownership, release process | R-05, integration proposal |
| P-02 | Field or network technician in Singapore | Physical setup, common failure modes, on-site constraints | N-01..N-06, support workflow |
| P-03 | Client IT/operations contact | Egress, firewall changes, consent for telemetry, outlet list | N-03, D-05, enrollment consent |
| P-04 | Client's data-protection contact (DPO under the Singapore PDPA) | Consent, retention, cross-border access from Malaysia | D-11, D-17 |
| P-05 | Support lead in Malaysia | Current support workflow, tools, on-call, ticket system | Console workflow, alert routing |
| P-06 | Owner | The open preconditions of the decisions in 09 (D-01..D-18 were decided on 2026-12-18) | Everything after P0 |

## E: environment
| ID | Request | Unblocks | AC |
|---|---|---|---|
| E-01 | A staging lab: at least 1 Master POS, 1 Slave POS, 1 Master KDS and 2 Slave KDS on the production OS and hardware models, plus a managed switch and a router able to cut WAN | All device-level ACs | A04–A10, A12, A17–A19, A26–A30 |
| E-02 | Test build of each app that can be pointed at synthetic data | A18a synthetic orders | A18a |

## Minimum set to restart P0
R-01..R-05, DV-1, DV-2, N-01..N-03, N-05, S-01..S-03 and P-01. With these, the inventory, the topology matrix and the integration ADR can be grounded, and the rest can follow in parallel.
