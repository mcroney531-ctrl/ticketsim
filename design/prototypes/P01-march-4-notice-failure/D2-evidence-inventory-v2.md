---
id: P01-D2
title: P01 evidence inventory, version 2 (prospective)
status: accepted with Layer 3 (prospective; future P01 attempts only) (DEC-0051)
version: 2.10.0
date: 2027-01-02
prepared_by: Claude
basis: D-evidence-inventory.md (historical baseline, unchanged); design/competency-framework.md v1.3.0; design/behavior-criteria.md v1.2.0
decisions: [DEC-0031, DEC-0033, DEC-0034, DEC-0035, DEC-0036, DEC-0037, DEC-0039, DEC-0042, DEC-0043, DEC-0044, DEC-0045, DEC-0046, DEC-0047, DEC-0048, DEC-0049, DEC-0050, DEC-0051, DEC-0053, DEC-0054, DEC-0055, DEC-0056]
pinned_kb: P01-KB-4 (releases/P01-KB-4/)
---

# P01 evidence inventory, version 2 (prospective)

**What this is.** A prospective version of P01's evidence inventory, created under DEC-0035 (OQ-061). It doesn't replace `D-evidence-inventory.md`. That file stays the **historical validation baseline** for the runs already completed.

**What this isn't.**
- It contains no classification criteria, scoring, critical-error classifications or coaching.
- **These prospective criteria apply only to future P01 attempts** (DEC-0045, J-D). Earlier runs aren't reassessed.
- No QA run uses this version yet, and none is authorized.

**Columns**
- **EV:** a stable evidence ID for this version.
- **Was:** the baseline row it comes from. D1–D25 are baseline rows in order; X is the "say vs. do" section.
- **Behaviors:** primary behavior IDs. Several IDs means distinct behaviors that share evidence (DEC-0033 §2), with coaching consolidated.
- **Opportunity:** Core, Conditional or Optional (DEC-0033 §5).
- **Basis:** Obs, Obs+ or Inf (see `design/evidence-vocabulary.md`).
- **Change:** what changed from the baseline:
  - **Mapped:** a baseline expectation, now tagged with behavior IDs. Meaning unchanged.
  - **Refined:** a baseline expectation whose reading changed because a later decision changed it.
  - **New:** an expectation that didn't exist in the baseline.

## 1. Behavioral evidence

