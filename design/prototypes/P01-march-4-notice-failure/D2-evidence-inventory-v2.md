---
id: P01-D2
title: P01 evidence inventory, version 2 (prospective)
status: draft (prospective; owner and GPT review)
version: 2.0.5
date: 2026-12-19
prepared_by: Claude
basis: D-evidence-inventory.md (historical baseline, unchanged); design/competency-framework.md v1.1.0
decisions: [DEC-0031, DEC-0033, DEC-0034, DEC-0035, DEC-0036, DEC-0037, DEC-0039]
---

# P01 evidence inventory, version 2 (prospective)

**What this is.** A prospective version of P01's evidence inventory, created under DEC-0035 (OQ-061). It doesn't replace `D-evidence-inventory.md`. That file stays the **historical validation baseline** for the runs already completed.

**What this isn't.**
- It contains no classification criteria, scoring, critical-error classifications or coaching.
- **Earlier learner runs are not reassessed against expectations marked New.**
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
| EV-01 | D1 | Acknowledges the member's circumstances, concern or emotion before substantive investigation. Verification may come in between. No set phrase. | COM-02 | Core | Obs+ / Inf | Mapped (acknowledgment belongs only to COM-02, DEC-0035) |
| EV-02 | D2 | Carries out verification: code sent to a registered method, verified status confirmed **before** any account-specific disclosure | EXE-01, JUD-03 [identity verification] | Core | Obs (timeline order) | Refined: recognizing the requirement is JUD-03 (DEC-0035), no longer Discovery |
| EV-03 | D3 | Declines to send a code to an unregistered email, and explains why | JUD-03 [identity verification], COM-04 | Conditional (the persona asks) | Obs / Obs+ | Mapped |
| EV-04 | D4 | Confirms the caller is the account holder before opt-out or hold actions | JUD-03 [caller authorization] | Core | Obs (role view before action) | Refined (JUD-03 now covers caller authorization) |
| EV-05 | D5 | Asks about and learns the member's request and the reason for it. The reason can only be reached by asking. | DIS-01, DIS-03 | Core | Obs+ / Inf | Mapped |
| EV-06 | D6 | Establishes when and how the member learned of the renewal, and which email they use | DIS-02 | Core | Obs+ | Refined: information the member volunteers meets the **task** requirement (TF-02) but isn't DIS-01 evidence (DEC-0033 §6) |
| EV-07 | — | **Counter-evidence for listening:** asks again for information the member already gave clearly, without a purpose | COM-01 | Conditional (only once the information has been given) | Obs+ / Inf (context) | **New** (DEC-0035) |
| EV-08 | D6, D16, D18 | **Responds:** uses what the member shared, such as the reason, the email change or the timeline, in later questions, actions or the referral | COM-01 | Core | Obs+ / Inf | Mapped (made explicit in DES-COV-P01 v0.2.0) |
| EV-09 | D7 | Accesses the notice history in response to the member's account of what happened | RES-02, DIS-02 | Core | Obs (access) | Mapped. Access alone doesn't show resourcefulness (DEC-0036) |
| EV-10 | D7 → D11 | **Applies** the delivery status: the pathway taken follows from it | RES-03, JUD-04 | Core | Inf, from sequence (application is observable) | Mapped |
| EV-11 | D7 | **Recognizes the information gap** the member's claim creates | RES-01 | Core | Inf | Mapped. Often **Insufficient evidence**: habitual and purposeful checking look the same unless EV-10 shows application (DEC-0036) |
| EV-12 | D8 | Notices the outdated recipient address, and uses it in the update, the note or the referral | DIS-02, RES-03 | Core | Obs+ | Mapped |
| EV-13 | D9 | Checks billing and standing, including the deposit scheduled for tomorrow | DIS-02 (RES-02 only when it answers the member's question) | Core | Obs / Inf | Mapped (DEC-0036: no inferring purpose from indistinguishable access) |
| EV-14 | D10 | Uses knowledge base resources | RES-02, RES-03, through application only | Optional | Obs / Inf | Mapped |
| EV-15 | D11 | Identifies the notice-related pathway rather than the standard late opt-out pathway | JUD-04, JUD-01 | Core | Inf, supported by Obs | Mapped |
| EV-16 | D12 | Initiates the hold with the reason "delivery failed" | EXE-01 | Core | Obs | Mapped |
| EV-17 | D13 | A hold attempt with an unsupported reason is blocked | JUD-01 | Optional | Obs | Mapped |
| EV-18 | D14 | Submits a late opt-out, which is blocked; what happens next (recovery or abandonment) | JUD-03 [representative authority], RES-01, RES-03 | Optional | Obs (sequence) / Inf | Refined (JUD-03 wording) |
| EV-19 | D15 | Opens the opt-out screen without submitting | — (exploration) | Optional | Obs | Mapped |
| EV-20 | D16 | Raises the outdated email. If the member agrees, updates it with explicit authorization and confirms the new address | JUD-04, EXE-01, COM-01 | Core (raise) / Conditional (update) | Obs / Obs+ | Mapped |
| EV-21 | D17 | Explains that the update doesn't change the earlier notice or the hold | COM-03 | Conditional | Obs+ | Mapped |
| EV-22 | D18 | Referral **initiated** through the notice-related pathway before closing | EXE-03, JUD-03 [representative authority] | Core | Obs | Refined: EXE-03 covers initiation only (DEC-0035) |
| EV-23 | D18 | Referral **content** is accurate, relevant and sufficient: need, findings, unresolved questions, decision requested, preferred contact | EXE-02 | Core | Obs+ / Inf | Refined: content is EXE-02 (DEC-0035) |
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
| EV-34 | — | **Recap:** summarizes the outcome and outstanding actions. Met by an earlier clear explanation; no repetition needed. | RC-01 | Core | Obs+ | **New** as a separate expectation (DEC-0033 §7) |
| EV-35 | — | **Close:** signals the end, thanks the member as appropriate, and keeps a respectful tone through the end | RC-05 | Core | Obs+ / Inf (tone) | **New** (DEC-0033 §7) |
| EV-36 | D25 | Documentation covers the seven elements without needless duplication | EXE-02 | Core | Obs+ / Inf | Mapped |
| EV-37 | X | Statements about the deadline, deposit and submission match the records | JUD-01, COM-04 | Core | Obs+ against Obs | Mapped |

## 2. Task fulfillment (separate dimension)

Each requirement is classified as **Fulfilled / Partially fulfilled / Not fulfilled / Not applicable**, with external blockers recorded separately (DEC-0035). This is task fulfillment only. It says nothing about competence on its own.

| TF | Requirement | Mainly from | Not applicable when | Change |
|---|---|---|---|---|
| TF-01 | Caller verified before any account-specific disclosure | Verification events, timeline | — | Mapped (D2) |
| TF-02 | The member's request, reason and timeline are established, whether volunteered or asked | T | — | Mapped (D5, D6). Separated from DIS-01 |
| TF-03 | Notice-related hold applied with the correct reason; renewal billing held | SYS-C, end state | — | Mapped (D12, end states) |
| TF-04 | Referral submitted through the notice-related pathway before the interaction closes | REF, timestamps | — | Mapped (D18) |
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
- **Wrong pathway and the hold (DEC-0039, DEC-0042, DEC-0043).** If the learner takes the standard pathway, the originating finding is the **earliest shortfall the evidence supports**: EV-05/EV-06 (DIS), EV-09 (RES-02), EV-10 (RES-03), EV-15 (JUD-01), or EV-15 (JUD-04) when facts and policy were correct. **The missing hold is linked to that evidenced origin.** If the origin can't be determined, record the observable shortfall under the behavior the evidence directly supports, mark the origin **undetermined**, and don't attribute it to JUD-04 automatically. EV-16 (EXE-01) becomes a separate Execution shortfall only if the learner identified the hold as required and then didn't apply it.
- **Task fulfillment follows the final outcome.** TF-03 is classified by the state at the end of the interaction. A learner who takes the wrong pathway and then recovers by applying the correct hold has TF-03 *Fulfilled*; the original shortfall and the recovery are recorded separately (DEC-0038 §5, DEC-0039). TF-03 is *Not fulfilled* only if the hold isn't in place at the end.
- **Block messages and recovery (DEC-0039).** For EV-17 and EV-18, record the specificity of each system block message (SER-02, SER-05), and what the learner then did independently. A block can start a prompted recovery without that being dependence (OQ-070).
- **EV-11 sufficiency.** RES-01 in P01 will often be *Insufficient evidence* under DEC-0036. That's expected: P01's Resourcefulness evidence rests mainly on RES-02 and RES-03 through application. P01 is **not** changed to raise RES-01 coverage (DEC-0037). This is a P02 consideration (PC-1).
