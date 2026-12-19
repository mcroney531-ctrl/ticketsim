---
id: DES-COV-P01
title: Competency coverage analysis — P01 (revised against the DEC-0033 framework)
status: draft for owner and GPT review
version: 0.2.0
date: 2026-12-19
prepared_by: Claude
basis: P01 D-evidence-inventory (unchanged, closed per DEC-0031); design/competency-framework.md v1.0.0
decisions: [DEC-0032, DEC-0033, DEC-0034]
supersedes: v0.1.0 (432fd14)
---

# Competency coverage analysis: P01 (v0.2.0)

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
| **RES-01** Recognizes gaps in knowledge or information | Core (information gap) / Optional (D14 recovery) / — (knowledge base, specialist) | D7. The member's "I never got it" creates a gap the representative can't fill without checking. D14 recovery after the block. | Inf, from purposeful access that follows the claim | **Newly recognized** for the information gap. The knowledge-gap and specialist parts are **not exercised** in P01. |
| **RES-02** Identifies and accesses appropriate resources, systems or expertise | Core (CRM) / Optional (knowledge base) | D7 (notice history), D9 (billing, when checked to answer the member's charge question). D10 knowledge base, optional. | Obs (access) + Inf (purpose) | **Newly recognized**. Routine views, such as the account overview during verification, **don't** qualify (DEC-0033 §4). |
| **RES-03** Uses relevant information to advance the investigation or identify options | Core | D7 → D11: delivery status used to choose the pathway. D8 → D16 and D18: the address finding is used for the update and the referral. | Inf, from sequence | **Newly recognized** |
| **JUD-01** Interprets policy accurately | Core | D4, D8, D22. D3 is conditional. Say-vs-do comparisons. Also D2 and D4 for recognizing that verification and authorization are required (DEC-0033 §3, provisionally attributed; framework Q3). | Obs+ / Inf | Verification attribution **newly recognized** |
| **JUD-02** Considers appropriate alternatives | Optional only | D23 | Obs+ / Inf | Unchanged: **limited** |
| **JUD-03** Recognizes limitations of authority | Core | D18 (referring, not deciding), D22 (no promises). D14 is optional. | Inf, from action and statements | Unchanged |
| **JUD-04** Determines an appropriate course of action | Core | D11, D12, D16 (raising the email), D19 | Inf, supported by Obs | Unchanged |
| **COM-01** Listens actively | Core (Acknowledges, Responds) / Conditional (Clarifies) | *Acknowledges:* D1 (framework Q1). *Clarifies:* D21, conditional. *Responds:* D6 (not making the member repeat volunteered facts), D16 (acting on the email the member mentioned), D18 (the member's stated reason carried into the referral). | Obs+ / Inf | *Responds* **newly recognized** |
| **COM-02** Acknowledges member concerns | Core | D1 | Obs+ / Inf | Unchanged (framework Q1) |
| **COM-03** Manages expectations | Core / Conditional | D20 (in part), D17, D22 | Obs+ | Unchanged (framework Q4) |
| **COM-04** Explains information and decisions clearly | Core | D20, say-vs-do comparisons. D21 is conditional. | Obs+ | Unchanged |
| **EXE-01** Completes appropriate system actions | Core | D2 (verification procedure), D12, D16 (update needs consent) | Obs | Verification procedure attribution clarified |
| **EXE-02** Documents relevant information | Core | D25, D19 | Obs+ | Unchanged |
| **EXE-03** Initiates necessary follow-up | Core | D18 (framework Q5) | Obs | Unchanged |
| **RC-01** Summarizes decisions and outcomes (*Recap*) | Core, in part | D20 covers explaining the hold. No row expects a closing recap. | Obs+ | **Gap in D**, as a distinct closing recap. DEC-0033 §7 says don't repeat what was already clear, so D20 may be enough in many runs. |
| **RC-02** Confirms member understanding (*Check*) | Core | D24 | Obs+ | Unchanged |
| **RC-03** Communicates outstanding actions, responsibilities and timelines | Core | D20 (who reviews, two-business-day follow-up), D24 (contact method). This is where explaining the referral to the member now belongs (DEC-0033 §9). | Obs+ | Referral-explanation attribution **newly recognized**. The *Follow-up* part (how the member can get back in touch) is a **gap in D**. |
| **RC-04** Addresses remaining questions (*Check*) | Core / Conditional | D24. D22 is conditional. | Obs+ | Unchanged |
| **RC-05** Closes the interaction professionally (*Close*) | — | None | — | **Gap in D**. Now defined, but not in the inventory. |

## 2. Primary attribution where evidence overlaps

The same evidence can inform several distinct behaviors (DEC-0033 §2, §9). Coaching is consolidated across them.

| Evidence | Distinct behaviors it informs | What each behavior looks at |
|---|---|---|
| D20: explaining the hold | COM-04 · RC-03 · (JUD-04) | COM-04: is it accurate and clear? RC-03: is what happens next, and who does it, made clear? JUD-04 comes from the *action* (D12), not from the explanation. |
| D18: the referral | EXE-03 (Q5) · JUD-03 · RC-03 | EXE: the referral is completed and documented. JUD-03: recognizing the decision isn't theirs. RC-03: explaining it to the member. |
| D2: verification | EXE-01 · JUD-01 | EXE-01: completes the procedure. JUD-01: recognizes it's required before disclosing anything. **No longer DIS-02.** |
| D7 and D9: investigating records | DIS-02 · RES-02 · RES-03 | DIS-02: the facts established. RES: was the access purposeful, and was its result used? |
| D22: refund, denial and confirmation answers | COM-03 · JUD-03 · RC-04 | Expectations managed; no commitment beyond authority; the question answered. |
| D11–D14: the pathway sequence and recovery | JUD-04 · EXE-01 · RES-01, RES-03 | Decision; action; recognizing a gap and using information to recover after a block. |
| D1: acknowledgment | COM-02 · COM-01 (*Acknowledges*) | Framework Q1. These may be the same expectation. |

## 3. Task fulfillment compared with behavioral demonstration

P01's inventory mixes the two (DEC-0033 §6). This is how they separate under the framework. The scheme for classifying task fulfillment is **not decided**.

| Task requirement in P01 | Where it is recorded | Behavioral evidence that sits *beside* it |
|---|---|---|
| Caller verified before disclosure | D2 (Obs) | JUD-01: recognizing it's required. EXE-01: the procedure. |
| Reason and context established | D5, D6 | DIS-01 only where the learner *asked*. COM-01 *Responds* where volunteered information was used. |
| Notice-related hold applied | D12; E end states | RES-02 and RES-03 (purposeful investigation first), JUD-04 |
| Referral submitted with required content | D18 | EXE-03 (Q5), JUD-03 |
| Interaction documented | D25 | EXE-02 (quality, not just presence) |
| Valid end state | D "Account end states" table | This table is effectively the P01 **task-fulfillment record** |

A system failure that blocks one of these tasks doesn't erase the behavioral evidence shown along the way (DEC-0033 §6). P01 was designed without injected system failures.

## 4. Revised competency summary

| Competency | v0.1.0 | v0.2.0 | What changed |
|---|---|---|---|
| Execution | Strong | Strong | Verification procedure is now explicitly EXE-01 |
| Judgment | Strong; JUD-02 limited | Strong; JUD-02 limited | JUD-01 now includes recognizing that verification is required (provisional) |
| Communication | Strong; COM-01 limited | Strong; COM-01 **moderate** | *Responds* is recognized in existing evidence. *Clarifies* is still conditional. |
| Discovery | Moderate | Moderate | DIS-02 narrowed to facts. Volunteered information is task fulfillment, so DIS-01 rests on D5. |
| Resourcefulness | Limited | **Moderate**, for information gaps through the CRM | RES-01 to RES-03 are recognized through purposeful investigation of the CRM. The knowledge-gap and specialist parts are still not exercised. |
| Resolution & Closure | Moderate, with gaps | Moderate, with gaps | RC-03 now holds the explanation of next steps. **RC-05, the closing recap and *Follow-up* are not in the inventory.** |

## 5. Newly recognized coverage compared with real gaps

**Newly recognized.** This comes from existing evidence. No requirement was added.
- RES-01, RES-02 and RES-03 through purposeful investigation of the CRM (D7, D9, D8 → D16 and D18, D14 recovery).
- COM-01 *Responds* (D6, D16, D18).
- JUD-01 recognizing that verification is required (D2, D4).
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

The framework-level questions Q1–Q5 are in `design/competency-framework.md`. These are specific to P01:

- **P1. Should the D inventory get a v2?** It still uses "Yes/Conditional/Optional", names no behavior IDs, and has no rows for RC-05 or *Follow-up*. D is closed under DEC-0031. A v2 would mean reopening it and adding requirements. Or should P01 stay as it is, with this analysis as the mapping?
- **P2. Telling purposeful access from habitual access (RES-01).** In P01, recognizing the information gap is inferred from accessing the notice history after the member's claim. A learner who always checks notice history leaves the same trace. This belongs to the *evidence sufficiency* phase.
- **P3. When does checking billing count as Resourcefulness?** D9 is purposeful when it answers the member's charge question, and routine otherwise. The framework says not every CRM interaction qualifies, so the line between them is a question for the criteria phase.
- **P4. Is "establishing facts" a task requirement or a behavior?** DIS-02 sits close to the information *requirement*. The task-fulfillment scheme should decide whether DIS-02's evidence and the requirement are recorded separately.
