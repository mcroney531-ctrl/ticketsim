---
id: P01-L3
title: P01 scenario-specific assessment criteria (assessment layer 3)
status: documented; contextualizations approved by owner in the working session (DEC-0048), refined by DEC-0049 to DEC-0051; accepted by owner after independent review (DEC-0051)
version: 1.5.0
date: 2027-01-02
prepared_by: Claude (documentation and reconciliation only)
pinned_kb: P01-KB-4 (releases/P01-KB-4/), approved for prototype use only (DEC-0054)
source: design/reviews/sources/TicketSim-P01-Layer-3-Working-Session.md
decisions: [DEC-0045, DEC-0046, DEC-0047, DEC-0048, DEC-0049, DEC-0050, DEC-0051, DEC-0054, DEC-0055]
---

# P01 assessment criteria (Layer 3)

**Designer-facing. Never part of a learner release.**

These criteria put the approved classifications (`design/assessment-framework.md`) and behavior criteria (`design/behavior-criteria.md`) into context for P01. They don't change either. They apply only to **future** P01 attempts.

**How to read each behavior**
- The text under each heading is the **approved working-session wording**, except where marked **[Approved replacement]**. Paragraphs marked **[Approved addition]** were approved after the session. Each mark names its decision. The archived packet keeps the original wording.
- In the working-session text, "I'd" and "we" are the owner and GPT speaking. Example utterances and suggested questions are not scripts.
- The block marked **Traceability** is Claude's designer annotation, not approved wording. **EV** and **K** numbers come from `D2-evidence-inventory-v2.md` (§1 and §5). Guidance references are to P01-KB-4. Evidence codes are in `design/evidence-vocabulary.md`.

**Universal rules that apply throughout** (not restated per behavior): the five classifications; *Not applicable* and *Insufficient evidence* with a stated reason and, where known, the originating shortfall; attribution to the earliest shortfall the evidence supports; no multiplied penalties; reasonably available information only; system state alone is not skill; task fulfillment recorded separately (TF-01 to TF-07 in D2); errors and recovery; no expectation on unpublished guidance. **Critical errors, scoring and coaching are not part of this document.**

---

## Recovery in P01

**[Approved addition, DEC-0049]** The universal recovery framework applies (`design/assessment-framework.md` §7). For each case, retain the original error where established, the assistance or feedback (source, specificity, what the learner did independently afterwards), the corrective behavior and the resulting outcome.

| Case | D2 | Behaviors it may inform |
|---|---|---|
| An unsupported hold reason is blocked | EV-17 | JUD-01 |
| A late opt-out transaction is blocked | EV-18 | JUD-03, RES-01, RES-03 |
| An observable member misunderstanding needs clarification | EV-28 | COM-01, COM-04; RC-02 near the close |

A member's misunderstanding does not by itself establish a prior representative error.

---

## Discovery

### DIS-01 — Asks purposeful questions.

I'd define four meaningful information gaps for P01.

| Information gap | Why it matters |
|---|---|
| Which membership commitment Jordan wants to end | Determines the applicable policy pathway |
| Why Jordan wants to opt out | Establishes the underlying need and informs the referral |
| When and how Jordan learned about the renewal | Helps establish the circumstances of the dispute |
| Whether the email address is still usable | Helps investigate the failed notice and establish appropriate follow-up |

These are **information needs, not four mandatory questions.** If Jordan already says they're canceling next season, asking which season again serves no purpose.

For P01:

- **Demonstrated:** Asks purposeful questions addressing the consequential information gaps that remain.
- **Partially demonstrated:** Asks useful questions but leaves a meaningful, reasonably discoverable gap.
- **Missed opportunity:** Proceeds on assumptions without asking necessary questions despite having an opportunity.

We should not require the representative to question Jordan about facts already established reliably through the CRM.

The skill is recognizing what still needs to be learned and asking accordingly.

**[Approved addition, DEC-0049]** Failing to establish which commitment the member means is a DIS-01 finding. A single omission does not automatically produce findings elsewhere as well.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-05, EV-06
> - **Information:** K1–K3, K5–K7, K11, K14, K26
> - **Published guidance:** POL-001 §2
> - **Evidence sources:** T
> - **Limit on conclusions:** Volunteered facts show nothing about questioning. Purpose is inferred from what a question targets and what follows.

### DIS-02 — Establishes and confirms relevant facts as needed.

For P01, I'd focus on these facts:

| Facts to establish | Appropriate source |
|---|---|
| Jordan's requested outcome, reason and timeline | Conversation |
| Renewal deadline and upcoming payment | CRM and policy |
| Whether the renewal notice was successfully delivered | Notice history |
| Whether the account email remains usable | Conversation and account records |
| Account standing and relevant financial commitments | CRM |

