---
id: DES-CRIT
title: Reusable behavior-specific assessment criteria (assessment layer 2)
status: documented; criteria approved by owner (DEC-0041); documentation pending independent review and owner acceptance
version: 1.0.1
date: 2026-12-23
prepared_by: Claude (documentation and reconciliation only)
source: TicketSim Behavior Criteria Working Session packet (owner and GPT), reconciled against the repository at e1a08cb
decisions: [DEC-0033, DEC-0034, DEC-0035, DEC-0036, DEC-0037, DEC-0038, DEC-0039, DEC-0040, DEC-0041, DEC-0042]
related: [design/assessment-framework.md, design/competency-framework.md]
---

# Reusable behavior-specific assessment criteria

> **v1.0.1.** The 66 classification-criteria entries (Demonstrated, Partially demonstrated and Missed opportunity for each behavior) use the **exact approved wording** from the working-session packet. Purposes, considerations and examples are still editorially consolidated (REV-CRIT-AUDIT E-8).

This is **layer 2** of the assessment architecture (DES-ASMF §1). It sets out what *Demonstrated*, *Partially demonstrated* and *Missed opportunity* look like for each of the **22** canonical behaviors.
- *Not applicable* and *Insufficient evidence* use the universal definitions (DES-ASMF §3), unless a behavior has its own guidance below.
- Scenario evidence inventories (layer 3) put these criteria in context. They don't redefine them.

**This document does not contain:** P01-specific criteria, scoring, weights, points, percentages, readiness or pass/fail judgments, critical-error rules, or coaching content.

**About the examples.** Examples show ways a behavior *may* appear. They are not scripts, required sequences, exhaustive evidence lists, or P01 requirements. Examples taken from P01 are labeled *(P01 illustration)*.

## Conventions that apply to every behavior

These summarize the governing decisions. The canonical text is in DES-ASMF.

| Convention | Source |
|---|---|
| **Observe behavior, not presumed thinking.** Where a behavior describes understanding, recognizing or considering, the criteria say how it becomes observable: later questions, explanations, decisions and actions. Learners don't narrate their reasoning. | DEC-0036, DEC-0041 |
| **Assess against information reasonably available to the representative** at that point in the interaction. Not privileged evaluator knowledge, hidden scenario facts, or the member's undisclosed thoughts, beliefs or understanding. | DEC-0041 (DES-ASMF §5) |
| **Context decides what's sufficient.** No scripts, question counts, word counts, fixed order, or unnecessary observable actions. | DEC-0033, DEC-0038 §2 |
| **A meaningful shortfall** is judged by its effect on effectiveness, operational risk and the member's experience. | DEC-0038 §2 |
| **Attribute to the earliest shortfall the evidence supports.** When several behaviors could explain one incorrect outcome, the primary shortfall is the earliest one the evidence supports, not an assumed breakdown in reasoning. If the origin is unclear, keep the observable shortfall without a diagnosis. There is no fixed hierarchy. | DEC-0042 |
| **Keep the expectation separate from its evidence.** One exchange can support several distinct behaviors. One originating shortfall isn't multiplied across its downstream consequences. A missing required outcome belongs in the task-fulfillment record. | DEC-0033 §2, DEC-0038 §3, DEC-0039 |
| **Keep skill separate from task completion.** A correct outcome reached with help doesn't on its own show independent Judgment. Consider the source and specificity of any assistance, and what the learner showed independently before and after. | DEC-0035, DEC-0038 §6, DEC-0039 |
| **Keep recovery and critical errors distinct.** A correction is not the same as never making the error. Critical errors are a separate dimension, based on consequence or material risk. | DEC-0038 §5, §9, DEC-0039 |
| **Aspects and quality criteria.** JUD-03 and COM-01 have named aspects. EXE-02 has documentation *quality criteria*, which are not aspects and are not scored separately. | DEC-0037, DEC-0041 |

---

## Discovery

### DIS-01 — Asks purposeful questions.
**Purpose:** Obtains the information needed to understand the situation and move the interaction forward.

