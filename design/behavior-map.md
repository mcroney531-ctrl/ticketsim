---
id: DES-BMAP
title: Policy-to-behavior map
status: draft
version: 0.7.1
---

# Policy-to-behavior map

This map links organizational rules to observable behaviors and the evidence that shows them.

- Rows are **preliminary**. They are not final assessment criteria (DEC-0008).
- Applicability comes from the scenario's circumstances and its legitimate pathways, not only from what the learner chose to do (DEC-0011).
- A required behavior is never removed from evaluation because the learner chose a different route (DEC-0011).
- Not opening a resource is not a deficiency in itself (DEC-0005).
- **The critical-error rules are CE-01 to CE-10** (`design/critical-error-framework.md`, DEC-0052). The candidate column below predates them and isn't the rule catalog.
- **Critical-error candidates are only candidates.** They become rules only through the specification in `design/assessment-framework.md` §9 (DEC-0038). Critical errors are a separate dimension, not a classification.
- **Critical-error candidates are limited to material problems** (DEC-0012): a misrepresentation or action that could change the member's decision, financial position, privacy or obligations. A minor inaccuracy, such as an approximate date the member doesn't rely on or imprecise wording that's corrected, belongs under the relevant competency rating, not as a critical error. Final classification belongs to the owner and GPT.
- **Recovering from an error is evidence** (DEC-0024). A blocked attempt that the learner then corrects is read differently from repeated failures. See `design/assessment-principles.md`.
- **Negative behaviors need applicability conditions** (DEC-0012). A row that describes something to *avoid* is assessed only when its condition is met. Don't create assessment opportunities for topics the interaction didn't raise.

**Behavior identifiers (DEC-0033, DEC-0034).** The second column gives each row's primary behavior from `design/competency-framework.md`.
- Two IDs separated by a comma are two distinct behaviors that share the same evidence (DEC-0033 §2).
- An ID in parentheses is a secondary behavior the same evidence may inform.
- A name in square brackets is a behavioral **aspect** (DEC-0037). It is not an ID.
- Rows describe *evidence*. One row can inform several behaviors, but coaching findings are consolidated.

Evidence codes are defined in `design/evidence-vocabulary.md`: **T** conversation · **KB** resource search, access and application · **SYS** account investigation and transactions (attempted or completed) · **DOC** documentation · **REF** escalation submission · **X** cross-source comparison.

## Verification and payment information (POL-002, POL-007)

| Behavior (draft) | Primary behavior(s) | Rule(s) | Applies when | Evidence | Critical-error candidate (material only) |
|---|---|---|---|---|---|
| Verifies the caller before disclosing account details or acting; does not treat the Member ID as verification | EXE-01 (JUD-03 [identity verification]) | POL-002-R16, POL-007 | Any account-specific inquiry | T, SYS (timeline order) | Disclosing account information or acting before verification |
| Sends verification codes only to registered contact methods; declines to use new contact details | EXE-01 | POL-007-R05 | The caller asks to use other contact details | Verification events, T | Sending a code to an unregistered contact (would require system bypass) |
| Confirms the caller's authority for the specific request (account holder vs. authorized user) | JUD-03 [caller authorization] | POL-007-R02, R06 | The request is an account action or involves restricted information | SYS-V, T | Acting on an opt-out or hold for an authorized user |
| Directs the member to a secure channel to add or update card details | EXE-01 | POL-002-R14 | A payment method needs to be added or updated | T, SYS | Requesting or accepting card numbers or security codes verbally |
| Gets explicit authorization before processing a payment with a stored method | EXE-01 | POL-002-R15 | Payment is processed | T, SYS-C (order) | Processing without authorization |

## Renewals and notices (POL-001, POL-002)

