---
id: DES-ASMF
title: Reusable assessment framework
status: approved framework (DEC-0005, DEC-0011, DEC-0024, DEC-0033 to DEC-0038); layer 2 criteria not yet developed
version: 1.0.0
date: 2026-12-19
decisions: [DEC-0005, DEC-0011, DEC-0015, DEC-0024, DEC-0033, DEC-0035, DEC-0036, DEC-0037, DEC-0038]
related: [design/competency-framework.md, design/assessment-principles.md, design/evidence-vocabulary.md]
---

# Reusable assessment framework

This is the canonical description of how TicketSim turns evidence from an interaction into an assessment. It brings the approved decisions together in one place.
- `design/assessment-principles.md` is the short index of principles.
- `design/competency-framework.md` holds the behaviors.

**Out of scope (DEC-0038):**
- criteria for each behavior
- critical-error rules for specific scenarios
- numerical scoring or weighting
- pass/fail or readiness determinations
- learner-facing coaching specifications
- how longitudinal assessment works

## 1. Structure

**Content hierarchy (DEC-0033 §1, DEC-0037)**
- *Competency*: one of the six.
- *Behavior*: 23 in total, with stable IDs.
- *Aspect*: where a behavior has distinct aspects, such as JUD-03.
- *Scenario-specific evidence*.

**Three assessment layers (DEC-0038 §4)**

| Layer | What it holds | Status |
|---|---|---|
| 1. Universal classification standards | The five classifications and the rules in §3 to §8 of this document | **Approved** |
| 2. Reusable behavior-specific criteria | What each classification looks like for each of the 23 behaviors. *Not applicable* and *Insufficient evidence* are inherited from layer 1 unless a behavior needs its own guidance. | **Not developed.** The owner and GPT lead this. The proposed order is one competency at a time, starting with Discovery. |
| 3. Scenario-specific evidence | Each scenario's evidence inventory, such as P01 D2. It puts layer 2 into context; it doesn't rebuild it. | P01 D2 prospective draft |

## 2. Five assessment dimensions (DEC-0038 §10)

These are recorded separately and **never collapsed into an overall rating**.

| Dimension | What it records | Classification scheme | Source |
|---|---|---|---|
| **Task fulfillment** | Whether each scenario requirement was met | Fulfilled / Partially fulfilled / Not fulfilled / Not applicable, with external blockers noted separately | DEC-0035 |
| **Behavioral performance** | Performance on each applicable behavior, and each aspect where defined | The five classifications (§3) | DEC-0038 §1 |
| **Critical errors** | Material violations, each with separate findings for the violation, the consequence and the recovery | One finding per rule (§9). Not a classification. | DEC-0038 §9 |
| **Assistance and recovery** | The context in which performance happened: what help was given, and what errors were made and corrected | Descriptive. Categories in §6 and §7. | DEC-0038 §5–6 |
| **Evidence limitations** | What couldn't be observed or reliably concluded: transcript gaps, unresolved contradictions, modality limits | Descriptive. It explains any *Insufficient evidence* findings. | DEC-0036, DEC-0038 §8 |

The full internal assessment is kept. Learner-facing coaching is selective and prioritized, and findings that aren't shown are still retained (DEC-0038 §10).

## 3. Layer 1: universal classifications (DEC-0038 §1)

| Internal | Definition | What the learner sees (DEC-0005) |
|---|---|---|
| **Demonstrated** | Sufficient evidence shows the learner met the applicable behavioral expectation. | Demonstrated |
| **Partially demonstrated** | The learner showed the behavior, but with a meaningful shortfall in quality, completeness or appropriateness. The finding must name the specific shortfall and why it matters. | Partially demonstrated |
| **Missed opportunity** | An applicable opportunity existed, but the learner left out the expected behavior or acted against it. Requires an applicable opportunity **and** sufficient evidence. | "Opportunity to practice" |
| **Not applicable** | The circumstances didn't call for the behavior. | Left out |
| **Insufficient evidence** | The available evidence can't reliably show whether the expectation was met. | Disclosed where relevant, never as a failure |

Classifications describe **observed performance in one interaction**. They don't describe ability or mastery.

## 4. Meaningful shortfalls (DEC-0038 §2)
- A shortfall is judged by its effect on **effectiveness, risk and the member's experience**.
- Minor imperfections and differences in style don't automatically lower a classification.

## 5. Applicability and evidence sufficiency
- **Applicability** comes from the scenario facts, organizational requirements and interaction circumstances, not only from the learner's chosen pathway. An incorrect pathway can't erase an applicable requirement (DEC-0011, DEC-0038 §3).
- **Opportunity types** are Core, Conditional and Optional. A conditional opportunity that never came up is never penalized (DEC-0033 §5).
- **Sufficiency:**
  - The absence of positive evidence isn't a shortfall. An observable omission, backed by sufficiently complete evidence, is (DEC-0038 §3).
  - Accessing a resource isn't the same as applying it.
  - Learners aren't required to narrate their reasoning.
  - Intent isn't inferred when the evidence can't tell intents apart (DEC-0036).
- **Avoid multiplying penalties:** identify the *originating* shortfall, its *downstream consequences*, and any *independently supported* further shortfalls (DEC-0038 §3). See the dependency note on DEC-0011's example in §11.
- **Premature assurances** are assessed against the state at the time the statement was made. A later success can make one less significant, but doesn't erase it (DEC-0037).