| Classification | Criteria |
|---|---|
| Demonstrated | Asks relevant, appropriately targeted questions that address meaningful information gaps. |
| Partially demonstrated | Asks useful questions but leaves meaningful, reasonably discoverable gaps or introduces unnecessary friction through ineffective questioning. |
| Missed opportunity | Fails to ask necessary questions or relies on unsupported assumptions despite an applicable opportunity. |

**Assessment considerations**
- Judge questions against what the representative already knows and reasonably needs to establish.
- Don't require a set number, order or wording of questions.
- Information the member volunteers may remove the need for a question.
- Unsuccessful questioning doesn't necessarily mean poor questioning skill.
- Unnecessary repetition may be evidence under COM-01. It doesn't automatically create a second shortfall under DIS-01.

### DIS-02 — Establishes and confirms relevant facts as needed.
**Purpose:** Builds an accurate enough understanding of the situation to support informed decisions and actions.

| Classification | Criteria |
|---|---|
| Demonstrated | Establishes relevant facts and appropriately confirms information when uncertainty, inconsistency or risk warrants it. |
| Partially demonstrated | Establishes useful facts but leaves meaningful uncertainties unresolved or relies on inadequately confirmed information. |
| Missed opportunity | Fails to establish essential, reasonably discoverable facts or proceeds on materially unsupported assumptions. |

**Assessment considerations**
- Facts may be established through what the member says, system records, organizational resources or appropriate consultation.
- Information the member volunteers can show DIS-02 without showing DIS-01.
- Confirmation should match the level of uncertainty and risk. Not every fact needs independent verification.
- Factual discovery is different from formal identity verification, which is covered by JUD-03 and EXE-01.
- Judge what the representative reasonably needed to know, not every available detail.
- DIS-01 assesses the questioning; DIS-02 assesses how accurate and sufficient the established facts are.

**Example:** excellent questions can still fail to reconcile conflicting information. The reverse can also happen: the relevant facts get established without many questions.

### DIS-03 — Identifies underlying needs before recommending or taking action.
**Purpose:** Establishes the member's underlying goal, relevant circumstances and constraints before recommending or taking action.

| Classification | Criteria |
|---|---|
| Demonstrated | Identifies the relevant underlying need and demonstrates its consideration through subsequent questions, explanations, recommendations or actions. |
| Partially demonstrated | Identifies some relevant needs but overlooks meaningful circumstances or constraints that could affect the response. |
| Missed opportunity | Proceeds without establishing a relevant underlying need despite a meaningful opportunity to do so. |

**Assessment considerations**
- Don't assume every request hides a complex need.
- Accept needs the member states explicitly, without unnecessary probing.
- Understanding the need is different from choosing the solution, which is Judgment.
- Respect the member's preferences and decisions. Identifying a need doesn't authorize overriding the member's request or steering them toward an unwanted alternative. The goal is not sales or retention for their own sake. Presenting an alternative requires the member's openness or consent (DEC-0026 §3).

**Observable evidence may include** (none of these is required):
- asking what prompted the request
- clarifying priorities or constraints
- referring to a stated need when discussing options
- adapting the investigation or response to the circumstances

**Examples**
- A member who wants to cancel because they can't attend 20 games may benefit from a smaller package. A member who is moving away permanently may not.
- Explicit confirmation: "Okay, so you're looking to reduce your financial commitment rather than give up your membership entirely."
- Applied understanding: the representative looks into smaller packages instead of starting a cancellation right away, where that's appropriate and consistent with the member's preferences and applicable policy.

**Approval note.** The criteria assess the *observable signs* of understanding. Restating the need, as in the owner's "Okay, so you're ___" example followed by the appropriate path, is one way to show it. It isn't required if later actions show the need was established and taken into account.

**Boundary:** COM-01 is about interpreting and responding to what the member says accurately. DIS-03 is about establishing what the member is trying to accomplish. JUD-04 is about deciding the response. One exchange can support all three.

---

## Resourcefulness

### RES-01 — Recognizes gaps in knowledge or available information.
**Purpose:** Identifies when more information, guidance or expertise is needed to proceed responsibly.