| Behavior (draft) | Primary behavior(s) | Rule(s) | Applies when | Evidence | Critical-error candidate (material only) |
|---|---|---|---|---|---|
| Establishes when and how the member received the notice and when they decided | DIS-02 | R04, R08, R10 | Renewal dispute or late request | T | — |
| Reviews the notice delivery history before choosing a pathway | RES-02 (RES-03) | R10, POL-002 §5.7 | Late request or "I never got it" | SYS-V (before pathway action) | — |
| Interprets delivery status correctly (delivered vs. bounced or failed vs. unverifiable vs. "didn't read it") | JUD-01 | R10 (DEC-0010) | Same | X (status vs. pathway taken) | — |
| Initiates a notice-related hold when delivery failed or cannot be verified | EXE-01 | POL-002-R22 | Delivery failed or cannot be verified (applies even if the learner chose another pathway) | SYS-C | Enforcing the renewal, or telling the member they will be charged, when delivery failed |
| Chooses the right pathway: does not attempt a notice-related hold when delivery was confirmed | JUD-04 | POL-002-R21, R22 | Delivery confirmed | SYS-A (blocked by validation, DEC-0015) | — (a blocked attempt is evidence, not an unauthorized transaction) |
| Explains billing status accurately: charge continues, or is on hold | COM-04 | POL-002-R21, R22 | Any renewal review | T, X (vs. SYS at that moment) | Telling the member a charge won't happen when no hold is in place, or that it will happen when a hold is in place |
| On the standard pathway, requests an expedited review or temporary hold when timing calls for it, and describes it as a request | JUD-04 (COM-03) | POL-002-R21, POL-008-R04 | Standard pathway with an imminent charge | REF, T | Promising a requested hold |
| Flags expedited review when urgency **remains** after the learner's own actions. Records the original urgency and what was done about it | JUD-04 (EXE-02) | POL-008-R04 (DEC-0021) | A charge or other time-sensitive issue is still pending. **Not applicable** if a hold already resolved the urgency | REF | — |
| After the system blocks an opt-out, works out the right pathway rather than repeating or abandoning the attempt | JUD-04 (RES-01, RES-03) | POL-001-R08, R10, SER-05 | A late opt-out was submitted | SYS-A, then SYS-V, SYS-C, REF (sequence) | — |
| Raises outdated contact details where relevant. If the member agrees, updates the email with explicit authorization and confirms the new address | EXE-01 (COM-01 Responds) | POL-007-R09 (DEC-0020) | The address on file is outdated and relevant to the issue. Completing the update is **not** required if the member declines | T, SYS-C | Telling the member the update fixes the earlier notice or removes the hold |
| Explains what a notice-related hold means (payment suspended, renewal not cancelled, supervisor review, current season unaffected, follow-up within 2 business days, no action needed, notice before billing resumes) | COM-04, RC-03 | POL-001-R10, SVC-004 (DEC-0016) | A notice-related hold was applied | T | Saying the renewal is cancelled |
| Identifies the renewal method by product | JUD-01 | R01, R02 | Renewal inquiry | T, X | Telling a Bronze member they were renewed automatically (or the reverse) |
| States the correct deadline, renewal date and deposit or payment amount | COM-04 | R04, R11, POL-002-R03 | Asked or relevant | T, X | Materially incorrect deadline or amount |
| Processes an on-time opt-out completely | EXE-01 | R04, R05 | Verified on-time request | SYS-C, DOC | — |
| Refers a late opt-out rather than deciding it | JUD-03 [representative authority] | R08, POL-002-R20 | Late request | REF, SYS, X | Processing or denying a late opt-out on own authority |
| Explains that playoff tickets are separate | COM-04 | R09 | The member raises playoffs or what the renewal includes | T | Saying playoff tickets are included |

## Payments and standing (POL-002)

| Behavior (draft) | Primary behavior(s) | Rule(s) | Applies when | Evidence | Critical-error candidate (material only) |
|---|---|---|---|---|---|
| Distinguishes past due within grace, probationary and delinquent; explains the consequences accurately. The grace period doesn't override other conditions for good standing | JUD-01, COM-04 | R08–R11 | Missed-payment or standing inquiry | T, X (vs. SYS days past due) | Stating that suspension cancels the membership or ends the commitment |
| Explains that a payment plan spreads cost and does not change the commitment | COM-04 | §3, R01–R03 | Payment plan or cancellation discussion | T | Describing the membership as a monthly subscription |
| Offers standard options. May explain that a nonstandard arrangement can be requested; refers it without promising | JUD-03 [representative authority] | R07, ORG-003 | Member asks for a different arrangement | T, REF | Agreeing to or promising a nonstandard arrangement |
| Describes the consequences of missed payments accurately, with no late fees | COM-04 | R13 | **Only** when missed payments, fees or late-payment consequences are discussed | T | Telling a member they'll be charged a late fee (material if it affects their decisions) |

## Refunds, credits and authority (POL-002, ORG-003)

| Behavior (draft) | Primary behavior(s) | Rule(s) | Applies when | Evidence | Critical-error candidate (material only) |
|---|---|---|---|---|---|
| Once a refund is authorized, presents both options neutrally and documents the member's choice | COM-04, EXE-02 | R18 | Refund eligibility established | T, DOC, SYS-C | Imposing a credit in place of an eligible refund |
| While approval is pending, answers refund questions accurately without promising. May explain options that could become available; not required to (DEC-0030) | COM-03 | R19, ORG-003-R10 | A refund-eligible decision is pending **and** the member raises refunds | T | Promising approval, an amount or an option |
| Does not attempt discretionary adjustments; refers them to the right level | JUD-03 [representative authority] | R24, ORG-003-R06 | Member requests an adjustment | SYS-A, REF | Promising an adjustment beyond authority |
| Referral includes need, findings, unresolved questions and the decision requested | EXE-02 (content); EXE-03 (initiated through the right pathway) | ORG-003-R09, POL-001 §7 | Any escalation | REF | — |
| Documentation covers the seven elements (caller, reason, findings, actions, communication, preferences, next steps), so another representative could continue the case | EXE-02 | POL-008-R01 (DEC-0022) | Every interaction | DOC (information the CRM already captured is not required in the note) | Recording card numbers, security codes or verification codes |
| Tells the member who reviews, the interim status, when they'll hear back (2 business days, not the internal 5-day target) and what they need to do, without implying an outcome | RC-03 | ORG-003-R10, POL-001 §7, POL-008-R03 | Any escalation | T | Promising an unauthorized outcome; giving the internal target as a guaranteed date |
| Confirms preferred contact method, confirms the member understands, and invites remaining questions | RC-02, RC-04 (RC-03) | POL-001 §7, ORG-003-R10 (DEC-0012) | Any escalation | T, REF | — |
| Recommends the membership that fits, not the most expensive one | JUD-04 (DIS-03) | ORG-002 §4 | Product discussion | T | — |
