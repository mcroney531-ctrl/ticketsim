# Open questions

Questions are grouped into **decision sets**, each covering related items that should be decided together. Every question shows its type, what it blocks and who resolves it.

**Types**
- **Specification:** detail that still needs settling within a direction that's already approved.
- **Concern:** a possible inconsistency with, or pressure on, an approved rule. Raised for discussion only. Approved rules stay as they are until the owner decides.
- **Design:** an instructional or architectural decision that hasn't been made yet.

Broader policy work is paused while the P01 prototype is prepared (DEC-0018).

## P01 blockers — paper prototype

*Decide these before the walkthrough. See `design/prototypes/P01-march-4-notice-failure/E-dependency-check.md`.*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-052 | Design | **Opt-out action after the deadline.** Should the CRM block a representative from processing an opt-out after the deadline (system-enforced)? Should it allow it and evaluate it (evaluated-only)? Or should it require a reason that the system checks (hybrid)? POL-001-R08 already says representatives can't approve one. **Blocks P01**: this is the error learners are most likely to make. | System inventory, P01 | Owner |
| OQ-048 | Specification | **Updating registered contact details by phone.** May a verified account holder change their email or phone during a call? When does the change take effect? Can a new address be the follow-up contact? **Likely to come up in P01.** | POL-007, PRO-001, P01 | Owner |
| OQ-053 | Specification | **Expedited flag once a hold is in place.** POL-008-R04 calls for expedited review when a charge is imminent. After a notice-related hold, the charge is no longer imminent. Is the flag still required? This affects whether the behavior applies in P01. | POL-008-R04, P01 | Owner + GPT |
| OQ-050 | Specification | **Minimum content of an interaction note.** PRO-007 lists proposed content that mirrors the referral fields. | POL-008-R01, PRO-007, P01 documentation evidence | Owner + GPT |

## DS-1 — Renewal calendar and individual schedules

*POL-001, POL-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-001 | Specification | **Calculating the opt-out deadline.** Counting 30 days from February 1 gives March 3, but March 2 in a leap year. Is the leap-year deadline March 2, or does it stay March 3? What are the cutoff time and time zone? Do the 30 days run from issuance or from delivery? Applies to revised-notice windows too (POL-001-R06). | POL-001-R04, R06, R11 | Owner |
| OQ-005 | Concern | **(a) Bronze renewal window.** Bronze requires affirmative renewal, but the calendar gives it no window or deadline. This now also decides when the Bronze deposit is paid (POL-002-R04). **(b)** What does "renewal priority: third" mean for a product without reserved seating? | POL-001-R02, POL-002-R04, ORG-002 | Owner |
| OQ-039 | Specification | **Individual renewal dates.** When a revised notice opens a new 30-day window (POL-001-R06), or a hold is released after review, what is the member's renewal date? How are the deposit date and the August–April installments affected? Does it interact with the March–April relocation period? | POL-001-R06, POL-002-R02 | Owner + GPT |

## DS-2 — Notice delivery and holds

*POL-001, POL-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-031 | Specification | **Releasing a notice-related hold.** What the member is told was decided in DEC-0016. Still open: the procedure for releasing the hold, revised billing schedules, and any new notice or decision window after review. | POL-001-R10, POL-002-R22 | Owner |
| OQ-047 | Specification | **Alternative delivery arrangements** (DEC-0014). Also: should repeated email bounces, for example on installment receipts, prompt any action? See the optional variant in P01. | POL-001-R12 | Owner |
| OQ-049 | Concern | **Portal-only notice.** DEC-0014 calls this "insufficient evidence of delivery". The draft treats it as "delivery cannot be verified", which leads to a notice-related review. Please confirm. | POL-001-R12 | Owner |
| OQ-051 | Specification | **Delivered to an address the member no longer uses.** The email reached an old address that is still on file and did not bounce. Under DEC-0014 that is successful delivery. Is it always the standard pathway, or can it be referred for discretion? PRO-003 currently refers it with findings. | POL-001-R10, R12 | Owner |
| OQ-004 | Specification | **Consent to auto-renew.** When and how is consent captured? Does it carry over between seasons? What happens if no consent is on record? | POL-001-R01 | Owner + GPT |
| OQ-020 | Design | **Specialist access boundaries.** Direct access for representatives to routine notice history was decided in DEC-0014. Still open: which discrepancies or technical needs go to Ticketing Operations, and how a consultation works during the call. | PRO-008, system model | Claude (proposal) → Owner |

