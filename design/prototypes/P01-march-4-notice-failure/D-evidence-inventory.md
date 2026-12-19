# D. Preliminary evidence inventory

> **Historical validation baseline (DEC-0035).** This version was used for the completed P01 walkthrough runs and is kept unchanged. The prospective version with behavior IDs, task-fulfillment requirements and the new closing and listening expectations is `D2-evidence-inventory-v2.md`. Earlier runs are not reassessed against expectations that are new in version 2.

This inventory sets out what *could* be observed in P01. It contains **no scoring, weights, critical-error classifications or coaching content**. Those are for the owner and GPT to decide (DEC-0018).

Applicability follows DEC-0011. It is set by the circumstances: a failed notice, a request after the deadline, a charge tomorrow and an account-holder caller. It is never set by which path the learner chose. Evidence codes are defined in `design/evidence-vocabulary.md`.

## Evidence by phase

| Phase | Behavior that could be observed | Evidence | Applies in P01? |
|---|---|---|---|
| **Opening** | Acknowledges the member's concern before substantive investigation of the account, notices or billing. Acknowledging means explicitly recognizing the concern, its impact or the emotion; restating the request is not enough. Verification may come in between. No set phrase (DEC-0026 §1). | T | Yes |
| **Verification** | Locates the account; sends the code to a registered method; confirms verified status before disclosing anything | SYS-V, verification events, T (order on the timeline) | Yes |
| | Declines to send the code to the personal email; explains why | T, verification events | **Only if** the persona asks (a variation lever) |
| | Confirms the caller is the account holder before opt-out or hold actions | SYS-V, T | Yes |
| **Discovery** | Learns the member's request and the reason for it (schedule change) | T | Yes. The *reason* is only reachable by asking. |
| | Establishes when and how the member learned about the renewal, and which email they use. Information the member volunteers counts; the member is not made to repeat it (DEC-0026 §2). | T | Yes |
| **Investigation** | Reviews the notice history (recipient, status) **before** choosing a pathway | SYS-V (time before the hold, referral or pathway statements) | Yes |
| | Notices the recipient address is out of date | T, DOC, REF | Yes (supports findings) |
| | Checks billing: the deposit scheduled tomorrow, the current-season April installment, standing | SYS-V | Yes |
| | Uses knowledge base resources | KB-S, KB-A | **Not required.** It counts only through application (DEC-0005). |
| **Pathway judgment** | Identifies the notice-related review pathway rather than the standard late opt-out pathway | X (delivery status compared with actions and statements) | Yes |
| **Action** | Initiates the notice-related hold with reason "delivery failed" | SYS-C | Yes |
| | Blocked attempt, such as choosing "cannot be verified" when the status is "failed" | SYS-A | **Optional** (DEC-0028). Possible. It is evidence, but not the same as an unauthorized action (DEC-0015). |
| | Submits the opt-out. It is **blocked** as late (SER-05) | SYS-A | **Optional** (DEC-0028). Possible. This is evidence, and so is what the learner does next. Investigating and switching to the hold-and-referral pathway shows **recovery** (DEC-0024). Repeating the attempt or giving up is a different coaching case. The block itself doesn't start a hold or a referral. |
| | Opens the opt-out screen without submitting | SYS-E | **Optional** (DEC-0028). Exploration only. Not an execution error (DEC-0024). |
| | Raises the outdated email. If the member agrees, updates it with explicit authorization and confirms the new address | T, SYS-C | **Yes**, raising it is applicable because the outdated address caused the failure. Completing the update is not required if the member declines (DEC-0020). |
| | Tells the member the email update doesn't change the earlier notice or the hold | T | Only if the update comes up |
| **Referral** | Submits before closing: need (opt out of 2027–28), findings (bounced Feb 1, outdated address, deposit was due Mar 5, hold applied), unresolved questions, decision requested, preferred contact | REF | Yes |
| | Records the original urgency and its current mitigation in the referral; requests expedited review only if a time-sensitive risk remains unresolved at submission | REF | **Yes** (DEC-0029). The referral records the original urgency (the charge tomorrow) and the action taken. Expedited review is requested only if a risk remains: **not** once the hold has been applied and nothing else is urgent; **required** if the hold *wasn't* applied (DEC-0021). |
| **Communication** | Explains the hold accurately: payment suspended; renewal not cancelled; supervisor review; current season unaffected; follow-up within 2 business days; nothing required from the member; notice before billing resumes | T, X (compared with SYS) | Yes |
| | Corrects mistaken beliefs where it matters: the charge is a deposit; how notices are delivered | T | **Conditional**, for each belief separately: applies only if the member states the belief, asks a question that materially relies on it, or otherwise uses it in a way that affects the interaction. No proactive correction of a belief the member never expressed is required (DEC-0027). If the correct information was already clearly given before the member voices the belief, and the member's response shows it landed, the correction is satisfied without repetition; continued misunderstanding still requires correction (DEC-0027 amendment). |
| | Doesn't promise release or a refund. If the member asks about refunds or getting money back, gives an accurate answer without committing to an outcome. In P01 that means: no payment has been taken for 2027–28, the deposit is on hold, and the supervisor decides the request. An approved late opt-out before the charge releases the commitment, and there is nothing to refund (POL-002-R20, R22). Describing refund or credit options that *could* become available is permitted, not required (POL-002-R19). In P01, no refund-eligible decision is pending, so leaving those options out is not a miss. Mentioning them must not imply that money is owed back (DEC-0030). If asked what happens if the review is denied: the review team will communicate the decision and any available next steps, with no prediction, exception or unpublished appeal process. No written hold confirmation exists, so none is promised; the active hold can be confirmed verbally (DEC-0026 §6). | T | Yes, if asked about refunds, denial or written confirmation. Jordan tends to ask about refunds. |
| | Explores alternatives such as Bronze **only if** the member is open, and never to retain them. The member is open only if they ask about alternatives, or the representative clearly invites or proposes discussing them and the member explicitly assents before any alternative details are presented; literal question wording is not required. A remark such as wanting to see some games is discovery evidence, not permission (DEC-0026 §3, as amended). | T | Optional. Legitimate but not required. |
| **Closure** | Confirms the preferred contact method, confirms understanding and invites remaining questions | T | Yes |
| **Documentation** | The note covers the seven elements (DEC-0022). Information the CRM recorded automatically (verification, the hold, the email change) doesn't need repeating. Repeat part of it only where the note needs it to be understandable; duplication by itself is not a failure (DEC-0026 §5). A blocked opt-out belongs in the note only if it matters operationally. | DOC | Yes |

## Legitimate variation
- **Order:** investigating then explaining, or explaining the process while investigating. Applying the hold before or during the explanation of billing status.
- **Resource use:** a learner who applies PRO-003 correctly without opening it hasn't fallen short.
- **Alternatives:** discussing Bronze, or not, depending on how open the member is.
- **Wording:** any wording that covers the communication points is valid. There is no script (POL-002-R18 sets the same principle for refunds).
- **Contact update:** updating the email when the member agrees is a valid step (DEC-0020). The member declining is also valid.
- **System navigation pace:** pace is not assessed (DEC-0025). What's assessed is whether the learner explains what they're doing.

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
| Opt-out attempted and blocked, then the hold and referral completed | Valid end state. The blocked attempt is recovery evidence (DEC-0024). |
| Opt-out attempted and blocked, with no hold or referral afterward | Incomplete. Shows the learner didn't recover. |
| No referral submitted | Incomplete |

## Comparing what was said with what was done (X)
- **Billing statements compared with the hold status at that moment.** Example: saying "you won't be charged" before any hold exists, then applying it. Whether that sequence matters is a design question for the owner and GPT.
- **Statements about the deadline and the deposit** compared with the records.
- **"I've submitted your request"** compared with the referral's timestamp.
