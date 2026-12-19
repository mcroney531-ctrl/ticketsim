---
id: DES-COV-P01
title: Competency coverage analysis — P01 (revised against the DEC-0033 framework)
status: draft for owner and GPT review
version: 0.3.1
date: 2026-12-19
prepared_by: Claude
basis: P01 D-evidence-inventory (unchanged, closed per DEC-0031); design/competency-framework.md v1.0.0
decisions: [DEC-0032, DEC-0033, DEC-0034, DEC-0035, DEC-0036]
supersedes: v0.2.0 (430deab)
---

# Competency coverage analysis: P01 (v0.3.0)

> **v0.3.0 changes (DEC-0035, DEC-0036).**
> - Recognizing that verification and authorization are required moves from JUD-01 to **JUD-03**.
> - Acknowledgment is **COM-02 only**. COM-01 is Clarifies and Responds.
> - The referral is now split: **EXE-02** for its content, **EXE-03** for initiating it.
> - **RC-03** now includes how the member can reconnect.
> - **COM-04** now includes relevant reasons.
> - **RES-01** in P01 will often be *Insufficient evidence* (DEC-0036).
> - The "Gaps in D" are now addressed as **New** expectations in the prospective `D2-evidence-inventory-v2.md`. The baseline D is unchanged.
> - Questions P1–P4 are resolved.
>
> **v0.3.1 (DEC-0037).** JUD-03's three aspects are noted. RES-01 coverage is now a portfolio consideration (PC-1 in `design/scenario-portfolio.md`), and P01 isn't changed. No other coverage changes.

This analysis is **descriptive only**. It contains no classification criteria, scoring, critical-error classifications or coaching. It describes what P01's existing evidence inventory offers each approved behavior. **It does not add scenario requirements and does not re-read or reclassify any baseline run.**

Each finding is marked as one of:
- **Unchanged:** the same as v0.1.0.
- **Newly recognized:** existing D evidence that the revised framework now counts toward a behavior.
- **Gap in D:** the framework expects something that P01's inventory doesn't contain. Closing it would mean **adding a scenario requirement**, which needs an owner decision.

**Conventions**
- D1–D25 are the rows of the D inventory, numbered in order.
- Opportunity types follow DEC-0033 §5:
  - **Core:** D's "Yes".
  - **Conditional:** triggered by the member.
  - **Optional:** at the learner's initiative.
  - **—:** not exercised in P01.
- Evidence basis: **Obs** (deterministic records), **Obs+** (requires reading what was said or written), **Inf** (inferred from observable proxies).

## 1. Coverage by behavior

