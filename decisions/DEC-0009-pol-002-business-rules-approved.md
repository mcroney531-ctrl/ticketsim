---
id: DEC-0009
title: POL-002 Payments & Financial Commitments — business rules approved (P2-1 to P2-10)
status: accepted
date: 2026-12-15
decided_by: Project owner (with GPT review)
affects: [POL-001, POL-002, ORG-002, ORG-003]
resolves: [OQ-003, OQ-006, OQ-008, OQ-012, OQ-018, OQ-023, OQ-026]
source: briefs/POL-002-framing.md (commit 05a3641)
---

# DEC-0009: POL-002 business rules approved

The project owner approved all ten POL-002 decision points **at the business-rule level**. This record captures the approved rules. Operational specifications listed under each decision remain open and are tracked in `open-questions.md`. Policy wording is drafted separately and needs review on its own.

## P2-1: Payment plan structure
- All three products offer payment in full and a standard installment option.
- Standard renewal payment calendar:
  - **March 5:** next-season renewal deposit.
  - **April:** final current-season installment.
  - **May–July:** offseason payment break.
  - **August–April:** nine monthly installments for the upcoming season.
- Later purchases may use compressed schedules. These still finish by the April deadline.
- Some overlap between current-season obligations and the next-season deposit is intentional. Two standard recurring installment schedules should not normally run at the same time.
- Nonstandard payment arrangements need supervisor approval.
- A membership is a financial commitment for one season, not a monthly subscription.

*Open: installment due dates, rounding, compressed-schedule calculations (OQ-030).*

## P2-2: Initial renewal payment
- The standard renewal deposit is **10%** of the total membership price and is applied to the balance. The remaining 90% is paid in nine monthly installments, August through April. *Example: a $3,000 membership means a $300 deposit, then nine installments of $300.*
- Members paying in full pay the whole balance at renewal.
- Gold and Silver renewal payments follow the automatic renewal calendar, subject to consent, eligibility and notice requirements.
- Bronze members make their initial payment when they actively renew.

*Open: exact due dates, rounding, compressed schedules (OQ-030).*

## P2-3: Good standing
A member is in good standing when all three are true:
1. No payment is more than 14 calendar days past due.
2. No chargeback or formal payment dispute is unresolved.
3. No active account restriction affects membership eligibility.

Further rules:
- Future scheduled payments do not affect good standing.
- Standing is checked when renewal notices are issued, and again before the renewal is processed.
- A member who is **not in good standing at renewal is placed on hold for review**. They do not automatically lose the membership.
- **A payment can be past due while the member is still in good standing**, as long as it is within the 14-day grace period.

*Open: what the issuance-time check does (OQ-038); how the standing hold is reviewed (OQ-035).*

## P2-4: Failed payments and progressive delinquency

Days are counted from the original missed payment date.

| Timing | Action |
|---|---|
| Payment failure | Member is notified immediately |
| Day 3 | Automatic retry |
| Day 7 | Second automatic retry; reminder if it fails |
| Day 14 | Final grace-period reminder explaining the consequences |
| Day 15 | Loss of good standing; probationary-period warning |
| Day 30 | Final ticket suspension notice |
| Day 31 | Temporary suspension of ticket access |

| Days | Account treatment | Ticket access |
|---|---|---|
| 1–14 | Past due, within grace period | Unaffected |
| 15–30 | Not in good standing; probationary period | Unaffected |
| 31+ | Delinquent | Temporarily suspended |

- There are no late fees.
- Representatives can help members resolve standard payments through approved secure channels.
- Nonstandard arrangements need a supervisor.
- Good standing and ticket access are restored once overdue payments are resolved, unless another restriction applies.
- Suspending ticket access does not cancel the membership or release the member from the financial commitment.

*Open: restoration timing, notification channels, retry eligibility, how suspension works (OQ-032).*

## P2-5: Payment information handling
- Representatives must not ask for, accept or record full card numbers or security codes spoken aloud.
- Members add or update payment methods through the secure member portal or another approved secure channel.
- Representatives can see masked stored payment information, transaction history, outstanding balances, scheduled payments and account standing.
- After verifying the account **and** getting the member's explicit authorization, a representative may process an outstanding payment using a stored payment method.
- The **Member ID** is the main account identifier in the CRM. It links membership, financial and service information. **The Member ID identifies the account. It does not verify the caller's identity.**
- Detailed verification belongs to POL-007.