## 6. Interpreting evidence

**Aspects (DEC-0037).**
- Each aspect may carry its own evidence, findings and coaching.
- Consolidate redundant findings, not distinct development needs.
- Strength in one aspect must not hide weakness in another.

**Repeated opportunities (DEC-0038 §7).**
- Keep each observation and assess the overall pattern.
- Don't average mechanically, and don't default to the worst observation.
- Consider frequency and significance.
- Keep meaningful positive evidence even within a *Partially demonstrated* finding.

**Conflicting evidence (DEC-0038 §8).**
- Decide which source is authoritative for each claim.
- Tell real contradictions apart from complementary evidence about different aspects.
- An unresolved, material contradiction makes the affected findings *Insufficient evidence*. Unrelated findings stand.

**Shared evidence (DEC-0033 §2).** One piece of evidence can support distinct behaviors. Coaching is consolidated.

## 7. Errors and recovery (DEC-0024, DEC-0038 §5)

| Situation | Meaning |
|---|---|
| Exploration, no error | Viewing or navigating without submitting anything. **Not an error** (DEC-0024). |
| Independent recovery | The learner spots and corrects the error themselves |
| Prompted recovery | The error is corrected after a prompt, such as a system block, the member or instructional support |
| Incomplete recovery | The correction doesn't fully address the error or its consequences |

- Assess the original error and the recovery **separately**, then decide the classification.
- Consider severity, independence, timeliness and completeness.
- Effective correction addresses the original error and, where possible, its consequences.
- A minor error that was effectively corrected doesn't have to prevent *Demonstrated*. A meaningful error may still warrant *Partially demonstrated* after recovery. These are guidelines, not automatic rules.
- Attempted and completed actions are kept distinct. A blocked attempt is not an unauthorized completed transaction (DEC-0015, DEC-0024).

## 8. Assistance and independence (DEC-0038 §6)
- Distinguish **real workplace support** (specialists, supervisors, procedures) from **instructional support** (guided-practice suggestions, DEC-0033 §10).
- Judge how much the assistance **replaced** the learner's own reasoning or action. Assistance isn't a shortfall in itself, and appropriate reliance on expertise or authority isn't penalized.
- A learner can show Resourcefulness, Execution and Judgment (recognizing limits) without independently working out the resolution pathway.
- The context of any assistance is kept alongside the findings.

## 9. Critical errors (DEC-0038 §9)

A **separate dimension**, not a sixth classification. It is defined by unacceptable material risk, significant harm, or a breach of a non-negotiable requirement.

**Candidate categories:** privacy and security · financial integrity · authority violations · material misinformation · record integrity.

**Required content of every critical-error rule** (this is the structure; no rules have been written):

| Field | Content |
|---|---|
| Prohibited action or omission | |
| Organizational requirement it rests on | The rule ID it comes from |
| Trigger conditions and the point the violation occurs | |
| Do attempted violations count? | Must be consistent with DEC-0015 and DEC-0024 for blocked attempts |
| Why it carries consequences | |
| How risk, actual consequences and recovery are taken into account | Actual, potential or prevented consequence; any mitigation afterward |

**Findings:** keep separate findings for the violation, the consequence and the recovery. A critical error can't be offset by unrelated strengths, and recovery doesn't automatically erase it. Learner-facing feedback explains **why** it matters. **No pass/fail or readiness determinations.**

The "critical-error candidate" entries in the behavior map and in P01 D2 stay *candidates*. They become rules only through the specification above.

## 10. Longitudinal development (DEC-0038 §11)

An individual interaction assessment is separate from a developing competency profile.
- **Consistency:** repeated demonstrations in similar situations.
- **Transfer:** demonstrations in unfamiliar situations, which are stronger evidence.

Rules:
- Keep each interaction's scenario complexity, assistance, applicable opportunities and recency.
- Don't average across interactions.
- No permanent labels, and no mastery claimed from one success.

**How this works is deferred** until the practice and coaching experiences are designed.

## 11. Dependency notes (for owner review)

- **DEC-0011's worked example and "without multiplying penalties."** DEC-0011's example says a learner who takes the standard pathway after a failed delivery "still gets 'hold not initiated' evaluated as a missed opportunity." Under DEC-0038 §3, the missing hold looks like a **downstream consequence** of the originating pathway shortfall (JUD-04), not automatically an independent shortfall. The requirement still applies (DEC-0011 stands). What's open is whether the omission is recorded as a separate *Missed opportunity* under EXE-01, or as a consequence attached to the JUD-04 finding (OQ-066).
- **There's no category for "no recovery".** The four situations in §7 don't name the case where an error is never corrected. DEC-0024 called it "repeated failures or giving up." Is it *incomplete recovery*, or a fifth descriptor? (OQ-067)
- **What counts as prompted.** Is a system block (SER-05) a prompt? A system block is real workplace support, but if it counts as prompting, almost every recovery in P01 is "prompted". (OQ-068)
- **Authoritative sources need naming.** §6 needs a default list of authoritative sources for each type of claim. For example: the system log for actions; the transcript for what was said; documentation for what was recorded; the knowledge base for what policy requires. (OQ-069)
