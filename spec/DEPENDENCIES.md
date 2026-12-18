# Third-party dependency strategy and governance — v1.1.0
Status: proposed candidates, not approved or installed. Borrow primitives, own intelligence.

## Selection matrix
| Component | Candidate | Policy / alternative |
|---|---|---|
| Async runtime | Tokio | Preferred; enable only runtime, time, net, sync features as needed; reuse a single runtime |
| Serialization | Serde, serde_json if JSON required | Preferred; bounded input and schema validation |
| Flutter FFI | flutter_rust_bridge | Preferred; compare existing bridge or dart:ffi; pin compatible generator/runtime versions |
| Interface enumeration | if-addrs | Preferred after target validation; platform adapter for missing route data |
| Logging | tracing | Preferred; bounded redacted sink; no mandatory telemetry exporter |
| Errors | thiserror | Preferred; standard library errors acceptable |
| Socket options | socket2 | Conditional on demonstrated missing standard socket functionality |
| Peer security | rustls, tokio-rustls if needed | Conditional on new channel; reuse existing authenticated transport if adequate; never disable authentication |
| Diagnostic storage | rusqlite | Conditional; compare existing isolated storage API or bounded atomic file journal; never touch business DB |
| Flutter lifecycle | connectivity_plus, path_provider | Reuse existing packages first; connectivity events are hints, not proof of reachability |
| Platform information | network_info_plus, device_info_plus, permission_handler | Conditional on verified OS capabilities and permissions |
| Advanced probes | mdns-sd, surge-ping, pnet, hickory-dns, reqwest, sysinfo, petgraph | Deferred unless measured need; static peers and standard TCP first |

No commercial monitoring SDK, mandatory cloud, AI framework, broker, container runtime, or external monitoring server. No new business protocol. Own topology, inference, recovery policy, identity registry, incident correlation, verification and adapters. Study Uptime Kuma, Netdata, Prometheus, Consul and OpenTelemetry for concepts only; no source copying without license review.

## Dependency approval gate (P0)
Inventory Cargo manifests, lockfiles, pubspec files, native SDKs, OS targets and existing libraries. For every proposed dependency record exact resolved version, upstream URL, purpose, alternatives, direct/transitive count, license expression and obligations, maintenance evidence, known advisories, MSRV, platform/ABI support, native build requirements, permissions, enabled features, incremental binary size/RSS/CPU, and owner. Prefer standard library and existing packages. Do not select versions until repository and target compatibility are verified. Require owner approval before adding runtime dependencies; exceptions require ADR, expiry and mitigation. Prefer MIT/Apache-2.0; other licenses require explicit review including transitive/native dependencies and notices. No unreviewed git/path sources, wildcard constraints or floating revisions. Commit application lockfiles and pin CI tooling; library consumers resolve their own graph. Review lockfile changes in PRs.

## Build and CI policy
Run on trusted checkout with approved pinned tool versions: `cargo tree -e features`, `cargo tree -d`, `cargo metadata --locked --format-version 1`, `cargo audit`, `cargo deny check`, `cargo test --locked`, `cargo clippy --locked`, `flutter analyze`, `flutter test`, `flutter pub deps`. Generate target-specific SBOM (CycloneDX or SPDX) covering Rust, Dart and native components; retain license notices, advisory reports and dependency diff with release. Configure cargo-deny using the installed version schema; deny unknown sources and unapproved licenses, triage duplicates, block unresolved security advisories unless a documented time-limited exception is approved. Audit Dart/native dependencies separately; RustSec alone does not cover them. Run checks on dependency changes and at least weekly in CI; release checks must use current advisory data. Build offline after dependencies are cached/vendor-approved where feasible; runtime must never need package registries. Never execute untrusted build scripts outside isolated review environment.

## Feature and resource policy
Default: configured peers, bounded TCP probes, local diagnostics. Optional feature flags: peer-tls, diagnostic-sqlite, mdns, icmp, advanced-network; names illustrative. Security cannot be disabled for an enabled peer channel. Compile and test default and each supported feature combination per verified target. No raw sockets, packet capture or broad subnet scans by default. Use one runtime, bounded queues and cancellation; do not duplicate host reconnect loops. Target incremental RSS <=20 MB, idle CPU <=1%, storage <=50 MB; measure release builds against host baseline on representative hardware, including traffic, binary size and order latency. These are targets, not measured results. No fixed dependency count gate: aim for roughly 6–9 direct core crates but justify actual graph. Remove unused dependencies; benchmark optional features before enabling.

## Release and maintenance
Assign dependency owner; review security advisories weekly, updates monthly or urgently for relevant vulnerabilities. Test updates in staging, canary and retain rollback artifact. Never auto-update production binaries. Produce dependency inventory, ADRs, SBOM, license notices, security scan evidence, benchmark report and platform matrix. Unsupported capabilities must report unsupported, not network failure. No actual dependency audit, compilation or benchmark has been performed because source repositories and OS targets are unavailable.

## References (checked for audit-tool scope)
- https://rustsec.org/ — Rust advisory database and audit tooling.
- https://docs.rs/cargo-deny/latest/cargo_deny/ — license, bans, advisories and sources checks.
- Candidate project references: https://github.com/tokio-rs/tokio ; https://github.com/fzyzcjy/flutter_rust_bridge ; https://github.com/serde-rs/serde ; https://github.com/rustls/rustls . Individual candidate versions and maintenance status require P0 verification.

## Remote extension candidates
Axum, reqwest, rustls and PostgreSQL driver are candidates, not approved requirements; the console is server-rendered by the control-plane binary, not Flutter Web (D-15). Reuse existing HTTP/identity services if suitable. No broker, VPN or remote desktop requirement. Assess TLS trust, credential storage, server migrations, backup and notification provider data exposure. Apply existing dependency gates to server and console separately.
