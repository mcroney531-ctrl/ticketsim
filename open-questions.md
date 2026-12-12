# Open questions

Each item names its type, what it blocks and who resolves it.

**Types**
- **Specification:** detail needed inside an approved direction.
- **Concern:** a possible inconsistency with, or a pressure on, an approved rule. Raised for discussion only. Approved rules stay unchanged until the owner decides.
- **Design:** an instructional or architectural decision that hasn't been made yet.

## POL-001 — Membership Agreements & Renewals (approved at business-rule level, DEC-0002)

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-001 | Specification | **How the opt-out deadline is calculated.** Counting from February 1 exclusive gives March 3 in a non-leap year and March 2 in a leap year. Is the leap-year deadline March 2, or does it stay March 3 (31 days)? What is the cutoff time and time zone? Is the deadline counted from issuance or from delivery? Option for discussion: print a fixed deadline in each notice and treat 30 days as a guaranteed minimum. | POL-001 text, simulation date logic | Owner |
| OQ-002 | Specification | **Notice delivery failures.** What counts as a verified notice: sent, delivered, or opened? What happens to the renewal during a referral review: does it proceed, pause, or stay pending? Who reviews, the Supervisor or Ticketing Operations? Can representatives see the notice history? If a notice is reissued late, does that member get a 30-day window of their own? | POL-001, PRO for renewal review, account data model | Owner + GPT |
| OQ-003 | Specification | **What good standing means.** Is an overdue balance enough to lose it? An unpaid *future* installment on a current-season plan? An account under review? What happens if an account loses good standing between February 1 and March 5? Who tells the member? | POL-001, POL-002 | Owner (pair with POL-002) |
| OQ-004 | Specification | **Recording consent to auto-renew.** When is consent captured: at purchase, in the agreement, or each year? Does it carry over from season to season? What happens if there is no consent on record? | POL-001, account data model | Owner + GPT |
| OQ-005 | Concern | **Bronze renewal timeline.** Bronze renewal must be affirmative, but the approved calendar gives no Bronze renewal window or deadline. Does Bronze follow the February–March dates, or does it need its own window? Separately, what does "renewal priority: third" mean for a product without reserved seating? | POL-001, ORG-002 | Owner |
| OQ-006 | Specification | **Late opt-outs.** A late opt-out before the March 5 charge involves only the commitment. One after the charge involves a refund, which brings in POL-002 and POL-006. Should these be handled differently? What outcomes can the supervisor choose? | POL-001, POL-002, POL-006, PRO | Owner + GPT |
| OQ-007 | Specification | **Opt-out channels and who may submit.** Do email, voicemail, or messages to staff count as opt-out requests, or only the portal and verified representative-assisted requests? Can authorized users opt out, or only the account holder? | POL-001, POL-007 | Owner (pair with POL-007) |
| OQ-008 | Specification | **Price-change notice.** How much advance notice is required? Is the renewal notice itself the advance notice? | POL-001, POL-002 | Owner |
| OQ-009 | Concern | **Playoff priority and renewal.** Playoff tickets are a separate commitment, and playoffs follow the March renewal. Does playoff priority depend on renewing for next season? | POL-001, ORG-002 | Owner |
| OQ-010 | Concern | **Relocation, upgrades and authority.** Relocation and upgrades run March–April, during the regular season. The authority matrix sends "midseason membership modifications" to a supervisor. Do next-season changes made during the renewal window count as midseason modifications? Proposed glossary split for discussion: **modification** (current season) vs **renewal change** (next season). Are these opportunities limited to renewed members? Are they before or after the charge? | ORG-003, POL-003, glossary | Owner |
| OQ-011 | Specification | **Partial opt-out.** For example, a member reduces from 4 seats to 2. Is that an opt-out or a renewal change? | POL-001, POL-003 | Owner + GPT |
| OQ-012 | Concern | **Overlapping payment plans.** A current-season payment plan may still have installments due after March 5, when next season's initial payment is taken. Is the initial payment the full amount or the first installment? How do overlapping plans affect good standing? | POL-001, POL-002 | Owner (pair with POL-002) |

## Cross-cutting

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-013 | Design | **Simulated date.** Every scenario needs a declared simulation date and season, because POL-001 rules depend on the date. | Scenario specification | Claude (proposal) → Owner |
| OQ-014 | Design | ~~How escalation works in a session.~~ **Resolved by DEC-0004:** escalation followed by closing communication with the member is a valid endpoint; no supervisor agents and no case resolution. | — | Resolved |
| OQ-015 | Design | **Text or voice first.** This affects what Communication behaviors can be observed and adds transcription error into the evidence. | Observable behaviors | Owner |
| OQ-016 | Design | **Assessment scale.** Should "Not applicable" (the situation didn't call for the behavior) and "Insufficient evidence" be distinct from "Opportunity to practice" and "Not observed"? The scale in DEC-0001 is unchanged until decided. | Rubric | Owner + GPT |
| OQ-017 | Design | **Rule enforcement classes.** Proposed classes: parameter, deterministic rule, judgment guidance, informational. Deterministic rules would also be tagged *system-enforced* or *evaluated-only*. | Formal policy documents | Owner |
| OQ-018 | Specification | **Authority thresholds.** Placeholder financial thresholds are needed for ORG-003 so that unauthorized commitments can be detected. | ORG-003, critical-error catalog | Owner |
| OQ-019 | Specification | **Review timeframes.** What timeframe do representatives give members for supervisor and director reviews, such as a late opt-out (R08) or an unverified notice (R10)? How is the member told the outcome? DEC-0004 requires learners to communicate expected timelines, so the knowledge base must give them one. | POL-001 §7, ORG-003, Resolution & Closure criteria | Owner + GPT |
| OQ-020 | Design | **Specialist consultation in session.** What form does it take? Options include a structured lookup or request form that returns information written by the scenario, or a short message-style reply. Which information is visible to representatives directly, and which needs a Ticketing Operations specialist? Example: notice delivery history. | Scenario specification, evidence model | Claude (proposal) → Owner |