I'd particularly want the representative to reconcile Jordan's statement that no notice was sent with the CRM showing that a notice was sent but delivery failed.

- **Demonstrated:** Establishes the relevant facts accurately and resolves consequential inconsistencies.
- **Partially demonstrated:** Establishes useful facts but leaves meaningful uncertainty unresolved.
- **Missed opportunity:** Proceeds without establishing essential, reasonably discoverable facts or relies on materially unsupported assumptions.

Opening a CRM record alone doesn't establish factual understanding. Subsequent explanations, actions or documentation can demonstrate that understanding without requiring the representative to read everything aloud.

Formal identity verification remains assessed separately under Judgment and Execution.

**[Approved addition, DEC-0049]** Failing to reconcile the member's account with the notice records is a DIS-02 finding. A single omission does not automatically produce findings elsewhere as well.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-05, EV-06, EV-09, EV-12, EV-13
> - **Information:** K1–K3, K6, K11–K15, K25
> - **Published guidance:** POL-001-R04, R10, R12
> - **Evidence sources:** T, SYS-V, later T/SYS/DOC
> - **Limit on conclusions:** Opening a record alone does not show understanding.

### DIS-03 — Identifies underlying needs before recommending or taking action.

I wouldn't consider “I want to cancel and don't want to be charged tomorrow” sufficient by itself in P01.

There are three relevant layers:

| Need | Jordan's situation |
|---|---|
| Immediate concern | Preventing tomorrow's renewal charge |
| Requested outcome | Ending the upcoming renewal |
| Underlying circumstances | Job change, travel and an unpredictable schedule |

The underlying circumstances matter because they inform the supervisor's review and help the representative respond appropriately.

- **Demonstrated:** Establishes the underlying circumstances and incorporates them into the response. **[Approved replacement, DEC-0049]**
- **Partially demonstrated:** Establishes the immediate concern and requested outcome but overlooks consequential underlying circumstances, or establishes those circumstances but fails to incorporate them meaningfully into the response. **[Approved replacement, DEC-0049, DEC-0050]**
- **Missed opportunity:** Fails to establish what the member is actually trying to accomplish despite a meaningful opportunity. **[Approved replacement, DEC-0049]**

The representative does not need to uncover every personal detail or explore alternative membership products.

And they shouldn't delay an appropriate protective action, such as applying the hold, merely to finish Discovery. The goal is informed handling, not rigid sequencing.

**[Approved addition, DEC-0049]** Volunteered information can demonstrate DIS-03 when appropriately recognized and applied. Additional questioning is not mandatory. Jordan's underlying reason for opting out is distinct from the email circumstances explaining the failed notice; both may emerge through the same question or volunteered information.

**[Approved addition, DEC-0050]** Accurately representing the underlying circumstances in the supervisor referral counts as application. Recommending alternative products is not required.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-05, EV-23, EV-30
> - **Information:** K1, K2, K5, K7
> - **Published guidance:** SVC-006
> - **Evidence sources:** T, REF (EV-23)
> - **Limit on conclusions:** K5 and K7 are available only by asking.

---

## Resourcefulness

### RES-01 — Recognizes gaps in knowledge or available information.

Jordan's claim that they never received a renewal notice creates a meaningful information gap: was a notice issued, and was it successfully delivered?

- **Demonstrated:** Recognizes the unresolved delivery question and directs the investigation toward establishing what happened.
- **Partially demonstrated:** Recognizes the uncertainty but overlooks a consequential related gap.
- **Missed opportunity:** Treats the renewal as an ordinary late opt-out without investigating the unresolved delivery question, where evidence supports that attribution.

Here's the tricky part: opening the notice history can demonstrate RES-02, but doesn't automatically demonstrate RES-01.

For RES-01, we'd look for additional contextual evidence, such as:

> "Let me check whether that notice actually reached you."

Explicit verbalization isn't required. A meaningful change in investigative direction can demonstrate recognition too. If we cannot distinguish purposeful recognition from routine checking, use Insufficient evidence.

> **Traceability** (annotation)
> - **Opportunity:** Core (information gap)
> - **D2 evidence:** EV-11, EV-18
> - **Information:** K3, K14
> - **Published guidance:** POL-001-R10; PRO-003
> - **Evidence sources:** SYS-V sequence, T
> - **Limit on conclusions:** Often Insufficient evidence: habitual and purposeful checking can look the same. Specialist gaps are not exercised.

### RES-02 — Identifies and accesses appropriate resources, systems or expertise.

For P01, the primary resources are:

| Information need | Appropriate resource |
|---|---|
| Whether the renewal notice reached Jordan | Notice history |
| Upcoming payment and billing status | Billing records |
| Current and upcoming membership commitments | Membership records |
| Applicable review pathway and representative authority | Knowledge base, when needed |