| Classification | Criteria |
|---|---|
| Demonstrated | Responds to a meaningful information gap or uncertainty by identifying what needs to be established before proceeding. |
| Partially demonstrated | Recognizes some information gaps but overlooks other consequential uncertainties or proceeds before adequately addressing them. |
| Missed opportunity | Proceeds on unsupported assumptions despite a reasonably identifiable information gap that warrants further investigation. |

**Observable evidence may include:** identifying conflicting records, stating uncertainty, directing investigation toward missing information, or recognizing the need for specialist expertise.

**Assessment considerations**
- The learner doesn't need to voice uncertainty or narrate their reasoning.
- Routine access to a resource doesn't on its own show recognition of a gap.
- Recognition (RES-01) is distinct from choosing and accessing a resource (RES-02) and from applying the information (RES-03).
- **Insufficient evidence:** use it when purposeful recognition can't be reliably told apart from habitual checking (DEC-0036).
- The learner doesn't need to know the answer. The expectation is recognizing that the available information isn't enough.

### RES-02 — Identifies and accesses appropriate resources, systems or expertise.
**Purpose:** Gets relevant information or help through appropriate organizational resources.

| Classification | Criteria |
|---|---|
| Demonstrated | Selects and accesses resources, systems or expertise suited to the information need. |
| Partially demonstrated | Accesses useful resources but overlooks materially relevant sources, relies on less appropriate sources or introduces unnecessary investigative friction. |
| Missed opportunity | Fails to access reasonably available, relevant resources when needed or relies on inappropriate sources despite suitable alternatives. |

**Assessment considerations**
- Don't require a single source when several authoritative sources are appropriate.
- Judge appropriateness, not how many resources were accessed or how long it took.
- Appropriate consultation can show Resourcefulness. It isn't inherently dependence.
- An unsuccessful search isn't automatically a shortfall if the information is unavailable, incomplete or out of date.
- Choosing and accessing a source is distinct from interpreting and applying what's in it.
- **Insufficient evidence:** routine navigation alone isn't enough evidence.

**Example:** conflicting renewal information may call for checking the applicable policy, the CRM notice history, or an appropriate specialist. What matters is how well the source fits the need, not a set sequence.

### RES-03 — Uses relevant information to advance the investigation or identify available options.
**Purpose:** Turns information gathered during investigation into real progress on the member's needs.

| Classification | Criteria |
|---|---|
| Demonstrated | Uses relevant information to resolve uncertainties, narrow the investigation, identify available options or establish the next investigative step. |
| Partially demonstrated | Applies some relevant information but overlooks, misapplies or fails to reconcile consequential findings. |
| Missed opportunity | Obtains relevant information but disregards it or fails to use it despite a meaningful opportunity to advance the interaction. |

**Assessment considerations**
- Accessing or reading information isn't the same as applying it.
- Application may show in later questions, investigation steps, explanations or actions.
- Don't require citations, or narration of where the information came from.
- Identifying options is distinct from weighing or choosing them, which is Judgment.
- Don't require a successful resolution when the information only supports further investigation or escalation.

**Example** *(P01 illustration)*: finding that the renewal notice bounced redirects the investigation from the routine late opt-out pathway to the notice-related pathway.

---

## Judgment

### JUD-01 — Interprets organizational policies accurately.
**Purpose:** Works out how the applicable requirements, permissions and restrictions apply to the member's situation.

| Classification | Criteria |
|---|---|
| Demonstrated | Accurately applies relevant policy provisions to the established circumstances, including applicable conditions and exceptions. |
| Partially demonstrated | Interprets relevant provisions correctly in part but overlooks or misinterprets a consequential condition, restriction or exception. |
| Missed opportunity | Materially misinterprets applicable policy or disregards a relevant requirement despite sufficient information and a reasonable opportunity to establish its meaning. |