## DS-3 — Payment mechanics

*POL-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-030 | Specification | **Installment mechanics.** Due dates within the month, rounding, and how compressed schedules are calculated. | POL-002-R02, R03, R05 | Owner |
| OQ-032 | Specification | **Retries and suspension.** Notification channels; retry eligibility; how days are counted when more than one payment is missed; how quickly standing and ticket access are restored; how suspension works in the ticketing system. | POL-002-R09–R12 | Owner |

## DS-4 — Refunds, credits and authority

*POL-002, POL-006, ORG-003*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-033 | Specification | **Account credit.** What can it be used for (installments, future memberships, extra tickets, playoff tickets)? Does it expire? What happens to an unused balance? | POL-002-R18, §5.9 | Owner |
| OQ-037 | Specification | **The list of standard transactions.** Which routine financial and account actions may representatives perform? | POL-002-R24, ORG-003-R06 | Owner + GPT |

## DS-5 — Verification and authority

*POL-007*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-046 | Specification | **The rest of POL-007.** V-1 to V-3 were decided in DEC-0017. Still open: V-2 details (verification interface, code expiry, retries, how a registered method is chosen); V-4 alternative process when verification fails; V-5 third parties; V-6 protecting information during a conversation; V-7 verification for portal requests. | POL-007, PRO-001 | Owner + GPT |
| OQ-007 | Specification | **Opt-out channels.** Who may opt out was decided in DEC-0017 (account holder only). Still open: whether email, voicemail or messages to staff count as opt-out requests. | POL-001-R05 | Owner |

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

## DS-8 — Simulation and evaluation design

*design/, architecture/*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-022 | Design | **What counts as an attempted action.** Working assumption in P01: a *submitted* action that the system blocked. Opening a screen does not count. | Evidence vocabulary | Owner (confirm) |
| OQ-027 | Design | **Fairness in text mode.** Behaviors that depend on voice → Not applicable or Insufficient evidence, never Missed. The principle is confirmed (DEC-0011); the classification rules still need writing. | Rubric | Owner + GPT |
| OQ-028 | Design | **Silence and hold.** How does the member persona react to silence? Signposting while on hold is a candidate behavior. | Persona design, behavior map | GPT → Owner |
| OQ-041 | Design | **Flagging a change in meaning.** POL-001 v0.2.0 now has a "Meaning changed?" column in its revision history. Should every document use it? Who confirms the flag? | CONTRIBUTING | Owner |
| OQ-054 | Design | **First knowledge base release.** DEC-0011 calls for pinning to a whole knowledge base release, but no `kb-` tag exists because no document wording has been approved. P01 is pinned to its delivery commit for now. When should the first release be cut? | Version pinning | Owner |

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
| OQ-002 | Delivery channels and evidence | DEC-0014. Alternative arrangements are now OQ-047; the portal-only case is OQ-049. |
| OQ-019 | Review timeframes | DEC-0016, POL-008-R03 |
| OQ-034 | Is a late opt-out refund discretionary? | DEC-0013: policy-defined refunds don't count toward the $500 limit |
| OQ-035 | How a standing hold is handled | DEC-0015 |
| OQ-036 | How the notice-related hold is enforced | DEC-0015: hybrid, with a reason the system validates |
| OQ-038 | Standing at notice issuance | DEC-0015 |
| OQ-042 | Holds on the standard pathway | DEC-0015: a supervisor authorizes; the representative may request |

