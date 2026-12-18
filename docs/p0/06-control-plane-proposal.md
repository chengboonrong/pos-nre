# P0-06 Remote control plane architecture proposal (ADR draft)

Status: **proposed; nothing provisioned** (`HANDOFF.md:18`). It covers enrollment, telemetry security, Singapore data residency and the PDPA, the Malaysia-to-Singapore support workflow, and deployment options. None of it is legal advice: the PDPA notes are questions for the client's DPO and counsel (P-04).

## Shape: one small service
```mermaid
flowchart LR
  subgraph Outlet["Outlet LAN (Singapore)"]
    E1[Edge agent<br/>Master POS] & E2[Edge agent<br/>Slave POS] & E3[Edge agent<br/>KDS ...]
  end
  E1 & E2 & E3 -- "HTTPS 443 outbound<br/>device credential" --> RP
  subgraph CP["Control plane (Singapore region)"]
    RP[TLS termination] --> API[nre-server: single Rust binary<br/>ingest · projection · heartbeat evaluator · notifier · console]
    API --> DB[(PostgreSQL)]
    API --> BK[(Encrypted backups, same region)]
  end
  API -- "alerts: minimal IDs + link" --> N[Email first<br/>Telegram only with client approval, D-11]
  S[Support engineer<br/>Malaysia] -- "HTTPS + OIDC SSO or TOTP MFA (D-16)<br/>read-only" --> API
```

There is one binary (Axum), with bounded internal tasks for ingestion, projection, the heartbeat evaluator, notifications and retention. Components get split out only when measured load demands it. This departs from the component list in `CONTROL_PLANE.md:3` in packaging only, not in function. The console is server-rendered HTML from the same binary (D-15, accepted 2026-12-18), not Flutter Web. Console identity uses the support team's IdP via OIDC if one exists, otherwise built-in accounts with TOTP (D-16).

## API (MVP)
| Route | Auth | Notes | AC |
|---|---|---|---|
| `POST /v1/enroll` | One-time enrollment token | Returns the device credential. See Enrollment | A33 |
| `POST /v1/heartbeats` | Device credential | 60 s ± jitter (`PRD.md:44`) | A29 |
| `POST /v1/events/batch` | Device credential | ≤100 events and ≤256 KiB (`TELEMETRY_PROTOCOL.md:3`). The response lists the event IDs that were durably committed | A27, A31, A34 |
| `GET /v1/outlets`, `GET /v1/incidents/{id}` and the console pages | Support session | Tenant-scoped, read-only | A32 |
| Admin: create a tenant, outlet or enrollment token; revoke a device | Admin session plus MFA | Audited | A32, A33 |
| **No** command, exec, shell or config-push route | n/a | A39 is checked by a route-table test | A39 |

## Enrollment and device identity
These are proven patterns: step-ca's one-time-token provisioning and ACME-like key generation on the device. They are not new inventions.

1. An admin creates the enrollment token in the console. It is bound to `tenant/outlet/role/device_id`, single-use, and expires in 24 h or less.
2. A technician enters it on the device. The token is never stored or logged once used.
3. The device generates its key pair locally, and the private key never leaves the device. It is stored with OS protection where available: Android Keystore, Windows DPAPI, or a file with mode 0600 on Linux. **The per-OS mechanism is UNVERIFIED — needs DV-2/DV-3.**
4. The device sends the token plus its public key (a CSR) over server-authenticated TLS. The server returns either:
   - **Option 1 (preferred): a client certificate** for mTLS, with a short lifetime (for example 90 days) and auto-renewal before expiry; or
   - **Option 2: a device ID plus the registered public key**, after which every request is signed (Ed25519 over method, path, timestamp, nonce and body hash). This is simpler when TLS terminates at a proxy that cannot pass client certificates through.
5. The server derives `tenant/outlet/device` **only** from the authenticated credential, never from the payload (`INCIDENT_SCHEMA.md:3`, A33). A payload `tenant_id` that differs from the credential's is rejected and audited.
6. Revocation is a per-device deny list checked on every request, so it takes effect immediately and does not wait for certificate expiry.

There is no shared global secret (`ARCHITECTURE.md:46`). Server trust works either by pinning the control-plane CA in the edge config, or through the OS trust store plus the hostname. Pick one in the ADR: pinning is stronger but complicates certificate rotation.

## Telemetry integrity and delivery
- **At-least-once delivery.** The edge keeps each event until its ID appears in an ack. The server inserts with `UNIQUE (tenant_id, event_id)` and treats conflicts as already-acked duplicates (A27, A31).
- **Monotonic incident revision.** Projection updates only when `revision > current` (A31). Late events are stored but never regress state.
- **Validation at ingestion.** Sizes, enums, schema version and an allowlist of attribute keys are checked. Anything else goes to quarantine with counters (`TELEMETRY_PROTOCOL.md:3`, A34).
- **Load control.** Rate limits per device, `429` with `Retry-After`, and edge jitter (R15).
- **Heartbeat evaluator.** A device goes `unreachable` after 3 × 60 s plus a grace period. That is **unreachable**, not a confirmed cause (A29).

