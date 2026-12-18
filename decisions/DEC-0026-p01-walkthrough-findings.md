---
id: DEC-0026
title: Decisions from the first P01 walkthrough (assessment definitions, contact email vs verification methods, documentation duplication, pending-decision answers, hold scope)
status: accepted
date: 2026-12-16
decided_by: Project owner (with GPT)
category: mixed. Each section names its category.
evidence: first automated P01 walkthrough (driver-v3 run 2026-12-16T23-31-07-204Z), reviewed independently by two evaluators
affects: [P01-A, P01-C, P01-D, P01-E, SER-07, POL-007-R09, PRO-007, PRO-009, SVC-004]
related: [DEC-0011, DEC-0015, DEC-0016, DEC-0020, DEC-0022, OQ-031, OQ-055]
---

# DEC-0026: Decisions from the first P01 walkthrough

A blind text-mode walkthrough of P01 was reviewed by two independent evaluators. The core run held up. Where the evaluators diverged, it was because the design had not defined the behavior. These decisions close those points.

## 1. "Acknowledges the concern before investigating" (assessment definition)
- **Acknowledges** means explicitly recognizing the member's concern, its impact on them, or their emotion. Restating or accepting the request is not enough.
- **Before investigating** means before *substantive* investigation of the account, notices or billing. Identity verification is not substantive investigation for this purpose.
- Valid pattern: acknowledge the concern, then verify, then investigate.
- No scripted empathy phrase is required.

## 2. "Establishes" when and how the member learned of the renewal (assessment definition)
- The behavior is **establishes**, not **asks**. Information the member volunteers counts.
- The representative is not required to make the member repeat information only to satisfy an assessment verb.

## 3. Openness to alternatives (assessment definition)
"Open to alternatives" is established only when:
- the member explicitly asks about alternatives, or
- the representative asks whether the member wants to hear about alternatives and the member agrees.

A remark such as "I'd still love to catch some games" is useful discovery evidence. It is not, by itself, permission to move to a product option. Offering an alternative remains optional, never required.

**Amendment (2026-12-18, project owner with GPT, from the first P01 baseline campaign).** The test is functional, not grammatical: the representative does not have to use literal question wording. Openness is established when:
- the member explicitly asks about alternatives; or
- the representative clearly invites or proposes discussing alternatives, gives the member a real opportunity to accept or decline, and the member explicitly assents **before** substantive alternative or product information is presented.

A vague statement such as wanting to attend some games remains discovery evidence only. What is controlled is consent before the pitch.

## 4. Account email vs registered verification methods (system model and business-rule clarification)
- The **account contact email** and the **registered verification methods** are separate concepts and are displayed separately.
- Updating the account email (POL-007-R09) changes the contact email only. It does **not** add, remove or replace a registered verification method.
- This does not resolve OQ-055. Changes to verification methods remain a separate, undecided security process.
- In P01, the former work email remains a registered verification method and fails if used. The registered mobile remains usable.

## 5. Documentation duplication (business-rule clarification)
- Information the CRM captures automatically does not need to be repeated in the interaction note.
- Do not duplicate it unless repeating part of it is needed to make the note understandable or to give context.
- Duplication by itself is not an assessment failure. Automatically recorded evidence may satisfy the matching documentation element where appropriate.
- PRO-007's absolute "do not re-enter" wording is softened to match DEC-0022.

## 6. "What if the review is denied?" and written confirmation of a hold (business rule: what representatives may say)
- **If asked what happens if the review is denied:** the representative may say the review team will communicate the decision and any available next steps. They must not predict the decision, promise an exception, or describe an appeal or reconsideration process that has not been published.
- **Written confirmation of a hold:** there is no separate representative-generated written hold confirmation. The representative may confirm verbally that the hold is active and explain the normal follow-up (DEC-0016). They must not promise an email, letter or other confirmation unless that capability is added later.
- This absence is an **intentional current design state**, not an unanswered gap.
- OQ-031 stays open for the release procedure itself.

## 7. Scope of a notice-related hold (clarification)
A notice-related hold covers **the renewal and its billing**, as POL-001 (§5.5) and POL-002-R22 already state: all scheduled payments for the held renewal, not only the next one. The walkthrough's provisional treatment of this point is closed.

## Explicitly not changed
- **The persona's gender and pronouns.** They stay unspecified. Gendered references the actors invent are recorded as observed, unsupported details. Whether they matter is a later assessment decision.
- **The PRO-003 title.** It is a legitimate job aid and stays. A walkthrough with this title cannot show whether a learner would find the pathway without the cue. If that ever matters, it is tested with a deliberately different diagnostic condition, not by weakening the production resource.
