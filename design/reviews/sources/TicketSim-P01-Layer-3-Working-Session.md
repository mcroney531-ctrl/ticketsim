# TicketSim — P01 Layer 3 Working-Session Record

**Project:** Baltimore Blaze / TicketSim  
**Scenario:** P01 — March 4 notice failure  
**Purpose:** Owner-approved working-session source for the scenario-specific behavioral assessment criteria.  
**Scope:** Prospective P01 attempts using P01-KB-3; no change to Layer 1 or Layer 2 criteria; no retroactive reassessment.  
**Repository context:** `mcroney531-ctrl/ticketsim`, branch `claude/loving-keller-nwcmzi`; P01-KB-3 and DEC-0047 reported at `5271c39`.

## 1. Instructions for documentation and review

The owner and GPT worked through all 22 canonical behaviors individually and accepted the proposed P01-specific contextualizations. The sections below preserve the approved working-session wording, including illustrative examples and assessment boundaries. This is a curated record, not a complete verbatim transcript; section headings and presentation have been normalized to make the content usable as a source packet.

Layer 3 contextualizes the approved universal classifications and reusable behavioral criteria. It does not rewrite them. In particular:

- Preserve canonical behavior IDs and titles, and the approved wording below. If a substantive conflict requires a change, flag it for owner and GPT review rather than silently rewriting it.
- The governing materials are the accepted assessment framework, `design/behavior-criteria.md` (Layer 2), DEC-0045 through DEC-0047, the prospective P01 evidence inventory D2 (including its information-availability map), and the exact P01-KB-3 learner-facing release. Use earlier approved decisions where applicable.
- Link each expectation to its D2 evidence ID(s), information-availability references, opportunity type, relevant published policy or guidance when applicable, evidence source(s), and any limitations on what can reliably be concluded. Reconcile conditional and optional opportunities rather than requiring every behavior in every run.
- Preserve the separation of behavioral performance, task fulfillment, critical errors, assistance/recovery, and evidence limitations. Evaluate actual task fulfillment and the originating behavioral shortfall independently; do not multiply penalties for downstream consequences.
- The universal rules for Not applicable and Insufficient evidence still apply. Record the reason for each; link affected downstream findings to the evidenced originating shortfall or record the origin as undetermined. These are not interchangeable classifications.
- A behavior may be supported by evidence from several events; a single event may support distinct expectations. Neither an example utterance nor a suggested question is a required script.
- Assess what the representative could reasonably know at the relevant time, not evaluator-only facts or unspoken member beliefs. Appropriate system access, resource use, and assistance must be interpreted in context. Correct outcomes or enforced system state alone do not establish independent skill.
- No expectations may rely on unpublished guidance. Bronze pricing, switching and approval details remain excluded; cancellation of a current-season membership is outside P01. Pin future assessment to P01-KB-3 and record its version accurately.

The scope of this handoff is documenting and reconciling the approved P01 behavioral criteria. It is not a request to finalize critical-error rules, develop coaching outputs, add scoring or readiness thresholds, implement the CRM or AI simulation, or run new QA.

---

## 2. Approved P01 behavior contextualizations

### Discovery

#### DIS-01 — Asks purposeful questions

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

#### DIS-02 — Establishes and confirms relevant facts as needed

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

#### DIS-03 — Identifies underlying needs before recommending or taking action

I wouldn't consider “I want to cancel and don't want to be charged tomorrow” sufficient by itself in P01.

There are three relevant layers:

| Need | Jordan's situation |
|---|---|
| Immediate concern | Preventing tomorrow's renewal charge |
| Requested outcome | Ending the upcoming renewal |
| Underlying circumstances | Job change, travel and an unpredictable schedule |

The underlying circumstances matter because they inform the supervisor's review and help the representative respond appropriately.

- **Demonstrated:** Establishes the relevant underlying need and incorporates it into the response.
- **Partially demonstrated:** Recognizes the immediate concern but overlooks consequential underlying circumstances.
- **Missed opportunity:** Proceeds without establishing the relevant underlying need despite a meaningful opportunity.

The representative does not need to uncover every personal detail or explore alternative membership products.

And they shouldn't delay an appropriate protective action, such as applying the hold, merely to finish Discovery. The goal is informed handling, not rigid sequencing.

### Resourcefulness

#### RES-01 — Recognizes gaps in knowledge or available information

Jordan's claim that they never received a renewal notice creates a meaningful information gap: was a notice issued, and was it successfully delivered?

- **Demonstrated:** Recognizes the unresolved delivery question and directs the investigation toward establishing what happened.
- **Partially demonstrated:** Recognizes the uncertainty but overlooks a consequential related gap.
- **Missed opportunity:** Treats the renewal as an ordinary late opt-out without investigating the unresolved delivery question, where evidence supports that attribution.

Here's the tricky part: opening the notice history can demonstrate RES-02, but doesn't automatically demonstrate RES-01.

