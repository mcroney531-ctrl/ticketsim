---
id: DES-CRIT
title: Reusable behavior-specific assessment criteria (assessment layer 2)
status: documented; criteria approved by owner (DEC-0041, refined by DEC-0042, DEC-0043); documentation pending final independent review and owner acceptance
version: 1.2.0
date: 2026-12-23
prepared_by: Claude (documentation and reconciliation only)
source: TicketSim Behavior Criteria Working Session packet (owner and GPT), reconciled against the repository at e1a08cb
decisions: [DEC-0033, DEC-0034, DEC-0035, DEC-0036, DEC-0037, DEC-0038, DEC-0039, DEC-0040, DEC-0041, DEC-0042, DEC-0043]
related: [design/assessment-framework.md, design/competency-framework.md]
---

# Reusable behavior-specific assessment criteria

> **v1.2.0: approved wording plus approved refinements.** Everything below the conventions heading, including each behavior's purpose, criteria, considerations, examples and notes, uses the **exact approved wording** of the working-session packet (DEC-0041). Canonical behavior titles are used for the headings. The only additions are the approved principles marked **[Approved addition]**.

This is **layer 2** of the assessment architecture (`design/assessment-framework.md` §1). It covers the **22** canonical behaviors. *Not applicable* and *Insufficient evidence* use the universal definitions unless a behavior has its own guidance. Scenario evidence inventories (layer 3) put these criteria in context.

## Reusable assessment conventions

The criteria for each behavior specify a purpose and the three classifications for applicable, assessable performance. The remaining two classifications inherit the universal definitions in the approved assessment framework.

| Classification | General meaning |
|---|---|
| Demonstrated | Sufficient evidence establishes that the applicable behavioral expectation was met. |
| Partially demonstrated | The behavior was exhibited, but with a meaningful deficiency in quality, completeness or appropriateness. |
| Missed opportunity | An applicable opportunity existed, but the behavior was omitted or the learner acted contrary to it. |
| Not applicable | The situation did not call for the behavior. |
| Insufficient evidence | The available evidence cannot reliably establish the behavior. |

A meaningful deficiency is contextual: consider its impact on the effectiveness of the interaction, operational risk, and member experience. Do not convert these classifications into points, percentages, professional readiness judgments, or a pass/fail scheme.

The existing framework governs applicability, evidence sufficiency, task fulfillment, assistance, errors and recovery, critical errors, and overlapping evidence. These are separate assessment considerations; completing a task does not automatically establish skill.

### Cross-cutting decisions reinforced in this session

- **Observe behavior, not presumed cognition.** Where a behavior describes understanding, recognizing or considering something, the criteria must identify how it becomes observable. Subsequent questions, explanations, decisions and actions can provide evidence; learners do not have to narrate their internal reasoning.
- **Assess against what the learner could reasonably know.** The evaluator may have access to hidden scenario or member-persona information that the representative does not. Do not establish a deficiency using undisclosed information, hidden thoughts, or genuine confusion the representative could not reasonably detect.
- **Context determines sufficiency.** A brief response may be entirely appropriate for a routine matter; a consequential decision or ambiguous situation may need more explanation, investigation or clarification. Do not prescribe scripts, question counts, word counts, a fixed order, or otherwise unnecessary observable actions.
- **Separate the expectation from its evidence.** The same exchange may support several behaviors, but each behavior assesses a distinct expectation. Do not multiply one originating shortfall across downstream consequences. A missing required outcome still belongs in the task-fulfillment record.
- **Separate skill from task completion.** A learner may satisfy an operational requirement with help without independently demonstrating the underlying judgment. For example, a representative who receives explicit instructions about the correct action may still execute it accurately; the correct outcome alone cannot establish independent Judgment. Consider assistance source, specificity, and what the learner demonstrated independently before and afterward.
- **Preserve recovery and critical-error distinctions.** A correction is not the same as an absence of error. Record what was wrong, how it was corrected, how recovery started, how complete it was, and any actual or potential consequence, in accordance with the approved framework. Critical errors remain separate from the behavior classification. Their significance must be grounded in the action's consequence or material risk, rather than merely a label.
- **Examples illustrate, not prescribe.** They are ways behavior may manifest; do not turn them into mandatory dialogue, a sequence, or P01-specific requirements.
- **Working design recommendation, not a new approved rule:** resolve OQ-070 during system interaction design. Authentic system messages should not be made deliberately vague to increase assessment difficulty; their actual specificity should be represented in evaluation. Retain the existing recovery label “full correction” unless the owner decides otherwise.

### Approved additions since the working session