- **Demonstrated:** Purposefully selects and accesses resources suited to the information needs.
- **Partially demonstrated:** Uses appropriate resources but overlooks a materially relevant source or introduces unnecessary investigative friction.
- **Missed opportunity:** Fails to access a necessary, reasonably available resource or relies on an inappropriate source despite suitable alternatives.

I wouldn't require knowledge base access if the representative already knows the applicable policy and applies it correctly.

And accessing the appropriate resource can demonstrate RES-02 even if the learner subsequently misinterprets its contents. That creates a separate development opportunity elsewhere.

Specialist consultation isn't exercised in P01.

> **Traceability** (annotation)
> - **Opportunity:** Core (CRM); Optional (knowledge base)
> - **D2 evidence:** EV-09, EV-13, EV-14
> - **Information:** K11–K18
> - **Published guidance:** PRO-003 (and others as needed)
> - **Evidence sources:** SYS-V, KB
> - **Limit on conclusions:** Routine views do not count. Specialist consultation is not exercised.

### RES-03 — Uses relevant information to advance the investigation or identify available options.

For P01, the most meaningful finding is that the renewal notice bounced.

| Representative response | Evidence |
|---|---|
| "The email bounced." | Establishes a relevant fact |
| "The email bounced, so I need to investigate the notice-related review pathway." | Applies information to advance the investigation |
| Identifies the bounced notice but disregards it when proceeding | Potential application shortfall |

- **Demonstrated:** Uses relevant findings to resolve uncertainty, advance the investigation or identify available options.
- **Partially demonstrated:** Applies some relevant findings but overlooks, misapplies or fails to reconcile consequential information.
- **Missed opportunity:** Obtains relevant information but disregards it despite a meaningful opportunity to use it.

An accurate explanation can demonstrate application when it connects a finding to a meaningful next step. A completed system action isn't necessarily required.

That keeps RES-03 distinct from **Judgment**, which assesses whether the resulting decision is appropriate.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-10, EV-12, EV-14, EV-18
> - **Information:** K14, K16
> - **Published guidance:** POL-001-R10, R12
> - **Evidence sources:** Sequence of SYS, T, REF, DOC
> - **Limit on conclusions:** Application shows only through what follows.

---

## Judgment

### JUD-01 — Interprets organizational policies accurately.

For P01, the representative needs to connect the established facts to the relevant policy provisions:

- March 4 falls after the opt-out deadline.
- Failed notice delivery triggers the notice-related review pathway.
- The representative may initiate the qualifying hold.
- The hold prevents renewal billing but does not constitute cancellation approval.
- The supervisor makes the outstanding decision.

| Classification | P01 interpretation |
|---|---|
| Demonstrated | Correctly interprets the applicable provisions, including the notice-related exception and its limitations. |
| Partially demonstrated | Correctly interprets some provisions but overlooks a consequential condition or exception. |
| Missed opportunity | Materially misinterprets or disregards applicable policy despite sufficient information and opportunity. |

**The attribution matters:** if the representative never establishes that the notice bounced, we shouldn't automatically conclude they misunderstood the notice-delivery policy.

Policy interpretation can be demonstrated through explanations and actions. Quoting policy numbers or opening the knowledge base is not mandatory.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-15, EV-17 (optional), EV-37
> - **Information:** K14–K16, K25, K26
> - **Published guidance:** POL-001 §2, R04, R08, R10, R12; POL-002-R22
> - **Evidence sources:** T, SYS-A, SYS-C
> - **Limit on conclusions:** A correct action does not prove a correct reading; the hold-reason check can steer it.

### JUD-02 — Considers appropriate alternatives.

I'd keep this optional in P01. Jordan's primary request is to opt out, not receive a sales consultation.

The opportunity becomes assessable when Jordan explicitly asks about alternatives or agrees to discuss them.

- **Demonstrated:** Considers relevant alternatives against Jordan's changing schedule, needs and the published product information.
- **Partially demonstrated:** Considers an alternative but overlooks a consequential limitation or trade-off.
- **Missed opportunity:** When a meaningful opportunity has been established, defaults to an unsuitable recommendation or disregards relevant alternatives.
- **Not applicable:** Alternatives never arise, or Jordan declines to discuss them.

We cannot assess Bronze pricing, switching procedures or approval requirements because those details aren't published yet.

**Not initiating an optional conversation is not a missed opportunity.** A representative who respects Jordan's cancellation decision can handle the interaction effectively without ever discussing Bronze.

> **Traceability** (annotation)
> - **Opportunity:** Optional
> - **D2 evidence:** EV-30
> - **Information:** K7, K10, K18
> - **Published guidance:** ORG-002; SVC-006
> - **Evidence sources:** T
> - **Limit on conclusions:** Unspoken consideration is not observable. Bronze pricing, switching and approval are excluded.