## Data residency, the PDPA and cross-border access
Facts in the spec:
- hosting in Singapore is proposed (`CONTROL_PLANE.md:3`);
- support is in Malaysia, and access "may constitute overseas transfer if personal data involved" (`DATA_GOVERNANCE.md:3`).

The design minimises how much personal data exists at all:
- Telemetry is restricted to pseudonymous device and outlet IDs, roles, versions, timings, codes and outcomes (`DATA_GOVERNANCE.md:3`). The aim is that the control plane holds **no personal data in normal operation**. Whether that is achieved has to be confirmed against the real allowlist and against outlet naming. Device labels that contain a staff name could be personal data. Whether outlet names or internal IPs count is a question for P-04.
- Malaysian engineers see rendered console pages only. They get no DB access and no bulk export without a separate audited permission.
- Backups stay in the same region.

**Questions for the client DPO and counsel (P-04, D-17)**, not answered here:
1. Is the NRE operator a *data intermediary* for the client under Singapore's PDPA? If so, which protection, retention and breach-notification duties flow down by contract?
2. Does viewing the console from Malaysia count as a transfer of personal data out of Singapore? If so, what is the transfer mechanism (contractual clauses or binding terms)?
3. Do Malaysia's PDPA obligations apply to the support team's own processing, given the 2024 amendments covering data processors and breach notification?
4. Retention: the proposal of 30/90/180 days (`DATA_GOVERNANCE.md:3`) must be client-approved, including the backup deletion schedule.
5. Does the email provider (and Telegram, if the client approves it, D-11) receive anything that counts as personal data?

## Malaysia-to-Singapore support workflow (proposed)
SG and MY are both UTC+8, so the clocks match. The existing support channel and ticket system are **UNVERIFIED — needs P-05**.

1. An edge incident is detected locally, and staff see guidance on the device (works offline).
2. If WAN is up, a critical incident is uploaded within the 15 s target (`PRD.md:44`). Alerting deduplicates and sends a minimal alert with a console link (A35).
3. A Malaysian engineer opens the console: evidence, timeline, the device's last-seen time, and what is unknown or stale.
4. The engineer guides outlet staff through the existing channel (phone or chat, P-05) using the code-mapped guidance. **No remote action is possible** (R19).
5. If it is unresolved, it escalates to an on-site technician in Singapore (P-02), and the incident is marked escalated.
6. Recovery outcome and verification arrive as telemetry, and the incident resolves only on verified evidence (A37).
7. Optionally, the engineer exports a sanitised report, which is authorised and audited.

## Tenancy
This follows the spec: tenant → outlet → device (`MULTI_TENANCY.md:3`).
- Every table carries `tenant_id NOT NULL`, with composite foreign keys.
- All queries go through one scoped repository layer.
- Postgres row-level security is defence in depth, cheap to add on Postgres.
- Cross-tenant tests use guessed IDs (A32).

For the MVP pilot, run **one instance per client** (D-06, accepted 2026-12-18). That adds hard isolation at zero code cost, while keeping the schema multi-tenant-ready.

## Deployment options (nothing provisioned; not priced)
| Option | What | Pros | Cons | Fits pilot? |
|---|---|---|---|---|
| 1. Single VPS, Singapore region, self-managed | One VM running nre-server and Postgres; nightly encrypted backups to a separate object store in the same region | Cheapest and simplest; full control; easy to self-host | Single point of failure; the operator patches the OS and DB; RPO is about 24 h unless WAL archiving is set up | **Chosen for the pilot (D-18, accepted 2026-12-18)**, with the availability risk accepted (`CONTROL_PLANE.md:3`) |
| 2. Managed cloud, Singapore region | Container service plus managed Postgres, in any major provider's Singapore region | Managed backups and point-in-time restore, multi-AZ option, patching handled | Higher cost; vendor-specific; more IAM surface | Yes, if the owner prefers to operate less |
| 3. Client-hosted (on-prem or the client's own cloud) | The same binary and Postgres, operated by the client or by us under the client's account | Strongest residency and control story; no transfer question for hosting | Our access to it becomes the cross-border question; operations depend on the client | Possible for a security-sensitive client |

Edge agents keep working if the control plane is down (A30), so the pilot's availability need is modest. **Define RPO/RTO before production** (`CONTROL_PLANE.md:3`, D-18).

Outside-in monitoring of the control plane itself (`CONTROL_PLANE.md:3`, "independent of outlet") can use an external uptime check. Which one is an owner choice, and a self-hosted Uptime Kuma on separate infrastructure is one option.

## AC coverage
A26–A35, A38, A39, A40a (uploader disable) and A41–A44.
