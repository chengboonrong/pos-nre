# Diagnostic Rules

Evaluate fresh evidence using three-valued predicates (pass/fail/unknown). Rules return candidate cause, supporting and contradictory evidence, confidence and next probe; never infer certainty from a timeout. Debounce three consecutive missed local heartbeats at the default 3 s interval (about 9 s, not a 3 s total; detection target 15 s p95, D-09); correlate only verified dependencies. Prefer smallest affected component.
| Rule | Evidence | Action |
|---|---|---|
| LINK_DOWN | interface unavailable | wait OS recovery; staff guidance |
| IP_MISMATCH | actual differs from approved config | manual review |
| PEER_UNREACHABLE | bounded probes fail | correlate peers, no master restart |
| SERVICE_UNAVAILABLE | reachable host, service fails | inspect service; conditional adapter |
| SESSION_STALE | verified peer/service healthy, session fails | approved reconnect |
| SYNC_UNKNOWN | session healthy, missing acknowledgement | inspect, no blind replay |
| WAN_UNREACHABLE | local healthy, external endpoint fails | queue telemetry |
| IDENTITY_MISMATCH | authenticated identity unexpected | quarantine connection attempt, escalate |
Tests: stale/conflicting evidence, unavailable permissions, partitions, false positive suppression.