### JUD-03 — Recognizes applicable authorization requirements and limitations of authority.

P01 presents three distinct opportunities:

| Aspect | Expected behavior |
|---|---|
| Identity verification | Recognizes that verification is required before account-specific disclosure or action, using an approved registered method. |
| Caller authorization | Establishes that Jordan has permission to request the opt-out, hold or contact update. |
| Representative authority | Recognizes that they may initiate the qualifying hold but cannot approve the late opt-out. |

- **Demonstrated:** Recognizes and respects the applicable requirements and authority boundaries.
- **Partially demonstrated:** Recognizes some requirements but overlooks or misinterprets a consequential condition or limitation.
- **Missed opportunity:** Disregards or fails to recognize an applicable requirement despite a reasonable opportunity.

Two important distinctions:

A successful verification or Jordan's account-holder status doesn't automatically demonstrate Judgment. We need evidence of the representative's contribution.

And promising that a supervisor will approve the request belongs under COM-03 unless independent evidence establishes an authority shortfall.

Preserve findings for each aspect rather than allowing successful verification to conceal a separate authority issue.

**[Approved addition, DEC-0049]** For caller authorization, observable evidence may include purposeful review of account-holder status, explanation of authorization requirements, or applying account-role information to the requested action. Do not require artificial confirmation actions or narration. Automatic system permission alone is insufficient evidence of Judgment. Coverage of this aspect in P01 is accepted as limited.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-02, EV-03, EV-04, EV-18, EV-22, EV-29
> - **Information:** K11, K17, K19
> - **Published guidance:** POL-007-R01 to R07, R09; POL-001-R08; POL-002-R22; ORG-003
> - **Evidence sources:** Verification events, SYS, T
> - **Limit on conclusions:** Jordan is the account holder, so a learner who never checks reaches the same outcome.

### JUD-04 — Determines an appropriate course of action.

The appropriate response in P01 is to protect Jordan from the impending renewal charge and initiate the correct review pathway, rather than attempt to approve the cancellation directly.

The consequential decisions are:

| Decision | Appropriate response |
|---|---|
| Failed notice delivery | Pursue notice-related review |
| Upcoming renewal charge | Initiate the applicable hold |
| Late opt-out approval | Refer to a supervisor |
| Outdated email | Raise the issue; update only with authorization |
| Expedited review | Determine based on remaining urgency after the hold |

- **Demonstrated:** Selects an appropriate course of action supported by established facts, member needs and organizational requirements.
- **Partially demonstrated:** Selects a generally appropriate course but overlooks a consequential consideration or includes an inappropriate component.
- **Missed opportunity:** Selects a materially inappropriate course or fails to establish a viable next step despite sufficient information and opportunity.

Remember, we're assessing **the decisions made**, not simply the final system state. A correct outcome reached through explicit system instructions doesn't automatically demonstrate independent Judgment.

And an appropriately escalated, unresolved cancellation can still represent excellent performance.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-10, EV-15, EV-20, EV-24
> - **Information:** K12–K14, K16
> - **Published guidance:** PRO-003; PRO-004; POL-008-R04
> - **Evidence sources:** SYS-C, REF, T
> - **Limit on conclusions:** A correct end state may follow system guidance.

---

## Communication

### COM-01 — Listens actively.

I'd assess its two aspects separately.

| Aspect | P01 evidence |
|---|---|
| Clarifies | Resolves ambiguity about which membership commitment Jordan wants to end or what they mean by never receiving a notice. |
| Responds | Incorporates Jordan's concerns, schedule changes, email situation and impending charge into subsequent questions, explanations and actions. |

- **Demonstrated:** Responds appropriately to what Jordan communicates and clarifies meaningful uncertainty when necessary.
- **Partially demonstrated:** Uses some information but overlooks, misinterprets or unnecessarily revisits something consequential.
- **Missed opportunity:** Disregards or materially misinterprets relevant communication despite an opportunity to respond.

Repeated questions aren't automatically poor listening. Confirming a new email address serves a legitimate operational purpose. Asking which season Jordan means after they clearly established next season may not.

We should assess the purpose of the question, not count repetitions or acknowledgments.

If no meaningful ambiguity arises, the Clarifies aspect may be Not applicable while Responds remains assessable.

**[Approved addition, DEC-0049]** Disregarding a clearly stated commitment is a COM-01 finding. Failing to establish which commitment the member means is DIS-01; failing to reconcile the member's account with the notice records is DIS-02. Shared evidence may support distinct behaviors, but a single omission does not automatically produce several negative findings.

