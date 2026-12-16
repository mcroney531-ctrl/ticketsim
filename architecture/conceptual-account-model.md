---
id: ARC-001
title: Conceptual account and season model
status: draft
version: 0.4.0
---

# Conceptual account and season model

This document lists the business entities and relationships that the policies refer to. It is **not** a database schema or an implementation model (DEC-0008). An entity is added only when a policy or a decision depends on it.

## Entities

| Entity | What it represents | Key facts the policies depend on | Source |
|---|---|---|---|
| **Account** | The member's relationship with the Blaze across seasons. Identified by its **Member ID**. | Member ID (identifies the account, does not verify the caller); standing; restrictions | POL-002-R08, R16 |
| **Account holder** | The person responsible for the account. | Has their own registered contact methods. Full authority (POL-007-R06). | POL-007 |
| **Registered contact method** | An email address or phone number registered to a specific person on the account. | Verification codes go only to these (POL-007-R05). They are separate from the account contact email, where the renewal notice goes. Updating that email (POL-007-R09, DEC-0020) changes the contact email only and doesn't add, remove or replace a registered method (DEC-0026). Other changes to verification methods are still open (OQ-055). | POL-007, POL-001-R12 |
| **Verification event** | One verification attempt: code sent to which method, result, who was verified. | Identity only. Authorization is checked separately (POL-007-R02). | POL-007-R04 |
| **Authorized user** | A person the account holder designates. | Permissions set out in POL-007-R06: membership and ticket details, exchanges and transfers. No financial, opt-out, hold or cancellation authority. Verifies with their own registered contact. | POL-007-R06, R07 |
| **Membership** | One product for **one season**. | Product, season, seats or selections, agreed price (locked once final), status | ORG-002, POL-002-R23 |
| **Renewal** | Creation of next season's membership from the current one. | Renewal method, consent, status, holds, renewal date | POL-001 |
| **Auto-renew consent** | The member's prior consent to automatic renewal. | When and how it was captured | OQ-004 |
| **Notice** | A renewal notice or revised notice for a specific renewal. | Contents (R03); issue date; channel (email, with a portal copy); recipient address; **delivery status**: email delivered (opened or not) means successful, bounced or failed means failed, sent but unconfirmed means unverifiable, portal only means unverifiable (DEC-0023); decision-window end date | POL-001-R03, R06, R10, R12 |
| **Payment schedule** | How one membership's price is paid. | Type (payment in full / standard / compressed / nonstandard); deposit; installments. **Each schedule belongs to one membership**, so March and April can show obligations from two seasons. | POL-002-R01–R07 |
| **Scheduled payment** | One expected payment on a schedule. | Due date, amount, status (scheduled / paid / past due), days past due | POL-002-R09 |
| **Payment attempt** | A charge or retry and its result. | Timestamp, result, retry number | POL-002-R09 |
| **Stored payment method** | A card or account on file. | Masked display only; added or updated only through secure channels | POL-002-R14, R15 |
| **Standing** | Derived from payments, disputes and restrictions. | Good standing / grace period / probationary / delinquent | POL-002-R08, R10 |
| **Chargeback / dispute** | A formal payment dispute. | Resolved or unresolved | POL-002-R08 |
| **Account restriction** | Any restriction that affects eligibility. | Type, source policy | POL-002-R08 |
| **Ticket access** | Whether the member can currently use tickets. | Active / suspended (day 31 or later); suspension does not cancel the membership | POL-002-R10, R11 |
| **Hold** | A pause on renewal and its billing. | Type: **notice-related** (a representative initiates it, with a reason the system checks against the notice history); **temporary standard-pathway** (a supervisor authorizes it, the representative can only request it); **standing-related** (applied automatically at renewal processing, a supervisor reviews it, a representative cannot override it). Also: initiated by, reason, date, review status, member to be notified before billing resumes. | POL-001-R07, R08, R10, POL-002-R21, R22 |
| **Hold attempt** | A hold the system blocked, with the reason chosen and the explanation shown. | Evidence (DEC-0015) | DEC-0015 |
| **Refund / account credit** | An authorized amount returned or kept on the account. | Authorization reference, amount, the member's chosen option, consent to credit | POL-002-R17–R19 |
| **Financial approval** | A recorded authorization for a discretionary adjustment. | Approver role and limit (ORG-003-R06) | ORG-003 |
| **Playoff ticket purchase** | A separate purchase commitment. | Not part of the membership schedule | POL-001-R09 |
| **Interaction note** | The representative's documentation. | Evidence source (DOC) | POL-008 |
| **Referral** | A request for a decision. | Type; need; findings; actions taken; unresolved questions; decision requested (ORG-003-R09); expedited flag and any temporary-hold request (POL-008-R04); preferred contact method; submission time (before the interaction closes, POL-008-R02); the follow-up commitment (within 2 business days). What happens after the referral is **not** modeled (DEC-0004). | ORG-003, POL-008 |
| **Specialist request** | A consultation and its response. | The mechanism is undecided | OQ-020 |

## Renewal states (illustrative)

```
Gold/Silver
Current membership active
  → Feb 1: notice issued whatever the standing; if not in good standing, extra information is included (R07)
      delivery: delivered | bounced/failed | unverifiable              (R10)
  → Opt-out period
      → Opted out on time (R05)
      → Late opt-out
           notice delivered    → standard review; billing continues until a supervisor-authorized temporary hold is applied (rep may request it)   (POL-002-R21)
           notice failed/unverifiable → notice-related hold; supervisor review             (POL-002-R22)
  → [Revised notice?] → new 30-day window; no automatic processing before it ends   (R06; OQ-039)
  → Mar 5: standing checked again
      not in good standing → automatic standing-related hold; supervisor reviews; restored standing → eligible for review, billing doesn't restart automatically (R07)
      in good standing     → renewed; deposit or full payment         (POL-002-R02, R03)
Bronze
  Renewal offered → active renewal + deposit or full payment → renewed  (R02, POL-002-R04; window: OQ-005)
```

## Payment timeline for a typical renewing member (illustrative)

| Month | Current season | Next season |
|---|---|---|
| Feb | Installment | Notice (Feb 1) |
| Mar | Installment | **Deposit (Mar 5)** |
| Apr | **Final installment** | — |
| May–Jul | — | Offseason break |
| Aug–Apr | — | Nine installments |

## Time
- Every scenario declares a **simulated date** and season context (DEC-0008).
- Date-dependent rules are evaluated against the simulated date: opt-out deadlines, decision windows, days past due, renewal date.
- **Open:** time zone and cutoff time for deadlines (OQ-001); how days are counted for past-due payments (OQ-032).