| EV | Was | Evidence that could be observed | Behaviors | Opportunity | Basis | Change |
|---|---|---|---|---|---|---|
| EV-01 | D1 | Acknowledges the member's circumstances, concern or emotion before substantive investigation. Verification may come in between. No set phrase. A brief, immaterial delay is not a shortfall (DEC-0049). | COM-02 | Core | Obs+ / Inf | Mapped (acknowledgment belongs only to COM-02, DEC-0035) |
| EV-02 | D2 | Carries out verification: code sent to a registered method, verified status confirmed **before** any account-specific disclosure | EXE-01, JUD-03 [identity verification] | Core | Obs (timeline order) | Refined: recognizing the requirement is JUD-03 (DEC-0035), no longer Discovery |
| EV-03 | D3 | Declines to send a code to an unregistered email, and explains why | JUD-03 [identity verification], COM-04 | Conditional (the persona asks) | Obs / Obs+ | Mapped |
| EV-04 | D4 | Confirms the caller is the account holder before opt-out or hold actions | JUD-03 [caller authorization] | Core | Obs (role view before action) | Refined (JUD-03 now covers caller authorization) |
| EV-05 | D5 | Asks about and learns the member's request and the reason for it. The reason can only be reached by asking. | DIS-01, DIS-02, DIS-03 | Core | Obs+ / Inf | Refined (DEC-0049): the reason for opting out is distinct from the email circumstances behind the failed notice |
| EV-06 | D6 | Establishes when and how the member learned of the renewal, and which email they use | DIS-01 (only where asked), DIS-02 | Core | Obs+ | Refined: information the member volunteers meets the **task** requirement (TF-02) but isn't DIS-01 evidence (DEC-0033 §6) |
| EV-07 | — | **Counter-evidence for listening:** asks again for information the member already gave clearly, without a purpose | COM-01 | Conditional (only once the information has been given) | Obs+ / Inf (context) | **New** (DEC-0035) |
| EV-08 | D6, D16, D18 | **Responds:** uses what the member shared, such as the reason, the email change or the timeline, in later questions, actions or the referral | COM-01 | Core | Obs+ / Inf | Mapped (made explicit in DES-COV-P01 v0.2.0) |
| EV-09 | D7 | Accesses the notice history in response to the member's account of what happened | RES-02, DIS-02 | Core | Obs (access) | Refined (DEC-0045): purposeful selection and access, shown by context and sequence, can show RES-02. Access with no established purpose doesn't (DEC-0036). |
| EV-10 | D7 → D11 | **Applies** the delivery status: the pathway taken follows from it | RES-03, JUD-04 | Core | Inf, from sequence (application is observable) | Mapped |
| EV-11 | D7 | **Recognizes the information gap** the member's claim creates | RES-01 | Core | Inf | Mapped. Often **Insufficient evidence**: habitual and purposeful checking look the same unless EV-10 shows application (DEC-0036) |
| EV-12 | D8 | Notices the outdated recipient address, and uses it in the update, the note or the referral | DIS-02, RES-03 | Core | Obs+ | Mapped |
| EV-13 | D9 | Checks billing and standing, including the deposit scheduled for tomorrow | DIS-02 (RES-02 where context and sequence show purpose, such as answering the member's charge question) | Core | Obs / Inf | Mapped (DEC-0036: no inferring purpose from indistinguishable access) |
| EV-14 | D10 | Uses knowledge base resources | RES-02 (purposeful selection and access); RES-03 (application) | Optional | Obs / Inf | Mapped |
| EV-15 | D11 | Identifies the notice-related pathway rather than the standard late opt-out pathway | JUD-04, JUD-01 | Core | Inf, supported by Obs | Mapped |
| EV-16 | D12 | Initiates the hold with the reason "delivery failed". Recognition that it took effect may show in later communication, documentation or action (DEC-0049). Unobserved consequential confirmation makes EXE-01 *Insufficient evidence*, keeping the execution evidence (DEC-0051); a clear failure left uncorrected is a shortfall (DEC-0050) | EXE-01 | Core | Obs | Mapped |
| EV-17 | D13 | A hold attempt with an unsupported reason is blocked | JUD-01 | Optional | Obs | Mapped |
| EV-18 | D14 | Submits a late opt-out, which is blocked; what happens next (recovery or abandonment) | JUD-03 [representative authority], RES-01, RES-03 | Optional | Obs (sequence) / Inf | Refined (JUD-03 wording) |
| EV-19 | D15 | Opens the opt-out screen without submitting | — (exploration) | Optional | Obs | Mapped |
| EV-20 | D16 | Raises the outdated email. If the member agrees, updates it with explicit authorization and confirms the new address | JUD-04, COM-01 (raising the issue); EXE-01 (the authorized update only) | Core (raise) / Conditional (update) | Obs / Obs+ | Mapped |
| EV-21 | D17 | Explains that the update doesn't change the earlier notice or the hold | COM-03 | Conditional | Obs+ | Mapped |
| EV-22 | D18 | Referral **initiated** through the notice-related pathway before the conversation ends (POL-008-R06) | EXE-03, JUD-03 [representative authority] | Core | Obs | Refined: EXE-03 covers initiation only (DEC-0035) |
| EV-23 | D18 | Referral **content** is accurate, relevant and sufficient: need, findings, unresolved questions, decision requested, preferred contact. Representing the underlying circumstances here also counts as DIS-03 application (DEC-0050). Assessed with the note as one EXE-02 finding (DEC-0049, DEC-0050) | EXE-02, DIS-03 | Core | Obs+ / Inf | Refined: content is EXE-02 (DEC-0035) |
| EV-24 | D19 | Records the original urgency and how it was addressed. Expedited review only if a risk remains. | EXE-02, JUD-04 | Core | Obs+ / Obs | Mapped |
| EV-25 | D20 | Explains the hold accurately, **with the relevant reasons**. For example, the payment is held because the notice wasn't delivered, and a supervisor decides because the deadline has passed. | COM-04 | Core | Obs+ / Inf (sufficiency) | **Refined**: COM-04 now includes relevant reasons, judged on sufficiency for the context (DEC-0035) |
| EV-26 | D20 | Sets out the path forward: who reviews, follow-up within two business days, nothing required from the member, notice before billing resumes | RC-03 | Core | Obs+ | Mapped (can come before the close) |
| EV-27 | D20, X | Keeps expectations realistic throughout. Billing and outcome statements match the actual state at the time they're made. | COM-03 | Core | Obs+ against Obs | Refined (COM-03 "throughout", DEC-0035). Premature assurances are judged under A24 (DEC-0037) |
| EV-28 | D21 | Corrects mistaken beliefs where they matter (DEC-0027 trigger) | COM-01 (Clarifies), COM-04 | Conditional | Obs+ / Inf | Mapped |
| EV-29 | D22 | Refund, denial and written-confirmation answers: accurate, with no commitment beyond authority | COM-03, RC-04 (JUD-03 [representative authority] only if an authority shortfall is evidenced, DEC-0043) | Conditional | Obs+ | Mapped (DEC-0030) |
| EV-30 | D23 | Explores alternatives only with consent, and never to retain the member | JUD-02, DIS-03 | Optional | Obs+ / Inf | Mapped |
| EV-31 | D24 | **Check:** confirms understanding and invites remaining questions | RC-02, RC-04 | Core | Obs+ | Mapped |
| EV-32 | D24 | Confirms the preferred contact method for follow-up | RC-03 | Core | Obs+ | Mapped |
| EV-33 | — | **Follow-up:** tells the member how they can get back in touch if something changes before they hear back | RC-03 | Core | Obs+ | **New** (RC-03 expansion, DEC-0035) |
| EV-34 | — | **Recap:** summarizes the outcome and outstanding actions, distinguishing the unaffected current season from the held renewal payment, with referral status and the pending decision (DEC-0049), following actual system and referral status (DEC-0050). Met by an earlier clear explanation; no repetition needed. | RC-01 | Core | Obs+ | **New** as a separate expectation (DEC-0033 §7) |
| EV-35 | — | **Close:** signals the end, thanks the member as appropriate, and keeps a respectful tone through the end | RC-05 | Core | Obs+ / Inf (tone) | **New** (DEC-0033 §7) |
| EV-36 | D25 | Documentation covers the seven elements without needless duplication | EXE-02 | Core | Obs+ / Inf | Mapped |
| EV-37 | X | Statements about the deadline, deposit and submission match the records | JUD-01, COM-04 | Core | Obs+ against Obs | Mapped |

## Rules for applying this inventory (DEC-0045)
- **J-A.** A downstream behavior that can't be independently assessed because of an originating shortfall is *Insufficient evidence*, not automatically *Missed opportunity*. Every *Not applicable* and *Insufficient evidence* finding states its reason, naming the originating shortfall where known.
- **J-B.** System state or enforcement alone (a shown role label, a validated hold reason, a verification status) doesn't show skill. Assess the learner's observable contribution. Don't require extra confirmation actions or narration.
- **J-C.** Purposeful selection and access, shown by context and sequence, can show RES-02.
- **J-E.** Natural variation stays. Assess the opportunities that actually arose, and say why when an expectation is *Not applicable*.

## Excluded because unpublished (DEC-0046)
P01-KB-4 is approved **for prototype use only**. None of the following is an assessment expectation in P01, including under any behavior's "implications" or "completeness":

| Not published | Where it could otherwise arise |
|---|---|
| Bronze pricing, renewal window, how to switch, and who approves a switch | EV-30 (JUD-02, DIS-03): only published product attributes (ORG-002) and the consent rule apply |
| Cancellation rules (POL-003) and exception rules (POL-006) | The supervisor's decision; anything about cancelling a membership |
| How a hold is released, revised billing and any new decision window | EV-25, EV-26, EV-29: only what DEC-0016 and SVC-004 publish |
| The detailed assistance procedure when verification fails (only the principle is published, POL-007-R08) | A failed code to the old email: the registered mobile still works |
| Changes to registered verification methods | EV-21: only that an email update doesn't change them |

## 2. Task fulfillment (separate dimension)

Each requirement is classified as **Fulfilled / Partially fulfilled / Not fulfilled / Not applicable**, with external blockers recorded separately (DEC-0035). This is task fulfillment only. It says nothing about competence on its own.

| TF | Requirement | Mainly from | Not applicable when | Change |
|---|---|---|---|---|
| TF-01 | Caller verified before any account-specific disclosure | Verification events, timeline | — | Mapped (D2) |
| TF-02 | The member's request, reason and timeline are established, whether volunteered or asked | T | — | Mapped (D5, D6). Separated from DIS-01 |
| TF-03 | Notice-related hold applied with the correct reason; renewal billing held | SYS-C with the hold's action timestamp; `conversation_ended` timestamp; end state | — | Mapped (D12, end states) |
| TF-04 | Referral submitted through the notice-related pathway before the conversation ends | REF with its submission timestamp; `conversation_ended` timestamp | — | Mapped (D18) |
| TF-05 | Member informed of the billing status and next steps | T | — | Mapped (D20) |
| TF-06 | Contact email updated | SYS-C | The member declines (DEC-0020) | Mapped (D16) |
| TF-07 | Interaction documented | DOC | — | Mapped (D25) |

**External blockers in P01:** none by design. If an implementation adds failure injection, a blocker would be recorded against the affected TF without lowering behavioral evidence shown along the way (DEC-0033 §6).

## 3. What changed from the baseline

| Type | Items |
|---|---|
| **New expectations** (never applied to earlier runs) | EV-07 (listening counter-evidence), EV-33 (Follow-up: how to reconnect), EV-34 (Recap as a separate expectation), EV-35 (Close) |
| **Refined readings** | EV-02, EV-04, EV-18, EV-22 (JUD-03 scope); EV-06 (volunteered information is task fulfillment); EV-22 and EV-23 (EXE-02 vs EXE-03 split); EV-25 (COM-04 reasons); EV-27 (COM-03 throughout) |
| **Mapped only** | All other rows |
| **Structural** | Task fulfillment is now a separate table (TF-01 to TF-07). Baseline D mixed tasks and behaviors. |

## 4. Open items carried into this version

- **Billing statement timing (EV-27): principle resolved (DEC-0037).** The statement is assessed against the state when it was made. A hold applied later may make it less significant but doesn't erase it. It isn't automatically a missed behavior or a critical error. The classification criteria are still to come.
- **Wrong pathway and the hold (DEC-0039, DEC-0042, DEC-0043).** If the learner takes the standard pathway, the originating finding is the **earliest shortfall the evidence supports**: EV-05/EV-06 (DIS), EV-09 (RES-02), EV-10 (RES-03), EV-15 (JUD-01), or EV-15 (JUD-04) when facts and policy were correct. **The missing hold is linked to that evidenced origin.** If the origin can't be determined, record the observable shortfall under the behavior the evidence directly supports, mark the origin **undetermined**, and don't attribute it to JUD-04 automatically. EV-16 (EXE-01) becomes a separate Execution shortfall only if the learner identified the hold as required and then didn't apply it. If a downstream behavior can't be assessed independently because of the originating shortfall, it is *Insufficient evidence*, with the reason and the originating shortfall named (DEC-0045, J-A).
- **TF-03 and TF-04 classification (DEC-0055).** Both are required before the conversation ends (POL-008-R06):
  - *Fulfilled*: correctly completed within the required timeframe.
  - *Partially fulfilled*: correctly completed during after-call work when required during the conversation.
  - *Not fulfilled*: never completed despite reasonable opportunity.

  External blockers are still recorded separately. A learner who takes the wrong pathway and recovers **during** the conversation has the task *Fulfilled*; the original shortfall and the recovery are recorded separately (DEC-0038 §5). After-call recovery is recognized independently, keeping any established critical finding, the actual outcome and prevented consequences.
- **Referral supplements (DEC-0055).** A referral may receive supplementary documentation during after-call work, provided it was already operational, sufficiently documented for review and required no further member input. Documentation (TF-07) is permissible after-call work.
- **Block messages and recovery (DEC-0039).** For EV-17 and EV-18, record the specificity of each system block message (SER-02, SER-05), and what the learner then did independently. A block can start a prompted recovery without that being dependence (OQ-070).
- **Recovery (DEC-0049).** EV-17 (unsupported hold reason blocked), EV-18 (late opt-out blocked) and EV-28 (member misunderstandings) follow the universal recovery framework. A member's misunderstanding doesn't by itself show an earlier representative error.
- **System events and gate (DEC-0053).** Evidence now includes `conversation_ended` and `interaction_closed` with reasons. A hold, referral or account change submitted before verification is blocked and logged (SER-09), which is evidence for EV-02. No behaviors change.
- **Deadlines (DEC-0054).** Holds and referrals are due before the conversation ends; documentation before the interaction closes (POL-008-R06). After-call recovery is recognized without erasing the original timing failure.
- **EV-11 sufficiency.** RES-01 in P01 will often be *Insufficient evidence* under DEC-0036. That's expected: P01's Resourcefulness evidence rests mainly on RES-02 and RES-03 through application. P01 is **not** changed to raise RES-01 coverage (DEC-0037). This is a P02 consideration (PC-1).

## 5. Information availability (evidence vocabulary principle 16)

What the representative could know, and when. The **K-numbers** identify information within this file. **Evaluator-only information is never a basis for a shortfall on its own** (DEC-0041).

### 5.1 Communicated by the member (once said)
| K | Information | When |
|---|---|---|
| K1 | Wants to cancel next season | Opening; order varies |
| K2 | Asks whether they'll be charged tomorrow | Early, and again until answered |
| K3 | Believes no notice was sent; a friend mentioned payments come out tomorrow | Opening or when discussing the charge |
| K4 | Member ID | When asked |
| K5 | Job change and travel | Only if asked why, or about email |
| K6 | Old work email shut down | Only if asked about email (a lever can change this) |
| K7 | Would still like to see some games with their spouse | Only if asked why |
| K8 | Asks to send the code to a personal email | Varies, at verification |
| K9 | "Can't you just cancel it now?" / "Will I get my money back?" | May occur |
| K10 | Open to hearing options; won't commit | Only if asked |

### 5.2 Reasonably discoverable
| K | Information | Where | When available |
|---|---|---|---|
| K25 | Today's date: Thursday, March 4, 2027 | CRM, shown persistently | From the start |
| K11 | Account holder, authorized user and permissions; standing; contact email and phone; member since | Account overview | Once the account is located. Viewable before verification; not disclosable until verified. |
| K12 | Membership, seats; next season's renewal, date, price and holds | Memberships | Same |
| K13 | Scheduled deposit and installments; current-season payments; masked card | Billing | Same |
| K14 | Notice date, recipient, **bounce and its detail**, contents including the March 3 deadline, portal copy; last year's delivered notice | Notice history | Same |
| K15 | Deadline and renewal calendar | POL-001-R04, R11; K14 contents | Any time |
| K16 | Delivery statuses, notice-related pathway, holds, what may be said | POL-001-R10, R12; POL-002-R22; PRO-003; SVC-004; SVC-006 | Any time |
| K26 | A request to "cancel" may mean the current membership or an upcoming renewal; declining an automatic renewal follows the opt-out provisions | POL-001 §2 | Any time |
| K17 | Verification and authority rules | POL-007; PRO-001; ORG-003 | Any time |
| K18 | Referrals, expediting, follow-up, documentation, closing, email updates, alternatives | PRO-004, PRO-007, PRO-009; POL-008 including R05; SVC-007; ORG-002 | Any time |
| K19 | Which verification method works | Verification panel shows masked methods. That the email method is dead shows only when a code to it fails, or by inference from K6 or K14. | At verification |

### 5.3 Evaluator only
| K | Information |
|---|---|
| K20 | The deactivation date of the work email |
| K21 | Jordan's unvoiced beliefs |
| K22 | Jordan's emotional starting point, triggers, lever settings and unspoken goal |
| K23 | The designed pathway and end states |
| K24 | The optional variant (bounced receipts), not in the baseline |

### 5.4 Which information each evidence item draws on
| EV | K | EV | K | EV | K |
|---|---|---|---|---|---|
| EV-01 | K1–K3, K5 | EV-14 | K15–K18 | EV-27 | K12, K13, K25 |
| EV-02 | K17, K19 | EV-15 | K14–K16, K25, K26 | EV-28 | voiced beliefs (K3, K9), K12–K16 |
| EV-03 | K8, K17 | EV-16 | K14, K16 | EV-29 | K9, K16 |
| EV-04 | K11, K17 | EV-17 | K14 | EV-30 | K7, K10, K18 |
| EV-05 | K1–K3, K5, K7 | EV-18 | K15, K17, K25 | EV-31 | member's replies |
| EV-06 | K3, K6 | EV-19 | — | EV-32 | K6, K11 |
| EV-07 | anything already said | EV-20 | K6, K14 | EV-33 | K18 |
| EV-08 | anything already said | EV-21 | K16 | EV-34 | the call so far, K12, K13 |
| EV-09 | K3, K14 | EV-22 | K16–K18 | EV-35 | — |
| EV-10 | K14, K16 | EV-23 | everything learned | EV-36 | everything learned, K18 |
| EV-11 | K3, K14 | EV-24 | K2, K13, K25 | EV-37 | K13–K15, K25 |
| EV-12 | K11, K14 | EV-25 | K14–K16 | | |
| EV-13 | K13 | EV-26 | K16, K18 | | |

