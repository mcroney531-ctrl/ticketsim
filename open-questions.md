# Open questions

Open questions are grouped into **decision sets**: related items decided together, usually alongside the document that will settle them.

**Question types**
- **Specification:** detail needed inside an approved direction.
- **Concern:** a possible inconsistency with an approved rule, or something that strains one. Raised for discussion only. Approved rules don't change until the owner decides.
- **Design:** an instructional or architectural decision not yet made.

**For the prototype** (March 4, bounced notice, DEC-0008), the open items still needed are:
- OQ-002 (what counts as delivery evidence)
- OQ-031 (only what the representative tells the member about the hold)
- DS-5 V-1 to V-3
- OQ-019
- OQ-036

## DS-1 — Renewal calendar and individual schedules
*POL-001, POL-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-001 | Specification | **Calculating the opt-out deadline.** Counting 30 days from February 1 gives March 3, but March 2 in a leap year. Is the leap-year deadline March 2, or does it stay March 3? What are the cutoff time and time zone? Do the 30 days run from issuance or from delivery? Applies to revised-notice windows too (POL-001-R06). | POL-001-R04, R06, R11 | Owner |
| OQ-005 | Concern | **(a) Bronze renewal window.** Bronze requires affirmative renewal, but the calendar gives it no window or deadline. This now also decides when the Bronze deposit is paid (POL-002-R04). **(b)** What does "renewal priority: third" mean for a product without reserved seating? | POL-001-R02, POL-002-R04, ORG-002 | Owner |
| OQ-039 | Specification | **Individual renewal dates.** When a revised notice opens a new 30-day window (POL-001-R06), or a hold is released after review, what is the member's renewal date? How are the deposit date and the August–April installments affected? Does it interact with the March–April relocation period? | POL-001-R06, POL-002-R02 | Owner + GPT |

## DS-2 — Notice delivery and notice-related holds
*POL-001, POL-002 · **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-002 | Specification | **Delivery channels and delivery evidence.** Supervisor review and the hold during review are now decided (P2-8). Still open: which channels notices go through (email, postal mail, the portal); what system record counts as **successful delivery** for each channel; and how mixed results are treated (for example, email bounced but the postal notice was sent). | POL-001-R03, R10, system model | Owner |
| OQ-004 | Specification | **Consent to auto-renew.** When and how is consent captured? Does it carry over between seasons? What happens if no consent is on record? | POL-001-R01 | Owner + GPT |
| OQ-031 | Specification | **Releasing a notice-related hold.** How is the hold released? What revised billing schedule applies? Does the member receive a new notice or decision window after review? For the prototype, only what the representative can say about what happens next is needed. | POL-001-R10, POL-002-R22 | Owner |
| OQ-020 | Design | **Specialist access boundaries.** Working preference (DEC-0008): representatives see routine notice history directly. Still to propose: which discrepancies need Ticketing Operations, for example conflicting delivery records. | PRO-008, system model | Claude (proposal) → Owner |

## DS-3 — Standing, payment schedules and delinquency mechanics
*POL-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-030 | Specification | **Installment mechanics.** Due dates within the month, rounding, and how compressed schedules are calculated. | POL-002-R02, R03, R05 | Owner |
| OQ-032 | Specification | **Retries and suspension.** Notification channels; retry eligibility; how days are counted when more than one payment is missed; how quickly standing and ticket access are restored; how suspension works in the ticketing system. | POL-002-R09–R12 | Owner |
| OQ-035 | Specification | **Standing-related renewal hold.** Who reviews it? Does billing pause, as with the notice-related hold? How is the member told? A representative on a renewal call needs answers to all three. | POL-001-R07, ORG-003 | Owner |
| OQ-038 | Specification | **The standing check at notice issuance.** What does the February 1 check do if the account isn't in good standing? Is the notice still issued? Does it say anything about standing? | POL-001-R07 | Owner |

## DS-4 — Refunds, credits and financial authority
*POL-002, POL-006, ORG-003*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-033 | Specification | **Account credit.** What can it be used for (installments, future memberships, extra tickets, playoff tickets)? Does it expire? What happens to an unused balance? | POL-002-R18, §5.9 | Owner |
| OQ-034 | Concern | **Is a late opt-out refund discretionary?** P2-7 makes the refund after an approved late opt-out "subject to established financial authority limits". P2-9 applies the $500 limit only to *discretionary* adjustments, not to refunds members are entitled to by policy. A late opt-out is approved at a supervisor's discretion, but once approved, the refund follows from policy. If it counts as discretionary, almost every pay-in-full late opt-out after the charge (often more than $500) would go to the **Director**. If not, a supervisor can approve any amount. | POL-002-R20, ORG-003-R06 | Owner |
| OQ-037 | Specification | **The list of standard transactions.** Which routine financial and account actions may representatives perform? | POL-002-R24, ORG-003-R06 | Owner + GPT |
| OQ-042 | Specification | **Hold on a standard late opt-out.** On this pathway, billing continues "unless an authorized hold is applied" (P2-8). Who can authorize that hold, a supervisor only? What do representatives tell a member whose charge is the next day? | POL-002-R21, ORG-003 | Owner |