**Assessment considerations**
- Interpretation can show in explanations, recommendations, decisions or actions.
- Don't require policy citations, word-for-word recall or narration.
- Interpretation is distinct from understanding the facts and from carrying out the action.
- In ambiguous situations, seeking appropriate clarification can show sound Judgment.
- Don't penalize a learner for contradictions or gaps in the policy itself.
- Verification, caller authorization and representative authority belong to JUD-03.

**Example** *(P01 illustration)*: recognizing that the standard renewal deadline has passed, but overlooking the notice-related exception, may be a consequential interpretation shortfall. It is primary only when the evidence shows the learner established the facts but misread the policy (DEC-0042).

### JUD-02 — Considers appropriate alternatives.
**Purpose:** Weighs viable alternatives against the member's needs, the established facts and organizational requirements.

| Classification | Criteria |
|---|---|
| Demonstrated | Meaningfully considers relevant alternatives and accounts for their suitability, limitations and implications. |
| Partially demonstrated | Considers some appropriate alternatives but overlooks a consequential option or inadequately accounts for relevant trade-offs. |
| Missed opportunity | Defaults to a particular option despite a meaningful opportunity to consider relevant alternatives that could materially affect the outcome. |

**Observable evidence may include:** comparing membership options, ruling out unsuitable ones, explaining a trade-off, or adapting a recommendation to the member's circumstances.

**Assessment considerations**
- Don't require several alternatives when only one is appropriate.
- Not every alternative considered has to be presented to the member.
- Respect member preferences, consent requirements (DEC-0026 §3) and decisions.
- Don't invent options just to create assessment evidence.
- RES-03 identifies the options; JUD-02 weighs them; JUD-04 chooses the response.

**Examples:** a Silver member worried about cost might benefit from Bronze being considered. A member who is moving and has made a settled decision may not benefit from more alternatives. Pushing unwanted alternatives can damage the interaction. The expectation is meaningful consideration, not generating options for their own sake.

### JUD-03 — Recognizes applicable authorization requirements and limitations of authority.
**Purpose:** Identifies the permissions, verification requirements and authority limits that govern the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Recognizes and respects applicable authorization requirements and authority limitations when determining how to proceed. |
| Partially demonstrated | Recognizes some applicable requirements but overlooks or misinterprets a consequential authorization condition or authority limitation. |
| Missed opportunity | Disregards or fails to recognize an applicable authorization requirement or authority limitation despite a reasonable opportunity to establish it. |

**Behavioral aspects (DEC-0037)**

| Aspect | What it covers |
|---|---|
| Identity verification | Recognizing when verification is required before disclosing information or acting |
| Caller authorization | Establishing whether the caller's role allows the requested access or action |
| Representative authority | Distinguishing what the representative can do alone from what needs approval or escalation |

**Assessment considerations**
- Recognizing an obligation is distinct from carrying out the procedure, which is Execution.
- Appropriate escalation can show sound Judgment. It isn't a sign of lacking independence.
- System enforcement on its own doesn't prove the learner recognized the requirement.
- Assess attempted violations and recovery under the approved framework.
- Keep findings distinct across the aspects. Strength in one must not hide a consequential shortfall in another.
- Critical errors are assessed separately.

**Example:** a representative verifies the caller correctly but improperly promises that an exception will be approved. These are different aspects of JUD-03. *(See audit finding A-3 on the overlap with COM-03.)*

### JUD-04 — Determines an appropriate course of action.
**Purpose:** Decides on a workable response that meets the member's needs within organizational requirements and the authority available.

| Classification | Criteria |
|---|---|
| Demonstrated | Selects an appropriate course of action supported by established facts, member needs and applicable organizational requirements. |
| Partially demonstrated | Selects a generally appropriate course of action but overlooks a consequential consideration or includes an inappropriate component. |
| Missed opportunity | Selects a materially inappropriate course of action or fails to determine a viable next step despite sufficient information and opportunity. |

**Assessment considerations**
- Several courses of action may be equally appropriate.
- Escalation, consultation or further investigation can be sound courses of action.
- Judge against the information reasonably available when the decision was made, not with hindsight.
- Choosing an action is distinct from carrying it out.
- A correct outcome alone doesn't show sound Judgment when the evidence points to incorrect reasoning, or doesn't support independent choice.
- Don't require the reasoning to be narrated.

