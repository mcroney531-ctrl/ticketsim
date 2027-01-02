---
id: DES-PORT
title: Scenario portfolio — design considerations
status: living record (considerations only; no scenario development)
version: 0.1.0
date: 2026-12-19
decisions: [DEC-0032, DEC-0033 §5, §10, DEC-0037]
---

# Scenario portfolio: design considerations

This file collects the portfolio-level considerations the owner has approved, so they're in one place when P02 planning starts. **It is not a P02 design.** Competency coverage is spread across the portfolio on purpose (DEC-0033 §5). Each individual scenario doesn't need equal coverage.

## Scenarios

| Scenario | Status | Coverage profile (descriptive) |
|---|---|---|
| P01: March 4 failed notice | Design validation complete (DEC-0031). D is the historical baseline; D2 is prospective. | Strong: Execution, Judgment, Communication. Moderate: Discovery, Resolution & Closure, Resourcefulness through RES-02 and RES-03. RES-01 is often *Insufficient evidence*. See `design/competency-coverage-P01.md`. |

## Considerations for P02 planning

| # | Consideration | Source |
|---|---|---|
| PC-1 | **Make stronger RES-01 coverage a priority.** Make recognizing a gap observable through the scenario's design, not narration. Options: conflicting records, incomplete information, unfamiliar exceptions, a genuine need for specialist expertise. | DEC-0037 |
| PC-2 | Behaviors P01 doesn't exercise: RES-02 for specialist consultation, JUD-02 (only optional in P01), the advising and sales side of the role, financial transactions, the refund-or-credit choice, delinquency. | DES-COV-P01 §5 |
| PC-3 | What sets P02 apart should come from complexity, ambiguity and the level of instructional support (guided, independent, transfer). It must **never** come from hiding or obscuring knowledge base content. | DEC-0033 §10 |
| PC-4 | Hold off on expanding further policy until P02's instructional purpose is defined. | DEC-0032 |
| PC-5 | P01 is not changed to improve coverage. | DEC-0037 |
| PC-6 | Give stronger **caller-authorization** opportunities (JUD-03), for example a caller who isn't the account holder. P01 covers this aspect only weakly. | DEC-0049 |
| PC-7 | Critical errors P01 exercises weakly or not at all: CE-02 (verification circumvention), CE-06 (sensitive information), CE-01 and CE-03 beyond caller permissions, CE-10 adjustments. | DEC-0052, P01-CE |
| PC-8 | **Failure to intervene** when a member volunteers sensitive information (CE-06, POL-007-R10). Needs a scenario where disclosure arises naturally. | DEC-0055 |
| PC-9 | P02 deliberately offers opportunities to transfer capabilities developed in P01 while introducing additional challenges. P02 development is not started. | DEC-0057 §15 |