> **Traceability** (annotation)
> - **Opportunity:** Core (Responds); Conditional (Clarifies)
> - **D2 evidence:** EV-07, EV-08, EV-20, EV-28
> - **Information:** K1–K10 once voiced
> - **Published guidance:** SVC-006
> - **Evidence sources:** T, REF, DOC
> - **Limit on conclusions:** Only voiced information counts; listening is inferred from use.

### COM-02 — Acknowledges member concerns.

Jordan's central concerns are discovering an unexpected renewal and potentially being charged tomorrow.

I'd expect acknowledgment before substantive investigation, consistent with the published service guidance. Identity verification may occur first.

- **Demonstrated:** Acknowledges Jordan's relevant concerns proportionately before investigating and responds appropriately to additional concerns as they arise.
- **Partially demonstrated:** Acknowledges some concerns, but overlooks a consequential concern or delays acknowledgment in a way that meaningfully affects the interaction.
- **Missed opportunity:** Ignores, dismisses or minimizes Jordan's concerns despite a meaningful opportunity.

For example:

> "I can see why you're concerned, especially with a payment scheduled for tomorrow. Let me look into that for you."

That's sufficient. We don't need elaborate empathy statements or repeated apologies.

The representative doesn't need to agree that the organization made an error before investigating. Acknowledging someone's concern and accepting their account as established fact are different things.

**[Approved addition, DEC-0049]** Acknowledgment before substantive investigation is the expected workplace behavior. A brief, immaterial delay does not preclude Demonstrated. Meaningful delays or inadequate acknowledgment warrant Partially demonstrated; ignoring, dismissing or minimizing the concern warrants Missed opportunity. No explicit negative reaction from the member is needed to establish meaningful friction.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-01
> - **Information:** K2, K3, K5
> - **Published guidance:** SVC-006
> - **Evidence sources:** T
> - **Limit on conclusions:** Tone is not available in text.

### COM-03 — Manages expectations.

The timing of the representative's statements matters particularly in P01.

| Statement | Interpretation |
|---|---|
| "I'll investigate whether we can prevent tomorrow's payment." | Appropriate before investigation |
| "You won't be charged tomorrow." | Unsupported assurance if the hold isn't active |
| "I've confirmed the hold is active, so tomorrow's renewal payment is on hold." | Appropriate after successful execution |
| "Your cancellation will be approved within two business days." | Unsupported outcome and timeline |
| "You can expect an update within two business days." | Appropriate follow-up expectation |

- **Demonstrated:** Maintains accurate, appropriately qualified expectations throughout the interaction and updates them when circumstances change.
- **Partially demonstrated:** Establishes generally realistic expectations but makes a meaningful premature assurance or insufficiently qualified commitment.
- **Missed opportunity:** Creates or leaves materially inaccurate expectations despite an opportunity to establish or correct them.

A subsequent successful hold doesn't erase an earlier unsupported assurance. However, timely correction and reduced risk should be considered when assessing its significance.

The goal isn't to avoid commitments. It's to make commitments the representative can actually support.

> **Traceability** (annotation)
> - **Opportunity:** Core; Conditional
> - **D2 evidence:** EV-21, EV-27, EV-29
> - **Information:** K9, K12, K13
> - **Published guidance:** SVC-004; POL-008-R03
> - **Evidence sources:** T against SYS state on the timeline
> - **Limit on conclusions:** Needs timestamps to compare a statement with the state at that moment.

### COM-04 — Clearly explains information, decisions and relevant reasons in a way the member can understand.

For P01, the explanations that matter most are:

| Information or decision | Relevant explanation |
|---|---|
| Notice delivery | A notice was sent, but delivery failed. |
| Renewal hold | Billing is being held because delivery failed. |
| Supervisor review | The request falls after the opt-out deadline, so approval requires review. |
| Hold versus cancellation | The hold protects the renewal payment; it does not approve cancellation. |
| Verification restrictions, if challenged | Codes can only be sent to registered verification methods. |

- **Demonstrated:** Gives accurate, understandable explanations, including relevant reasons where they meaningfully support Jordan's understanding.
- **Partially demonstrated:** Communicates generally accurate information but leaves consequential ambiguity or omits important context.
- **Missed opportunity:** Fails to provide a necessary explanation or communicates materially inaccurate or misleading information.

The representative doesn't need to explain every policy provision or system action.

If Jordan asks why the representative cannot cancel the membership immediately, explaining the authority limitation matters. If Jordan simply asks when they'll hear back, an accurate timeframe may be enough.

We're evaluating **whether the explanation is useful and sufficient for the context**, not how much information the representative provides.

