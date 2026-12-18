# P0-04 Dependency assessment

Status: **candidate verification only**. Nothing has been installed, compiled or benchmarked, per the hard limits of this task and `DEPENDENCIES.md:23` ("Do not select versions until repository and target compatibility are verified").

Data was pulled on 2026-12-18 from the crates.io API (`/api/v1/crates/<name>` and `/dependencies`), the pub.dev API (`/api/packages/<name>` and `/score`) and the GitHub repos API. The figures below are as returned on that date.

## Method and limits
- **Version, licence, MSRV and release date** are the latest stable version's crates.io metadata. MSRV is the crate's declared `rust-version`, and some crates declare none.
- **Footprint** is measured only as the `.crate` source size and the number of *required* (non-optional) normal dependencies. Binary size, RSS and CPU deltas are **not measured**: that needs a build on verified targets (DV-2), which is out of scope here.
- **Maintenance** is the latest release date plus repository activity. It is not an audit.
- **Advisories**: `cargo audit` and `cargo deny` were not run, because there is no lockfile yet. A21/A22 stay open.

## Edge core candidates (`DEPENDENCIES.md:7-18`)
| Crate | Latest | Licence | MSRV | Released | Required deps | Verdict for MVP |
|---|---|---|---|---|---|---|
| tokio | 1.54.2 | MIT | 1.85 | 2026-12-11 | 1 (`default = []`; features add more) | **Adopt.** Features `rt`, `time`, `net`, `sync` only, one runtime (`DEPENDENCIES.md:7`) |
| serde | 1.0.230 | MIT OR Apache-2.0 | 1.71 | 2026-12-08 | 1 | **Adopt** |
| serde_json | 1.0.157 | MIT OR Apache-2.0 | 1.71 | 2026-12-07 | 5 | **Adopt** (JSON telemetry, `INCIDENT_SCHEMA.md:3`) |
| thiserror | 2.0.21 | MIT OR Apache-2.0 | 1.77 | 2026-09-23 | 1 (proc-macro) | Adopt, or use plain `std` error enums. It's optional, so pick one style |
| tracing | 0.1.45 | MIT | 1.71 | 2026-12-14 | 2 | Adopt with a bounded, redacting sink. No exporter |
| if-addrs | 0.16.0 | MIT OR BSD-3-Clause | not declared | 2026-12-07 | 2 (`libc`, `windows-sys`) | **Candidate.** Gives interface and address only, with **no routes or gateway**, so R03's route check needs a platform adapter. Verify it per OS (DV-2) |
| netdev | 0.48.1 | MIT | not declared | 2026-11-28 | 14 | Alternative to if-addrs that also reports the default gateway. Heavier, especially netlink on Linux and objc2 on Apple. Compare only if gateway data is required |
| socket2 | 0.6.7 | MIT OR Apache-2.0 | 1.70 | 2026-12-11 | 2 | **Defer.** `tokio::net::TcpStream::connect` plus `tokio::time::timeout` covers R04. Add only on a proven need (`DEPENDENCIES.md:13`) |
| rustls | 0.23.49 | Apache-2.0 OR ISC OR MIT | 1.71 | 2026-12-11 | 5 | Adopt for the uploader. The peer channel is deferred past the MVP (D-04). **Default crypto provider is `aws-lc-rs`** (see below) |
| tokio-rustls | 0.26.6 | MIT OR Apache-2.0 | 1.71 | 2026-09-28 | 2 | **Defer.** Only with the peer channel, which D-04 deferred past the MVP |
| rusqlite | 0.44.0 | MIT (bundled SQLite is public domain) | **1.89.0** | 2026-12-10 | 5 | Candidate for the diagnostic store and telemetry queue. Compare against an append-only file journal and redb (below) |
| redb | 5.0.1 | MIT OR Apache-2.0 | **1.90** | 2026-12-02 | 2 | Pure-Rust embedded key-value store, no C toolchain. Alternative to rusqlite |
| petgraph | 0.8.3 | MIT OR Apache-2.0 | 1.64 | 2025-09-30 | 3 | **Reject for MVP.** An outlet has under about 20 nodes, so a `Vec` and adjacency list is enough. Repo active (pushed 2026-12-12) |
| mdns-sd | 0.23.1 | Apache-2.0 OR MIT | 1.71 | 2026-12-18 | n/a | **Defer** (no discovery; static peers, `DEPENDENCIES.md:18`) |
| surge-ping | 0.9.1 | MIT | 1.85 | 2026-09-16 | n/a | **Defer.** ICMP needs privileges or OS support that varies (`ARCHITECTURE.md:19`, "No raw socket privilege requirement") |
| pnet | 0.35.0 | MIT OR Apache-2.0 | not declared | **2024-05-30** | n/a | **Reject.** No release in over 2.5 years, and raw packet access conflicts with "No raw sockets, packet capture" (`DEPENDENCIES.md:29`) |
| hickory-resolver | 0.26.4 | MIT OR Apache-2.0 | 1.88 | 2026-11-24 | n/a | **Defer.** Static IPs. The OS resolver is enough for the control-plane hostname |
| sysinfo | 0.40.5 | MIT | **1.95** | 2026-11-30 | 1 | **Defer.** Self-RSS can come from the OS directly. Its MSRV is the highest in this list |

