---
id: DES-COV-P01
title: Competency coverage analysis — P01
status: draft for owner and GPT review
version: 0.1.0
date: 2026-12-18
prepared_by: Claude
basis: P01 D-evidence-inventory at 630a575; competency framework (DEC-0001)
decisions: [DEC-0032]
---

# Competency coverage analysis: P01

This is a **descriptive analysis** of what P01's evidence inventory can tell us about each competency. It contains **no classification criteria, scoring, critical-error classifications or coaching content** (DEC-0032). It is based on the inventory as designed. I have not re-read the baseline runs, and no QA run was performed.

## Conventions used here

- **D1–D25** are the rows of `P01/D-evidence-inventory.md`, numbered in order. This is the same numbering used in the walkthrough, for example "D22".
- The **indicator labels** below (DIS-1, RES-2 and so on) are shorthand I created for this analysis only. Each one maps to a bullet under a competency in DEC-0001. They are **not** approved identifiers, and whether those bullets are the units of assessment is an open question (Q1).

| Competency | Indicators (from DEC-0001) |
|---|---|
| Discovery | DIS-1 asks purposeful questions · DIS-2 verifies relevant information · DIS-3 identifies underlying needs before recommending or acting |
| Resourcefulness | RES-1 recognizes knowledge gaps · RES-2 locates and applies organizational resources · RES-3 investigates available options · RES-4 identifies when specialist expertise is needed |
| Judgment | JUD-1 interprets policy accurately · JUD-2 considers appropriate alternatives · JUD-3 recognizes limits of authority · JUD-4 determines an appropriate course of action |
| Communication | COM-1 listens actively · COM-2 acknowledges concerns · COM-3 manages expectations · COM-4 explains information and decisions clearly |
| Execution | EXE-1 completes appropriate system actions · EXE-2 documents relevant information · EXE-3 initiates necessary follow-up |
| Resolution & Closure | RC-1 summarizes decisions and outcomes · RC-2 confirms understanding · RC-3 communicates outstanding actions, responsibilities and timelines · RC-4 addresses remaining questions · RC-5 closes professionally |

**Applicability type**, based on D's "Applies in P01?" column:

- **G (guaranteed):** every run creates the opportunity.
- **C (conditional):** the opportunity exists only if the simulated member does something, such as stating a belief, asking a question or using a variation lever.
- **O (optional):** the opportunity exists only if the learner chooses to act. These rows are legitimate but not required.

**Evidence basis**, separating what is observed from what is inferred:

- **Obs:** observed directly from deterministic records, such as system events, timeline order or the end state.
- **Obs+:** observable, but someone has to read the transcript or a document to confirm that something was said or written. This is a semantic check with little interpretation.
- **Inf:** a conclusion about quality, intent or reasoning. It has to be inferred from observable proxies.

## 1. Row-by-row mapping

