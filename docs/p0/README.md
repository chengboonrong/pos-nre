# Phase P0: plan audit and discovery (draft)

**Status: blocked on discovery artefacts.** No Flutter POS/KDS repository, device inventory, OS details, network capture or database information has been provided, so the only inputs were the spec in [`spec/`](../../spec/) and the owner's mission brief (the P0 task text; it is quoted where used, for example "safe self-healing" and "preserve Flutter architecture and business logic"). Every claim about the existing estate is marked **UNVERIFIED — needs <artefact ID>**, and the IDs refer to [01](01-discovery-requests.md). No product code was written, no dependency was installed and no infrastructure was provisioned.

| # | Deliverable | State |
|---|---|---|
| 00 | [Plan audit](00-plan-audit.md) | Complete for the spec as supplied |
| 01 | [Discovery requests](01-discovery-requests.md) | Complete. Waiting on the owner |
| 02 | [Architecture discovery report](02-architecture-discovery-report.md) | Skeleton; content blocked |
| 03 | [Topology and communication matrix](03-topology-and-communication-matrix.md) | Template plus labelled hypotheses |
| 04 | [Dependency assessment](04-dependency-assessment.md) | Candidates checked (2026-12-18); real inventory blocked |
| 05 | [Edge integration proposal](05-edge-integration-proposal.md) | ADR draft; choice blocked on OS and Flutter version |
| 06 | [Control plane proposal](06-control-plane-proposal.md) | ADR draft |
| 07 | [Threat model and data flows](07-threat-model-and-data-flows.md) | Draft against the proposed design |
| 08 | [Milestones and estimates](08-milestones-and-estimates.md) | Ranges with assumptions |
| 09 | [Risks and decisions](09-risks-and-decisions.md) | 18 owner decisions, all decided 2026-12-18 (open preconditions listed), 16 risks |

## Acceptance-criteria traceability
A requirement marked `*` is inferred: the A26–A40b table in `spec/ACCEPTANCE.md` has no requirement column (audit F16). "Addressed in" lists the P0 documents that design for, unblock or raise a finding against each AC. **Nothing here passes an AC.** All 46 (spec v1.2.1) are specifications that have not been executed (`spec/ACCEPTANCE.md:71`). v1.2.1 split A18 into A18a/A18b and A40 into A40a/A40b, and added A41–A44 (D-12). [08](08-milestones-and-estimates.md) schedules every AC to a milestone.

| AC | Requirement | Addressed in |
|---|---|---|
| A01 | R01 | 01, 02, 05, 07, 09 |
| A02 | R02 | 01, 02, 03 |
| A03 | R03 | 00, 01, 03 |
| A04 | R04 | 01, 03, 07, 09 |
| A05 | R05 | 00, 01, 03, 05, 09 |
| A06 | R06 | 01, 03, 09 |
| A07 | R06 | 01, 03, 09 |
| A08 | R06 | 01, 03, 07, 09 |
| A09 | R07 | 01, 02, 05, 09 |
| A10 | R07 | 00, 01, 02, 05, 07, 09 |
| A11 | R07, R11 | 05, 07 |
| A12 | R08 | 00, 01, 09 |
| A13 | R08 | 00, 01, 05 |
| A14 | R09 | 01, 02, 05, 07 |
| A15 | R10 | 01, 07 |
| A16 | R05, R07 | 00, 01, 03, 07, 09 |
| A17 | R01, R05 | 01, 02, 05, 07, 09 |
| A18a | R07 | 00, 01, 02, 07, 09 |
| A18b | R12 | 00, 01 |
| A19 | R01, R09 | 00, 01, 05, 07, 09 |
| A20 | R11 | 01, 02, 05 |
| A21 | R13 | 01, 04, 07, 09 |
| A22 | R13 | 00, 04, 07, 09 |
| A23 | R13 | 00, 01, 04 |
| A24 | R13 | 04, 05 |
| A25 | R13 | 01, 04, 07, 09 |
| A26 | R14, R15, R20* | 01, 05, 06 |
| A27 | R15* | 01, 06 |
| A28 | R14* | 00, 01, 03, 06, 09 |
| A29 | R16* | 01, 06, 09 |
| A30 | R20* | 00, 01, 06, 07, 09 |
| A31 | R15* | 06, 07 |
| A32 | R18* | 06, 07 |
| A33 | R18* | 01, 06, 07 |
| A34 | R18* | 06, 07, 09 |
| A35 | R17* | 00, 06, 07, 09 |
| A36 | R06, R16* | 00, 01, 07 |
| A37 | R07* | 00, 07 |
| A38 | R15* | 05, 06, 07, 09 |
| A39 | R19* | 06, 07, 09 |
| A40a | R20* | 00, 02, 05, 06, 09 |
| A40b | R20* | 00, 08 |
| A41 | R18 | 00, 07, 09 |
| A42 | R18 | 00, 03, 07, 09 |
| A43 | R18 | 00, 07, 09 |
| A44 | R15 | 00, 06, 09 |