## P2-6: Refunds and account credits
- Membership payments are not automatically refundable. A refund has to come from an established policy or an authorized approval:
  - an approved late opt-out
  - an eligible change or cancellation under POL-003
  - an authorized exception under POL-006
- Refunds go to the original payment method by default.
- Once eligibility and the approved amount are settled, the representative presents two options:
  - **(A)** return the money to the original payment method, or
  - **(B)** keep it as an account credit, with the member's explicit consent.
- Presenting both options is a required part of the conversation, not a word-for-word script.
- Representatives must not:
  - steer members toward credit
  - impose a credit in place of an eligible refund
  - promise an unauthorized financial outcome
- The member's preference is documented.
- While approval is pending, representatives may explain that these options *could* become available. They may not promise either one.
- Representatives may process refunds and credits that have already been authorized. They cannot authorize discretionary adjustments themselves.

*Open: what credit can be used for, expiration, unused balances (OQ-033).*

## P2-7: Late opt-outs and financial treatment

**Before the renewal charge:**
- The request is about releasing the member from the upcoming season's commitment.
- It needs supervisor approval.
- If approved, the renewal and its future payments are cancelled.

**After the renewal charge:**
- The request is about release from the commitment **and** a refund.
- It needs supervisor approval, within the established financial authority limits.
- If approved, the renewal is cancelled, future payments stop and the authorized refund is processed.

**In both cases:**
- The representative investigates, documents, escalates and explains next steps, without promising approval.
- An approved late opt-out affects only the upcoming season. Current-season obligations stay in place.

## P2-8: Billing during renewal review

**Standard late opt-out review.** Delivery of the notice is verified and the member missed the deadline.
- A supervisor must review the request.
- Scheduled renewal billing continues unless an authorized hold is applied.
- The representative cannot approve the cancellation.

**Notice-related renewal review.** Delivery of the notice failed or cannot be verified.
- The renewal and its billing are placed **on hold** pending review.
- Representatives may start this hold as a standard authorized system action.
- A supervisor must review the request.
- Starting the hold does not authorize cancellation, release from the commitment or a refund.

**Both pathways:**
- Representatives must investigate the account and notice history before deciding which pathway applies.
- The member must get accurate information about billing status and next steps.

*Open: releasing holds, revised billing schedules, notice requirements after a hold (OQ-031); who may authorize a hold on the standard pathway (OQ-042).*

## P2-9: Financial authority

| Role | Authority |
|---|---|
| Representative | Standard authorized transactions: processing payments after verification and authorization, starting qualifying billing holds, processing refunds or credits that were already authorized, and other routine financial actions set by policy and procedure. **No independent discretionary financial adjustment authority.** |
| Supervisor | Nonstandard payment arrangements; exceptions the policy permits; discretionary financial adjustments **up to and including $500**. |
| Director | Discretionary financial adjustments **over $500**; exceptions outside established policy. |

- The $500 threshold applies to **discretionary** adjustments. It does not apply to routine refunds a member is entitled to under established policy.
- Splitting an adjustment into smaller transactions to get around an approval limit is prohibited.

*Open: definitions of standard transactions and how approvals work (OQ-037).*

## P2-10: Price-change notification
- The annual renewal notice is the official notice of next season's price changes. It must include:
  - the current-season price
  - the upcoming-season price
  - changes to benefits
  - the renewal deposit and payment schedule
  - the opt-out deadline and instructions
- Members must have at least 30 calendar days to make an informed decision.
- If the price changes after the notice is issued:
  - a revised notice must be successfully delivered
  - the member gets a new 30-calendar-day decision window
  - the renewal cannot be processed automatically before that window closes
- Once a membership commitment is final, its agreed price cannot go up for that season.

*Open: deadline calculations, cutoff times, renewal schedules for individual members (OQ-001, OQ-039).*

## Where the rules live in the knowledge base
To keep one authoritative source for each fact (DEC-0006):

| Rules | Recorded in |
|---|---|
| Payment structure, standing definition, delinquency, payment information, refunds, billing holds, price lock | POL-002 |
| Notice contents, price-change notice, revised-notice windows, standing checks at renewal and the standing hold | POL-001 (R03, R06, R07) |
| Authority thresholds | ORG-003 |

POL-002 refers to these other documents rather than repeating them.