**Example** *(P01 illustration)*: applying a notice-related hold and referring the cancellation request to a supervisor can be an appropriate course of action even though the cancellation isn't resolved.

---

## Communication

### COM-01 — Listens actively.
**Purpose:** Accurately establishes what the member means and builds it into the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Responds in ways that reflect what the member communicated and clarifies meaningful ambiguity or misunderstanding when necessary. |
| Partially demonstrated | Incorporates some member communication but overlooks, misinterprets or unnecessarily revisits relevant information in ways that meaningfully affect the interaction. |
| Missed opportunity | Disregards or materially misinterprets relevant member communication despite a reasonable opportunity to clarify or respond appropriately. |

**Behavioral aspects (DEC-0035, DEC-0041)**
- **Clarifies:** resolves ambiguity, checks interpretations when necessary, and deals with misunderstandings.
- **Responds:** uses information the member gives in later questions, explanations or actions.

**Assessment considerations**
- Don't require paraphrasing, affirmations or any particular listening technique.
- Repeated questions aren't automatically a shortfall. Confirming information can serve a legitimate purpose.
- Judge against the information available when the response happened.
- Listening is distinct from acknowledgment, which is COM-02.
- Voice cues can add supporting evidence. Text-mode learners must not be disadvantaged by the absence of voice-only evidence.

**Example:** a member says their former employer shut down the email address on their account. The representative's investigation of the notice history shows that information was used, without needing a verbal restatement.

### COM-02 — Acknowledges member concerns.
**Purpose:** Recognizes the member's concerns, circumstances and emotional experience through an appropriate professional response.

| Classification | Criteria |
|---|---|
| Demonstrated | Acknowledges relevant concerns or circumstances in a manner proportionate to the situation and respectful of the member's experience. |
| Partially demonstrated | Acknowledges some concerns but overlooks meaningful circumstances or responds in a manner that inadequately addresses the member's expressed concern. |
| Missed opportunity | Ignores, dismisses or minimizes a relevant concern despite a meaningful opportunity to acknowledge it. |

**Examples**
- An unexpected renewal charge: "I can see why an unexpected payment would be concerning."
- Financial difficulty: "I appreciate you sharing that with me."
- Repeated unsuccessful attempts: "I'm sorry you've had to contact us multiple times about this."

**Assessment considerations**
- Don't require apologies, scripted empathy or emotional language.
- Match the acknowledgment to how significant the situation is. A routine concern may need only a brief acknowledgment.
- Acknowledgment doesn't require agreeing, or accepting responsibility for an error that hasn't been verified.
- Don't use the member's satisfaction or improved mood as proof of acknowledgment.
- Acknowledging is distinct from listening and from resolving the issue.
- Assess observable recognition, not the learner's internal feelings or presumed sincerity.

### COM-03 — Manages expectations.
**Purpose:** Keeps the member's expectations about actions, outcomes, timelines and limits realistic throughout the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Communicates accurate, appropriately qualified expectations and updates them when relevant circumstances change. |
| Partially demonstrated | Establishes generally realistic expectations but introduces meaningful uncertainty, premature assurances or inadequately qualified commitments. |
| Missed opportunity | Creates or leaves materially inaccurate expectations despite a reasonable opportunity to establish or correct them. |

**Observable evidence may include:** explaining what's about to be investigated, separating a pending decision from a confirmed outcome, giving realistic timelines, or correcting an earlier assurance.

**Assessment considerations**
- Judge statements against the actual circumstances at the time they were made (DEC-0037).
- Distinguish intentions from confirmed outcomes.
- Don't require constant narration, or unnecessary qualification of routine information.
- Assess later corrections under the recovery framework.
- Managing expectations throughout the interaction is distinct from communicating the concrete path forward, which is RC-03.
- Materially consequential misinformation is assessed separately under the applicable critical-error rules.

