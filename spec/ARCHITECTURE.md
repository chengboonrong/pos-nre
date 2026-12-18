# Technical architecture
## Boundaries and topology
Each Flutter process embeds a Rust agent through a typed FFI bridge. Each agent observes local state and configured dependency links; in the MVP each agent probes its configured service endpoints and reports independently; authenticated LAN peer heartbeat exchange is deferred past the MVP (D-04). No central diagnostic master. Existing master/slave roles are not changed. Initial assumed logical links (verify): Slave POS -> Master POS; Master POS -> Master KDS; Slave KDS -> Master KDS. Direction represents dependency, not necessarily socket initiation. Support multiple devices per slave role. Physical topology is not inferred from logical edges.

```mermaid
flowchart TD
  F[Existing Flutter POS or KDS] --> A[Application observer and recovery adapter]
  A --> B[Typed FFI bridge]
  B --> C[Rust diagnostic core]
  C --> P[Bounded network probes]
  C --> T[Registry and topology]
  C --> D[Evidence and incident engine]
  D --> R[Recovery policy]
  R --> A
  C --> S[Bounded diagnostic store]
  C --> H[Authenticated peer health exchange, deferred post-MVP]
```
## Modules and contracts
Use a small Rust workspace initially: nre-core (types, topology, inference, policy), nre-runtime (Tokio scheduling, probes, storage and peer transport), nre-ffi (Flutter bindings). Split further only when justified. Dart package owns UI, host adapters and platform permission/lifecycle handling. Core is platform-independent; probes, clock, storage and recovery are injected interfaces. Proposed Flutter Rust Bridge subject to compatibility audit. No raw socket privilege requirement.

Contracts (illustrative, not existing APIs):
- RegistryEntry: outlet_id, device_id, role, expected_ip, prefix, optional gateway, configured endpoints, dependency IDs, config_revision. Identity provisioned independently of IP; duplicate IDs rejected. Never silently rewrite configured addresses.
- Observation: schema_version, observation_id, observer_id, subject_id, dependency_id?, layer, outcome (pass/fail/unknown/unsupported), reason_code, observed_at_utc, monotonic_elapsed, duration_ms, evidence_metadata, expiry_ms. No payloads or credentials.
- Incident: id, fingerprint, first_seen, last_seen, state, affected_links, evidence_refs, candidate_causes with confidence class, operational_impact, recovery_attempts. Deduplicate by outlet/subject/link/failure class; retain observer provenance.
- RecoveryRequest: incident_id, action_id, target_id, action_kind, deadline, policy_revision. Host returns accepted/rejected/completed/failed/unknown with reason. Acceptance is not completion.
- Host adapter: observeConnection, observeServiceHealth, requestReconnect, queryRecoveryReadiness, verifyConnection; optional observeMessageAcknowledgement only after semantics verified. All callbacks asynchronous, cancellable where possible, never blocking UI thread.
- SDK surface: initialize(config), updateRegistry(revision) (revision from a signed config file imported locally by an authorised user; unverifiable or older revisions rejected; remote config push deferred with remote commands, D-07), reportObservation(event), subscribeHealth(), runDiagnostic(target), cancelDiagnostic(id), exportReport(options), setRecoveryEnabled(flag), shutdown(). Version schemas and handle unknown fields safely.

## Scheduling and state
Default heartbeat (probe of each configured dependency) every 3 seconds, suspect after first miss, diagnose after three consecutive misses; timeout and scheduling may extend detection, so the detection target is 15 s at p95 until measured on staging hardware (D-09). Use monotonic time for deadlines, wall time for reports. Add jitter, bounded concurrency (initial 4 probes/device), per-peer single-flight, cancellation and bounded queues. Probe configured dependencies first; corroborate on anomaly using known peers only. No unrestricted scans. Stale observations become unknown. Background suspension is not proof of device failure. On resume, refresh observations and reset stale timers.

State machine: HEALTHY -> SUSPECT -> DIAGNOSING -> RECOVERING -> VERIFYING -> HEALTHY; unresolved -> DEGRADED or MANUAL_REQUIRED. UNKNOWN on insufficient/stale evidence. Recovery disabled by default until pilot approval. Exponential backoff with jitter starting at 1 second, capped at 30 seconds; maximum three attempts per incident, then cooldown and manual escalation (D-08). One action per dependency at a time; existing host reconnect ownership takes precedence. Verification: peer identity where identity exists, transport and host service healthy for two consecutive observations; if business verification unavailable, label connection restored / business status unknown.

## Inference rules
- Local interface down: local connectivity failure; other causes unknown.
- Expected IP differs: configuration mismatch; never auto-change.
- TCP refused with peer identity reachable: probable service/port failure, not confirmed process crash.
- TCP timeout: ambiguous path, firewall or service; request corroboration.
- Several slaves report master dependency failure: group incident; master service or shared path candidate. If master responds to another observer, investigate partition.
- One KDS session fails while peers and master healthy: isolated session/path candidate.
- Gateway or internet fails while local services pass: internet degraded, local operational.
- Peer identity mismatch: security/configuration incident; block reconnection to unverified endpoint.
- Contradictory or stale evidence: unknown; do not force a diagnosis.

## Security and persistence
Authenticated LAN peer exchange is deferred past the MVP (D-04); when added, prefer existing authenticated channel if suitable; otherwise provision outlet-scoped mutual TLS or equivalent reviewed authenticated transport. Enrollment, key storage, rotation and revocation must be designed after OS audit. No shared global secret; reject cross-outlet messages and replayed health messages using session nonce/sequence. Restrict endpoints to configured peers; no remote shell or arbitrary commands. Local diagnostic storage behind a trait; SQLite is a candidate only, not an assumption about existing database. Atomic writes, rolling retention (initial 7 days/50 MB, whichever first; the telemetry queue has its own budget, TELEMETRY_PROTOCOL), bounded export, corruption recovery without touching business data. Redact customer, payment, credentials and order content; pseudonymize identifiers where feasible. Diagnostic storage failure degrades monitoring, never blocks sales.

## Platform and crash limits
Audit actual Android/iOS/desktop targets, local network permissions, background execution, FFI packaging and socket capabilities. Unsupported probes return unknown/unsupported. Embedded agent cannot observe its own terminated process; peers can report loss of reachability, not prove a crash. External watchdog is optional future work. No independent OS configuration writes in MVP.

## Dependency boundary
DEPENDENCIES.md governs library selection. Keep third-party primitives behind internal adapters; no mandatory optional probes. Reuse existing authenticated transport where appropriate; do not introduce an unauthenticated fallback.

## v1.2 deployment boundary
Edge agents -> outbound HTTPS -> independent control plane -> support console / notification adapters. Edge is authoritative for local recovery; server is authoritative for receipt and remote visibility, not local business state. Every enrolled device uploads independently. Separate bounded workers and storage from business paths; no synchronous cloud call in a transaction. See CONTROL_PLANE, TELEMETRY_PROTOCOL and DATA_GOVERNANCE. Proposed server Axum and PostgreSQL are new service candidates only; existing POS database/protocols unchanged. Singapore hosting is a proposal, not a compliance determination.
