# P0-03 Device topology and communication matrix

Status: **template plus labelled hypotheses**. No link, port or protocol below is verified.

## Hypothesised logical dependencies (from the spec, not from the estate)
`ARCHITECTURE.md:3` gives "initial assumed logical links (verify)". The direction of each arrow is *dependency*, not socket initiation.

```mermaid
flowchart LR
  SP["Slave POS (1..n?)"] -- "H1 (UNVERIFIED)" --> MP[Master POS]
  MP -- "H2 (UNVERIFIED)" --> MK[Master KDS]
  SK["Slave KDS (1..n)"] -- "H3 (UNVERIFIED)" --> MK
```

| ID | Hypothesis | Source | Status | Falsified or confirmed by |
|---|---|---|---|---|
| H1 | Slave POS depends on Master POS | `ARCHITECTURE.md:3` | **UNVERIFIED — needs N-05, R-05** | Capture of an order from a Slave POS |
| H2 | Master POS depends on Master KDS | `ARCHITECTURE.md:3` | **UNVERIFIED — needs N-05, R-05** | Capture of an order reaching the KDS |
| H3 | Slave KDS depends on Master KDS | `ARCHITECTURE.md:3` | **UNVERIFIED — needs N-05, R-05** | Capture of a ticket fan-out and bump |
| H4 | No other device-to-device links exist (for example Slave POS → KDS directly, or POS → printer) | Absence in the spec | **UNVERIFIED — needs N-05, N-06** | Captures plus code search |
| H5 | Every device can reach the internet without going through the Master POS | Implied by R14/A28; D-05 (a) depends on it | **UNVERIFIED — needs N-03** | Egress test from each role |
| H6 | Devices sit on one flat subnet | Not stated | **UNVERIFIED — needs N-01** | Network diagram |

## Existing-estate communication matrix (template)
One row per observed flow. **Every row is UNVERIFIED until filled from N-05/R-05.**

| # | From (role) | To (role) | Purpose | L4/L7 protocol | Port | Socket initiator | Auth | Encryption | Keepalive/heartbeat | Reconnect owner (file:symbol) | Ack semantics | Behaviour when the peer is down | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E1 | Slave POS | Master POS | order submit? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-05 pcap, R-05 |
| E2 | Master POS | Master KDS | ticket? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-05, R-05 |
| E3 | Master KDS | Slave KDS | ticket fan-out? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-05, R-05 |
| E4 | Slave KDS | Master KDS | bump/ack? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-05, R-05 |
| E5 | any | printer / payment terminal | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-06 |
| E6 | any | existing cloud backend (if any) | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | N-06 |

## Flows NRE would add (proposed, not existing)
| # | From | To | Purpose | Protocol | Port | Initiator | Auth | Notes | AC |
|---|---|---|---|---|---|---|---|---|---|
| N1 | Each enrolled device | Control plane | Heartbeat and incident telemetry | HTTPS (TLS 1.3) | 443 outbound | Device | Per-device credential (06) | No inbound ports (R14). Needs H5 | A26–A31, A33 |
| N2 | NRE agent | Configured peer service endpoints | Bounded TCP connect probes (R04) | TCP connect only, no payload | The existing service ports | Probing device | None needed. A connect probe sends no data | Only configured endpoints, no scans (`ARCHITECTURE.md:30`). Must not disturb the existing server's accept loop: **verify on E-01** that a connect-and-close is harmless to the existing server | A04–A07 |
| N3 | NRE agent | NRE agent (LAN) | Authenticated peer heartbeat (R05) | TBD: mTLS over TCP or a signed UDP datagram | New listening port (TBD) | Both | Outlet-scoped keys | **Deferred past the MVP (D-04, accepted 2026-12-18).** Needs N-04 if reinstated | A05, A16 |
| N4 | Support engineer (Malaysia) | Control plane console | Read-only console | HTTPS | 443 | Browser | OIDC SSO if an IdP exists, otherwise TOTP MFA (D-16) | No outlet access | A32, A42 |
| N5 | Control plane | Email provider (Telegram only with client approval) | Alerts | HTTPS/SMTP | 443/587 | Server | Provider API key | Minimal identifiers (`ALERTING.md:3`); email first (D-11) | A35 |

## Probe safety notes for N2
- A TCP connect followed by an immediate close can still show up as an error in the existing server's logs, or use up a connection slot if the server has a small accept backlog or a single-client design. **Verify against the real server code (R-05) before enabling.**
- The default rate is one probe per dependency per heartbeat interval, with an initial limit of 4 concurrent probes per device (`ARCHITECTURE.md:30`).

## AC coverage
A02, A03, A04, A05, A06, A07, A08, A16 and A28. Filling the matrix also satisfies the "protocol/port table" P0 deliverable (`IMPLEMENTATION.md:3`).