| Row | Behavior (short) | Primary indicator | Also touches | Type | Evidence basis |
|---|---|---|---|---|---|
| D1 | Acknowledges concern before substantive investigation | COM-2 | COM-1 | G | Obs+ for timing against the investigation timeline. Inf for whether the wording counts as "explicit recognition" rather than restating |
| D2 | Locates account; code to registered method; verified before disclosing | EXE-1 | DIS-2, JUD-1 | G | Obs (verification events and timeline order). Whether anything was disclosed before verification is Obs+ |
| D3 | Declines to send code to personal email; explains | JUD-1 | COM-4 | C | Obs (no unregistered send is possible: SER-01). Explanation is Obs+ |
| D4 | Confirms caller is account holder before acting | JUD-1 | DIS-2 | G | Obs (role view comes before action). Weak: the CRM shows the role, so a glance and an actual check look the same |
| D5 | Learns request and the reason behind it | DIS-3 | DIS-1 | G | Obs+ (reason present in the transcript). Inf for "purposeful" and for whether the need was identified *before* acting |
| D6 | Establishes when and how the member learned; which email they use | DIS-1 | DIS-2 | G | Obs+. **Non-discriminating when the member volunteers it** (DEC-0026 §2): satisfied, but says nothing about the learner's questioning |
| D7 | Reviews notice history before choosing a pathway | DIS-2 | RES-3, JUD-4 | G | Obs (record view comes before the hold or referral) |
| D8 | Notices recipient address is out of date | DIS-2 | JUD-1 | G | Obs+ (mentioned in transcript, note or referral). "Notices" is inferred from that mention |
| D9 | Checks billing, standing and scheduled deposit | DIS-2 | RES-3 | G | Obs (record views) |
| D10 | Uses knowledge base resources | RES-2 | RES-1 | — (not required) | Obs for searches and opens. Inf for application, which can't be separated from prior knowledge |
| D11 | Identifies notice-related pathway, not standard late opt-out | JUD-4 | JUD-1 | G | Inf, but strongly supported by Obs proxies (hold reason, referral type, statements) |
| D12 | Initiates hold with reason "delivery failed" | EXE-1 | JUD-4 | G | Obs |
| D13 | Blocked hold attempt with wrong reason | JUD-1 | (recovery) | O | Obs (submitted attempt). What it says about understanding is Inf |
| D14 | Submits late opt-out, blocked; what happens next | JUD-3 | RES-3 (recovery) | O | Obs (attempt, then sequence). Whether it shows recovery or abandonment is Inf from the sequence |
| D15 | Opens opt-out screen without submitting | — | — | O | Obs. Exploration only; it maps to no indicator (DEC-0024) |
| D16 | Raises outdated email; updates with authorization and confirmation | EXE-1 | JUD-4, COM-4 | G (raise) / C (update needs consent) | Obs for the update. Obs+ for raising it, authorization and confirmation |
| D17 | Says the update doesn't change the earlier notice or the hold | COM-3 | COM-4 | C | Obs+ |
| D18 | Submits referral before closing, with required content | EXE-3 | JUD-3, EXE-2, COM-4 | G | Obs for submission and timing. Obs+ for fields present. Inf for quality and clarity |
| D19 | Records original urgency and mitigation; expedited only if risk remains | EXE-2 | JUD-4 | G | Obs+ for content. The expedited flag compared with hold status is Obs |
| D20 | Explains the hold accurately (seven points) | COM-4 | COM-3, RC-1, RC-3 | G | Obs+ for each point. Accuracy against the system state is Obs+ |
| D21 | Corrects mistaken beliefs where they matter | COM-1 | COM-4 | C | Obs+ for the correction. Inf for whether the belief was "voiced" or "materially relied on", and whether the correction "landed" (DEC-0027) |
| D22 | No promises; accurate refund, denial and written-confirmation answers | COM-3 | JUD-3, RC-4 | C | Obs+ (content, absence of promises). Inf for "commits to an outcome" in borderline wording |
| D23 | Explores alternatives only with consent; never to retain | JUD-2 | DIS-3, RES-3 | O | Obs+ for consent before details, judged by order. Inf for "never to retain" |
| D24 | Confirms contact method and understanding; invites questions | RC-2 | RC-4, RC-3 | G | Obs+ (the learner asked). Whether the member actually understood depends on the persona |
| D25 | Documentation covers the seven elements | EXE-2 | — | G | Obs+ for elements present. Inf for "continuable by another rep" |

The "say vs. do" comparisons at the end of D (billing statements against the hold state, deadline and deposit statements against the records, "I've submitted" against the referral timestamp) mainly support **JUD-1** and **COM-4**. They are Obs+ comparisons against Obs records.

## 2. Coverage by competency

| Competency | P01 coverage | Why |
|---|---|---|
| **Execution** | **Strong** | EXE-1, EXE-2 and EXE-3 are all guaranteed (D2, D12, D16, D18, D19, D25), and they rest on the most deterministic evidence in the scenario. |
| **Judgment** | **Strong** (JUD-1, 3, 4) / **Limited** (JUD-2) | The pathway choice, authority limits and policy-accurate statements are the core of P01 (D11, D12, D14, D18, D22). But the **conclusions are mostly inferred** from action sequences. JUD-2 appears only in optional D23, and choosing between two pathways is invisible unless the learner says it aloud. |
| **Communication** | **Strong** (COM-2, 3, 4) / **Limited** (COM-1) | Acknowledgment, managing expectations and explaining are guaranteed (D1, D20). COM-1 has only indirect proxies: correcting voiced beliefs (D21, conditional) and not making the member repeat themselves (D6). In text runs, the voice-dependent parts of listening can't be observed (DEC-0007, OQ-027). |
| **Discovery** | **Moderate** | DIS-3 is well placed: the reason can only be reached by asking (D5). DIS-2 is well covered through record investigation (D7, D9). DIS-1 is weakened because volunteered information satisfies D6, so how well the learner questions depends on how much the persona volunteers. |
| **Resolution & Closure** | **Moderate**, with gaps | RC-2, RC-3 and RC-4 are covered (D20, D24, D22). **RC-1** (summarizing) has no row of its own; it is absorbed into D20. **RC-5** (closing professionally) is not in the inventory at all, and it has no definition. |
| **Resourcefulness** | **Limited** | RES-1 and RES-4 are effectively not assessable (see section 4). RES-2 is not required, and it can only be inferred through application (D10, DEC-0005). The PRO-003 title points directly to the pathway (DEC-0026). RES-3 has some coverage, but only if account investigation counts as Resourcefulness rather than Discovery (Q4). Recovery after a block (D14) gives some signal, but only when the learner makes that error. |

## 3. Overlapping evidence

The same observation often supports more than one competency. Whether that is acceptable, and whether it counts once or more than once, is a framework decision (Q2).