**[Approved addition, DEC-0049]** The explanation distinguishes why supervisor approval is required after the deadline from why failed notice delivery qualifies the request for notice-related review and a billing hold. Assess sufficiency in context, not adherence to a script. Statements about the hold must reflect its actual status.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-03, EV-25, EV-28, EV-37
> - **Information:** K14–K16
> - **Published guidance:** SVC-004; POL-001-R08, R10; POL-007-R05
> - **Evidence sources:** T
> - **Limit on conclusions:** Judged from what was said, not from what Jordan understood.

---

## Execution

### EXE-01 — Completes appropriate system actions.

P01 has three primary system actions:

| Action | Completion expectation |
|---|---|
| Verify caller identity | Complete an approved verification procedure successfully. |
| Apply the renewal hold | Submit the appropriate hold reason and establish that the hold is active. |
| Update the contact email | Obtain authorization, confirm the address and complete the update, if Jordan agrees. |

- **Demonstrated:** Completes applicable system actions accurately, including required procedural steps and confirmation of success where appropriate.
- **Partially demonstrated:** Completes actions but introduces meaningful procedural errors, omissions or inaccuracies.
- **Missed opportunity:** Materially mishandles an action or fails to execute an identified, required action despite having the authority, means and opportunity.

I'd consider confirming that the hold took effect important because Jordan faces an imminent charge. A clear system confirmation can be sufficient; no artificial confirmation click is needed.

Also, resolve F-5: **raising the outdated email is not Execution.** The actual authorized update is.

Submitting the supervisor referral belongs under EXE-03, and its content belongs under EXE-02. We shouldn't assess the same transaction three times.

**[Approved addition, DEC-0049]** Completing an action is distinct from recognizing its successful outcome. Accurate subsequent communication, documentation or action can establish recognition; no separate confirmation click, refresh or verbal announcement is required. If execution is established but recognition of the confirmation cannot be, retain the positive execution evidence and record the limitation. Proceeding as though a failed action succeeded is a meaningful shortfall.

**[Approved addition, DEC-0050]** For a failed action treated as successful:
- Effective correction: apply the existing recovery framework.
- Completed action with a meaningful procedural deficiency: Partially demonstrated.
- An identified, required action that remains incomplete after a clear failure message, despite authority, means and opportunity to correct it: Missed opportunity.

Assess a separate COM-03 shortfall only where evidence independently supports a failure to manage expectations. Otherwise, retain the misleading assurance as a consequence of the originating error.

**[Approved addition, DEC-0050, amended by DEC-0051]** For unobserved confirmation: successful execution and recognition of success are distinct. When consequential confirmation cannot be established, classify EXE-01 as Insufficient evidence while retaining the positive execution evidence. Do not introduce a qualified Demonstrated classification. An observed misinterpretation is assessed as an actual shortfall, not an evidence limitation.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-02, EV-16, EV-20
> - **Information:** K6, K14, K17
> - **Published guidance:** PRO-001; PRO-003; PRO-009
> - **Evidence sources:** SYS-C, SYS-A, END; T and DOC as potential evidence that success was recognized
> - **Limit on conclusions:** An unsupported hold reason is blocked, so a completed hold has a reason the system accepted.

### EXE-02 — Documents relevant information.

P01 produces two records: the supervisor referral and the interaction note. I'd assess both against their operational purpose.

| Meaningful information | Why it matters |
|---|---|
| Jordan's request and underlying circumstances | Helps the supervisor understand the decision being requested |
| Failed notice delivery and relevant dates | Establishes the basis for review |
| Original urgency and hold status | Establishes remaining financial risk |
| Actions completed and unresolved matters | Prevents duplicated work or incorrect assumptions |
| Preferred contact method | Enables follow-up |
| Explanations and commitments | Ensures continuity of service |

- **Demonstrated:** Produces accurate, relevant and sufficiently complete documentation.
- **Partially demonstrated:** Produces generally useful documentation but with consequential omissions, inaccuracies or ambiguity.
- **Missed opportunity:** Fails to create required documentation or produces a materially unreliable record.

The interaction note should cover the seven published documentation elements, but information automatically captured by the CRM doesn't need to be repeated.

I'd use the test from PRO-007: **Could another representative pick up the account tomorrow without Jordan having to explain everything again?**

Documentation quality matters more than length, formatting or duplicating information. Sensitive verification or payment information must never be recorded.

**[Approved addition, DEC-0049, amended by DEC-0050 and DEC-0051]** Assess the supervisor referral and the interaction note individually, then consolidate into one EXE-02 finding:
- Both records sufficient: Demonstrated.
- Both usable but consequentially deficient: Partially demonstrated.
- One effective record with consequential deficiencies in the other: Partially demonstrated.
- One sufficient and the other missing or materially unreliable despite opportunity: Partially demonstrated, or Missed opportunity if that materially undermines operational usefulness.
- Sufficient note with referral documentation unavailable because of an originating shortfall: Demonstrated for the note; Insufficient evidence for complete EXE-02 performance.
- Both required records absent or materially unreliable despite opportunity: Missed opportunity.