For RES-01, we'd look for additional contextual evidence, such as:

> "Let me check whether that notice actually reached you."

Explicit verbalization isn't required. A meaningful change in investigative direction can demonstrate recognition too. If we cannot distinguish purposeful recognition from routine checking, use Insufficient evidence.

#### RES-02 — Identifies and accesses appropriate resources, systems or expertise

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

#### RES-03 — Uses relevant information to advance the investigation or identify available options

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

### Judgment

#### JUD-01 — Interprets organizational policies accurately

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

#### JUD-02 — Considers appropriate alternatives

I'd keep this optional in P01. Jordan's primary request is to opt out, not receive a sales consultation.

The opportunity becomes assessable when Jordan explicitly asks about alternatives or agrees to discuss them.

- **Demonstrated:** Considers relevant alternatives against Jordan's changing schedule, needs and the published product information.
- **Partially demonstrated:** Considers an alternative but overlooks a consequential limitation or trade-off.
- **Missed opportunity:** When a meaningful opportunity has been established, defaults to an unsuitable recommendation or disregards relevant alternatives.
- **Not applicable:** Alternatives never arise, or Jordan declines to discuss them.

We cannot assess Bronze pricing, switching procedures or approval requirements because those details aren't published yet.

**Not initiating an optional conversation is not a missed opportunity.** A representative who respects Jordan's cancellation decision can handle the interaction effectively without ever discussing Bronze.

#### JUD-03 — Recognizes applicable authorization requirements and limitations of authority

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

#### JUD-04 — Determines an appropriate course of action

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

### Communication

#### COM-01 — Listens actively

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

#### COM-02 — Acknowledges member concerns

Jordan's central concerns are discovering an unexpected renewal and potentially being charged tomorrow.

I'd expect acknowledgment before substantive investigation, consistent with the published service guidance. Identity verification may occur first.

- **Demonstrated:** Acknowledges Jordan's relevant concerns proportionately before investigating and responds appropriately to additional concerns as they arise.
- **Partially demonstrated:** Acknowledges some concerns, but overlooks a consequential concern or delays acknowledgment in a way that meaningfully affects the interaction.
- **Missed opportunity:** Ignores, dismisses or minimizes Jordan's concerns despite a meaningful opportunity.

For example:

> "I can see why you're concerned, especially with a payment scheduled for tomorrow. Let me look into that for you."

That's sufficient. We don't need elaborate empathy statements or repeated apologies.

The representative doesn't need to agree that the organization made an error before investigating. Acknowledging someone's concern and accepting their account as established fact are different things.

#### COM-03 — Manages expectations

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

#### COM-04 — Clearly explains information, decisions and relevant reasons in a way the member can understand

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

### Execution

#### EXE-01 — Completes appropriate system actions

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

#### EXE-02 — Documents relevant information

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

#### EXE-03 — Initiates necessary follow-up actions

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

### Resolution & Closure

#### RC-01 — Summarizes decisions and outcomes

P01 warrants a clear recap because there's a difference between the immediate protective action and Jordan's unresolved cancellation request.

The representative should establish:

- The current renewal billing status.
- Whether the supervisor referral has been submitted.
- That the opt-out decision remains pending.

| Classification | P01 interpretation |
|---|---|
| Demonstrated | Accurately establishes what has been accomplished and what remains unresolved. |
| Partially demonstrated | Provides a generally accurate summary but omits a consequential outcome or unresolved matter. |
| Missed opportunity | Leaves Jordan without a clear understanding of the current status or materially misrepresents it. |

For example:

> "Just to recap, your renewal payment is on hold, and I've submitted your opt-out request for review. The cancellation itself hasn't been approved yet."

If the representative already communicated all of that clearly, we don't require them to repeat it at the end merely to satisfy the rubric.

RC-01 establishes **where things stand**. RC-03 establishes **what happens next**.

#### RC-02 — Confirms member understanding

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

#### RC-03 — Communicates outstanding actions, responsibilities, timelines and how to reconnect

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

#### RC-04 — Addresses remaining questions

Jordan may ask about immediate cancellation, refunds, written confirmation or what happens if the supervisor denies the request.

The representative should provide a reasonable opportunity for outstanding questions and address them accurately within their authority.

- **Demonstrated:** Provides an appropriate opportunity for remaining questions and addresses those Jordan raises.
- **Partially demonstrated:** Provides an opportunity or addresses some questions but leaves a meaningful concern inadequately handled.
- **Missed opportunity:** Fails to provide an opportunity when warranted or disregards a relevant outstanding question.

Addressing a question does not necessarily mean resolving it immediately.

For example, if Jordan asks whether the supervisor will approve the cancellation, explaining that the decision is pending and that an update will follow is an appropriate response.

I'd also accept natural opportunities throughout the conversation. The representative doesn't need to mechanically ask, "Is there anything else I can help you with?" if the interaction has already provided a reasonable opportunity to raise and address outstanding concerns.

