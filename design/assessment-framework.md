---
id: DES-ASMF
title: Reusable assessment framework
status: approved framework (DEC-0005, DEC-0011, DEC-0024, DEC-0033 to DEC-0041); layer 2 criteria accepted (DEC-0044)
version: 1.6.1
date: 2026-12-19
decisions: [DEC-0005, DEC-0011, DEC-0015, DEC-0024, DEC-0033, DEC-0035, DEC-0036, DEC-0037, DEC-0038, DEC-0039, DEC-0040, DEC-0041, DEC-0042, DEC-0043, DEC-0045, DEC-0046, DEC-0053, DEC-0055]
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
- *Behavior*: **22** in total, with stable IDs (DEC-0041 §3 corrects an earlier "23").
- *Aspect*: where a behavior has distinct aspects, such as JUD-03.
- *Scenario-specific evidence*.

**Three assessment layers (DEC-0038 §4)**

| Layer | What it holds | Status |
|---|---|---|
| 1. Universal classification standards | The five classifications and the rules in §3 to §8 of this document | **Approved** |
| 2. Reusable behavior-specific criteria | What each classification looks like for each of the 22 behaviors. Documented in `design/behavior-criteria.md` (DES-CRIT). *Not applicable* and *Insufficient evidence* are inherited from layer 1 unless a behavior needs its own guidance. | **Approved and accepted (DEC-0044).** |
| 3. Scenario-specific evidence | Each scenario's evidence inventory, such as P01 D2. It puts layer 2 into context; it doesn't rebuild it. | P01 criteria (L3) and D2 **accepted** (DEC-0051) |

## 2. Five assessment dimensions (DEC-0038 §10)

These are recorded separately and **never collapsed into an overall rating**.

| Dimension | What it records | Classification scheme | Source |
|---|---|---|---|
| **Task fulfillment** | Whether each scenario requirement was met | Fulfilled / Partially fulfilled / Not fulfilled / Not applicable, with external blockers noted separately | DEC-0035 |
| **Behavioral performance** | Performance on each applicable behavior, and each aspect where defined | The five classifications (§3) | DEC-0038 §1 |
| **Critical errors** | Material violations, each with separate findings for the violation, the consequence and the recovery | One finding per rule (§9). Not a classification. | DEC-0038 §9 |
| **Assistance and recovery** | The context in which performance happened: what help was given, and what errors were made and corrected | Descriptive. Categories in §6 and §7. | DEC-0038 §5–6 |
| **Evidence limitations** | What couldn't be observed or reliably concluded: transcript gaps, unresolved contradictions, modality limits | Descriptive. It explains any *Insufficient evidence* findings. | DEC-0036, DEC-0038 §8 |

**During-call requirements and after-call work (DEC-0055).** Approved wording:

> Establish a reusable assessment principle distinguishing during-call requirements from permissible after-call work (ACW).
>
> During-call requirements include actions that:
> - Materially affect the member's outcome or protection.
> - Require member participation, clarification or authorization.
> - Enable accurate communication of the resolution or next steps.
> - Are explicitly required by policy before the conversation ends.
>
> After-call work may include administrative activities that document, supplement or finalize an established course of action without materially changing the member's outcome or communicated expectations.
>
> A guiding question for scenario design:
>
> "If the representative never completed this action after hanging up, would the member's situation, protection or communicated expectations materially change?"
>
> Individual policies may establish specific exceptions.
>
> Do not automatically classify permissible ACW as delayed execution.
>
> Recognize after-call recovery independently. Preserve any established critical finding, actual outcome and prevented consequences.

**Coaching** is defined in `design/coaching-framework.md` (DEC-0057); `design/coaching-crosswalk.md` maps these dimensions to it.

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
  - Accessing a resource isn't the same as applying it. Purposeful selection and access, shown by context and sequence, can show RES-02 on its own; RES-03 needs application (DEC-0045).
  - Learners aren't required to narrate their reasoning.
  - Intent isn't inferred when the evidence can't tell intents apart (DEC-0036).