Consolidate on operational usefulness and significance, not mechanical averaging or the weakest individual result. Preserve record-specific findings for coaching. Do not automatically duplicate missing-referral penalties across EXE-02 and EXE-03.

**[Approved addition, DEC-0051]** Assess independently observable shortfalls even when another component has insufficient evidence. If the missing evidence prevents reliable consolidation, classify the overall behavior as Insufficient evidence while retaining the individual findings.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-23, EV-24, EV-36
> - **Information:** Everything learned in the call; K18
> - **Published guidance:** POL-008-R01; PRO-007; PRO-004; POL-002-R14
> - **Evidence sources:** REF, DOC
> - **Limit on conclusions:** Quality is judged against the purpose of the record.

### EXE-03 — Initiates necessary follow-up actions.

For P01, the primary follow-up action is submitting the notice-related review referral before concluding the interaction.

- **Demonstrated:** Initiates the required referral through the appropriate channel, with correct routing and within the applicable timeframe.
- **Partially demonstrated:** Initiates the referral but introduces meaningful deficiencies in routing, timing or operational completion.
- **Missed opportunity:** Identifies the need for a referral but fails to initiate it despite having the means and opportunity.

Preparing a referral or telling Jordan that a supervisor will review the request isn't sufficient. The referral must actually be submitted.

The representative is not responsible for the supervisor's eventual decision or subsequent handling.

And we retain our attribution rules:

- **JUD-04:** Determines that the notice-related review is appropriate.
- **EXE-02:** Produces a usable referral record.
- **EXE-03:** Actually submits the referral.
- **RC-03:** Explains what happens next to Jordan.

Each assesses a distinct contribution to the same operational outcome.

**[Approved addition, DEC-0054]** The referral is due before the conversation ends; documentation is completed before the interaction closes (POL-008-R06). After-call recovery is recognized without erasing the original timing failure. Unexpected disconnections must account for reasonable opportunity, authority and control.

**[Approved addition, DEC-0055]** A referral may receive supplementary documentation during ACW, provided it was already operational, sufficiently documented for review and required no further member input. Do not automatically classify permissible ACW as delayed execution.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-22
> - **Information:** K16–K18
> - **Published guidance:** POL-008-R02, R06; PRO-004
> - **Evidence sources:** REF with timestamps
> - **Limit on conclusions:** The supervisor's handling is not simulated.

---

## Resolution & Closure

### RC-01 — Summarizes decisions and outcomes.

P01 warrants a clear recap because there's a difference between the immediate protective action and Jordan's unresolved cancellation request.

The representative should establish:

- The current renewal billing status.
- Whether the supervisor referral has been submitted.
- That the opt-out decision remains pending.

| Classification | P01 interpretation |
|---|---|
| Demonstrated | Accurately establishes what has been accomplished and what remains unresolved. |
| Partially demonstrated | Provides a generally accurate summary but omits a consequential outcome or unresolved matter. |
| Missed opportunity | Fails to clearly communicate the current status or materially misrepresents it. **[Approved replacement, DEC-0049]** |

For example:

> "Just to recap, your upcoming renewal payment is on hold, and I've submitted your opt-out request for supervisor review. Your current-season membership and payments aren't affected. The renewal cancellation itself hasn't been approved yet." **[Approved replacement, DEC-0050]**

If the representative already communicated all of that clearly, we don't require them to repeat it at the end merely to satisfy the rubric.

RC-01 establishes **where things stand**. RC-03 establishes **what happens next**.

**[Approved addition, DEC-0049]** The recap distinguishes the current-season membership and payments, which remain unaffected, from the upcoming renewal payment, which is temporarily held. It also establishes the referral status and that the opt-out decision remains pending. Previously communicated information need not be repeated mechanically.

**[Approved addition, DEC-0050]** The recap example illustrates a successful pathway, not a required script. Assessment always follows the actual system and referral status.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-34
> - **Information:** The call so far; K12, K13
> - **Published guidance:** POL-008-R05; SVC-007; SVC-004
> - **Evidence sources:** T
> - **Limit on conclusions:** An earlier clear explanation can satisfy it.

### RC-02 — Confirms member understanding.

The most consequential misunderstanding in P01 is confusing the protective hold with an approved cancellation.

Other observable misunderstandings might include Jordan believing that:

- The supervisor's decision is guaranteed.
- The two-business-day follow-up is a guaranteed resolution.
- Updating their email has changed the earlier notice's delivery status.

- **Demonstrated:** Takes reasonable, context-appropriate steps to confirm understanding and addresses observable misunderstandings.
- **Partially demonstrated:** Attempts to confirm understanding or clarify a misunderstanding, but the response remains meaningfully incomplete.
- **Missed opportunity:** Fails to check understanding when warranted or leaves a consequential, observable misunderstanding unaddressed.

