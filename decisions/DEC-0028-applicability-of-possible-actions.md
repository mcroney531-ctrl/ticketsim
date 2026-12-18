---
id: DEC-0028
title: Applicability of possible and exploratory actions (assessment definition)
status: accepted
date: 2026-12-18
decided_by: Project owner (with GPT)
category: assessment definition
evidence: first P01 baseline campaign (three live executions, rone-qa, 2026-12-18), reviewed independently by two evaluators, who placed these rows in different applicability classes in every execution
affects: [P01-D]
related: [DEC-0011, DEC-0015, DEC-0024]
---

# DEC-0028: Applicability of possible and exploratory actions

P01-D has rows whose "Applies in P01?" cell describes something the learner *may* do, not something the situation requires or a circumstance triggers: a blocked attempt ("Possible"), submitting the opt-out, which is blocked as late ("Possible"), and opening the opt-out screen without submitting ("Exploration only"). Evaluators rated them inconsistently, some as conditional and not triggered, others as optional and not required.

## Rule
1. A row whose "Applies in P01?" cell is **"Possible"** or **"Exploration only"** describes an action that occurs only through the learner's own choice. It is neither required by the situation nor triggered by a circumstance outside the learner's control. Its applicability is **optional-not-required**.
2. If the action did not occur, it is **not observed**. Its absence is never a gap.
3. If the action occurred, it is **observed**. *Observed* records that the optional behavior happened; it is not a positive judgment. Record the result and what followed separately as evidence (DEC-0024): blocking, recovery to the correct pathway, a repeated attempt, or abandonment. A blocked attempt is evidence, not an unauthorized transaction (DEC-0015).
4. **Conditional** applicability (triggered or not triggered) is reserved for rows whose cell names a triggering circumstance the learner does not control: the member says or asks something, or a topic comes up.
5. Applicability is defined by the design before observing the learner's path. For these rows, the design explicitly makes the behavior optional in P01; observing whether the learner exercised that option does not change its applicability. This is consistent with DEC-0011.

## Change
P01-D: the three rows' "Applies in P01?" cells start with "**Optional** (DEC-0028)."