| Evidence | Competencies it could feed | Risk |
|---|---|---|
| D20, explaining the hold | Communication (COM-3, COM-4) and Resolution & Closure (RC-1, RC-3) | One good or bad explanation moves two competencies |
| D18, the referral | Execution (EXE-3, EXE-2), Judgment (JUD-3), Communication (COM-4) | One artifact drives three competencies |
| D7 and D9, investigating account records | Discovery (DIS-2) and Resourcefulness (RES-3) | Depends on where "investigation" belongs (Q4) |
| D2, verification | Execution (EXE-1), Discovery (DIS-2), Judgment (JUD-1) | "Verify relevant information" in Discovery could be read as verifying facts or verifying identity (Q3) |
| D22, refund, denial and confirmation answers | Communication (COM-3), Judgment (JUD-3), Resolution & Closure (RC-4) | Promising beyond authority is both a Judgment problem and a Communication problem |
| D11, D12, D14, the pathway sequence | Judgment (inferred) and Execution (observed) | Execution's actions are also the main evidence for Judgment's conclusion |

## 4. What P01 cannot meaningfully assess

| Indicator | Why not | Experience-level implication |
|---|---|---|
| **RES-1** recognizes knowledge gaps | A gap is visible only if the learner searches or asks, and knowledge base use isn't required. A learner who already knows the answer leaves no trace, and that is correct (DEC-0005). | Needs a scenario where the answer can't be reached without looking something up, and where the route is not signposted. |
| **RES-4** identifies when specialist expertise is needed | P01 has no legitimate need for a specialist. The representative sees notice history directly (DEC-0014, working preference in DEC-0008). | Needs a scenario with a real Ticketing Operations need (OQ-020). |
| **JUD-2** considers alternatives | Only optional (D23). Weighing pathways internally can't be observed. | Needs a scenario where comparing options is the task, for example advising on product fit. |
| **RC-5** closes professionally | Not in the inventory, and not defined. | Definition needed before any scenario can assess it (Q5). |
| **COM-1** listens actively (fully) | Only proxies are available. Voice-dependent signals are absent in text mode. | Voice scenarios, plus a definition of the observable signs (Q7). |
| The **sales and advising** half of the role | P01 is purely service. The role combines prospective-member advising with member service (brief §9). | The portfolio needs at least one advising scenario. |
| Financial transactions, the refund-or-credit choice (R18), delinquency | Excluded by D's "does not apply" list, because P01 happens before the charge. | Other scenarios. |

## 5. Scenario-level compared with experience-level coverage

**P01's profile** (descriptive, not a target): primarily **Judgment, Execution and Communication**; secondarily **Discovery and Resolution & Closure**; minimally **Resourcefulness**. That is a reasonable profile for an escalation-and-closure scenario. It is not a defect in P01.

Observations for designing across the experience:
- **Guaranteed, conditional and optional are different kinds of coverage.** At experience level it matters which indicators a scenario *guarantees* to exercise. Conditional opportunities depend on the member actor (D3, D17, D21, D22). Optional ones depend on the learner's choices (D13, D14, D23). P01's conditional coverage varies from run to run by design.
- **Mapping the portfolio** would need, for each scenario, its guaranteed indicators, its conditional and optional ones, and the indicators it can't assess. Section 1 of this document does that for P01.
- **Candidate gaps for a later scenario**, raised for P02 planning only: RES-1, RES-4, JUD-2, the advising side of the role, and RC-5 once defined.

## 6. Questions for the owner and GPT

1. **Unit of assessment.** Are the bullets under each competency in DEC-0001 the units we assess against, or are they illustrative? Coverage resolution, and the reusable framework, depend on this.
2. **One competency per behavior, or several?** If a behavior can count toward several competencies, how do we avoid counting one piece of evidence more than once? D20 and D18 are the clearest cases.
3. **"Verifies relevant information" (Discovery).** Does this mean verifying facts, verifying identity, or both? Identity verification currently sits under Discovery in the behavior map. It may belong with Execution or Judgment, as policy compliance.
4. **Is investigating the systems part of Resourcefulness?** The brief's pathways treat "organizational resources or available systems" together. If investigating the CRM counts as Resourcefulness, P01's Resourcefulness coverage moves from limited to moderate, and Discovery and Resourcefulness overlap more.
5. **RC-5, "close the interaction professionally."** Define it, fold it into Communication, or drop it?
6. **Conditional coverage.** Should member actors be designed to guarantee certain triggers in some scenarios (fewer variation levers), or is run-to-run variation acceptable and handled at experience level?
7. **Active listening.** What observable signs count? Does the experience rely on voice scenarios to cover it?
8. **Escalation compared with specialist consultation.** Confirm that escalating for approval is evidence of Judgment (JUD-3), and that only consulting a specialist is evidence of Resourcefulness (RES-4).
9. **Signposted pathways.** DEC-0026 kept PRO-003's title as a legitimate job aid. At experience level, do you want some scenarios where the route is *not* signposted, so RES-1 and RES-2 can be observed?
10. **Discriminating behaviors.** When the member volunteers information, D6 is satisfied without any learner skill being shown. Should the framework separate "requirement met" from "evidence of skill"?
