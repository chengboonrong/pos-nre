# P0-07 Threat model and data flow analysis

Status: **draft against the proposed design** (05, 06). The existing estate's own flows (E1–E6 in 03) are unknown, so they appear here as one opaque "existing business traffic" flow. That flow must be re-modelled once N-05 and R-05 arrive. The method is STRIDE per element on DFDs.

## Assets
| Asset | Why it matters |
|---|---|
| A1 Business operations (orders, KDS tickets, payments) | The SDK must never degrade or duplicate them (A12, A18a) |
| A2 Business DB | NRE must never touch it (A14) |
| A3 Device credentials (enrollment token, private key) | Spoofing a device or tenant (A33) |
| A4 Diagnostic evidence and incidents | Integrity of diagnosis; may contain IPs or hostnames |
| A5 Tenant data in the control plane | Cross-tenant leak (A32) |
| A6 Support console sessions | Read access to every outlet of a tenant |
| A7 Recovery capability (P3) | Misuse could disrupt operations |
| A8 Network topology knowledge | Reconnaissance value to an attacker (F02) |

## Trust boundaries
- **TB1**: the Flutter host code and the NRE core in the same process (FFI). This is a crash and memory-safety boundary, not a privilege boundary.
- **TB2**: device ↔ outlet LAN. Peers and anything else on the LAN are **untrusted** (`HANDOFF.md:8`).
- **TB3**: outlet ↔ internet.
- **TB4**: the control plane perimeter.
- **TB5**: support users in Malaysia ↔ the control plane, which is also a cross-border boundary.
- **TB6**: the control plane ↔ third-party notification providers.

## DFD level 0
```mermaid
flowchart LR
  Staff([Outlet staff]) -->|view guidance, run manual check, export| Edge
  subgraph TB2["TB2: outlet LAN"]
    Edge["Edge agent (in each POS/KDS app)"]
    Peer["Peer devices / existing services"]
  end
  Edge <-->|"TCP connect probes (peer heartbeat deferred, D-04)"| Peer
  Edge -->|"TB3: HTTPS telemetry"| CP
  subgraph TB4["TB4: control plane (SG)"]
    CP[nre-server] --> DB[(Postgres)]
  end
  Support([Support engineer, MY]) -->|"TB5: HTTPS, OIDC SSO or TOTP MFA"| CP
  CP -->|"TB6: alert"| Notify([Email; Telegram only with client approval])
```

## DFD level 1: edge device
```mermaid
flowchart TB
  subgraph App["Flutter POS/KDS process (TB1 inside)"]
    UI[Existing UI + NRE dashboard] -->|FFI calls| Core
    Host["Host adapter (existing connection code)"] -->|observations| Core
    Core["NRE core: registry, inference, policy"] -->|"recovery request (P3, off)"| Host
    Core --> Store[(NRE diagnostic store and telemetry queue)]
    Core --> Probe[Bounded TCP probes]
    Core --> Up[Uploader]
    Biz[(Business DB)]:::biz
    Host --- Biz
  end
  Probe -->|connect only| LAN[(Peers' existing ports)]
  Up -->|HTTPS| CP[Control plane]
  Cfg["Signed config file (D-07)"] -->|import| Core
  classDef biz fill:#eee,stroke:#999,stroke-dasharray: 4
```
The business DB is shown only to mark it as out of bounds: there is no edge from the NRE core to it.