### Uploader HTTP client
| Crate | Latest | Licence | MSRV | Required deps | Notes |
|---|---|---|---|---|---|
| reqwest | 0.13.5 | MIT OR Apache-2.0 | 1.85 | 21 | Async on hyper, so it fits Tokio. Its default features include `default-tls`, `http2` and `system-proxy`, so trim them to rustls and HTTP/1.1 |
| ureq | 3.6.0 | MIT OR Apache-2.0 | 1.85 | 5 | Blocking, with far fewer deps. Default features are `rustls` (with aws-lc-rs) and `gzip`. Needs `spawn_blocking` or a dedicated thread, which is fine for one 60 s uploader |
| hyper (direct) | not checked | | | | Possible, but more code of our own |

**Recommendation:** ureq on one dedicated uploader thread. It has a smaller graph, and blocking I/O is isolated from the probe runtime. Revisit if HTTP/2 or many concurrent uploads become necessary. This is a recommendation to put in the ADR, not a decision.

### TLS crypto provider (affects every target)
| Crate | Latest | Licence | Notes |
|---|---|---|---|
| aws-lc-rs | 1.20.0 | ISC AND (Apache-2.0 OR ISC) | rustls default. FIPS option |
| aws-lc-sys | 0.48.0 | ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND … | Compound licence expression, so it needs the licence review `DEPENDENCIES.md:23` requires. Builds C code, so cross-compile toolchain needs per target must be **verified on DV-2 targets** |
| ring | 0.17.14 | Apache-2.0 AND ISC | Alternative provider. Last release 2025-03-11 |

Choose the provider per target after a cross-compile spike (P1). Don't assume either one builds cleanly for the POS OS.

## Flutter bridge: flutter_rust_bridge versus alternatives
| Option | Version / status (2026-12-18) | Licence | Pros | Cons |
|---|---|---|---|---|
| flutter_rust_bridge (FRB) | Crate and Dart package 2.13.0 (released 2026-08-23); repo pushed 2026-12-17; 10 open issues and 13 open PRs; pub score 160/160 | MIT | Generated typed bindings, async and streams to Dart, widely used | **Dart SDK `>=3.9.2`**, which may force a Flutter upgrade of the POS apps (F09). A codegen step enters the build. 9 required Rust deps including `wasm-bindgen`/`js-sys`/`web-sys` (target-gated, but in the lockfile) |
| `dart:ffi` + `ffigen` over a hand-written C ABI | `ffi` 2.2.0, `ffigen` 23.0.0 (pub score 160/160) | BSD-3-Clause (Dart team) | No third-party bridge runtime. Works on older Dart (`ffi` needs `>=3.7.0`; check older versions for older SDKs). The surface is about 9 functions (`ARCHITECTURE.md:27`), which suits a small JSON-over-C-ABI design | Hand-written marshalling and async callbacks (`NativeCallable` or ports), and more unsafe code to review |
| UniFFI | 0.33.0 | **MPL-2.0** | Mature for Kotlin and Swift | No first-party Dart generator (third-party `uniffi-dart` exists, not evaluated). MPL-2.0 needs review. **Not recommended** |
| Sidecar process (local IPC) | n/a | n/a | Crash isolation, observes app death, no Flutter toolchain coupling | Needs a supervisor (systemd or Windows service). Android needs a foreground service. iOS is effectively infeasible. See 05 |
| Platform channels to native code that hosts the Rust library | n/a | n/a | Uses the existing Flutter plugin pattern | Two hops (Dart → Kotlin/Swift → Rust). More code per platform |

**Recommendation:** decide after R-01..R-04 show the Flutter version, and DV-2 shows the OS.
- If the apps are on Flutter or Dart at or above the FRB floor and run on Android or iOS: FRB.
- If the apps are older and an upgrade is not approved: `dart:ffi` with a small C ABI.
- On Windows or Linux desktop: consider a sidecar (05).

## Flutter-side packages (`DEPENDENCIES.md:16-17`)
The rule is to reuse whatever version the apps already lock. Latest versions are listed only to show the **toolchain floors**:

| Package | Latest | Requires |
|---|---|---|
| connectivity_plus | 7.3.2 | Dart `>=3.2.0`, Flutter `>=3.7.0` |
| path_provider | 2.1.7 (published 2026-12-17, pub score not yet computed) | Dart `^3.13.0`, Flutter `>=3.47.0` |
| network_info_plus | 8.2.2 | Flutter `>=3.38.1` |
| device_info_plus | 13.3.0 | Flutter `>=3.38.1` |
| permission_handler | 13.1.1 | Flutter `>=3.44.0` |

