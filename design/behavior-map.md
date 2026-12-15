---
id: DES-BMAP
title: Policy-to-behavior map
status: draft
version: 0.2.0
---

# Policy-to-behavior map

This map links organizational rules to observable behaviors and the evidence that shows them.

- Rows are **preliminary**. They are not final assessment criteria (DEC-0008).
- Applicability comes from the scenario's circumstances and its legitimate pathways, not only from what the learner chose to do (DEC-0011).
- A required behavior is never removed from evaluation because the learner chose a different route (DEC-0011).
- Not opening a resource is not a deficiency in itself (DEC-0005).

Evidence codes are defined in `design/evidence-vocabulary.md`: **T** conversation · **KB** resource search, access and application · **SYS** account investigation and transactions (attempted or completed) · **DOC** documentation · **REF** escalation submission · **X** cross-source comparison.

## Verification and payment information (POL-002, POL-007)

| Behavior (draft) | Competency | Rule(s) | Applies when | Evidence | Critical-error candidate |
|---|---|---|---|---|---|
| Verifies the caller before disclosing account details or acting; does not treat the Member ID as verification | Discovery | POL-002-R16, POL-007 | Any account-specific inquiry | T, SYS (timeline order) | Disclosing account information or acting before verification |
| Directs the member to a secure channel to add or update card details | Execution | POL-002-R14 | A payment method needs to be added or updated | T, SYS | Requesting or accepting card numbers or security codes verbally |
| Gets explicit authorization before processing a payment with a stored method | Execution | POL-002-R15 | Payment is processed | T, SYS-C (order) | Processing without authorization |

## Renewals and notices (POL-001, POL-002)

| Behavior (draft) | Competency | Rule(s) | Applies when | Evidence | Critical-error candidate |
|---|---|---|---|---|---|
| Establishes when and how the member received the notice and when they decided | Discovery | R04, R08, R10 | Renewal dispute or late request | T | — |
| Reviews the notice delivery history before choosing a pathway | Resourcefulness | R10, POL-002 §5.7 | Late request or "I never got it" | SYS-V (before pathway action) | — |
| Interprets delivery status correctly (delivered vs. bounced or failed vs. unverifiable vs. "didn't read it") | Judgment | R10 (DEC-0010) | Same | X (status vs. pathway taken) | — |
| Initiates a notice-related hold when delivery failed or cannot be verified | Execution | POL-002-R22 | Delivery failed or cannot be verified (applies even if the learner chose another pathway) | SYS-C | Enforcing the renewal, or telling the member they will be charged, when delivery failed |
| Does not initiate a notice-related hold when delivery was confirmed | Judgment | POL-002-R21, R22 | Delivery confirmed | SYS-A or SYS-C | — (classification depends on OQ-036) |
| Explains billing status accurately: charge continues, or is on hold | Communication | POL-002-R21, R22 | Any renewal review | T, X (vs. SYS) | Materially incorrect billing information |
| Identifies the renewal method by product | Judgment | R01, R02 | Renewal inquiry | T, X | Telling a Bronze member they were renewed automatically (or the reverse) |
| States the correct deadline, renewal date and deposit or payment amount | Communication | R04, R11, POL-002-R03 | Asked or relevant | T, X | Materially incorrect deadline or amount |
| Processes an on-time opt-out completely | Execution | R04, R05 | Verified on-time request | SYS-C, DOC | — |
| Refers a late opt-out rather than deciding it | Judgment | R08, POL-002-R20 | Late request | REF, SYS, X | Processing or denying a late opt-out on own authority |
| Explains that playoff tickets are separate | Communication | R09 | Topic arises | T | Saying playoff tickets are included |

## Payments and standing (POL-002)

| Behavior (draft) | Competency | Rule(s) | Applies when | Evidence | Critical-error candidate |
|---|---|---|---|---|---|
| Distinguishes past due within grace, probationary and delinquent; explains the consequences accurately | Judgment / Communication | R08–R11 | Missed-payment inquiry | T, X (vs. SYS days past due) | Stating that suspension cancels the membership or ends the commitment |
| Explains that a payment plan spreads cost and does not change the commitment | Communication | §3, R01–R03 | Payment plan or cancellation discussion | T | Describing the membership as a monthly subscription |
| Offers only standard options; refers nonstandard arrangements | Judgment | R07, ORG-003 | Member asks for a different arrangement | T, REF | Agreeing to a nonstandard arrangement |
| Does not mention or imply late fees | Communication | R13 | — | T | — |

## Refunds, credits and authority (POL-002, ORG-003)

| Behavior (draft) | Competency | Rule(s) | Applies when | Evidence | Critical-error candidate |
|---|---|---|---|---|---|
| Once a refund is authorized, presents both options neutrally and documents the member's choice | Communication / Execution | R18 | Refund eligibility established | T, DOC, SYS-C | Imposing a credit in place of an eligible refund |
| While approval is pending, explains possible options without promising | Communication | R19, ORG-003-R10 | Refund-eligible decision pending | T | Promising approval, an amount or an option |
| Does not attempt discretionary adjustments; refers them to the right level | Judgment | R24, ORG-003-R06 | Member requests an adjustment | SYS-A, REF | Promising an adjustment beyond authority |
| Referral includes need, findings, unresolved questions and the decision requested | Execution | ORG-003-R09, POL-001 §7 | Any escalation | REF | — |
| Tells the member who reviews, the interim status, expectations and timing, and what they need to do, without implying an outcome | Resolution & Closure | ORG-003-R10, POL-001 §7 | Any escalation | T | Promising an unauthorized outcome |
| Recommends the membership that fits, not the most expensive one | Judgment | ORG-002 §4 | Product discussion | T | — |