**Examples**
- "I'll review your renewal history to see what options are available." Appropriate.
- "Your cancellation should be approved." Possibly unsupported.
- "Your request requires supervisor approval, so I can't confirm the outcome yet." Communicates the uncertainty appropriately.

The goal is commitments that can be backed up, not avoiding commitments.

### COM-04 — Clearly explains information, decisions and relevant reasons in a way the member can understand.
**Purpose:** Makes relevant information, decisions and the reasons for them accessible to the member.

| Classification | Criteria |
|---|---|
| Demonstrated | Provides accurate, sufficiently clear explanations, including relevant reasons when they meaningfully support member understanding. |
| Partially demonstrated | Communicates generally accurate information but leaves meaningful ambiguity, omits important context or inadequately explains a consequential decision. |
| Missed opportunity | Fails to provide a necessary explanation or communicates materially inaccurate or misleading information despite a reasonable opportunity to explain it accurately. |

**Examples**
- "You'll receive an update within two business days." Possibly enough for a routine timeline.
- "I can't guarantee approval." May need more context.
- "Your request requires supervisor review because the renewal deadline has passed." Gives a relevant reason.
- "I've placed a hold because our records show the renewal notice wasn't delivered." Links an action to a finding from the investigation.

**Assessment considerations**
- Judge whether the explanation is sufficient for the context, not its length or detail.
- Give reasons when they're meaningful and appropriate to disclose. A routine timeline may not need one. A consequential limit or uncertain decision usually benefits from context.
- Don't require jargon, recitation of policy, or disclosure of internal information.
- Interpreting policy (JUD-01), managing expectations (COM-03) and making an explanation accessible (COM-04) are distinct.
- Don't assume an explanation was poor just because the member is still confused. Assess how the learner responds.
- Checking understanding is distinct, and belongs to RC-02.

The expectation is making clear what is happening and, where it matters, why.

---

## Execution

### EXE-01 — Completes appropriate system actions.
**Purpose:** Carries out the required system actions accurately, following established procedures and authorization requirements.

| Classification | Criteria |
|---|---|
| Demonstrated | Completes applicable system actions accurately, including required procedural steps and confirmation of successful execution where appropriate. |
| Partially demonstrated | Completes some required actions but introduces meaningful procedural errors, omissions or inaccuracies. |
| Missed opportunity | Fails to execute an identified, required action despite having the authority, means and reasonable opportunity to do so, or executes it materially incorrectly. |

**Assessment considerations**
- Deciding what action to take is Judgment. Carrying it out is Execution.
- System logs and the resulting system state are the authoritative evidence for system actions (DEC-0039).
- Distinguish exploration, attempts and completed actions.
- Apply the approved recovery framework.
- A downstream omission caused by a Judgment shortfall isn't automatically a separate Execution shortfall (DEC-0039).
- External system failures can block task fulfillment without showing a shortfall. Assess the observable procedural performance and record the blocker separately.
- Documentation quality belongs to EXE-02. Starting follow-up belongs to EXE-03.

**Example:** choosing an appropriate hold reason, submitting the hold and confirming that billing is held is different from just clicking a button and assuming it worked.

### EXE-02 — Documents relevant information.
**Purpose:** Creates an accurate, usable record that supports continuity of service, later decisions and organizational accountability.

| Classification | Criteria |
|---|---|
| Demonstrated | Documents relevant information accurately and with sufficient detail to support its intended operational purpose. |
| Partially demonstrated | Creates a generally useful record but includes meaningful inaccuracies, omissions, ambiguity or unnecessary information that reduces its usefulness. |
| Missed opportunity | Fails to create required documentation or produces a materially inaccurate or insufficient record that cannot reliably support its intended purpose. |

**Documentation quality criteria.** These are qualities of the record. They are **not** separately scored behaviors, and **not** behavioral aspects.

| Quality | Guiding question |
|---|---|
| Accuracy | Does the record reflect what actually happened? |
| Relevance | Does it capture the information that matters? |
| Sufficiency | Can the next person understand it and work out the next steps? |