- **[Approved addition, DEC-0041] Aspects and quality criteria.** JUD-03 has three aspects (identity verification, caller authorization, representative authority). COM-01 has two (Clarifies, Responds). EXE-02's accuracy, relevance and sufficiency are qualities of the record, not aspects. None is scored separately.
- **[Approved addition, DEC-0041] Reasonably available information.** Assess performance against information reasonably available to the representative at that point in the interaction, not privileged evaluator knowledge or the member's undisclosed thoughts, beliefs or understanding (`design/assessment-framework.md` §5).
- **[Approved addition, DEC-0042] Attribution.** When several behaviors could explain one incorrect outcome, the primary shortfall is the **earliest shortfall the evidence supports**, not an assumed breakdown in reasoning. If the origin can't be reliably identified, keep the observable shortfall without inventing a diagnosis. Independently supported shortfalls are assessed separately. There is no fixed hierarchy of competencies.
- **[Approved addition, DEC-0043] Undetermined origin.** Keep an observable shortfall distinct from its underlying cause. Record the shortfall under the behavior the evidence directly supports, even if its origin is undetermined. Assess earlier behaviors independently, using *Insufficient evidence* where applicable and warranted. Record task fulfillment separately. Coaching addresses observable performance without inventing an underlying development need.
- **[Approved addition, DEC-0043] Scope of the reasonably-available-information principle.** It governs behavioral assessment. Task fulfillment records actual outcomes, with external blockers recorded separately. Critical-error specifications define their own trigger conditions, including relevant knowledge, opportunity and control.
- **[Approved addition, DEC-0043] Insufficient evidence** concerns the evaluator's ability to establish the representative's performance, not the ability to prove the member's internal comprehension.
- *Note:* the working recommendation above on OQ-070 and "full correction" was later decided in DEC-0040.

---

## Discovery

### DIS-01 — Asks purposeful questions.

**Purpose:** Obtains information needed to understand the situation and advance the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Asks relevant, appropriately targeted questions that address meaningful information gaps. |
| Partially demonstrated | Asks useful questions but leaves meaningful, reasonably discoverable gaps or introduces unnecessary friction through ineffective questioning. |
| Missed opportunity | Fails to ask necessary questions or relies on unsupported assumptions despite an applicable opportunity. |

**Assessment considerations**

- Judge questions against what the representative already knows and reasonably needs to establish.
- Do not require a predetermined number, sequence or wording of questions.
- Information volunteered by the member may eliminate the need for a question.
- Unsuccessful questioning does not necessarily indicate poor questioning skill.
- Unnecessary repetition may provide evidence under COM-01 without automatically creating a second deficiency under DIS-01.

### DIS-02 — Establishes and confirms relevant facts as needed.

**Purpose:** Establishes a sufficiently accurate understanding of the situation to support informed decisions and actions.

| Classification | Criteria |
|---|---|
| Demonstrated | Establishes relevant facts and appropriately confirms information when uncertainty, inconsistency or risk warrants it. |
| Partially demonstrated | Establishes useful facts but leaves meaningful uncertainties unresolved or relies on inadequately confirmed information. |
| Missed opportunity | Fails to establish essential, reasonably discoverable facts or proceeds on materially unsupported assumptions. |

**Assessment considerations**

- Facts may be established through member communication, system records, organizational resources or appropriate consultation.
- Information volunteered by a member can demonstrate DIS-02 without demonstrating DIS-01.
- Confirmation should be proportionate to uncertainty and risk. Not every fact needs independent verification.
- Distinguish factual discovery from formal identity verification, which is addressed in Judgment and Execution.
- Evaluate what the representative reasonably needed to know, not every available detail.
- DIS-01 evaluates the questioning method; DIS-02 evaluates the accuracy and sufficiency of the facts established.

**Illustrative distinction:** Excellent questions may still fail to reconcile conflicting information. Alternatively, the relevant facts may be established without many questions.

### DIS-03 — Identifies underlying needs before recommending or taking action.

**Purpose:** Establishes the member's underlying goal, relevant circumstances and constraints before recommending or taking action.

| Classification | Criteria |
|---|---|
| Demonstrated | Identifies the relevant underlying need and demonstrates its consideration through subsequent questions, explanations, recommendations or actions. |
| Partially demonstrated | Identifies some relevant needs but overlooks meaningful circumstances or constraints that could affect the response. |
| Missed opportunity | Proceeds without establishing a relevant underlying need despite a meaningful opportunity to do so. |

**Assessment considerations**

- Do not assume every request has a hidden or complex underlying need.
- Accept explicitly stated needs without unnecessary probing.
- Distinguish understanding the member's needs from selecting the appropriate solution (Judgment).
- Respect the member's preferences and decisions.
- Identifying a need does not authorize overriding a member's request or steering them toward an unwanted alternative. The goal is not sales or retention for its own sake.
- **[Approved addition, DEC-0043]** Understanding underlying needs is distinct from presenting alternatives. Presenting alternatives requires the member's consent to discuss them (DEC-0026 §3). Alternatives must not obstruct or delay a request the member is entitled to make, and the member keeps control of the decision. DIS-03 can be fully demonstrated even when the member declines alternatives.