Several of the latest releases need recent Flutter. Taking "latest" into an older app would drag a Flutter upgrade into a business app. The P1 dependency ADR must pin to versions compatible with each app's existing lock.

## Control plane candidates (`DEPENDENCIES.md:39-40`)
| Crate | Latest | Licence | MSRV | Required deps | Notes |
|---|---|---|---|---|---|
| axum | 0.8.9 | MIT | 1.80 | 17 | Last release 2026-04-14; repo pushed 2026-12-17 |
| sqlx | 0.9.1 | MIT OR Apache-2.0 | **1.94.0** | 1 (sqlx-core, which pulls in more) | Compile-time checked queries. Needs a DB or offline metadata at build time |
| tokio-postgres | 0.7.19 | MIT OR Apache-2.0 | 1.85 | 18 | Lower-level, no macros |

Either Postgres driver is fine. sqlx's compile-time checks help tenant-scoping review (every query visible and typed). Its MSRV is high, but that matters less on a server.

## MSRV summary
If the MVP set is tokio, serde, rustls, rusqlite or redb, and ureq, the edge floor is **Rust 1.90** (redb) or **1.89** (rusqlite). The server with sqlx needs 1.94. Pin one toolchain in `rust-toolchain.toml` at P1. These MSRVs move with each release.

## Proposed MVP edge set (for ADR, not approved)
These are the runtime crates the edge set needs:
- `tokio`
- `serde`
- `serde_json`
- `tracing`
- `rustls`
- one storage choice: a std-only file journal, `rusqlite` or `redb`
- `ureq`
- the bridge: FRB, or none if `dart:ffi` is chosen

That is 6–8 crates (6 with the std journal and `dart:ffi`), within the spec's "roughly 6–9 direct core crates" (`DEPENDENCIES.md:29`). `thiserror` and `if-addrs` are optional extras. Everything in the "Defer/Reject" rows stays out.

### Storage choice: start with the simplest
The data shape is append-only events with time- and size-based eviction and an "acked" marker per event. A **segmented append-only file journal** handles that in std only:
- fixed-size segment files with length-prefixed JSON records and a CRC per record;
- delete the oldest segment to evict;
- `fsync` on critical events.

This is the "bounded atomic file journal" the spec already lists as an alternative (`DEPENDENCIES.md:15`). Vector's disk buffer (MPL-2.0) is a reference for the concept only, with no code copied. Move to SQLite only if queries over history (the dashboard filters) become awkward.

## Open-source prior art (concepts only, `DEPENDENCIES.md:20`)
| Project | Licence (GitHub API or LICENSE file, 2026-12-18) | Borrow the idea | Code reuse |
|---|---|---|---|
| Uptime Kuma | MIT | Monitor/heartbeat model, notification and resolution UX, status pages | Allowed with notice, but it is JS/Node, so concept only |
| Gatus | Apache-2.0 | Declarative endpoint checks with explicit conditions; alert-on-N-failures and resolve-on-N-successes | Concept |
| Prometheus | Apache-2.0 | Staleness markers (this maps to "stale → unknown"); `up` metric semantics; Alertmanager-style grouping and inhibition for A35 | Concept |
| hashicorp/memberlist | MPL-2.0 | SWIM indirect probing: "ask another peer to probe before declaring failure". This maps to `ARCHITECTURE.md:30` "corroborate on anomaly using known peers" | Concept |
| Phi accrual failure detector (Hayashibara et al., 2004) | Paper | An adaptive suspicion level instead of a fixed miss count. Consider it if fixed 3-miss detection causes false alerts | Concept |
| Vector | MPL-2.0 | Disk buffer with acks, bounded size and drop counters (A38) | Concept |
| smallstep/certificates (step-ca) | Apache-2.0 | Self-hostable CA with one-time-token enrollment, a candidate for device enrollment (06) | Possible to run as a separate service; review needed |
| Consul | **BUSL-1.1** (Business Source License, since 2023; GitHub API reports `NOASSERTION`, LICENSE file checked) | Health-check concepts | **No code reuse.** The spec already says concepts only |
| Netdata | **GPL-3.0** | Edge self-monitoring ideas | **No code reuse.** Copyleft |
| OpenTelemetry Rust | Apache-2.0 | Event and attribute naming. A possible future OTLP export from the control plane | Not a dependency (no mandatory exporter, `DEPENDENCIES.md:11`) |

## AC coverage
A21 (inventory and ADR inputs; the **real inventory is blocked on R-01..R-06**), A22 (licence notes; audit and deny not yet runnable), A23 (feature and target matrix inputs), A24 (deferral of optional probes keeps the offline runtime minimal) and A25 (pinning guidance).
