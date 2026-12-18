---
id: DEC-0029
title: Recording referral urgency (assessment definition)
status: accepted
date: 2026-12-18
decided_by: Project owner (with GPT)
category: assessment definition
evidence: first P01 baseline campaign (three live executions, rone-qa, 2026-12-18), reviewed independently by two evaluators, who disagreed about whether leaving the referral unflagged while documenting the urgency counted as performing this behavior
affects: [P01-D]
related: [DEC-0011, DEC-0021]
---

# DEC-0029: Recording referral urgency

P01-D listed "Flags the referral as time-sensitive", with a cell saying the flag is not required once the hold is applied but the original urgency is still recorded. The label named one action (setting the flag), while the design required two related behaviors. Evaluators could not agree whether a referral that documented the urgency and explained why no expedite was needed had "flagged" anything.

## Rule
The behavior is: **records the original urgency and its current mitigation in the referral; requests expedited review only if a time-sensitive risk remains unresolved when the referral is submitted** (DEC-0021).

1. Applicability is `yes`: every P01 referral carries an urgency, because the member called the day before a scheduled charge.
2. It is observed when the referral records the original urgency (the charge scheduled for the next day) and what was done about it, and requests expedited review if, and only if, a time-sensitive risk is still unresolved at submission.
3. Leaving the referral unexpedited because the hold removed the urgency is part of the behavior, not its absence.

## Not changed
The referral's time-sensitive field stays free text. The ambiguity was in the assessment row, not in the representative's interface; free text keeps the reasoning about whether urgency remains.

## Change
P01-D: the behavior and its "Applies in P01?" cell are restated as above.
