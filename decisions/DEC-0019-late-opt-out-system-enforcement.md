---
id: DEC-0019
title: Hybrid system enforcement of the renewal opt-out action
status: accepted
date: 2026-12-15
decided_by: Project owner (with GPT)
category: system enforcement requirement
resolves: [OQ-052]
affects: [SER, P01-C, P01-D, PRO-003]
---

# DEC-0019: Late opt-out system enforcement

**Category:** system enforcement requirement. This decision changes no business rule. POL-001-R08 already says representatives cannot approve late opt-outs.

## Decision
The opt-out action is available to the representative. The system checks eligibility before completing it.

| Situation | System response |
|---|---|
| Eligible on-time opt-out | Permitted |
| Late opt-out | **Blocked.** The explanation states that supervisor approval is required. |
| Caller lacks authority (e.g., an authorized user) | **Blocked** |

- Unsuccessful submitted attempts are recorded as assessment evidence.
- When it blocks an opt-out, the system must **not** automatically start a billing hold or submit a supervisor referral.
- The representative remains responsible for investigating, choosing the pathway and completing the necessary actions.

**Design principle:** prevent unauthorized transactions without doing the representative's thinking for them.