## STRIDE
| ID | Element | Threat | Category | Mitigation (design) | AC |
|---|---|---|---|---|---|
| T01 | Peer heartbeat (N3) | A rogue device on the LAN impersonates the Master KDS to make NRE "recover" towards it | S | Outlet-scoped keys or mTLS. Pin identity to `device_id`, not IP. Mismatch → `IDENTITY_MISMATCH`, block reconnection (`DIAGNOSTIC_RULES.md`). N3 is deferred past the MVP (D-04), so in the MVP this applies only where identity exists | A16 |
| T02 | Peer heartbeat | A captured "healthy" message is replayed to hide an outage | T/S | Session nonce plus monotonic sequence plus freshness TTL (`ARCHITECTURE.md:46`) | A16 |
| T03 | Peer evidence | A peer sends crafted evidence (huge, malformed, or instruction-like) | T/D/E | Size and enum validation. Evidence is never treated as a command (`EVIDENCE_MODEL.md:3`). Bounded queues | A08, A16 |
| T04 | TCP probes | Probes overload a fragile existing server (single-client accept loop) | D | Probe only configured endpoints, concurrency 4, single-flight. Verify against real server code before enabling (03 N2 notes) | A04, A19 |
| T05 | Recovery adapter (P3) | Reconnect storm, or a race with the host's own reconnect causes duplicate sends | D/T | Off by default, and off for the first pilot (D-02). Single-flight, 3-attempt budget (D-08), cooldown, kill switch, host ownership takes precedence (`ARCHITECTURE.md:32`) | A10, A11, A18a |
| T06 | NRE store | A corrupted or full store blocks sales | D | Separate path from the business DB, byte cap, discard-and-count on corruption, never on the business thread | A14, A38 |
| T07 | Export / report | A report leaks customer, payment or credential data | I | Source-side allowlist redaction (not a blocklist); synthetic-secret fixtures in tests | A15, A34 |
| T08 | FFI boundary | A Rust panic or UB crashes the POS app | D | `catch_unwind` on every export, fuzz the JSON decoder, no `unsafe` outside the FFI crate | A01, A17 |
| T09 | Enrollment | A stolen or reused enrollment token enrolls an attacker device into a tenant | S | Single-use, short TTL, bound to outlet, device and role; audited; admin sees pending enrollments | A33 |
| T10 | Device credential | The private key is extracted from a stolen device | S/I | OS keystore where available (DV-3); per-device revocation takes effect immediately; short certificate lifetime | A33 |
| T11 | Ingestion | A device sends events for another tenant via payload fields | S/E | Tenant comes from the credential only; payload mismatch is rejected and audited | A32, A33 |
| T12 | Ingestion | Flooding or oversized batches | D | Per-device rate limit, 256 KiB/100-event caps, 429 + Retry-After | A30 |
| T13 | Ingestion | Duplicate or out-of-order events regress incident state | T | `UNIQUE(tenant_id,event_id)`, monotonic revision | A31 |
| T14 | Console | IDOR: guessing another tenant's incident ID | I/E | Scoped repository plus RLS; IDs are random UUIDs; denial is audited | A32 |
| T15 | Console | Session theft or phishing of a support engineer | S | OIDC SSO if an IdP exists, otherwise TOTP MFA (D-16); short session timeout, secure cookies, read-only role default | A41, A42 |
| T16 | Console | Support action without trace | R | Audit log of logins, views of incidents, exports and admin actions; append-only table | A32 |
| T17 | Control plane | A command channel is added later "temporarily" | E | No route exists, and a route-table test enforces it (A39). REMOTE_COMMANDS requires a separate threat model | A39 |
| T18 | Notifications | Alert content leaks outlet details to a third party | I | Minimal identifiers plus a link; email first, Telegram only with client approval (D-11) | A35 |
| T19 | Control plane DB/backups | Backup theft | I | Encrypted at rest, same-region storage, tested restore, retention deletion | A43 (retention); encryption still has no AC |
| T20 | Supply chain | A malicious crate, or a build script at build time | T/E | cargo-deny sources and licences, cargo-audit, lockfile review, no git deps, isolated build (`DEPENDENCIES.md:26`) | A21, A22, A25 |
| T21 | Config import (D-07) | A tampered config points probes or recovery at an attacker endpoint | T/S | Signed config (key held by an admin), revision monotonic, peers restricted to registry | A02, A16 |
| T22 | Public repo | Topology and IPs published (F02) | I | D-01: client material stays only on the owner's computer, never in any GitHub repo | n/a |
| T23 | Telemetry content | IP addresses and device labels are identifying | I | Omit internal IPs unless needed; pseudonymous IDs; allowlist (`DATA_GOVERNANCE.md:3`) | A34 |

## Data flow inventory (what crosses each boundary)
| Flow | Data | Classification | Retention |
|---|---|---|---|
| Edge → control plane | Pseudonymous IDs, role, versions, codes, timings, evidence summaries, recovery outcomes | Operational, intended to be non-personal (verify, 06) | Proposed 30 d raw / 90 d incidents (D-17) |
| Control plane → support (MY) | Rendered views of the above | Same; cross-border question (06) | Session only |
| Control plane → notification provider | Tenant/outlet short ID, severity, code, link | Minimal | Email provider's own retention (D-11) |
| Edge local store | Evidence, incidents, queue | May include internal IPs | History 7 d / 50 MB (`ARCHITECTURE.md:46`); queue on its own budget (D-10) |
| Export file | Redacted report | Staff-initiated | Wherever staff save it, so the format warns |

## Gaps to close in P1/P2
- MFA and session handling are now covered by A42, and retention deletion by A43 (D-12). Backup encryption (T19) still has no AC.
- The OS keystore per platform (T10) depends on DV-2/DV-3.
- The existing business protocol's own security (does it authenticate peers at all?) is **UNVERIFIED — needs N-05, R-05**. If the existing traffic is unauthenticated, NRE cannot fix that and must not claim to. It only detects identity mismatches where it has identity.

## AC coverage
A01, A04, A08, A10, A11, A14–A17, A18a, A19, A21, A22, A25, A30–A39 and A41–A43.
