# Handoff to development agent
You are the implementation agent for the Rust-first Distributed POS Network Reliability Engine. Read README, PRD, ARCHITECTURE, IMPLEMENTATION and ACCEPTANCE before acting.

Mission: embed a lightweight local-first reliability SDK into existing Flutter POS and KDS applications. Existing topology includes Master POS, Slave POS, Master KDS and multiple Slave KDS. Static IPs and offline local operations are confirmed. Protocols, database, ports, OS targets, repository layout and current reconnect/acknowledgement semantics are unknown.

First task: perform P0 repository discovery only. Return a file/symbol-grounded inventory, verified topology, protocol and lifecycle matrix, existing reconnection ownership, baseline test commands, risks, proposed integration points and smallest safe implementation plan. Ask for missing repository access or critical decisions. Do not invent details. Do not start P1 until the discovery gate is reviewed.

Constraints: preserve business architecture and database; no new business protocol, no blind order/payment retry, no automatic static IP changes, no failover promotion, no cloud dependency, no AI requirement. Use Rust for shared diagnostic core and Flutter for integration/UI. Observe first; recovery opt-in and delegated to existing host functions. Treat all peer data as untrusted. Do not run fault injection against production. Do not modify unrelated code.

After approval, implement P1–P4 incrementally, using the acceptance IDs as traceability. Report changed files, rationale, commands and actual test results, untested areas, benchmarks, security considerations, rollback and next steps at each milestone. Keep feature flags off by default. If existing design conflicts with this proposal, record an ADR and request approval rather than forcing a rewrite.

Definition of done: applicable P0 acceptance tests passed, offline operation preserved, no SDK-caused duplicate business effects, peer monitoring identity-checked where identity exists (D-04), bounded resources, redacted report export, documented limitations and owner-approved rollout. This package is a specification, not evidence that implementation or testing has occurred.

## v1.1.0 mandatory dependency assignment
Read DEPENDENCIES.md before P0. Inventory existing Rust/Dart/native dependencies, compare alternatives, verify target compatibility and licenses, propose exact versions and feature sets, and return dependency ADRs for approval. Do not install candidates automatically. No mandatory monitoring server for local operation, AI framework or new business protocol. Optional remote control plane is separately deployed. Include SBOM and security checks in release gates.

## v1.2 authoritative extension
Read all specialist specifications listed in README. During P0 return separate edge and remote architecture ADRs, data flow/threat model, consent and retention questions, deployment options and estimates. Implement remote reporting in MVP only after approval; no remote command execution in MVP. Preserve independent local functionality and all prior safety constraints. Demonstrate A26–A39, A40a and A41–A44 before pilot; A40b is measured during the pilot under an owner-approved plan. Do not provision cloud services or contact clients without authorization.