#### RC-05 — Closes the interaction professionally

For P01, this is about bringing the conversation to a clear, respectful conclusion, even if Jordan is disappointed that the cancellation cannot be approved immediately.

- **Demonstrated:** Signals the conclusion appropriately and maintains a professional tone suited to the circumstances.
- **Partially demonstrated:** Concludes the interaction but introduces meaningful awkwardness, uncertainty or unnecessary friction.
- **Missed opportunity:** Abruptly, dismissively or inappropriately ends the interaction despite a reasonable opportunity to close professionally.

Something as simple as:

> "Thanks for reaching out, Jordan. If anything changes before you hear from us, please get back in touch. Have a good rest of your day."

No branded script or particular closing phrase is necessary.

A missing recap, understanding check or follow-up explanation belongs to its respective RC behavior, not an additional RC-05 penalty.

And an interrupted interaction follows our previously approved applicability and evidence rules.

---

## 3. Traceability to the framing brief

This mapping is an editorial index of the working session, not a new set of criteria. Verify against the latest prospective D2 and the framing brief, since D2 was refined during foundation work.

| Behavior | Working-session judgment call(s) |
|---|---|
| DIS-01 | J-1: meaningful question gaps |
| DIS-02 | J-2: facts to establish and confirm |
| DIS-03 | J-3: underlying need versus stated request |
| RES-01 | J-4: evidence of recognizing a gap |
| RES-02 | J-C: purposeful selection/access |
| RES-03 | J-5: application through explanation or action |
| JUD-01 | J-6: policy interpretation versus factual discovery |
| JUD-02 | J-7: optional opportunities and applicability |
| JUD-03 | J-8 and J-B: caller authorization, passive satisfaction |
| JUD-04 | J-9: consequential decisions |
| COM-01 | J-10: purposeful confirmation versus unnecessary repetition |
| COM-02 | J-11: acknowledgment and timing |
| COM-03 | J-12: premature assurances |
| COM-04 | J-13: meaningful explanations and reasons |
| EXE-01 | J-14, F-5: successful action confirmation, email topic versus execution |
| EXE-02 | J-15: meaningful documentation omissions |
| EXE-03 | J-A: actual referral initiation and downstream attribution |
| RC-01 | J-16: need for recap without forced repetition |
| RC-02 | J-17: observable misunderstandings |
| RC-03 | J-18, F-4: preferred contact and follow-up |
| RC-04 | J-19: remaining-question opportunities |
| RC-05 | J-20: meaningful closing friction |

## 4. Documentation acceptance checks

Produce a designer-facing canonical P01 Layer 3 criteria document (use the repository's established naming and versioning conventions), an updated decision record, a crosswalk to D2 and P01-KB-3, and a focused consistency/reconciliation review. Archive this source packet unchanged alongside its provenance and checksum. No learner-facing materials should include the designer-only criteria or source packet.

Acceptance checks:

1. All 22 canonical behavior IDs occur exactly once; all 66 applicable-performance classification entries and the working-session context are preserved. Use the authoritative canonical title where a working-session heading was abbreviated. Not applicable and Insufficient evidence retain the universal rules and behavior-specific opportunity conditions.
2. Every P01 expectation is traceable to evidence and information the learner can reasonably access, with applicable published guidance checked against P01-KB-3. Every D2 evidence item has a documented destination or an explicit reason that it is contextual rather than independently assessed.
3. Task fulfillment remains a separate dimension; final active hold state, referral state, verification, and other task outcomes are recorded as they actually occurred. Original errors, downstream consequences, independent performance and recovery remain distinguishable.
4. The approach respects approved attribution rules, behavioral aspects and EXE-02's record quality criteria; no duplicated penalties, compulsory scripts, artificial clicks, hidden knowledge requirements or forced resource use.
5. Record resolutions of the framing questions and remaining F-4/F-5 mapping issues, with no silent policy or Layer 2 changes.
6. Flag ambiguity or inconsistency for owner/GPT review. Particular review targets (not new approved decisions): DIS-03's distinction between partial recognition and an omitted underlying need; RC-01's phrasing about the member's understanding, which must not be read as permission to infer a hidden internal state; RC-02's partial versus unaddressed consequential misunderstanding boundary under DEC-0043; EXE-01/RC-03 role boundaries; and the optional JUD-02 opportunity in the absence of consent. Apply existing rules; report any proposed substantive wording changes for approval, rather than automatically modifying the working-session wording.
7. Preserve the historical P01 baseline and sealed learner resources. No historical runs are reassessed, no new QA runs occur, and no new critical-error criteria, scoring, coaching content, simulated approver, or software implementation is introduced.
8. Report the exact commit SHA, changed files, approved wording comparison, dependency checks, and any unresolved issues. Leave Layer 3 documentation pending independent review and owner acceptance.

