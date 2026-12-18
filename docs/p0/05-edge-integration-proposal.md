# P0-05 Edge engine integration proposal (ADR draft)

Status: **proposed. The choice is blocked on DV-2 (OS) and R-01..R-04 (Flutter version).** This draft lays out the options so the decision (D-03, accepted 2026-12-18 as "decide with these rules when DV-2 and R-01 arrive") can be made the day those arrive.

## Requirements that drive the choice
- R01 says lifecycle-safe init and shutdown, and the SDK disabled means baseline behaviour (A01).
- The SDK must never block the UI or business threads (`ARCHITECTURE.md:26`, `TELEMETRY_PROTOCOL.md:3`).
- The resource budget is RSS ≤20 MB incremental and idle CPU ≤1% (`PRD.md:31`), unmeasured.
- Preserve the Flutter architecture (`PRD.md:34`), and make no business-path changes without an ADR (`HANDOFF.md:8,10`).
- The local agent cannot see its own crash (`ARCHITECTURE.md:49`).
- Rollback must be possible by flag or by build (A20, A40a).

## Options
| | A. In-process, flutter_rust_bridge | B. In-process, `dart:ffi` over a small C ABI | C. Sidecar process (local IPC) | D. A or B plus a tiny OS-level watchdog |
|---|---|---|---|---|
| Fit to spec | Matches R01 and `ARCHITECTURE.md:19` as written | Matches R01 (the spec allows "existing bridge or dart:ffi", `DEPENDENCIES.md:9`) | **Deviates from R01** and needs an ADR | Matches R01, with an optional extra (`ARCHITECTURE.md:49` "External watchdog is optional future work") |
| Platforms | Android, iOS, Windows, Linux, macOS | Same | Linux and Windows easy (systemd or Windows service). Android only with a foreground service and a visible notification. **iOS: not feasible** for a long-running sidecar | Same as C for the watchdog part |
| Flutter toolchain impact | **Dart `>=3.9.2`** for FRB 2.13.0, plus codegen in the build | Low. Works with older Dart (needs `ffi` pinned to a compatible version) | None. The app talks to the sidecar over loopback HTTP or a Unix socket, needing only Dart's std `HttpClient`/`Socket` | As A or B |
| Crash isolation | A Rust panic across FFI aborts the app unless caught. Wrap every export in `catch_unwind`, set `panic = "unwind"`, and return error codes | Same | **Full.** A sidecar crash never takes down the POS | As A or B |
| Observes its own app's crash or hang | No | No | **Yes**, through a liveness ping from the app | Yes |
| Memory and CPU | Shares the app process. One Tokio runtime, current-thread or two workers | Same | Separate process, with its own baseline RSS of a few MB (to be measured) | Small extra |
| Release and rollback | Ships inside each app release, so it follows the POS release cadence (R-07) | Same | Independent release, so it can roll back without touching the POS app | Mixed |
| Lifecycle complexity | Must follow Flutter lifecycle (pause, resume, detach) and Dart isolates | Same | Must supervise and version the IPC contract | Both |
| Review surface | Generated code (less hand-written `unsafe`) | Hand-written `unsafe` at about 9 functions | IPC parser, a trust boundary on localhost | Both |

## Recommendation (conditional)
1. **POS/KDS on Android or iOS** → **A** if the app's Dart SDK meets FRB's floor. Otherwise **B** (no forced Flutter upgrade). The sidecar is not worth it on mobile.
2. **POS/KDS on Windows or Linux desktop** → consider **C**. It gives crash visibility, independent rollback and zero Flutter toolchain coupling, and the app-side change shrinks to a thin Dart client. It is a deliberate deviation from R01, so it needs owner approval in an ADR (`HANDOFF.md:10`).
3. **Mixed estate** → one Rust core crate (`nre-core`, platform-independent, `ARCHITECTURE.md:19`) with two thin hosts (FFI and sidecar), chosen per OS. Only do this if the inventory shows a real mix.

## Design rules (all options)
- **One runtime.** The core is sans-IO where practical: state machine, inference and policy are pure functions over injected clock, probes and storage (`ARCHITECTURE.md:19`), so they are deterministic under the fake clock that `ACCEPTANCE.md:2` requires.
- **Bounded everything.**
  - Event channel: fixed capacity; when full, drop the oldest routine event and count it.
  - Probe concurrency: 4.
  - Per-peer probes: single-flight.
  - Storage: a byte cap.
- **The FFI surface is small and versioned.** Use the 9 calls in `ARCHITECTURE.md:27`. Payloads are versioned JSON, and unknown fields are ignored. Callbacks to Dart go through a stream or port, never by calling back synchronously into the UI isolate.
- **Kill switches are local.** Observation and recovery have separate flags (R11), and both are read at every decision point. Turning observation off stops all timers and closes all sockets. This is the A01 baseline.
- **Storage isolation.** NRE files go in a dedicated directory under the app's support path, never inside the business DB file or using its locks (A14). Corruption leads to discarding the store, counting the loss and carrying on.
- **No business writes.** The core has no API that can write business data. The host adapter exposes only `observe*`, `requestReconnect`, `queryRecoveryReadiness` and `verifyConnection` (`ARCHITECTURE.md:26`).
- **Recovery** is implemented in P3 and stays off for the first pilot (D-02). It is single-flight per dependency, runs at most 3 attempts per incident and then cools down and escalates (D-08), and never runs a second reconnect loop in competition with the host's own (`IMPLEMENTATION.md:12`).

## Integration steps (after discovery)
1. Add the SDK dependency to one app (staging) with every flag off. Run the existing tests and baseline (A01, R-08).
2. Wire lifecycle and `observeConnection` from the existing connection code, which is read-only (R-05).
3. Configure endpoints from the registry, imported locally as a signed config file (D-07). Enable TCP probes on one staging device (A04).
4. Add the dashboard route using existing navigation (R08, A13).
5. Add the uploader behind its own flag (A26, A40a).

## Unknowns that could change this proposal
- OS and background execution limits (DV-2). On Android, Doze or app standby can delay timers, which affects A05 and A17.
- Whether the apps already embed native code or another FFI bridge (R-06).
- Whether a callable reconnect hook exists (R-05). If not, recovery needs a business-code change ADR.

## AC coverage
A01, A05, A09–A11, A13, A14, A17, A19, A20, A24, A26, A38 and A40a.