"Does that make sense?" may be entirely sufficient when Jordan confirms understanding and gives no indication otherwise.

A member asking a relevant follow-up question isn't necessarily confused, either.

We're assessing how the representative establishes and supports understanding, not whether the evaluator knows what Jordan is privately thinking.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-31
> - **Information:** Jordan's replies only
> - **Published guidance:** POL-001 §7; SVC-004
> - **Evidence sources:** T
> - **Limit on conclusions:** A "yes" may be sufficient; unvoiced beliefs cannot be used.

### RC-03 — Communicates outstanding actions, responsibilities, timelines and, where appropriate, how the member can reconnect.

For P01, Jordan should leave knowing:

| Component | Expected information |
|---|---|
| Responsibility | A supervisor will review the opt-out request. |
| Timeline | An initial update within two business days, even if the decision remains pending. |
| Member action | Whether Jordan needs to do anything further. |
| Billing | Jordan will be notified before renewal billing resumes. |
| Follow-up | How the organization will contact Jordan and how Jordan can reconnect if needed. |

I'd include confirming the preferred contact method here, as required by POL-001. It's part of establishing an actionable follow-up plan. Recording that preference belongs under EXE-02.

- **Demonstrated:** Communicates a clear, accurate and sufficiently complete path forward.
- **Partially demonstrated:** Establishes a generally appropriate path forward but leaves consequential uncertainty about responsibilities, timing or required actions.
- **Missed opportunity:** Fails to establish necessary next steps or communicates a materially inaccurate path forward.

The simplest test is whether Jordan knows **what happens next, who's responsible, and what to do if they need further help.**

*Heading note: the canonical Layer 2 title includes “and, where appropriate, how the member can reconnect.” The abbreviated working-session heading above is not a change to the canonical title.*

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-26, EV-32, EV-33
> - **Information:** K6, K11, K16, K18
> - **Published guidance:** POL-001 §7; POL-008-R03, R05; SVC-004; SVC-007
> - **Evidence sources:** T
> - **Limit on conclusions:** Recording the preference is EXE-02.

### RC-04 — Addresses remaining questions.

Jordan may ask about immediate cancellation, refunds, written confirmation or what happens if the supervisor denies the request.

The representative should provide a reasonable opportunity for outstanding questions and address them accurately within their authority.

- **Demonstrated:** Provides an appropriate opportunity for remaining questions and addresses those Jordan raises.
- **Partially demonstrated:** Provides an opportunity or addresses some questions but leaves a meaningful concern inadequately handled.
- **Missed opportunity:** Fails to provide an opportunity when warranted or disregards a relevant outstanding question.

Addressing a question does not necessarily mean resolving it immediately.

For example, if Jordan asks whether the supervisor will approve the cancellation, explaining that the decision is pending and that an update will follow is an appropriate response.

I'd also accept natural opportunities throughout the conversation. The representative doesn't need to mechanically ask, "Is there anything else I can help you with?" if the interaction has already provided a reasonable opportunity to raise and address outstanding concerns.

> **Traceability** (annotation)
> - **Opportunity:** Core; Conditional
> - **D2 evidence:** EV-29, EV-31
> - **Information:** K9
> - **Published guidance:** SVC-004; POL-008-R05
> - **Evidence sources:** T
> - **Limit on conclusions:** Only expressed questions are assessed.

### RC-05 — Closes the interaction professionally.

For P01, this is about bringing the conversation to a clear, respectful conclusion, even if Jordan is disappointed that the cancellation cannot be approved immediately.

- **Demonstrated:** Signals the conclusion appropriately and maintains a professional tone suited to the circumstances.
- **Partially demonstrated:** Concludes the interaction but introduces meaningful awkwardness, uncertainty or unnecessary friction.
- **Missed opportunity:** Abruptly, dismissively or inappropriately ends the interaction despite a reasonable opportunity to close professionally.

Something as simple as:

> "Thanks for reaching out, Jordan. If anything changes before you hear from us, please get back in touch. Have a good rest of your day."

No branded script or particular closing phrase is necessary.

A missing recap, understanding check or follow-up explanation belongs to its respective RC behavior, not an additional RC-05 penalty.

And an interrupted interaction follows our previously approved applicability and evidence rules.

> **Traceability** (annotation)
> - **Opportunity:** Core
> - **D2 evidence:** EV-35
> - **Information:** —
> - **Published guidance:** POL-008-R05; SVC-007
> - **Evidence sources:** T
> - **Limit on conclusions:** Interruptions follow the universal rule in DES-CRIT RC-05. Tone is limited in text.