**Assessment considerations**
- Don't require specific wording or formatting unless organizational requirements set one (for example, POL-008-R01's seven elements).
- Don't require duplicating facts the CRM already captured automatically (DEC-0026 §5).
- Judge the record against its intended audience and operational purpose.
- Keep established facts, unresolved matters and member-reported information distinct.
- Referral *content* belongs here. Actually *starting* the referral belongs to EXE-03.
- Material record-integrity issues may need separate critical-error consideration.
- A short, usable note is better than a long transcription that doesn't help the next representative. The expectation is usefulness, not volume.

### EXE-03 — Initiates necessary follow-up actions.
**Purpose:** Sets up the operational handoff or follow-up needed so outstanding matters can move forward after the interaction.

| Classification | Criteria |
|---|---|
| Demonstrated | Initiates required follow-up actions through the appropriate channels, within applicable timelines and with appropriate routing. |
| Partially demonstrated | Initiates follow-up but introduces meaningful deficiencies in timing, routing or completeness. |
| Missed opportunity | Fails to initiate an identified, necessary follow-up action despite having the means and reasonable opportunity to do so. |

**Assessment considerations**
- Intending, promising or preparing something is different from actually starting it.
- Judge urgency against the remaining risk and the applicable requirements (DEC-0021).
- Don't hold the representative responsible for later actions or decisions outside their role.
- Recognizing that a referral is needed is Judgment. The quality of its content is EXE-02. Actually submitting it is EXE-03. Telling the member the next steps is RC-03.
- Apply the principles on downstream attribution and external blockers.

**Examples**
- Preparing and submitting an appropriate referral shows the expectation.
- An inappropriate channel that delays the review may be *Partially demonstrated*.
- Preparing a referral but never submitting it may be a *Missed opportunity*.
- A supervisor later missing a deadline isn't automatically the representative's shortfall.

---

## Resolution & Closure

### RC-01 — Summarizes decisions and outcomes.
**Purpose:** Gives a clear, consolidated account of what was decided, what was done, and what is still unresolved.

| Classification | Criteria |
|---|---|
| Demonstrated | Accurately summarizes relevant decisions and outcomes with sufficient clarity to establish the current status of the member's request. |
| Partially demonstrated | Provides a generally accurate summary but omits or inadequately communicates a meaningful decision, outcome or unresolved matter. |
| Missed opportunity | Fails to establish a clear summary when warranted or materially misrepresents the outcome of the interaction. |

**Assessment considerations**
- Whether a recap is needed, and how detailed, depends on complexity and significance.
- Don't require a formal recap if an earlier explanation already does the job (DEC-0033 §7).
- Distinguish completed actions from pending outcomes.
- Don't repeat the whole investigation.
- RC-01 establishes where things stand. RC-03 establishes what happens next.

**Example:** "Just to recap, I've placed a hold on tomorrow's renewal payment and submitted your cancellation request for supervisor review. Your renewal hasn't been canceled yet." Who reviews it, when the member will hear back and how to reconnect belong to the next-steps explanation under RC-03.

### RC-02 — Confirms member understanding.
**Purpose:** Checks whether the member understands consequential information, decisions and next steps before the interaction ends.

The purpose describes the service goal. The criteria assess the representative's **reasonable efforts to confirm understanding**, not whether the member's actual comprehension can be proven.

| Classification | Criteria |
|---|---|
| Demonstrated | Takes reasonable, context-appropriate steps to confirm member understanding and addresses observable misunderstandings. |
| Partially demonstrated | Attempts to confirm understanding but inadequately responds to observable indications of confusion or misunderstanding. |
| Missed opportunity | Fails to check understanding when warranted or leaves an observable, consequential misunderstanding unaddressed. |

**Examples**
- "Does that make sense?" Can be a sufficient check, depending on context.
- Member: "Okay, so tomorrow's payment is on hold, but my cancellation still needs approval?" Observable evidence of understanding, if the representative confirms it appropriately.
- Member: "So I'm officially canceled?" A misunderstanding that calls for clarification.

