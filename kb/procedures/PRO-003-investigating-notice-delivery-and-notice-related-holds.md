---
id: PRO-003
title: Investigating Notice Delivery and Initiating a Notice-Related Hold
status: draft
version: 0.3.0
owner: Member Services Supervisor
implements: [POL-001-R08, R10, R12, POL-002-R21, R22]
---

<!--
DRAFTING NOTE (remove before approval of document text)
- Follows DEC-0010, DEC-0014, DEC-0015 and DEC-0016.
- Content that goes beyond approved decisions, for review:
  (a) Step 2 includes checking whether the recipient address matches the member's current contact details. That is an investigative step, not a rule.
  (b) The "Delivered, but the member says it went to an old address" row raises a case no decision covers. It refers the case to a supervisor rather than settling it (OQ-051).
-->

# PRO-003 — Investigating Notice Delivery and Initiating a Notice-Related Hold

**Use when:** a member disputes a renewal, says they never received a renewal notice, or asks to opt out after the opt-out deadline.

**Before you start:** verify the caller and confirm they are the account holder (PRO-001). Only the account holder may opt out or request renewal-related billing holds (POL-007-R06).

## Steps

1. **Open the notice history** for the upcoming renewal in the CRM.
2. **Review each notice record:**
   - recipient address
   - date sent
   - delivery status
   - notice contents
   - whether a revised notice was issued

   Compare the recipient address with the member's current contact details.
3. **Find the delivery status** (POL-001-R12):

   | Record shows | Delivery status |
   |---|---|
   | Email confirmed delivered (opened or not) | Successful delivery |
   | Email bounced or failed | Failed delivery |
   | Email sent, delivery unconfirmed | Cannot be verified |
   | Notice only in member portal, with no other evidence of delivery | Cannot be verified |

4. **Choose the pathway** (POL-001-R10):

   | Delivery status | Pathway | Your actions |
   |---|---|---|
   | Failed, or cannot be verified | **Notice-related review** | Initiate the notice-related hold (step 5), then refer (PRO-004) |
   | Successful, deadline missed | **Standard late opt-out review** | Refer (PRO-004). Billing continues until a supervisor-authorized hold is applied. If the timing is urgent, request expedited review and a temporary hold |
   | Successful, but the member says it went to an address they no longer use | Standard late opt-out review | Refer with your findings. Note the address issue in the referral (OQ-051) |
   | Successful, member says they didn't read it | Standard late opt-out review | As above |

5. **To initiate a notice-related hold:**
   - Select **Renewal hold → Notice-related**.
   - Choose the reason that matches the notice history: *Renewal notice delivery failed* or *Successful delivery cannot be verified*.
   - The system checks your reason against the notice history. If the history doesn't support the reason, the hold is blocked and the system explains why. Review the history again before choosing a pathway.
   - Confirm the account shows the renewal and billing on hold.
6. **Update outdated contact information if relevant.** If the notice went to an address the member no longer uses, offer to update their email (PRO-009). The update does not change the delivery status of the notice already sent, and it does not affect the hold.
7. **Tell the member where things stand.** Explain the hold, or the current billing status, using SVC-004.
8. **Submit the referral** before you end the conversation (PRO-004), and **document the interaction** before you close it (PRO-007, POL-008-R06).

## Remember

- The notice-related hold does not cancel the renewal, release the member from the commitment or authorize a refund (POL-002-R22).
- On the standard pathway, don't tell the member a charge will be held unless a hold has actually been applied (POL-002-R21).
- You can't release a hold, decide the opt-out or promise an outcome.
- The opt-out action processes on-time opt-outs only. The system will not complete a late opt-out, and blocking one does not start a hold or a referral. If you're on a late request, follow the pathway above.
