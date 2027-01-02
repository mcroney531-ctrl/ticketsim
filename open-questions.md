# Open questions

Questions are grouped into **decision sets**, each covering related items that should be decided together. Every question shows its type, what it blocks and who resolves it.

**Types**
- **Specification:** detail that still needs settling within a direction that's already approved.
- **Concern:** a possible inconsistency with, or pressure on, an approved rule. Raised for discussion only. Approved rules stay as they are until the owner decides.
- **Design:** an instructional or architectural decision that hasn't been made yet.

P01 design validation is complete (DEC-0031), and the pause on broader policy work in DEC-0018 has ended.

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
| OQ-031 | Specification | **Releasing a notice-related hold.** What the member is told was decided in DEC-0016. Still open: the procedure for releasing the hold, revised billing schedules, and any new notice or decision window after review. What representatives may say if asked about a denial is set in DEC-0026 §6. | POL-001-R10, POL-002-R22 | Owner |
| OQ-047 | Specification | **Alternative delivery arrangements** (DEC-0014). Also: should repeated email bounces, for example on installment receipts, prompt any action? See the optional variant in P01. | POL-001-R12 | Owner |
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
| OQ-046 | Specification | **The rest of POL-007.** V-1 to V-3: DEC-0017. V-4 principle and V-6: DEC-0054. Still open: V-2 details (interface, code expiry, retries); V-4 detailed assistance procedure and available alternative methods; V-5 third parties; V-7 portal verification. | POL-007, PRO-001 | Owner + GPT |
| OQ-055 | Specification | **Changes to registered verification methods.** Is a verification method changed when the email is updated (DEC-0020)? Can the new address receive verification codes? This is a separate security decision. Interim (DEC-0026 §4): updating the contact email does not change verification methods. | POL-007-R09, SER-07 | Owner |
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

## DS-14 — Coaching
*`design/reviews/coaching-consistency-review.md` §2*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-097 | Design | K-1 to K-5: recap revealing findings; a learner who won't engage; reflection as evidence of need; insufficient and indeterminate outcomes; revealing undiscovered facts | Worked examples | Owner + GPT |
| OQ-098 | Design | K-6 and K-7: coached retry as independent evidence; practice modes vs. practice opportunities | P02 planning | Owner + GPT |
| OQ-099 | Concern | K-8: source of the SEDA framework | Traceability | Owner |

## DS-8 — Simulation and evaluation design

