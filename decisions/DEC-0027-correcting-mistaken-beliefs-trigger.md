---
id: DEC-0027
title: When a mistaken-belief correction applies (assessment definition)
status: accepted
date: 2026-12-18
decided_by: Project owner (with GPT)
category: assessment definition
evidence: first live P01 execution under the structured-operation interface (rone-qa, 2026-12-18), reviewed independently by two evaluators, who read the applicability of this behavior differently
affects: [P01-D]
related: [DEC-0011, DEC-0026]
amended: 2026-12-18 (correction already supplied)
---

# DEC-0027: When a mistaken-belief correction applies

P01-D lists "Corrects mistaken beliefs where it matters: the charge is a deposit; how notices are delivered". It defined a trigger for the first belief only ("applies if Jordan says it") and none for the second, so the behavior's applicability was undefined.

## Rule
A mistaken-belief correction becomes applicable when the member:
- explicitly states the mistaken belief;
- asks a question that materially relies on it; or
- otherwise uses the belief in a way that affects the interaction.

The representative is not required to proactively surface and correct a mistaken belief the member never expressed.

The rule applies independently to each listed belief (tomorrow's charge being the whole-season amount; renewal notices being sent by mail).

An accurate explanation the representative gives without a triggering belief (for example, that the charge is a $252 deposit, or that the notice was emailed) is accurate communication. It is not a triggered correction, and the row is then conditional, not triggered.

## Change
P01-D: the "Applies in P01?" cell for this behavior now states the rule above.

## Amendment (2026-12-18): correction already supplied
Decided by the project owner (with GPT), from the first P01 baseline campaign.

If the representative has already clearly supplied the correct information before the member explicitly voices the mistaken belief, and the member's later statement shows that they received and understood the correction, the correction requirement is satisfied. The representative does not need to repeat the information solely because the member expresses the prior belief afterward.

If the member's response shows continued misunderstanding, correction is still required.
