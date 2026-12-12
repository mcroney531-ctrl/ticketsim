# Open questions

Questions are grouped into **decision sets**: related questions decided together, usually alongside the document that settles them. Each question names its type, what it blocks and who resolves it.

**Types**
- **Specification:** detail needed inside an approved direction.
- **Concern:** a possible inconsistency with, or a pressure on, an approved rule. Raised for discussion only. Approved rules stay unchanged until the owner decides.
- **Design:** an instructional or architectural decision that hasn't been made yet.

**Prototype readiness:** the March 4 bounced-notice prototype (DEC-0008) needs DS-2, the pre-charge part of DS-4, basic POL-007 verification (DS-5) and DS-7.

## DS-1 — Renewal calendar mechanics

*POL-001 · resolves with the POL-001 specification*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-001 | Specification | **How the opt-out deadline is calculated.** Counting from February 1 exclusive gives March 3 in a non-leap year and March 2 in a leap year. Is the leap-year deadline March 2, or does it stay March 3 (31 days)? What is the cutoff time and time zone? Is the deadline counted from issuance or from delivery? Option for discussion: print a fixed deadline in each notice and treat 30 days as a guaranteed minimum. | POL-001 text, simulation date logic | Owner |
| OQ-005 | Concern | **Bronze renewal timeline.** (a) Bronze renewal must be affirmative, but the approved calendar gives no Bronze renewal window or deadline. Does Bronze follow the February–March dates, or does it need its own window? (b) Separately, what does "renewal priority: third" mean for a product without reserved seating? | POL-001, ORG-002 | Owner |
| OQ-008 | Specification | **Price-change notice.** How much advance notice is required? Is the renewal notice itself the advance notice? | POL-001, POL-002 | Owner |

## DS-2 — Renewal notices, consent and review status

*POL-001, POL-002 · **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-021 | Concern | **Issued vs. delivered (approved rule wording).** POL-001-R10 applies when "issuance" of the notice "cannot be verified." A notice that **bounced** was issued but not delivered. Read literally, R10 may not cover the prototype case. Did the owner intend *issued*, *delivered* or *received*? This touches the meaning of an approved rule, so it needs an owner decision. | POL-001-R10, prototype | Owner |
| OQ-002 | Specification | **Notice delivery failures.** What counts as a verified notice: sent, delivered, or opened? What happens to the renewal during a referral review: does it proceed, pause, or stay pending? Who reviews, the Supervisor or Ticketing Operations? Can representatives see the notice history? If a notice is reissued late, does that member get a 30-day window of their own? | POL-001, PRO for renewal review, account data model | Owner + GPT |
| OQ-023 | Specification | **Billing while under review.** If a renewal is under late opt-out review (R08) or referred for an unverified notice (R10), does the March 5 initial payment still process? The member on March 4 will ask "Will I be charged tomorrow?" The representative needs a source for the answer. | POL-001, POL-002, prototype | Owner |
| OQ-004 | Specification | **Recording consent to auto-renew.** When is consent captured: at purchase, in the agreement, or each year? Does it carry over from season to season? What happens if there is no consent on record? | POL-001, account data model | Owner + GPT |
| OQ-020 | Design | **Specialist consultation in session.** What form does it take? Options include a structured lookup or request form that returns information written by the scenario, or a short message-style reply. Which information is visible to representatives directly, and which needs a Ticketing Operations specialist? Example: notice delivery history. | Scenario specification, evidence model Working preference (DEC-0008): representatives see routine notice history directly; specialists handle information and discrepancies outside the representative's access or expertise. | Claude (proposal) → Owner |

## DS-3 — Financial standing and payment structure

*POL-002 · see briefs/POL-002-framing.md*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-003 | Specification | **What good standing means.** Is an overdue balance enough to lose it? An unpaid *future* installment on a current-season plan? An account under review? What happens if an account loses good standing between February 1 and March 5? Who tells the member? | POL-001, POL-002 | Owner (pair with POL-002) |
| OQ-012 | Concern | **Overlapping payment plans.** A current-season payment plan may still have installments due after March 5, when next season's initial payment is taken. Is the initial payment the full amount or the first installment? How do overlapping plans affect good standing? | POL-001, POL-002 | Owner (pair with POL-002) |
| OQ-026 | Specification | **Payment card details by voice.** Does a representative take card numbers verbally, or route the member to a secure channel such as the portal or a secure payment line? Routing is realistic for real card-handling practice, and it keeps learners from reading out payment data. | POL-002, POL-007, system model | Owner |

## DS-4 — Late opt-outs, refunds and financial authority