*design/, architecture/*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-027 | Design | **Fairness in text mode.** Behaviors that depend on voice → Not applicable or Insufficient evidence, never Missed. The principle is confirmed (DEC-0011); the classification rules still need writing. | Rubric | Owner + GPT |
| OQ-041 | Design | **Flagging a change in meaning.** POL-001 v0.2.0 now has a "Meaning changed?" column in its revision history. Should every document use it? Who confirms the flag? | CONTRIBUTING | Owner |
| OQ-054 | Design | **First knowledge base release.** DEC-0011 calls for pinning to a whole knowledge base release, but no `kb-` tag exists because no document wording has been approved. P01 is pinned to its delivery commit for now. When should the first release be cut? | Version pinning | Owner |

## Deferred

| ID | Type | Question | Resolver |
|---|---|---|---|
| OQ-070 | Design | How specific system messages are. Deferred to system interaction design (DEC-0040). Principle: authentic safeguards, not deliberately vague; specificity is accounted for in assessment. | Owner + GPT |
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
| OQ-022 | Attempted actions | DEC-0024: exploration, attempted and completed actions; recovering from errors |
| OQ-028 | Silence and signposting | DEC-0025: simulated member guideline, not scored |
| OQ-048 | Updating email addresses by phone | DEC-0020. Verification methods are now OQ-055. |
| OQ-049 | Portal-only notice | DEC-0023 (clarification) |
| OQ-050 | Minimum documentation | DEC-0022 |
| OQ-052 | System enforcement of late opt-outs | DEC-0019 (hybrid) |
| OQ-053 | Expedited flag after a hold | DEC-0021 |
| OQ-056 | COM-01 vs COM-02 | DEC-0035: acknowledgment is COM-02; COM-01 is Clarifies and Responds |
| OQ-057 | Closing structure vs RC | DEC-0035: four-part standard kept, five RC behaviors kept, RC-03 expanded |
| OQ-058 | Verification recognition | DEC-0035: JUD-03 revised |
| OQ-059 | COM-03 vs RC-03 | DEC-0035 |
| OQ-060 | Referral attribution | DEC-0035: EXE-02 content, EXE-03 initiation |
| OQ-061 | P01 D v2 | DEC-0035: prospective D2 created; D is the baseline |
| OQ-062 | Task-fulfillment scheme | DEC-0035: per requirement; four classes; blockers separate |
| OQ-063 | Premature assurances | DEC-0037: assessed against the state when made; not automatically critical or missed |
| OQ-064 | JUD-03 aspects | DEC-0037: three aspects, assessed separately; principle applies to all multifaceted behaviors |
| OQ-065 | RES-01 observability | DEC-0037: scenario design, not narration; P02 priority (DES-PORT PC-1) |
| OQ-066 | Downstream consequences | DEC-0039: originating shortfall + unfulfilled task + linked finding; DEC-0011 example amended |
| OQ-067 | No-recovery category | DEC-0039: five descriptors, not mutually exclusive; initiation recorded separately from completeness |
| OQ-068 | System block as prompt | DEC-0039: can start a prompted recovery; record source, specificity and what the learner did independently afterward |
| OQ-069 | Authoritative sources | DEC-0039: default mapping for each claim |
| OQ-071 | Unsupported assumption attribution | DEC-0042 |
| OQ-072 | Wrong-pathway attribution | DEC-0042 |
| OQ-073 | Unauthorized promises | DEC-0043 §3 |
| OQ-074 | Inaccurate information | DEC-0043 §4 |
| OQ-075 | DIS-03 example and consent | DEC-0043 §5 |
| OQ-076 | RC-02 boundary | DEC-0043 §6 |
| OQ-077 | Undetermined origin | DEC-0043 §2 |
| OQ-080 | Are J-A and J-B universal? | DEC-0046: yes |
| OQ-081 | Draft wording and unwritten references in P01-KB-2 | DEC-0046: prototype use only, with the safeguard |
| OQ-082 | "Cancel" vs. opt-out | DEC-0047: clarification added to POL-001 §2; released in P01-KB-3 |
| OQ-078 | P01 judgment calls J-1 to J-20 | DEC-0048 (J-8 residual is in OQ-083) |
| OQ-079 | P01 inconsistencies F-4, F-5 | DEC-0048 |
| OQ-083 | Layer 3 classification findings | DEC-0049 |
| OQ-084 | Layer 3 evidence and traceability findings | DEC-0049 |
| OQ-085 | Layer 3 findings N-1 to N-5 | DEC-0050 |
| OQ-086 | Layer 3 observations M-1, M-2 | DEC-0051 |
| OQ-087 | CRM capability gaps | DEC-0053 |
| OQ-088 | Rule boundaries and wording | DEC-0053 |
| OQ-089 | Confirmations | DEC-0053 |
| OQ-090 | POL-007 §4.4 and no-separate-consent wording | DEC-0054 |
| OQ-091 | Escalation when unverified; deadline wording | DEC-0054 |
| OQ-092 | Task fulfillment for after-call completion | DEC-0055 |
| OQ-093 | Failure to intervene on volunteered information | DEC-0055 (CE-06 extended) |
| OQ-094 | Repeating sensitive information aloud | DEC-0056 (CE-06) |
| OQ-095 | Coaching design questions 1 to 18 | DEC-0057 (remaining parts in OQ-097) |
| OQ-096 | T-1 and T-2 | DEC-0057 §16 resolves T-2; T-1 waits for P02 |
