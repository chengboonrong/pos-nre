# Safety Policy

Modes observe (default), assisted, autonomous (allowlisted only). Policy evaluated locally before every action, including after reconnect. Scope by outlet, role and adapter; deny by default; bounded attempts, cooldown, single-flight, circuit breaker and emergency disable. No cloud authority to override local safety. No arbitrary shell, database mutation, payment retry, blind replay, IP changes or failover. Recovery verification separate from action success. Audit policy version, decision and reason. Test kill switch during active attempt and competing reconnect loops.
