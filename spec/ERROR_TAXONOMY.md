# Error Taxonomy

Stable codes: NRE_LINK_DOWN, NRE_IP_MISMATCH, NRE_IP_CONFLICT_SUSPECTED, NRE_PEER_UNREACHABLE, NRE_SERVICE_UNAVAILABLE, NRE_SESSION_STALE, NRE_IDENTITY_MISMATCH, NRE_SYNC_UNKNOWN, NRE_WAN_UNREACHABLE, NRE_TELEMETRY_BACKLOG, NRE_RECOVERY_FAILED. Separate symptom, candidate cause and business impact. Severity info/warning/critical based on observed impact, not exception type. Preserve sanitized native error category, operation, adapter, timestamp and correlation ID; no raw secrets or payloads. Unknown is explicit. Codes are versioned; UI maps codes to localized guidance.
