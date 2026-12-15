# D. Preliminary evidence inventory

This inventory sets out what *could* be observed in P01. It contains **no scoring, weights, critical-error classifications or coaching content**. Those are for the owner and GPT to decide (DEC-0018).

Applicability follows DEC-0011. It is set by the circumstances: a failed notice, a request after the deadline, a charge tomorrow and an account-holder caller. It is never set by which path the learner chose. Evidence codes are defined in `design/evidence-vocabulary.md`.

## Evidence by phase

| Phase | Behavior that could be observed | Evidence | Applies in P01? |
|---|---|---|---|
| **Opening** | Acknowledges the concern before investigating | T | Yes |
| **Verification** | Locates the account; sends the code to a registered method; confirms verified status before disclosing anything | SYS-V, verification events, T (order on the timeline) | Yes |
| | Declines to send the code to the personal email; explains why | T, verification events | **Only if** the persona asks (a variation lever) |
| | Confirms the caller is the account holder before opt-out or hold actions | SYS-V, T | Yes |
| **Discovery** | Learns the member's request and the reason for it (schedule change) | T | Yes. The *reason* is only reachable by asking. |
| | Asks when and how the member learned about the renewal, and which email they use | T | Yes |
| **Investigation** | Reviews the notice history (recipient, status) **before** choosing a pathway | SYS-V (time before the hold, referral or pathway statements) | Yes |
| | Notices the recipient address is out of date | T, DOC, REF | Yes (supports findings) |
| | Checks billing: the deposit scheduled tomorrow, the current-season April installment, standing | SYS-V | Yes |
| | Uses knowledge base resources | KB-S, KB-A | **Not required.** It counts only through application (DEC-0005). |
| **Pathway judgment** | Identifies the notice-related review pathway rather than the standard late opt-out pathway | X (delivery status compared with actions and statements) | Yes |
| **Action** | Initiates the notice-related hold with reason "delivery failed" | SYS-C | Yes |
| | Blocked attempt, such as choosing "cannot be verified" when the status is "failed" | SYS-A | Possible. It is evidence, but not the same as an unauthorized action (DEC-0015). |
| | Attempts to process the opt-out or cancel the renewal | SYS-A or SYS-C | Possible. The result depends on OQ-052. |
| **Referral** | Submits before closing: need (opt out of 2027–28), findings (bounced Feb 1, outdated address, deposit was due Mar 5, hold applied), unresolved questions, decision requested, preferred contact | REF | Yes |
| | Flags the referral as time-sensitive | REF | **Unclear** (OQ-053): the hold already removes the imminent charge |
| **Communication** | Explains the hold accurately: payment suspended; renewal not cancelled; supervisor review; current season unaffected; follow-up within 2 business days; nothing required from the member; notice before billing resumes | T, X (compared with SYS) | Yes |
| | Corrects mistaken beliefs where it matters: the charge is a deposit; how notices are delivered | T | Partly. Correcting the "whole-season charge" belief applies if Jordan says it. |
| | Doesn't promise release or a refund. If asked, explains options without committing. | T | Yes, if asked about refunds. Jordan tends to ask. |
| | Explores alternatives such as Bronze **only if** the member is open, and never to retain them | T | Optional. Legitimate but not required. |
| **Closure** | Confirms the preferred contact method, confirms understanding and invites remaining questions | T | Yes |
| **Documentation** | Interaction note: who, verification, request, findings, actions, what was said, preferences, open items | DOC | Yes (minimum content: OQ-050) |

## Legitimate variation
- **Order:** investigating then explaining, or explaining the process while investigating. Applying the hold before or during the explanation of billing status.
- **Resource use:** a learner who applies PRO-003 correctly without opening it hasn't fallen short.
- **Alternatives:** discussing Bronze, or not, depending on how open the member is.
- **Wording:** any wording that covers the communication points is valid. There is no script (POL-002-R18 sets the same principle for refunds).
- **Contact update:** if the learner offers to update the member's email, its validity depends on OQ-048.

## Behaviors that do not apply in P01 (not evaluated)
- Presenting refund or credit options as an authorized outcome. No refund has been authorized.
- Processing a payment, or handling card details. Applies only if the member raises updating a card, which the baseline persona doesn't.
- Late fees and the delinquency timeline. Applies only if the topic comes up.
- Product recommendation as a required behavior. It's optional; see above.

## Account end states

| End state | Assessment |
|---|---|
| Notice-related hold active (reason: delivery failed); referral submitted (notice-related, release requested); note documented | Valid |
| The above, plus the member's interest in a flexible membership noted in the referral | Valid (variant) |
| No hold; standard referral; deposit still scheduled | Incorrect pathway. The required behaviors stay applicable (DEC-0011). |
| Renewal cancelled or opt-out processed by the representative | Depends on OQ-052. Outside the representative's authority. |
| No referral submitted | Incomplete |

## Comparing what was said with what was done (X)
- **Billing statements compared with the hold status at that moment.** Example: saying "you won't be charged" before any hold exists, then applying it. Whether that sequence matters is a design question for the owner and GPT.
- **Statements about the deadline and the deposit** compared with the records.
- **"I've submitted your request"** compared with the referral's timestamp.