*POL-002, POL-006, ORG-003 · pre-charge branch **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-006 | Specification | **Late opt-outs.** A late opt-out before the March 5 charge involves only the commitment. One after the charge involves a refund, which brings in POL-002 and POL-006. Should these be handled differently? What outcomes can the supervisor choose? | POL-001, POL-002, POL-006, PRO | Owner + GPT |
| OQ-018 | Specification | **Authority thresholds.** Placeholder financial thresholds are needed for ORG-003 so that unauthorized commitments can be detected. | ORG-003, critical-error catalog | Owner |

## DS-5 — Who can request, and through which channels

*POL-007 · basic verification **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-007 | Specification | **Opt-out channels and who may submit.** Do email, voicemail, or messages to staff count as opt-out requests, or only the portal and verified representative-assisted requests? Can authorized users opt out, or only the account holder? | POL-001, POL-007 | Owner (pair with POL-007) |

## DS-6 — Renewal changes and product benefits

*POL-003, ORG-002*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-009 | Concern | **Playoff priority and renewal.** Playoff tickets are a separate commitment, and playoffs follow the March renewal. Does playoff priority depend on renewing for next season? | POL-001, ORG-002 | Owner |
| OQ-010 | Concern | **Relocation, upgrades and authority.** Relocation and upgrades run March–April, during the regular season. The authority matrix sends "midseason membership modifications" to a supervisor. Do next-season changes made during the renewal window count as midseason modifications? Proposed glossary split for discussion: **modification** (current season) vs **renewal change** (next season). Are these opportunities limited to renewed members? Are they before or after the charge? | ORG-003, POL-003, glossary | Owner |
| OQ-011 | Specification | **Partial opt-out.** For example, a member reduces from 4 seats to 2. Is that an opt-out or a renewal change? | POL-001, POL-003 | Owner + GPT |

## DS-7 — Service standards and timeframes

*POL-008, ORG-003 · **needed for the prototype***

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-019 | Specification | **Review timeframes.** What timeframe do representatives give members for supervisor and director reviews, such as a late opt-out (R08) or an unverified notice (R10)? How is the member told the outcome? DEC-0004 requires learners to communicate expected timelines, so the knowledge base must give them one. | POL-001 §7, ORG-003, Resolution & Closure criteria | Owner + GPT |

## DS-8 — Simulation and evaluation design (designer-facing)

*design/, architecture/*

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-022 | Design | **What counts as an attempted action?** Options: opening a transaction screen; submitting a transaction that the system blocks; or both, recorded separately. This matters for hybrid enforcement evidence (DEC-0006). | Evidence vocabulary, system model | Claude (proposal) → Owner |
| OQ-024 | Design | **How to pin the knowledge base version.** Proposal: scenarios and sessions pin to a **whole knowledge base release** (git tag such as `kb-2027.1`), not to individual document versions, because one scenario cites many documents. When a rule changes, the author records whether its *meaning* changed, and that triggers the dependency review in DEC-0006 whatever the version number says. | Scenario specification, CONTRIBUTING | Owner |
| OQ-025 | Design | **Applicability depends on the path taken.** When several approaches are valid, whether a behavior applies can depend on which one the learner chose. For example, "processes opt-out" doesn't apply on the escalation path. Proposal: each scenario specification lists its valid paths and the behaviors that apply on each. The evaluator first identifies the path, then classifies the behaviors. | Scenario specification, evaluation design | Claude (proposal) → Owner + GPT |
| OQ-027 | Design | **Fairness of the text alternative.** In text mode, some voice-dependent communication behaviors can't be observed. They should be classified as *Not applicable* or *Insufficient evidence*, never as missed, and the evaluator must know which mode was used. | Rubric, accessibility | Owner + GPT |
| OQ-028 | Design | **Silence and hold in voice.** Using systems while on a call creates silences. How does the simulated member react to silence? Is signposting a candidate observable behavior under Communication, for example "let me check your notice history" or asking before placing someone on hold? The competency framework would not change. | Member persona design, behavior map | GPT → Owner |

## Deferred

| ID | Type | Question | Blocks | Resolver |
|---|---|---|---|---|
| OQ-029 | Design (deferred) | **Learner voice recordings.** Learner consent, retention and access for audio recordings. Deferred until hosting and evaluation design. | Later | Owner |

## Resolved

| ID | Question | Resolution |
|---|---|---|
| OQ-013 | Simulated date | DEC-0008: every scenario declares its simulated date and season context. |
| OQ-014 | How escalation works in a session | DEC-0004: escalation followed by closing communication with the member is a valid endpoint. |
| OQ-015 | Text or voice first | DEC-0007: voice is the primary modality. |
| OQ-016 | Assessment scale | DEC-0005: five internal classifications, with separate presentation to learners. |
| OQ-017 | Rule enforcement classes | DEC-0006: rule classes plus three system enforcement categories. |
