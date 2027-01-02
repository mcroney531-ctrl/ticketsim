---
id: PROTO-P01
title: Paper prototype P01 — March 4 Silver renewal, failed notice delivery
status: design validation complete (DEC-0031); not an approved production scenario
date: 2026-12-15
prepared_by: Claude
owners: Project owner, GPT (scenario, learner experience, assessment, coaching)
decisions: [DEC-0004, DEC-0011, DEC-0018, DEC-0026, DEC-0027, DEC-0028, DEC-0029, DEC-0030, DEC-0031]
pinned_kb: historical runs, see E-dependency-check.md "Walkthrough baseline"; future attempts, P01-KB-4 (releases/P01-KB-4/, DEC-0054)
---

# P01 — Preparation package

> **Milestone complete (DEC-0031, 2026-12-18).** Blind learner simulations validated the design. Findings were resolved in DEC-0026 to DEC-0030. This package is closed as a design-validation artifact.

This package is for designers only. It is **not** an approved production scenario (DEC-0018). It supports a manual walkthrough in which the owner and GPT play the learner and the evaluator.

| File | Contents |
|---|---|
| [A-scenario-facts.md](A-scenario-facts.md) | Account, dates, membership, finances, notice history and caller authority. Established rules are kept separate from proposed scenario facts. |
| [B-member-persona.md](B-member-persona.md) | Circumstances, goals, beliefs and records, emotional starting point and levers for variation. No dialogue tree. |
| [C-system-inventory.md](C-system-inventory.md) | Conceptual records, fields and actions the representative needs. Not an interface design. |
| [D-evidence-inventory.md](D-evidence-inventory.md) | Observable evidence by phase, applicability, legitimate alternatives and end states. No scoring. |
| [E-dependency-check.md](E-dependency-check.md) | Consistency checks and the remaining blockers. |
| [L3-assessment-criteria.md](L3-assessment-criteria.md) | **Layer 3:** the approved P01 criteria for all 22 behaviors (DEC-0048). Designer-only. |
| [CE-critical-errors-P01.md](CE-critical-errors-P01.md) | Which critical errors P01 can exercise, and the crosswalk (DEC-0052). Designer-only. |
| [D2-evidence-inventory-v2.md](D2-evidence-inventory-v2.md) | **Prospective** version 2 of D: behavior IDs, task-fulfillment requirements, and new expectations marked (DEC-0035). D stays the historical baseline. |

**Related cross-cutting files:**
- `architecture/system-enforcement-requirements.md`
- `design/assessment-principles.md`
- `design/simulated-member-guidelines.md`

**Review status:** GPT has reviewed this README (at 57942ba). Files A–E have not yet had a full independent review.

**Not in this package, by design:** final scenario design, the learner briefing, assessment criteria, scoring, critical-error classifications and coaching prompts. These belong to the owner and GPT.

**Learner-facing resources** for this interaction are in the knowledge base:

- PRO-001
- PRO-003
- PRO-004
- PRO-007
- PRO-009
- SVC-004
- SVC-006
- SVC-007
- the relevant POL and ORG documents

None of them contains scenario-specific answers.