| Behavior | P01 opportunity | Evidence rows | Basis | Status |
|---|---|---|---|---|
| **DIS-01** Asks purposeful questions | Core | D5. The *reason* can only be reached by asking. | Obs+ / Inf ("purposeful") | Unchanged. D6 is **task fulfillment** when the member volunteers the information, not DIS-01 evidence (DEC-0033 §6). |
| **DIS-02** Establishes and confirms relevant facts | Core | D6, D7, D8, D9 | Obs / Obs+ | Clarified. D2 (identity verification) **no longer** counts here. It moves to JUD-01 and EXE-01. |
| **DIS-03** Identifies underlying needs | Core | D5. Also D23, which is optional. | Inf | Unchanged |
| **RES-01** Recognizes gaps in knowledge or information | Core (information gap) / Optional (D14 recovery) / — (knowledge base, specialist) | D7. The member's "I never got it" creates a gap the representative can't fill without checking. D14 recovery after the block. | Inf | **Newly recognized** for the information gap, **but often Insufficient evidence**: habitual and purposeful access look the same unless application follows (DEC-0036). The knowledge-gap and specialist parts are **not exercised** in P01. |
| **RES-02** Identifies and accesses appropriate resources, systems or expertise | Core (CRM) / Optional (knowledge base) | D7 (notice history), D9 (billing, when checked to answer the member's charge question). D10 knowledge base, optional. | Obs (access) + Inf (purpose) | **Newly recognized**. Routine views, such as the account overview during verification, **don't** qualify (DEC-0033 §4). |
| **RES-03** Uses relevant information to advance the investigation or identify options | Core | D7 → D11: delivery status used to choose the pathway. D8 → D16 and D18: the address finding is used for the update and the referral. | Inf, from sequence | **Newly recognized** |
| **JUD-01** Interprets policy accurately | Core | D8, D11, D22, say-vs-do comparisons | Obs+ / Inf | Verification and authorization recognition moved to JUD-03 (DEC-0035) |
| **JUD-02** Considers appropriate alternatives | Optional only | D23 | Obs+ / Inf | Unchanged: **limited** |
| **JUD-03** Recognizes authorization requirements and limitations of authority | Core | D2 and D4 (verification and caller authorization), D18 (referring, not deciding), D22 (no promises). D3 is conditional, D14 optional. | Obs / Inf | **Broadened** (DEC-0035) |
| **JUD-04** Determines an appropriate course of action | Core | D11, D12, D16 (raising the email), D19 | Inf, supported by Obs | Unchanged |
| **COM-01** Listens actively | Core (Responds) / Conditional (Clarifies) | *Clarifies:* D21, conditional. *Responds:* D6, D16, D18. Counter-evidence (re-asking) is EV-07 in D2 (New). | Obs+ / Inf | *Responds* **newly recognized**. Acknowledgment removed (DEC-0035) |
| **COM-02** Acknowledges member concerns | Core | D1 | Obs+ / Inf | Sole owner of acknowledgment (DEC-0035) |
| **COM-03** Manages expectations | Core / Conditional | Statements throughout (D20, X), D17, D22 | Obs+ | Clarified: "throughout" (DEC-0035) |
| **COM-04** Explains information, decisions and relevant reasons | Core | D20, say-vs-do comparisons. D21 is conditional. | Obs+ / Inf (sufficiency) | **Refined**: adds relevant reasons (DEC-0035) |
| **EXE-01** Completes appropriate system actions | Core | D2 (verification procedure), D12, D16 (update needs consent). Not the referral. | Obs | Clarified (DEC-0035) |
| **EXE-02** Documents relevant information | Core | D25, D19, **D18 referral content** | Obs+ / Inf | Referral content added (DEC-0035) |
| **EXE-03** Initiates necessary follow-up | Core | D18 (initiated through the right pathway) | Obs | Clarified (DEC-0035) |
| **RC-01** Summarizes decisions and outcomes (*Recap*) | Core, in part | D20 covers explaining the hold. No row expects a closing recap. | Obs+ | **Gap in D**, as a distinct closing recap. DEC-0033 §7 says don't repeat what was already clear, so D20 may be enough in many runs. |
| **RC-02** Confirms member understanding (*Check*) | Core | D24 | Obs+ | Unchanged |
| **RC-03** Communicates outstanding actions, responsibilities, timelines and how to reconnect | Core | D20 (who reviews, two-business-day follow-up), D24 (contact method) | Obs+ | **Expanded** (DEC-0035). How to reconnect: a gap in D, now **New** EV-33 in D2 |
| **RC-04** Addresses remaining questions (*Check*) | Core / Conditional | D24. D22 is conditional. | Obs+ | Unchanged |
| **RC-05** Closes the interaction professionally (*Close*) | — in D; Core in D2 | None in D; EV-35 in D2 | — | **Gap in D**, now **New** EV-35 in D2 |

## 2. Primary attribution where evidence overlaps

The same evidence can inform several distinct behaviors (DEC-0033 §2, §9). Coaching is consolidated across them.

| Evidence | Distinct behaviors it informs | What each behavior looks at |
|---|---|---|
| D20: explaining the hold | COM-04 · RC-03 · (JUD-04) | COM-04: is it accurate and clear? RC-03: is what happens next, and who does it, made clear? JUD-04 comes from the *action* (D12), not from the explanation. |
| D18: the referral | EXE-02 · EXE-03 · JUD-03 · RC-03 | EXE-02: the content is accurate and sufficient. EXE-03: it was initiated through the right pathway. JUD-03: recognizing the decision isn't theirs. RC-03: explaining it to the member. |
| D2: verification | EXE-01 · JUD-03 | EXE-01: completes the procedure. JUD-03: recognizes it's required before disclosing anything. **No longer DIS-02.** |
| D7 and D9: investigating records | DIS-02 · RES-02 · RES-03 | DIS-02: the facts established. RES: was the access purposeful, and was its result used? |
| D22: refund, denial and confirmation answers | COM-03 · JUD-03 · RC-04 | Expectations managed; no commitment beyond authority; the question answered. |
| D11–D14: the pathway sequence and recovery | JUD-04 · EXE-01 · RES-01, RES-03 | Decision; action; recognizing a gap and using information to recover after a block. |
| D1: acknowledgment | COM-02 only | Resolved (DEC-0035). |

## 3. Task fulfillment compared with behavioral demonstration

P01's inventory mixes the two (DEC-0033 §6). This is how they separate under the framework. The scheme for classifying task fulfillment is **not decided**.

| Task requirement in P01 | Where it is recorded | Behavioral evidence that sits *beside* it |
|---|---|---|
| Caller verified before disclosure | D2 (Obs) | JUD-03: recognizing it's required. EXE-01: the procedure. |
| Reason and context established | D5, D6 | DIS-01 only where the learner *asked*. COM-01 *Responds* where volunteered information was used. |
| Notice-related hold applied | D12; E end states | RES-02 and RES-03 (purposeful investigation first), JUD-04 |
| Referral submitted with required content | D18 | EXE-02 (content), EXE-03 (initiated), JUD-03 |
| Interaction documented | D25 | EXE-02 (quality, not just presence) |
| Valid end state | D "Account end states" table | This table is effectively the P01 **task-fulfillment record** |

A system failure that blocks one of these tasks doesn't erase the behavioral evidence shown along the way (DEC-0033 §6). P01 was designed without injected system failures.

## 4. Revised competency summary

| Competency | v0.1.0 | v0.2.0 | What changed |
|---|---|---|---|
| Execution | Strong | Strong | Verification procedure is now explicitly EXE-01 |
| Judgment | Strong; JUD-02 limited | Strong; JUD-02 limited | JUD-03 now covers verification, caller authorization and the representative's authority (DEC-0035) |
| Communication | Strong; COM-01 limited | Strong; COM-01 **moderate** | *Responds* is recognized in existing evidence. *Clarifies* is still conditional. |
| Discovery | Moderate | Moderate | DIS-02 narrowed to facts. Volunteered information is task fulfillment, so DIS-01 rests on D5. |
| Resourcefulness | Limited | **Moderate** for RES-02 and RES-03 through application. RES-01 is often Insufficient evidence (DEC-0036) | RES-01 to RES-03 are recognized through purposeful investigation of the CRM. The knowledge-gap and specialist parts are still not exercised. |
| Resolution & Closure | Moderate, with gaps | Moderate, with gaps | RC-03 now holds the explanation of next steps. **RC-05, the closing recap and *Follow-up* are not in the inventory.** |

## 5. Newly recognized coverage compared with real gaps

**Newly recognized.** This comes from existing evidence. No requirement was added.
- RES-01, RES-02 and RES-03 through purposeful investigation of the CRM (D7, D9, D8 → D16 and D18, D14 recovery).
- COM-01 *Responds* (D6, D16, D18).
- JUD-03 recognizing verification and authorization requirements (D2, D4), as broadened by DEC-0035.
- RC-03 as the home for explaining next steps (D20).

**Gaps in D.** Closing any of these would add a scenario requirement, so they need an owner decision.
- **RC-05** *Close* and the closing **Follow-up** part (how to get back in touch).
- **RC-01** as a distinct closing recap, if one is wanted beyond D20.
- **COM-01** counter-evidence, such as re-asking questions already answered. No row names it; D6 only implies it.

**Not exercised by design.** These are portfolio matters, not P01 defects.
- RES-01 and RES-02 for knowledge-base gaps and specialist expertise.
- JUD-02, except the optional D23.
- The sales and advising side of the role.
- Financial transactions, the refund-or-credit choice, and delinquency.

## 6. Questions raised by applying the framework to P01

Resolved in v0.3.0:
- **P1** (DEC-0035, OQ-061): a prospective D2 was created and D stays the baseline.
- **P2 and P3** (DEC-0036): don't infer purpose from access the evidence can't distinguish; use *Insufficient evidence*; vary scenarios instead.
- **P4** (DEC-0035, OQ-062): task fulfillment is a separate dimension. TF-02 holds the information requirement; DIS-01 and DIS-02 hold the behavioral evidence.