- **Avoid multiplying penalties (DEC-0038 §3, DEC-0039).** Distinguish the *originating* shortfall, its *downstream consequences*, and any *further shortfalls the evidence independently supports*. **Accountability follows the required outcome; attribution to a behavior follows the evidence.**

  | Situation | Behavioral finding | Task fulfillment | Missing action |
  |---|---|---|---|
  | Wrong pathway, so a required action is never taken | Originating shortfall: the **earliest one the evidence supports** (DEC-0042), for example DIS-01, DIS-02, RES-02, RES-03, JUD-01, or JUD-04 when facts and policy were correct | Required task: *Not fulfilled* | Kept as an explicit finding **linked to** the originating shortfall. Not automatically an Execution shortfall. |
  | Right action identified, but not carried out | Execution shortfall assessed **separately** | Required task: *Not fulfilled* | Execution finding |
- **Attributing the primary shortfall (DEC-0042).** When several behaviors could explain the same incorrect outcome, the primary shortfall is the **earliest shortfall the evidence supports**, not an assumption about where the reasoning broke down. Different origins mean different development needs and different coaching. If the origin can't be reliably identified, keep the observable shortfall and don't invent a diagnosis. Shortfalls that are independently supported are assessed separately. This is not a fixed hierarchy of competencies.
- **Undetermined origin (DEC-0043).** Keep an observable shortfall distinct from its cause. Record it under the behavior the evidence directly supports, even when the origin is undetermined. JUD-04 may capture an observed inappropriate decision where sufficient information and opportunity are established, but unsuccessful outcomes are **not** attributed to JUD-04 automatically. Assess earlier behaviors independently, using *Insufficient evidence* where warranted. Record task fulfillment separately. Coaching doesn't invent an underlying development need.
- **Downstream behaviors (DEC-0045, universal by DEC-0046).** An applicable downstream behavior that can't be independently assessed because of an originating shortfall is *Insufficient evidence*, not automatically *Missed opportunity*. Actual task fulfillment is recorded separately. Every *Not applicable* and *Insufficient evidence* finding states its reason, naming the originating shortfall where known.
- **System state and enforcement (DEC-0045, universal by DEC-0046).** Neither alone shows learner skill. Assess the learner's observable contribution, without requiring artificial confirmation actions or narration.
- **Published expectations only (DEC-0046).** An assessment expectation never rests on unpublished guidance or a missing policy reference.
- **Reasonably available information (DEC-0041). Representative performance is assessed against the information **reasonably available to the representative at that point** in the interaction. It is not assessed against privileged evaluator knowledge, designer-only scenario facts, or the member's undisclosed thoughts, beliefs or understanding.
  - Assess reasonable efforts (for example, to confirm understanding), not internal states nobody can observe.
  - Ordinary conversational confirmation is accepted when the circumstances make it appropriate. Further clarification is required when observable signs reasonably call for it.
  - A misunderstanding the representative couldn't reasonably detect is not a shortfall.
  - Keep the evaluator's ground truth (canonical scenario facts, persona files) separate from what the representative could access (DEC-0039).
  - **Scope (DEC-0043).** This principle governs *behavioral* assessment. Task fulfillment records actual outcomes, with external blockers recorded separately. Critical-error rules define their own trigger conditions.
  - *Insufficient evidence* concerns the evaluator's ability to establish the **representative's performance**, not the ability to prove the member's internal comprehension (DEC-0043).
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

**Conflicting evidence (DEC-0038 §8, DEC-0039).**
- Decide which source is authoritative for each claim, using the default mapping below.
- Tell real contradictions apart from complementary evidence about different aspects.
- An unresolved, material contradiction makes the affected findings *Insufficient evidence*. Unrelated findings stand.

**Default authoritative sources (DEC-0039)**

