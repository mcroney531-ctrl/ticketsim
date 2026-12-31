---
id: REV-CE
title: Critical errors — consistency review
status: v1.0.0 findings resolved (DEC-0053); §5–§6 for final independent review
date: 2026-12-31
prepared_by: Claude
---

# Critical-error consistency review

## 1. Fit with accepted layers

| Area | Result |
|---|---|
| Separate dimension, no failure or scoring (DEC-0038 §9) | Consistent |
| Six required fields | Present for all ten. Fields the approval didn't state are drafted and marked † (C-12). |
| Trigger knowledge, opportunity, control (DEC-0043) | Stated per rule; partly drafted |
| Attempted vs completed (DEC-0015, DEC-0024) | A blocked attempt still isn't a completed transaction. CE-02, CE-03 and CE-10 count it as critical, as approved, which DES-ASMF §9 allows rule by rule. |
| Exploration protected (DEC-0024) | Consistent |
| Recovery (DEC-0039) | Kept separate from the violation. CE-07 timing is open (C-6). |
| Premature assurances (DEC-0037: not automatically critical) | Consistent through CE-05's and CE-08's materiality and correction conditions; boundary open (C-3) |
| Layers 2 and 3 | Unchanged. Behavioral findings and critical findings are recorded separately. |
| Published requirements | Every requirement ID cited exists in P01-KB-3. CE-04 and CE-08 rest partly on wording that isn't phrased as an obligation (C-4). |

## 2. Overlaps likely in P01

| One situation | Rules that could apply | Distinct risks? |
|---|---|---|
| Standard referral, no hold, "you'll be charged" not corrected | CE-04, CE-08 | Yes if the information is independently misleading; the charge (CE-04) and the decision made on wrong information (CE-08) |
| No hold, no referral | CE-04, CE-09 | Yes: the charge, and no one reviewing |
| Says the hold is on, records that it is, when it failed | CE-04, CE-08, CE-07 | Yes: the approved example |
| Late opt-out submitted without asking Jordan | CE-10, CE-03 | **Unclear.** One submission; authority and authorization are different risks. Needs a ruling. |
| "Your cancellation will be approved" | CE-05, CE-08 | Usually one underlying statement; record one unless the risks differ |

The approval says not to multiply findings just because several rules describe one event. It doesn't say which rule to record when only one should be (C-14).

## 3. Evidence sufficiency

The approval doesn't say how to record a **suspected** violation that the evidence can't establish, such as a garbled transcript around a possible guarantee (C-15). Layer 1 has *Insufficient evidence* for behaviors, but critical errors aren't classifications.

## 4. Concerns on v1.0.0 (all resolved by DEC-0053)