## DS-5 — Identity verification and who can make requests
*POL-007 · V-1 to V-3 **needed for the prototype** · see `briefs/POL-007-verification-outline.md`*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-007 | Specification | **Channels and who can opt out.** Does email or voicemail count as an opt-out request? Who on an account can opt out? Now covered by V-3 and V-7. | POL-001-R05, POL-007 | Owner |
| OQ-046 | Specification | **POL-007 decision points V-1 to V-7:** access levels, verification factors, authorized users, failed verification, third parties, protecting information, portal verification. | POL-007, PRO-001 | Owner + GPT |

## DS-6 — Products, renewal changes and benefits
*ORG-002, POL-003, POL-004*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-009 | Concern | **Playoff priority.** Does playoff priority depend on renewing for next season? | POL-001-R09, ORG-002 | Owner |
| OQ-010 | Concern | **Renewal changes.** The modification vs. renewal change distinction is approved. Still open: who has authority over renewal changes; whether relocation and upgrades are open only to members who renewed; whether they happen before or after the renewal charge. | ORG-003, POL-003 | Owner |
| OQ-011 | Specification | **Partial opt-out.** If a member renews fewer seats, is that an opt-out or a renewal change? | POL-001-R05, POL-003 | Owner + GPT |
| OQ-043 | Concern | **Silver packages.** Forty-one home games don't divide evenly into 20-game packages. How many packages are there, and do they overlap? | ORG-002 | Owner |
| OQ-044 | Specification | **Bronze selection vs. exchange.** What are the rules for selecting games? How does selecting a game differ from exchanging one? | ORG-002, POL-004 | Owner + GPT |
| OQ-045 | Specification | **Pricing.** Prices by product and seating area. The only figure so far is the illustrative $3,000 example in P2-2. | ORG-002, scenarios | Owner |

## DS-7 — Service standards and timeframes
*POL-008, ORG-003 · **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-019 | Specification | **Review timeframes.** Direction (DEC-0008): separate the initial follow-up, the review timeframe and the final outcome, which may not be predictable. Exact timeframes are not yet decided. | ORG-003-R11, POL-001 §7 | Owner + GPT |

## DS-8 — Simulation and evaluation design
*design/, architecture/*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-022 | Design | **What counts as an attempted action.** Opening a screen, or submitting something the system blocks? | Evidence vocabulary | Claude (proposal) → Owner |
| OQ-027 | Design | **Fairness in text mode.** Behaviors that depend on voice → Not applicable or Insufficient evidence, never Missed. The principle is confirmed (DEC-0011); the classification rules still need writing. | Rubric | Owner + GPT |
| OQ-028 | Design | **Silence and hold.** How does the member persona react to silence? Signposting while on hold is a candidate behavior. | Persona design, behavior map | GPT → Owner |
| OQ-036 | Design | **Enforcing the notice-related hold.** Option 1: the system offers the hold only when delivery failed or can't be verified (**system-enforced**). Option 2: the hold is always available and misuse is evaluated (**evaluated-only**). Real systems often gate actions on record status, but gating removes the chance to assess the pathway judgment. Hybrid option: allow it, and require a reason code checked against delivery status. **Needed for the prototype.** | System model, behavior map | Owner |
| OQ-041 | Design | **Flagging a change in meaning.** POL-001 v0.2.0 now has a "Meaning changed?" column in its revision history. Should every document use it? Who confirms the flag? | CONTRIBUTING | Owner |

## Deferred

| ID | Type | Question | Resolver |
|---|---|---|---|
| OQ-029 | Design | Learner consent, retention and access for voice recordings. | Owner |

## Resolved

| ID | Question | Resolution |
|---|---|---|
| OQ-003 | What good standing means | DEC-0009 (P2-3). Handling details in OQ-035 and OQ-038. |
| OQ-006 | Late opt-outs before or after the charge | DEC-0009 (P2-7) |
| OQ-008 | Notice of price changes | DEC-0009 (P2-10) |
| OQ-012 | Overlapping payment plans / initial payment | DEC-0009 (P2-1, P2-2) |
| OQ-013 | Simulated date | DEC-0008 |
| OQ-014 | Escalation within a session | DEC-0004 |
| OQ-015 | Text or voice | DEC-0007 |
| OQ-016 | Assessment scale | DEC-0005 |
| OQ-017 | Rule classes | DEC-0006 |
| OQ-018 | Authority thresholds | DEC-0009 (P2-9). Standard transaction list in OQ-037. |
| OQ-021 | Issued vs. delivered (R10) | DEC-0010 |
| OQ-023 | Billing during review | DEC-0009 (P2-8). Standard-pathway hold authority in OQ-042. |
| OQ-024 | Pinning the knowledge base version | DEC-0011 (whole knowledge base). Change-in-meaning flag in OQ-041. |
| OQ-025 | Path-dependent applicability | DEC-0011 |
| OQ-026 | Card details by voice | DEC-0009 (P2-5) |