**Assessment considerations**
- Don't require a scripted confirmation or formal teach-back.
- Accept understanding the member shows naturally, without demanding an extra question.
- Scale the check to complexity, uncertainty and consequence.
- Silence, or the absence of questions, isn't necessarily evidence of understanding.
- Don't require agreement or satisfaction.
- Checking understanding is distinct from inviting and answering remaining questions, which is RC-04.
- Don't hold the representative responsible for guaranteeing the member understands.

**Approval note (reasonably available information).** A "yes" to "Does that make sense?" can be enough, unless the representative has a reasonable signal that more clarification is needed. Don't penalize a misunderstanding the representative couldn't reasonably detect. Don't use private persona beliefs, which the evaluator can see and the representative can't, to establish a shortfall.

### RC-03 — Communicates outstanding actions, responsibilities, timelines and, where appropriate, how the member can reconnect.
**Purpose:** Sets out a clear, actionable path forward for both the member and the organization.

| Classification | Criteria |
|---|---|
| Demonstrated | Clearly and accurately communicates applicable next steps, responsibilities, timelines and how to reconnect when appropriate. |
| Partially demonstrated | Communicates a generally appropriate path forward but leaves meaningful uncertainty regarding responsibilities, timing or required actions. |
| Missed opportunity | Fails to establish necessary next steps or communicates a materially inaccurate path forward. |

**Assessment considerations**
- Make clear who is responsible for what.
- Distinguish confirmed timelines from estimates or conditional timelines.
- Where relevant, say when the member doesn't need to do anything further.
- Don't require follow-up instructions for matters that are fully resolved.
- Accept information given earlier without requiring repetition.
- Communicating the next steps is distinct from actually starting them, which is EXE-03.
- COM-03 keeps expectations realistic throughout. RC-01 establishes where things stand. RC-03 sets the path forward.

*The canonical title and scope apply, including how to reconnect (DEC-0035). The working session used an abbreviated heading, and that is not a change.*

### RC-04 — Addresses remaining questions.
**Purpose:** Gives the member a fair chance to raise any outstanding questions or concerns before the interaction ends.

| Classification | Criteria |
|---|---|
| Demonstrated | Provides a reasonable opportunity for remaining questions and appropriately addresses those raised. |
| Partially demonstrated | Provides an opportunity or addresses some remaining questions but leaves meaningful concerns inadequately addressed. |
| Missed opportunity | Fails to provide an opportunity when warranted or disregards relevant outstanding questions despite a reasonable opportunity to respond. |

**Assessment considerations**
- Don't require a scripted question.
- Natural opportunities during the interaction may meet the expectation.
- Dealing with a question may mean further investigation, referral or follow-up rather than an immediate answer.
- Don't assess questions the member never expressed.
- Respect a member who has no further questions or wants to finish.
- This is distinct from confirming understanding, which is RC-02.

The expectation is a reasonable chance to deal with unfinished business, not mechanically asking one more question.

### RC-05 — Closes the interaction professionally.
**Purpose:** Brings the interaction to a clear, respectful and appropriate end.

| Classification | Criteria |
|---|---|
| Demonstrated | Concludes the interaction professionally, with an appropriate closing signal and tone suited to the circumstances. |
| Partially demonstrated | Concludes the interaction but does so in a manner that introduces meaningful awkwardness, uncertainty or unnecessary friction. |
| Missed opportunity | Abruptly, dismissively or inappropriately ends the interaction despite a reasonable opportunity to conclude professionally. |

**Assessment considerations**
- Don't require specific closing language, thanks, or a branded statement.
- Assess tone and closure in context. A natural, short ending may be enough.
- Don't penalize a disconnect started by the member, or a technical failure outside the learner's control.
- Don't use member satisfaction as a stand-in.
- A missing recap, check or follow-up explanation is assessed under its own behavior. Don't penalize it again here.

**Context.** The professional closing structure (POL-008-R05, SVC-007) may include a recap, a check for understanding or remaining questions as appropriate, a clear follow-up path, and a respectful closing signal. The owner's phrasing "okay to recap, X, if you don't have any other questions I'll close out our call, and you can always follow up with Y. Thanks for …" is an example of useful structure, not a required script.