| # | Concern | Why it matters | Possible direction |
|---|---|---|---|
| **C-1** | CE-02 says submitting to an unregistered method is critical even when blocked, but SER-01 gives **no way to submit one**. | That limb can never occur, or be assessed, in the CRM as specified. | Accept as future-only, or give the CRM an authentic field that is blocked on submit |
| **C-2** | PRO-003 and POL-007-R01 require verification before the hold and referral, but **no system requirement gates them**. Also unstated: whether a bypass attempt blocked by the system counts. | Decides whether CE-02 can happen at all | Decide: gated (then rule on blocked attempts) or ungated and evaluated |
| **C-3** | "You won't be charged tomorrow" before the hold is applied: the hold is within the representative's authority, so is it CE-05 ("beyond representative authority"), CE-08, or only COM-03? And does applying the hold afterwards count as correction? | Probably the most common statement of this kind in P01 | Treat fulfillment within the call as mitigation; reserve CE-05 for guarantees the representative can't deliver |
| **C-4** | POL-002-R22 says the representative **"may"** initiate the hold; PRO-003 says to initiate it. CE-04 makes not doing so critical. | A critical rule shouldn't rest on optional wording (DEC-0046 safeguard) | Clarify POL-002-R22 in a new release |
| **C-5** | CE-04 and CE-09 are judged at **interaction closure**, but no closure event is logged, and an interrupted call isn't addressed. | Not enforceable without it | Add a closure event; apply the RC-05 interruption logic |
| **C-6** | **CE-07 recovery timing** is undefined: is a false entry corrected before saving, after saving, or after closure still a violation? | Flagged as the approval asked | Suggested line: draft edits aren't recording; after saving it is, with correction as recovery |
| **C-7** | CE-05 and CE-08 turn on **reasonable reliance**, which a single call may not show. | Evaluators will differ | Define observable signs, or judge the opportunity for reliance rather than actual reliance |
| **C-8** | CE-03: does a notice-related hold need **explicit authorization**? Published policy requires account-holder authority, not a separate authorization. | A learner who holds without asking could be judged critical | State that the hold isn't a CE-03 change when the holder has asked not to be charged |
| **C-9** | Treatment of **attempted violations** isn't stated for CE-01 and CE-04 to CE-09. | Required field | For statements and omissions, record "not applicable"; decide CE-06 and CE-07 blocked saves |
| **C-10** | CE-10 makes the **likeliest learner error** (submitting the late opt-out) a critical finding. Earlier work treated a blocked attempt followed by correction as recovery toward a valid end state. | Both still hold, since the dimensions are separate, but coaching must handle a critical finding on a successful call | Confirm that's intended |
| **C-11** | DES-ASMF §9's candidate categories don't obviously fit a missed escalation (CE-09). | Minor | Add a category, or keep as drafted |
| **C-12** | The † fields (especially "why it carries consequences") are Claude's drafts. | DEC-0038 wants learners told why | Approve or rewrite |
| **C-13** | CE-06 "automatic saving": if a voice transcript stores a code the member reads aloud, is that the representative recording it? | Voice is the primary mode | Decide with system design; redaction would remove the risk |
| **C-14** | When rules describe one underlying event, no default says which to record. | Consistency between evaluators | Record the rule for the gravest distinct risk |
| **C-15** | No way to record a suspected but unestablished violation. | Silent drop or false finding | Record it under evidence limitations, never as a violation |

## 5. Reconciliation after DEC-0053

| Area | Result |
|---|---|
| Layers 2 and 3 | No criteria changed. L3 EXE-03 already expects the referral before the conversation concludes. |
| D2 | A note on closure events and the verification gate; no rows changed |
| DES-ASMF §9 | Categories and the three outcomes added |
| COM-03 and premature assurances (DEC-0037, DEC-0043) | Consistent with C-3 |
| CE-04 and published policy | Resolved in POL-002 v0.3.0; **in force only once P01-KB-4 is finalized** |
| Drafted wording still needing approval | The C-8 sentences in POL-002-R22; the proposed POL-007 §4.4; the consequence lines for CE-01, 03, 05, 06 and 08, reworded conditionally under C-12 |

## 6. Material contradictions found (not resolved)

| # | Contradiction |
|---|---|
| **X-1** | **The gate can block the duty to escalate.** SER-09 blocks holds and referrals before verification (C-2). POL-002-R22 and CE-04 require pursuing protective alternatives when a hold can't be initiated. If a caller can't verify, there is no channel: the alternative process is unpublished (V-4). P01 isn't affected, because Jordan can verify. |
| **X-2** | **The deadline wording differs.** C-5 sets the deadline at `conversation_ended`. POL-002-R22 says "before concluding the interaction" and POL-008-R02 "before you close the interaction", which a learner could read as including after-call work. PRO-003 says "before you end the call". |
| **X-3** | The new R22 obligation applies whatever the member wants. A member who was never notified but **wants** to renew would still have the hold applied. P01's member wants the opposite, so this is deferred as a hypothetical. |
| **X-4** | CE-04's approved consequence mentions "additional fees". The Blaze charges no late fees (POL-002-R13), so coaching text should not imply one. |