**Observable evidence may include:**

- Asking what prompted the request.
- Clarifying priorities or constraints.
- Referencing a stated need when discussing options.
- Adapting investigation or response to the circumstances.

None of these individual techniques is mandatory.

**Illustrative examples**

- A member seeking cancellation because they cannot attend 20 games may benefit from a smaller package; a member permanently relocating may not.
- Explicit confirmation: “Okay, so you're looking to reduce your financial commitment rather than give up your membership entirely.”
- **[Approved addition, DEC-0043]** A member requests cancellation because they can no longer attend enough games to justify their membership. After establishing that underlying need and receiving consent to discuss alternatives, the representative explores a more suitable membership option. *(Replaces the working session's "applied understanding" example.)*

The owner specifically questioned how “understands” could be evaluated. The final criteria reflect the observable manifestation of understanding, including the owner's example of a representative saying “Okay so you're _____” and then going down the appropriate path. Restating the need is not mandatory if subsequent actions demonstrate that it was established and considered.

**Boundary:** COM-01 concerns accurately interpreting and responding to member communication; DIS-03 establishes what the member is trying to accomplish; JUD-04 determines the appropriate response. One exchange may support all three distinct expectations.

---

## Resourcefulness

### RES-01 — Recognizes gaps in knowledge or available information.

**Purpose:** Identifies when additional information, guidance or expertise is needed to proceed responsibly.

| Classification | Criteria |
|---|---|
| Demonstrated | Responds to a meaningful information gap or uncertainty by identifying what needs to be established before proceeding. |
| Partially demonstrated | Recognizes some information gaps but overlooks other consequential uncertainties or proceeds before adequately addressing them. |
| Missed opportunity | Proceeds on unsupported assumptions despite a reasonably identifiable information gap that warrants further investigation. |

**Observable evidence may include:** identifying conflicting records, articulating uncertainty, directing investigation toward missing information, or recognizing the need for specialist expertise.

**Assessment considerations**

- The learner need not verbalize uncertainty or narrate their reasoning.
- Routine resource access alone does not establish recognition of a gap.
- Distinguish recognition (RES-01), appropriate resource selection and access (RES-02), and information application (RES-03).
- Use Insufficient evidence when purposeful recognition cannot be reliably distinguished from habitual checking.
- The learner does not need to know the answer; the expectation is recognizing that the information currently available is insufficient.

### RES-02 — Identifies and accesses appropriate resources, systems or expertise.

**Purpose:** Obtains relevant information or assistance through appropriate organizational resources.

| Classification | Criteria |
|---|---|
| Demonstrated | Selects and accesses resources, systems or expertise suited to the information need. |
| Partially demonstrated | Accesses useful resources but overlooks materially relevant sources, relies on less appropriate sources or introduces unnecessary investigative friction. |
| Missed opportunity | Fails to access reasonably available, relevant resources when needed or relies on inappropriate sources despite suitable alternatives. |

**Assessment considerations**

- Do not require a single source when multiple authoritative sources are appropriate.
- Assess appropriateness, not the number of resources accessed or time spent.
- Appropriate consultation can demonstrate Resourcefulness; it is not inherently dependence.
- Unsuccessful retrieval is not automatically a deficiency if information is unavailable, incomplete or outdated.
- Distinguish resource selection and access from interpretation and information application.
- Routine navigation alone is insufficient evidence.

**Illustrative example:** Conflicting renewal information may warrant checking the applicable policy, CRM notice history or consulting an appropriate specialist. The fit of the source to the need matters, not a predetermined sequence.

### RES-03 — Uses relevant information to advance the investigation or identify available options.

**Purpose:** Converts information obtained through investigation into meaningful progress toward addressing the member's needs.

| Classification | Criteria |
|---|---|
| Demonstrated | Uses relevant information to resolve uncertainties, narrow the investigation, identify available options or establish the next investigative step. |
| Partially demonstrated | Applies some relevant information but overlooks, misapplies or fails to reconcile consequential findings. |
| Missed opportunity | Obtains relevant information but disregards it or fails to use it despite a meaningful opportunity to advance the interaction. |

**Assessment considerations**

- Accessing or reading information is not, by itself, applying it.
- Application may be demonstrated through subsequent questions, investigation steps, explanations or actions.
- Do not require citations or narration of the information source.
- Distinguish identifying available options from weighing or selecting them (Judgment).
- Do not require a successful resolution when the information supports only further investigation or escalation.

**Illustrative example:** In P01, the finding that a renewal notice bounced redirects the investigation from the routine late-opt-out pathway to the notice-related pathway.

---

## Judgment

### JUD-01 — Interprets organizational policies accurately.

**Purpose:** Determines how applicable organizational requirements, permissions and restrictions relate to the member's situation.

| Classification | Criteria |
|---|---|
| Demonstrated | Accurately applies relevant policy provisions to the established circumstances, including applicable conditions and exceptions. |
| Partially demonstrated | Interprets relevant provisions correctly in part but overlooks or misinterprets a consequential condition, restriction or exception. |
| Missed opportunity | Materially misinterprets applicable policy or disregards a relevant requirement despite sufficient information and a reasonable opportunity to establish its meaning. |

**Assessment considerations**

- Interpretation can be demonstrated through explanations, recommendations, decisions or actions.
- Do not require policy citations, verbatim recall or narration.
- Distinguish interpretation from factual understanding and execution.
- In ambiguous situations, seeking appropriate clarification can demonstrate sound Judgment.
- Do not penalize a learner for unresolved contradictions or gaps in the policy itself.
- Verification, caller authorization and representative authority specifically belong under JUD-03.
- **[Approved addition, DEC-0043]** Assess JUD-01 for inaccurate information only when evidence establishes incorrect policy interpretation. If the cause of an inaccuracy can't be reliably established, assess the observable communication shortfall (COM-03 or COM-04) without inferring a policy knowledge deficiency.

**Illustrative example:** Recognizing that the standard renewal deadline has passed but overlooking the notice-related exception may represent a consequential policy-interpretation shortfall. **[Approved addition, DEC-0042]** JUD-01 is the primary shortfall only when the evidence shows the facts were established but the policy was misinterpreted.

### JUD-02 — Considers appropriate alternatives.

**Purpose:** Evaluates viable alternatives against the member's needs, established facts and organizational requirements.

| Classification | Criteria |
|---|---|
| Demonstrated | Meaningfully considers relevant alternatives and accounts for their suitability, limitations and implications. |
| Partially demonstrated | Considers some appropriate alternatives but overlooks a consequential option or inadequately accounts for relevant trade-offs. |
| Missed opportunity | Defaults to a particular option despite a meaningful opportunity to consider relevant alternatives that could materially affect the outcome. |

**Observable evidence may include:** comparing membership options, eliminating unsuitable options, explaining a trade-off, or adapting a recommendation to the member's circumstances.

**Assessment considerations**

- Do not require multiple alternatives when only one is appropriate.
- Do not require every considered alternative to be presented to the member.
- Respect member preferences, consent requirements and decisions.
- Do not manufacture options simply to create assessment evidence.
- RES-03 identifies available options; JUD-02 evaluates them; JUD-04 selects an appropriate response.

**Illustrative examples:** A Silver member concerned about cost might benefit from consideration of Bronze. A member who is relocating and has made a settled decision may not benefit from further alternatives. Pushing unwanted alternatives can undermine the interaction. Meaningful consideration is the expectation, not mandatory option generation.

### JUD-03 — Recognizes applicable authorization requirements and limitations of authority.

**Purpose:** Identifies the permissions, verification requirements and authority boundaries governing an interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Recognizes and respects applicable authorization requirements and authority limitations when determining how to proceed. |
| Partially demonstrated | Recognizes some applicable requirements but overlooks or misinterprets a consequential authorization condition or authority limitation. |
| Missed opportunity | Disregards or fails to recognize an applicable authorization requirement or authority limitation despite a reasonable opportunity to establish it. |

**Behavioral aspects**

| Aspect | What it concerns |
|---|---|
| Identity verification | Recognizes when verification is required before disclosure or action. |
| Caller authorization | Establishes whether the caller's role permits the requested access or action. |
| Representative authority | Distinguishes actions that can be performed independently from those requiring approval or escalation. |

**Assessment considerations**

- Recognizing an obligation is distinct from completing the procedure (Execution).
- Appropriate escalation can demonstrate sound Judgment; it is not evidence of a lack of independence.
- System enforcement is not, by itself, proof the learner recognized the requirement.
- Assess attempted violations and recovery under the approved framework.
- Preserve distinct findings across the applicable aspects; a strength in one must not hide a consequential deficiency in another.
- Assess critical errors separately.
- **[Approved addition, DEC-0043]** **Unauthorized promises.** JUD-03 applies when evidence establishes that the representative incorrectly represents or exercises their authority. An unsupported promise does not on its own establish that the representative misunderstood their authority. That is assessed under COM-03.
  - "I can approve your cancellation myself.": JUD-03.
  - "It needs supervisor approval, but I'm sure they'll approve it.": COM-03.
  - "Your cancellation will be approved.": COM-03, unless additional evidence establishes a distinct authority shortfall.

**Illustrative example:** A representative correctly verifies the caller but improperly promises that an exception will be approved. These involve distinct aspects of JUD-03.

### JUD-04 — Determines an appropriate course of action.

**Purpose:** Determines a viable response that addresses the member's needs within organizational requirements and available authority.

| Classification | Criteria |
|---|---|
| Demonstrated | Selects an appropriate course of action supported by established facts, member needs and applicable organizational requirements. |
| Partially demonstrated | Selects a generally appropriate course of action but overlooks a consequential consideration or includes an inappropriate component. |
| Missed opportunity | Selects a materially inappropriate course of action or fails to determine a viable next step despite sufficient information and opportunity. |

**Assessment considerations**

- Multiple courses of action may be equally appropriate.
- Escalation, consultation or further investigation can be sound courses of action.
- Evaluate the information reasonably available when the decision was made, not with hindsight.
- Distinguish selecting an action from executing it.
- A correct outcome alone does not establish sound Judgment when the evidence indicates incorrect reasoning or does not support independent selection.
- Do not require narration of the reasoning.
- **[Approved addition, DEC-0043]** JUD-04 may capture an observed inappropriate decision where sufficient information and reasonable opportunity are established. Do not automatically attribute unsuccessful outcomes to JUD-04. Assess earlier behaviors independently (DEC-0042).

**Illustrative example:** In P01, applying a notice-related hold and referring the cancellation request to a supervisor can represent an appropriate course of action even though the cancellation has not been resolved.

---

## Communication

### COM-01 — Listens actively.

**Purpose:** Accurately establishes the meaning of member communication and incorporates it into the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Responds in ways that reflect what the member communicated and clarifies meaningful ambiguity or misunderstanding when necessary. |
| Partially demonstrated | Incorporates some member communication but overlooks, misinterprets or unnecessarily revisits relevant information in ways that meaningfully affect the interaction. |
| Missed opportunity | Disregards or materially misinterprets relevant member communication despite a reasonable opportunity to clarify or respond appropriately. |

**Behavioral aspects**

- **Clarifies:** Resolves ambiguity, checks interpretations when necessary and addresses misunderstandings.
- **Responds:** Incorporates information the member provides into subsequent questions, explanations or actions.

**Assessment considerations**

- Do not require paraphrasing, affirmations or a particular listening technique.
- Repeated questions are not inherently deficient; confirming information may serve a legitimate purpose.
- Evaluate information available at the time the response occurs.
- Distinguish listening from acknowledgment (COM-02).
- Vocal cues can provide supporting evidence, but text-mode learners must not be disadvantaged by the absence of voice-only evidence.

**Illustrative example:** A member says their former employer shut down the email address on their account. Investigating the notice history shows use of that information without requiring a verbal restatement.

### COM-02 — Acknowledges member concerns.

**Purpose:** Recognizes the member's concerns, circumstances and emotional experience through an appropriate professional response.

| Classification | Criteria |
|---|---|
| Demonstrated | Acknowledges relevant concerns or circumstances in a manner proportionate to the situation and respectful of the member's experience. |
| Partially demonstrated | Acknowledges some concerns but overlooks meaningful circumstances or responds in a manner that inadequately addresses the member's expressed concern. |
| Missed opportunity | Ignores, dismisses or minimizes a relevant concern despite a meaningful opportunity to acknowledge it. |

**Illustrative examples**

- Unexpected renewal charge: “I can see why an unexpected payment would be concerning.”
- Financial difficulty: “I appreciate you sharing that with me.”
- Repeated unsuccessful attempts: “I'm sorry you've had to contact us multiple times about this.”

**Assessment considerations**

- Do not require apologies, scripted empathy or emotional language.
- Match acknowledgment to the significance of the situation; a routine concern may require only brief acknowledgment.
- Acknowledgment does not require agreement or accepting responsibility for an unverified error.
- Do not use member satisfaction or emotional improvement as proof of acknowledgment.
- Distinguish acknowledgment from listening and resolving the issue.
- Assess observable recognition, not the learner's internal feelings or presumed sincerity.

### COM-03 — Manages expectations.

**Purpose:** Maintains realistic member expectations regarding actions, outcomes, timelines and limitations throughout the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Communicates accurate, appropriately qualified expectations and updates them when relevant circumstances change. |
| Partially demonstrated | Establishes generally realistic expectations but introduces meaningful uncertainty, premature assurances or inadequately qualified commitments. |
| Missed opportunity | Creates or leaves materially inaccurate expectations despite a reasonable opportunity to establish or correct them. |

**Observable evidence may include:** an explanation before investigation, distinguishing a pending decision from a confirmed outcome, realistic timelines, or correcting an earlier assurance.

**Assessment considerations**

- Evaluate statements against the actual circumstances at the time they were made.
- Distinguish intentions from confirmed outcomes.
- Do not require constant narration or unnecessary qualification of routine information.
- Consider later corrections under the recovery framework.
- Distinguish managing expectations throughout the interaction from communicating the concrete path forward (RC-03).
- Materially consequential misinformation is assessed separately under applicable critical-error rules.
- **[Approved addition, DEC-0043]** COM-03 covers unsupported assurances or commitments, including promising an outcome that needs someone else's approval ("It needs supervisor approval, but I'm sure they'll approve it."), and unsupported expectations about an outcome, timeline or commitment. Avoid duplicate findings with JUD-03, JUD-01 or COM-04 unless the evidence independently supports distinct shortfalls.

**Illustrative examples**

- “I'll review your renewal history to see what options are available.” — appropriate.
- “Your cancellation should be approved.” — potentially unsupported.
- “Your request requires supervisor approval, so I can't confirm the outcome yet.” — appropriate communication of uncertainty.

The goal is supported commitments, not avoidance of commitments.

### COM-04 — Clearly explains information, decisions and relevant reasons in a way the member can understand.

**Purpose:** Makes relevant information, decisions and their rationale accessible to the member.

| Classification | Criteria |
|---|---|
| Demonstrated | Provides accurate, sufficiently clear explanations, including relevant reasons when they meaningfully support member understanding. |
| Partially demonstrated | Communicates generally accurate information but leaves meaningful ambiguity, omits important context or inadequately explains a consequential decision. |
| Missed opportunity | Fails to provide a necessary explanation or communicates materially inaccurate or misleading information despite a reasonable opportunity to explain it accurately. |

**Illustrative examples**

- “You'll receive an update within two business days.” — potentially sufficient for a routine timeline.
- “I can't guarantee approval.” — may need more context.
- “Your request requires supervisor review because the renewal deadline has passed.” — provides a relevant rationale.
- “I've placed a hold because our records show the renewal notice wasn't delivered.” — connects an action to an investigative finding.

**Assessment considerations**

- Judge contextual sufficiency, not length or detail.
- Explain reasons when they are meaningful and appropriate to disclose. A routine timeline may not need an additional reason; a consequential limitation or uncertain decision generally benefits from context.
- Do not require unnecessary jargon, policy recitation or disclosure of internal information.
- Distinguish policy interpretation (JUD-01), expectation management (COM-03) and the accessibility of an explanation (COM-04).
- Do not assume an explanation was poor solely because a member remains confused; assess how the learner responds.
- Checking understanding is distinct and belongs under RC-02.
- **[Approved addition, DEC-0043]** COM-04 applies where evidence establishes an inaccurate, confusing or misleading explanation. Where the cause can't be reliably established, assess the observable communication shortfall here without inferring a policy knowledge deficiency (JUD-01).

The expectation is making what is happening and, when meaningful, why it is happening clear to the member.

---

## Execution

### EXE-01 — Completes appropriate system actions.

**Purpose:** Accurately carries out required system actions in accordance with established procedures and authorization requirements.

| Classification | Criteria |
|---|---|
| Demonstrated | Completes applicable system actions accurately, including required procedural steps and confirmation of successful execution where appropriate. |
| Partially demonstrated | Completes some required actions but introduces meaningful procedural errors, omissions or inaccuracies. |
| Missed opportunity | Fails to execute an identified, required action despite having the authority, means and reasonable opportunity to do so, or executes it materially incorrectly. |

**Assessment considerations**

- Distinguish deciding what action to take (Judgment) from performing the action (Execution).
- Use system logs and resulting system state as authoritative evidence for system actions.
- Distinguish exploration, attempts and completed actions.
- Apply the approved recovery framework.
- A downstream omission resulting from a Judgment shortfall is not automatically a separate Execution deficiency.
- External system failures may prevent task fulfillment without establishing a deficiency; assess observable procedural performance and record the blocker separately.
- Documentation quality and follow-up initiation belong to EXE-02 and EXE-03 respectively.

**Illustrative example:** Selecting an appropriate hold reason, submitting the hold and confirming that billing is held differs from merely clicking a button and assuming it worked.

### EXE-02 — Documents relevant information.

**Purpose:** Creates an accurate, usable record that supports continuity of service, subsequent decisions and organizational accountability.

| Classification | Criteria |
|---|---|
| Demonstrated | Documents relevant information accurately and with sufficient detail to support its intended operational purpose. |
| Partially demonstrated | Creates a generally useful record but includes meaningful inaccuracies, omissions, ambiguity or unnecessary information that reduces its usefulness. |
| Missed opportunity | Fails to create required documentation or produces a materially inaccurate or insufficient record that cannot reliably support its intended purpose. |

**Documentation quality criteria**

These are qualities of the record, not three independently scored behaviors or separate behavioral aspects.

| Quality | Guiding question |
|---|---|
| Accuracy | Does the record reflect what actually occurred? |
| Relevance | Does it capture pertinent information? |
| Sufficiency | Can the next person understand the record and determine the next steps? |

**Assessment considerations**

- Do not require specific wording or formatting unless organizational requirements prescribe it.
- Avoid requiring duplication of facts already captured automatically by the CRM.
- Assess the record against its intended audience and operational purpose.
- Distinguish established facts, unresolved matters and information reported by the member.
- Referral content belongs here; actual referral initiation belongs under EXE-03.
- Material record-integrity issues may warrant separate critical-error consideration.
- A concise, usable note is preferable to a long transcription that does not help the next representative. Usefulness, not volume, is the expectation.

### EXE-03 — Initiates necessary follow-up actions.

**Purpose:** Establishes the necessary operational handoff or follow-up so outstanding matters can progress beyond the current interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Initiates required follow-up actions through the appropriate channels, within applicable timelines and with appropriate routing. |
| Partially demonstrated | Initiates follow-up but introduces meaningful deficiencies in timing, routing or completeness. |
| Missed opportunity | Fails to initiate an identified, necessary follow-up action despite having the means and reasonable opportunity to do so. |

**Assessment considerations**

- Distinguish intention, promises and preparation from actual initiation.
- Evaluate urgency against remaining risk and applicable requirements.
- Do not hold the representative responsible for downstream actions or decisions outside their role.
- Recognizing that a referral is needed belongs to Judgment; quality of its content belongs to EXE-02; actual submission belongs to EXE-03; communication of next steps belongs to RC-03.
- Apply downstream-attribution and external-blocker principles.

**Illustrative examples**

- Preparing and submitting an appropriate referral demonstrates the initiation expectation.
- An inappropriate channel that delays review may represent a partial demonstration.
- Preparing a referral but never submitting it may constitute a missed opportunity.
- A supervisor later missing a deadline is not automatically a deficiency of the representative.

---

## Resolution & Closure

### RC-01 — Summarizes decisions and outcomes.

**Purpose:** Establishes a clear, consolidated account of what was decided, accomplished and remains unresolved.

| Classification | Criteria |
|---|---|
| Demonstrated | Accurately summarizes relevant decisions and outcomes with sufficient clarity to establish the current status of the member's request. |
| Partially demonstrated | Provides a generally accurate summary but omits or inadequately communicates a meaningful decision, outcome or unresolved matter. |
| Missed opportunity | Fails to establish a clear summary when warranted or materially misrepresents the outcome of the interaction. |

**Assessment considerations**

- The need and detail of a recap depend on complexity and significance.
- Do not require a formal recap if an earlier explanation already serves the same purpose.
- Distinguish completed actions from pending outcomes.
- Avoid repeating the entire investigation.
- RC-01 establishes the current status; RC-03 establishes what happens next.

**Illustrative example:** “Just to recap, I've placed a hold on tomorrow's renewal payment and submitted your cancellation request for supervisor review. Your renewal hasn't been canceled yet.” The reviewer, update timing and how to reconnect belong in the next-step explanation under RC-03.

### RC-02 — Confirms member understanding.

**Purpose:** Establishes whether the member understands consequential information, decisions and next steps before concluding the interaction.

The purpose describes the service goal. The final criteria below assess the representative's reasonable efforts to confirm understanding, not whether actual internal comprehension can be proven.

| Classification | Criteria |
|---|---|
| Demonstrated | Takes reasonable, context-appropriate steps to confirm member understanding and addresses observable misunderstandings. |
| Partially demonstrated | Attempts to confirm understanding but inadequately responds to observable indications of confusion or misunderstanding. |
| Missed opportunity | Fails to check understanding when warranted or leaves an observable, consequential misunderstanding unaddressed. |

**Illustrative examples**

- “Does that make sense?” — a potentially sufficient understanding check, depending on context.
- Member: “Okay, so tomorrow's payment is on hold, but my cancellation still needs approval?” — observable evidence of understanding if appropriately confirmed.
- Member: “So I'm officially canceled?” — indicates a misunderstanding that warrants clarification.

**Assessment considerations**

- Do not require scripted confirmation or formal teach-back.
- Accept naturally demonstrated understanding without demanding an additional question.
- Scale the check to complexity, uncertainty and consequence.
- Silence or the absence of questions is not necessarily evidence of understanding.
- Do not require agreement or satisfaction.
- Distinguish checking understanding from inviting and addressing remaining questions (RC-04).
- Do not hold the representative responsible for guaranteeing the member's comprehension.
- **[Approved addition, DEC-0043]** **Boundary between Partially demonstrated and Missed opportunity.** A meaningful but inadequate effort to address an observable misunderstanding differs from failing to address it. An earlier understanding check does not excuse ignoring a consequential misunderstanding later. For example, the member asks: "So my membership is officially canceled?"
  - Demonstrated: "Not yet. Your payment is on hold, and a supervisor still needs to review your request."
  - Partially demonstrated: "Not quite, there's still some processing to do."
  - Missed opportunity: "Alright, thanks for calling!"

**Final owner clarification:** The owner questioned whether a representative could actually determine if the member understands, given that a member might answer “yes” without comprehending the explanation. The approved distinction is that a response of “yes” to “Does that make sense?” can be sufficient unless the representative has a reasonable indication that further clarification is needed. Do not penalize a representative for misunderstanding that was not reasonably detectable. Do not use private member-persona beliefs available to the evaluator but unavailable to the representative to establish a deficiency.

### RC-03 — Communicates outstanding actions, responsibilities, timelines and, where appropriate, how the member can reconnect.

**Purpose:** Establishes a clear, actionable path forward for the member and organization.

| Classification | Criteria |
|---|---|
| Demonstrated | Clearly and accurately communicates applicable next steps, responsibilities, timelines and how to reconnect when appropriate. |
| Partially demonstrated | Communicates a generally appropriate path forward but leaves meaningful uncertainty regarding responsibilities, timing or required actions. |
| Missed opportunity | Fails to establish necessary next steps or communicates a materially inaccurate path forward. |

**Assessment considerations**

- Establish who is responsible for what.
- Distinguish confirmed timelines from estimates or conditional timelines.
- Communicate when no further action is required from the member, where relevant.
- Do not require follow-up instructions for matters that are fully resolved.
- Accept information communicated earlier without requiring unnecessary repetition.
- Distinguish communicating the next steps from actually initiating them (EXE-03).
- COM-03 establishes realistic expectations throughout; RC-01 establishes where matters stand; RC-03 establishes the path forward.

The working-session heading is abbreviated. Preserve the canonical repository title and scope, including how the member can reconnect when appropriate, rather than treating the abbreviated heading as a change.

### RC-04 — Addresses remaining questions.

**Purpose:** Provides the member an appropriate opportunity to raise outstanding questions or concerns before concluding the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Provides a reasonable opportunity for remaining questions and appropriately addresses those raised. |
| Partially demonstrated | Provides an opportunity or addresses some remaining questions but leaves meaningful concerns inadequately addressed. |
| Missed opportunity | Fails to provide an opportunity when warranted or disregards relevant outstanding questions despite a reasonable opportunity to respond. |

**Assessment considerations**

- Do not require a scripted question.
- Natural opportunities throughout the interaction may satisfy the expectation.
- Addressing a question may involve further investigation, referral or follow-up rather than an immediate answer.
- Do not assess unexpressed questions.
- Respect a member who has no further questions or wishes to conclude.
- Distinguish this behavior from confirming understanding (RC-02).

The expectation is allowing a reasonable opportunity to handle unfinished business, not mechanically asking one additional question.

### RC-05 — Closes the interaction professionally.

**Purpose:** Brings the interaction to a clear, respectful and appropriate conclusion.

| Classification | Criteria |
|---|---|
| Demonstrated | Concludes the interaction professionally, with an appropriate closing signal and tone suited to the circumstances. |
| Partially demonstrated | Concludes the interaction but does so in a manner that introduces meaningful awkwardness, uncertainty or unnecessary friction. |
| Missed opportunity | Abruptly, dismissively or inappropriately ends the interaction despite a reasonable opportunity to conclude professionally. |

**Assessment considerations**

- Do not require specific closing language, gratitude or a branded statement.
- Assess tone and closure in context; a natural, concise conclusion may suffice.
- Do not penalize a learner for a member-initiated disconnect or technical failure outside their control.
- Do not use member satisfaction as a proxy.
- **[Approved addition, DEC-0043]** **Interruptions.** An unexpected interruption before a closing opportunity exists: *Not applicable*. Not enough evidence to determine what happened: *Insufficient evidence*. The representative ends the interaction abruptly despite a reasonable opportunity to close professionally: *Missed opportunity*. Professional closure already shown before an interruption: *Demonstrated*. An interruption does not invalidate existing evidence.
- Omitted recaps, checks and follow-up explanations are assessed against their respective behaviors; do not penalize them again here.

**Context:** The approved professional closing structure may include recap, a check for remaining questions or understanding as appropriate, a clear follow-up path and a respectful closing signal. The owner offered the natural phrasing “okay to recap, X, if you don't have any other questions I'll close out our call, and you can always follow up with Y. Thanks for ...” as an example of useful structure, not a mandatory script.