| Claim | Authoritative source |
|---|---|
| What the representative communicated | Conversation record |
| Attempted and completed system actions | System event log |
| Resulting system changes | Final system state |
| Organizational permissions and requirements | Canonical policies and procedures |
| The representative's documentation | Saved documentation |
| Assistance provided | Assistance event record |
| What the member communicated | Conversation record |
| Objective scenario facts | Canonical scenario facts and the relevant system records |

- Being the authoritative source doesn't make the evidence reliable. For example, a transcription error in the conversation record is still an evidence limitation.
- Distinguish **objective scenario truth** from **what the learner could reasonably access**. A learner is assessed on what they could know or find out, not on designer-only facts.
- Use more than one source where a finding needs it. Document contextual exceptions and unresolved material contradictions.

**Shared evidence (DEC-0033 §2).** One piece of evidence can support distinct behaviors. Coaching is consolidated.

## 7. Errors and recovery (DEC-0024, DEC-0038 §5, DEC-0039)

**Descriptors:** Exploration · Independent recovery · Prompted recovery · Incomplete recovery · No recovery. These are **not mutually exclusive**. How a recovery started is recorded separately from how far it got.

| Recorded separately | Values |
|---|---|
| **Was there an error?** | Exploration only (viewing or navigating without submitting; **not an error**, DEC-0024), or a submitted action, statement or omission |
| **How recovery started** | *Independent* (the learner started it) or *prompted* (it followed feedback; see the table below) |
| **How far recovery got** | *Full correction* (DEC-0040); *incomplete recovery* (the error or its consequences are only partly addressed); *no recovery* |
| **Observable steps** | **Recognition** (said or shown), **corrective action** (submitted), **correction outcome** (the resulting state) |

**Don't infer that the learner was unaware just because no corrective action followed** (DEC-0039). If recognition can't be observed, that part is *Insufficient evidence*, not a shortfall.

**Feedback and prompted recovery (DEC-0039).** System feedback can start a prompted recovery. Receiving feedback isn't, by itself, dependence or poor performance. For each piece of feedback, record:

| Field | Values |
|---|---|
| Source | System · member · workplace resource · instructional support |
| Specificity | Alerts to a problem · identifies the cause · provides the solution |
| What the learner did independently afterward | What the learner worked out and corrected without further help |

Feedback that points out a problem is different from guidance that replaces the learner's reasoning. Where the evidence supports it, keep evidence of independent Resourcefulness, Judgment and Execution during the recovery.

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

**Categories (DEC-0053):** Privacy and Information Security · Financial Integrity · Authority Violations · Material Misinformation · Record Integrity · Service Continuity and Follow-Through.

**Evaluation outcomes (DEC-0053):** *Established*, *Not established* or *Indeterminate*. These aren't behavior classifications. An indeterminate outcome is recorded with the evidence limitations; it isn't a violation and doesn't lead to coaching that assumes wrongdoing. A separate review flag may be added.

**Required content of every critical-error rule.** The approved rules CE-01 to CE-10 are in `design/critical-error-framework.md` (DEC-0052):

| Field | Content |
|---|---|
| Prohibited action or omission | |
| Organizational requirement it rests on | The rule ID it comes from |
| Trigger conditions and the point the violation occurs | Must state explicitly the relevant **knowledge, opportunity and control** of the representative (DEC-0043) |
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

## 11. Dependency notes

The four notes raised with v1.0.0 were resolved by DEC-0039: OQ-066 (downstream consequences; DEC-0011's example amended), OQ-067 (recovery descriptors), OQ-068 (feedback), OQ-069 (authoritative sources).

**Deferred to system interaction design (OQ-070, DEC-0040).** System messages reflect authentic workplace safeguards and are not made deliberately vague. Their specificity is accounted for in assessment through the feedback fields in §7. Background: The *specificity* of system feedback now affects assessment. The system enforcement requirements say a blocked action returns "an explanation" (SER-02, SER-05), but they don't say how specific it is. For example, P01's "supervisor approval required" arguably *identifies the cause* of the block without *providing the solution*. Each scenario's block messages should be designed knowing their specificity level, and the level should be recorded.
