---
id: BRIEF-POL-002
title: POL-002 Payments & Financial Commitments — framing brief
status: closed            # decisions recorded in DEC-0009
date: 2026-12-12
prepared_by: Claude
for_review_by: Project owner, GPT
---

# POL-002 framing brief

Workflow step 1 (DEC-0003). This brief sets the scope of POL-002, shows how it depends on POL-001, and lists the business decisions it needs, grouped into decision sets. **It proposes no approved rules.** Where there are options, a recommendation is marked as such for discussion.

## 1. What POL-002 governs

**In scope:**
- Payment options: paying in full, payment plans, and which plans each product can use
- Payment schedules, including the renewal initial payment
- Stored payment methods and autopay
- Failed payments: retries, notification, consequences
- Account standing (the definition of *good standing* that POL-001-R07 relies on)
- Price changes and price notices (the financial side of POL-001-R06)
- Refunds and account credits: general principles and where money goes
- Playoff ticket payments (separate commitment, POL-001-R09)
- Handling payment information during interactions (with POL-007)
- Statements and receipts

**Boundaries:**

| Topic | Owned by | POL-002's role |
|---|---|---|
| Whether a membership renews | POL-001 | Says what is charged, and when |
| Ending or changing a membership | POL-003 | Sets the financial consequences when POL-003 points to it |
| Exceptions, goodwill credits, waivers | POL-006 | Defines the standard; POL-006 defines departures from it |
| Who may approve financial actions | ORG-003 | References the thresholds |
| Verifying a caller before discussing payments | POL-007 | References verification |

## 2. Established principles POL-002 must honor (DEC-0001)

- A membership is a financial commitment for one season. It is not a monthly subscription.
- Payment plans spread out cost. They do not set how long a membership lasts.
- All three products have payment plans available.
- Representatives handle standard transactions. **Nonstandard payment arrangements** and **discretionary credits** need a supervisor. **Exceptional financial adjustments** need the director.
- Authority to recommend an action does not mean authority to carry it out.

**Finding:** under the established authority levels, representatives already have **no discretionary financial authority**. OQ-018 (thresholds) is therefore narrower than it first looked. Representatives don't need an amount threshold. The threshold that matters is the **supervisor/director boundary**. The open question for representatives is what counts as *standard* versus *nonstandard*. The deterministic evaluator needs that definition.

## 3. Dependencies with POL-001

| POL-001 rule / question | What POL-002 must provide |
|---|---|
| R07, OQ-003: good standing | The criteria, and what happens when an account loses good standing before renewal |
| R11, OQ-012: March 5 initial payment | Full amount or first installment; how plans for different seasons interact |
| R06, OQ-008: price changes | Minimum notice; whether the renewal notice counts as the price notice |
| R08, OQ-006: late opt-out | Financial treatment before and after the March 5 charge (refund vs. release from the commitment) |
| R10, OQ-023: renewal under review | Whether the March 5 charge goes ahead, is held or is reversed later |
| R09: playoff tickets | Payment terms for playoff purchases |

## 4. Decision points (grouped)

### DS-3: Financial standing and payment structure

**P2-1. Payment plan structure and overlap (OQ-012).**
- Option A: next season's plan starts on March 5, and current-season installments may still be running, so obligations overlap.
- Option B: **every season's plan finishes before that season starts.** For example, renewal installments run from March to about September. A current-season plan is then fully paid by October, so there is nothing left to overlap with the next renewal on March 5.
- *Recommendation for discussion: B.* It is easy to explain and makes standing deterministic, and it closely resembles common real-world practice. That practice needs checking in `research/` before we rely on it. New memberships bought after May get shorter schedules. Anything else is a nonstandard arrangement and needs a supervisor, which the established authority levels already provide for. The account model still supports overlap if the owner prefers A.

**P2-2. Initial payment on the renewal date.** Is it the full amount for pay-in-full members and the first installment for plan members? Is it a fixed deposit? Or a percentage?

**P2-3. Good standing (OQ-003).** Recommendation: use objective criteria the system can check, so this becomes a **deterministic rule** (DEC-0006). Candidate criteria:
- no past-due balance beyond a set number of days
- no unresolved payment dispute or chargeback
- no account restriction placed under another policy

The owner decides which of these apply and when standing is checked: at notice issuance, on the renewal date, or both.

**P2-4. Failed payments.** Number of retries and their timing, how members are notified, a grace period, and the consequences. Candidates: loss of good standing after the grace period, and suspension of ticket access. Late fees: yes or no? *Recommendation: no late fees initially*, to avoid financial complexity that adds no learning value.

**P2-5. Payment card information (OQ-026).** *Recommendation:* representatives do **not** take card numbers verbally. They send members to a secure channel such as the portal or a secure payment line. This is realistic, it keeps payment data out of voice transcripts, and it simplifies POL-007.

### DS-4: Late opt-outs, refunds and financial authority

**P2-6. General refund principle.** Memberships are financial commitments. Refunds come only through defined routes:
- an approved late opt-out
- an outcome under POL-003
- an exception under POL-006

Refund to the original payment method, or account credit? Who decides which?

**P2-7. Late opt-out financial treatment (OQ-006).** There are two branches:
- **Before the charge (March 4):** the only question is whether the member is released from the commitment.
- **After the charge:** release plus a refund.

Both need a supervisor under R08. POL-002 sets what the representative may tell the member about money while the review is pending.

**P2-8. Billing while under review (OQ-023).** For a renewal under late opt-out review or referred under R10:
- Option A: charge as normal and refund if approved.
- Option B: hold the charge until the review is decided.
- Option C: hold under R10, charge under R08.

**Option C** fits the intent of R10 ("rather than automatically enforcing the commitment"). The owner decides. *This is the most important decision for the prototype*, because the member's first question on March 4 is likely to be "Will I be charged tomorrow?"

**P2-9. Supervisor/director financial boundary (OQ-018).** Placeholder amounts or categories, plus the definition of a *standard* transaction for representatives.

### DS-1 overlap

**P2-10. Price-change notice (OQ-008).** *Recommendation:* the renewal notice is the price notice, and the opt-out period guarantees at least 30 days to respond.

## 5. Rule-class preview (DEC-0006)

| Likely class | Candidates |
|---|---|
| Parameter | Installment dates and counts, retry timing, grace period, review timeframes |
| Deterministic rule | Good standing; whether a plan is standard; billing while under review; refund routes |
| Judgment guidance | Explaining financial commitments; discussing affordability and fit (connects to ORG-002: recommend the product that fits, not the bigger sale) |
| System-enforced | Representatives cannot issue discretionary credits or refunds (permission boundary) |
| Hybrid | Representatives can't execute a refund, but could still *promise* one (critical-error candidate) |

## 6. Effect on the prototype

These decisions are needed before the March 4 bounced-notice prototype:
- **POL-002:** P2-8 (billing under review); P2-7 pre-charge branch; P2-2 (what would be charged); P2-1 only if plan overlap affects the member's situation.
- **Outside POL-002:**
  - OQ-021 (issued vs. delivered)
  - OQ-002 (who reviews)
  - OQ-019 (timeframe to give the member)
  - **basic POL-007 phone verification**, because the representative must verify the caller before discussing the account. The agreed sequence doesn't yet include POL-007. *A short verification skeleton is recommended before the prototype.*

## 7. Suggested next step

GPT drafts candidate POL-002 rules from this brief (workflow step 2). The owner decides P2-1, P2-3 and P2-8 first, because most of the other decisions follow from them.
