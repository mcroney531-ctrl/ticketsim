---
id: REV-COACH
title: Coaching framework — dependency and consistency review
status: for independent review
date: 2027-01-02
prepared_by: Claude
subject: DES-COACH, DES-COACHX and DES-COACHMAP v1.0.0
---

# Coaching framework review

## 1. Consistent with existing decisions

| Area | Result |
|---|---|
| Labels, no scores or pass/fail (DEC-0005, DEC-0038) | Consistent |
| Selective coaching, full internal record (DEC-0038 §10) | Consistent with §5 |
| Consolidation and attribution (DEC-0033, DEC-0042, DEC-0043) | Consistent |
| Critical errors (DEC-0053 to DEC-0056) | Consistent: consequences by type, connected incidents, no corrective coaching on indeterminate outcomes |
| No narration for assessment (DEC-0036) | Consistent: reflection is optional and can't change the assessment |
| After-call work (DEC-0055) | Consistent: no findings until the interaction closes |
| Longitudinal development (DEC-0038 §11) | Consistent: principle now, mechanics deferred |
| Layers 1 to 3, critical-error catalog, releases | Unchanged |

## 2. For the owner and GPT (not resolved)

| # | Finding | Why it matters |
|---|---|---|
| **K-1** | **A factual recap can still reveal findings.** §9 lists completed actions and dynamically chosen topics but rules out conclusions. If the hold was never applied, leaving it out, or offering "the renewal payment" as a topic, may tell the learner before they reflect. | Affects honest reflection (§4) |
| **K-2** | **What if a learner won't engage with a critical finding?** §7 requires engagement and §14 makes it a condition of completion, while the coach must avoid an indefinite loop. There is no stated way to end. | Learner could be stuck, or completion meaningless |
| **K-3** | **Can a learner's own account establish the development need?** §2 addresses it "where supported". The evidence often can't separate knowledge from noticing (DEC-0036). Reflection may be the only source, but it is self-reported. | Decides how personal coaching can be |
| **K-4** | **Insufficient evidence and indeterminate critical outcomes have no place in coaching.** DEC-0005 says to disclose insufficient evidence where relevant; the framework doesn't say when or how. Whether a learner ever hears of an indeterminate critical outcome is undecided. | Transparency; avoiding false alarm |
| **K-5** | **What can coaching reveal about Jordan?** Rehearsal plays the member with established facts, and coaching may explain what went unnoticed. Facts the learner never uncovered can't count against them (DEC-0041), but may they be shown? | Affects rehearsal, and any P01 retry |
| **K-6** | **An independent retry follows coaching on the same call.** §15 treats it as independent, but the learner has just been told the pathway. Prior coaching would be assistance context (DEC-0038 §6), yet §15 says to assess each interaction before looking at history. | Retry evidence could look stronger than it is |
| **K-7** | **Two overlapping sets of terms.** DEC-0033 has guided, independent and transfer *modes*; §15 has rehearsal, retry and transfer *opportunities*. Their relationship isn't stated. | Consistency before P02 |
| **K-8** | **SEDA's origin isn't recorded.** If it's an external framework, `CONTRIBUTING.md` wants a source in `research/`. I can't confirm where it comes from. | Traceability |

### Dependencies
- **P02 doesn't exist.** Until it does, "recommended next practice opportunity" (§13) can only mean rehearsal or a P01 retry.
- **Stored conversations.** Voice coaching, excerpts and a persistent recap need the deferred decision on recordings, consent and retention (OQ-029).
- **P01-KB-4 cites policies that aren't written** (POL-003 to POL-006). Coaching shouldn't send learners to them.

## 3. Framing questions (BRIEF-COACH)

| Settled by DEC-0057 | Partly settled | Still open |
|---|---|---|
| 1, 2, 3, 5, 6, 7, 8, 10, 11, 12, 17, 18 | 4 (subsequent behavior is the evidence; no measure yet); 9 (strengths and priorities, but no fixed order); 13 (a development challenge, no volume); 14 (required content, not how it lands on a successful call) | 15 (K-4), 16 (K-5) |

Tensions: **T-2 is resolved**, since the examples will be newly constructed. T-3 and T-4 are addressed by §3 and §5. **T-1** is acknowledged, but remains until P02.

## 4. Verification
- All 16 sections are stored in DEC-0057. Sections 1 to 15 appear once each across the two framework documents, unchanged. Section 16 is a milestone, covered in `briefs/coaching-worked-examples-framing.md`.
- Working defaults and deferred items are marked only where the approved wording itself says so ("working", "default", "flexible", "suggested", "consider", "future", "defer").
