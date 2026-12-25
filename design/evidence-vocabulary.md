---
id: DES-EVID
title: Evidence vocabulary
status: draft
version: 0.9.1
---

# Evidence vocabulary

This document defines the kinds of evidence an evaluation can draw on. The codes are used in the behavior map. Evaluation criteria are preliminary until the policies, procedures and observable behaviors exist (DEC-0008).

## Principles

1. **Keep observed and inferred separate.** An *observed* event is recorded directly: something said, a search, a transaction. An *inferred* judgment is drawn from evidence: the learner understood the policy, the learner considered alternatives. Every inferred judgment must cite the observed events it relies on.
2. **Opening a resource shows access, not application** (DEC-0005). Application shows up in what the learner then says or does.
3. **Not opening a resource is not a weakness by itself** (DEC-0005). If the learner's statements and actions are correct, resourcefulness was not required.
4. **Three levels of interaction** (DEC-0024):
   - *Exploration*: viewing records, moving between screens, looking at what actions are available.
   - *Attempted action*: an action the learner **submitted**, whether or not it succeeded.
   - *Completed action*: an action that succeeded and changed the account or system state.

   Exploration alone is not an execution error. Attempts and completions are recorded separately. Whether the learner **recovered from an error** is itself evidence: a corrected attempt is a different case from repeated failed attempts or giving up.
5. **A gap in the evidence is not poor performance** (DEC-0005, DEC-0007). Transcription failures and missing recordings lead to *Insufficient evidence*.
6. **Applicability is set by the situation, not by what the learner chose** (DEC-0011). If the learner made a wrong decision, a behavior that was required still counts as required.
7. **Everything goes on one timeline.** Because voice is the primary modality and conversation runs alongside system use (DEC-0007), every event needs a timestamp on a single session timeline. Questions about order depend on this, for example "did they verify before disclosing?".
8. **Evidence of a task is not evidence of a skill** (DEC-0033 §6). The end state and the presence of required items show *task fulfillment*. Behavioral evidence shows *how* the task was done. For example, information the member volunteered meets an information requirement without showing questioning skill.
9. **System use is Resourcefulness evidence only when it has a purpose** (DEC-0033 §4). An SYS-V or KB-A event can count toward RES-02 when observable context and sequence show purposeful selection and access, whatever is later done with the result (DEC-0045). Counting toward RES-03 still needs application. Routine navigation or carrying out a procedure doesn't count.
10. **Active listening is shown through response** (DEC-0033 §8, DEC-0035). For COM-01, the evidence is clarification, and the use of member-supplied information in later questions, actions and documentation. Re-asking something already answered is possible counter-evidence, depending on context. Acknowledgment is COM-02 evidence.
11. **When evidence is insufficient** (DEC-0036). Use *Insufficient evidence* when observable evidence can't tell apart the intents or reasoning that would change the conclusion. Example: checking a record out of habit versus recognizing a gap, when nothing that follows applies the result. Never require narration to resolve the doubt.
12. **Task-fulfillment record** (DEC-0035). Each scenario requirement is recorded as Fulfilled, Partially fulfilled, Not fulfilled or Not applicable, with any **external blocker** (a system failure or unavailable resource) noted separately. It is derived mainly from Obs evidence (the end state, actions, referral and note presence), and it never substitutes for behavioral evidence.
13. **Assistance and feedback events** (DEC-0038 §6, DEC-0039). Each piece of assistance or feedback is recorded as an event on the timeline with: its **source** (system, member, workplace resource or instructional support); its **specificity** (alerts to a problem, identifies the cause, or provides the solution); its content; and **what the learner did independently afterward**. These events are what the *assistance and recovery* dimension is built from. The assistance event record is the authoritative source for what assistance was given.
14. **Per-claim authority** (DEC-0038 §8, DEC-0039). Conflicting evidence is resolved using the default mapping in `design/assessment-framework.md` §6. The conversation record covers what either party said. The system event log covers attempted and completed actions. The final system state covers resulting changes. Canonical policies and procedures cover requirements. Saved documentation covers what was recorded. The assistance event record covers assistance. Canonical scenario facts and the relevant system records cover objective facts. Authority doesn't guarantee reliability.
15. **Context kept for later profiles** (DEC-0038 §11). Each assessment keeps the scenario's complexity, the assistance given, the applicable opportunities and the date, so later longitudinal profiles don't need re-derivation.
16. **Evaluator truth compared with what the representative could know** (DEC-0041). Evidence inventories mark which facts the representative could reasonably access, and when. Designer-only facts and persona beliefs never establish a shortfall on their own.

## Evidence types

| Code | Evidence | Observed content | Typical use | Limits |
|---|---|---|---|---|
| **T** | Conversation | Timestamped transcript of what the learner and the member said | Discovery, communication, commitments made, accuracy of what was told to the member | Transcription errors; meaning drawn from it needs an AI judgment |
| **KB-S** | Resource search | Search terms and results | Recognizing knowledge gaps | Searching does not mean the learner applied what they found |
| **KB-A** | Resource access | Documents and sections opened, with times | Locating the right resource | Shows access only |
| **KB-X** | Resource application (inferred) | Links between a rule the learner accessed and their later statements or actions | Applying a resource | Inferred; must cite T, SYS or DOC |
| **SYS-V** | Account investigation | Records and screens viewed | Verifying information, investigating | Viewing is not interpreting |
| **SYS-E** | Exploration | Screens and action dialogs opened but not submitted | Context only | Not an execution error (DEC-0024) |
| **SYS-A** | Attempted action | Any *submitted* action and its result, whether completed or blocked (with the reason) | Hybrid enforcement; recovery after a block | Starts at submission, not when a screen is opened (DEC-0024) |
| **SYS-C** | Completed transaction | Actions executed and their parameters | Execution | — |
| **DOC** | Documentation | Text of interaction notes | Execution (documentation) | Quality judgment needs AI |
| **SPC** | Specialist consultation | Content of the request and the response | Resourcefulness (knowing when to consult) | Mechanism undecided (OQ-020) |
| **REF** | Escalation submission | States the need, findings, unresolved issues and decision requested | Judgment, execution (DEC-0004) | — |
| **END** | Final account state | Simulated account state at session end, compared with the valid end states | Execution, critical errors | Several valid end states may exist |
| **X** | Cross-source (inferred) | Comparison of what was said (T) with what was done (SYS, DOC, REF) | Accuracy, promises vs. actions | Inferred |

## Financial and notice evidence (POL-001, POL-002)

| Observable event | Code | Example use |
|---|---|---|
| Notice delivery history viewed | SYS-V | Investigated before choosing a pathway (POL-002 §5.7) |
| Standing, balance and scheduled payments viewed | SYS-V | Accurate explanation of billing status |
| Notice-related hold initiated | SYS-C | Required on the notice-related pathway (POL-002-R22) |
| Notice-related hold attempted with an unsupported reason (blocked by validation) | SYS-A | Evidence of a misunderstanding. **Not** the same as an unauthorized completed transaction (DEC-0015) |
| Hold completed | SYS-C | Doesn't by itself show understanding (DEC-0015). Read it alongside T and SYS-V. |
| Verification code sent (to which registered method), result | SYS-V/verification | Verify-before-disclose order; refusing to send to unregistered contact details (POL-007) |
| Temporary hold or expedited review requested in the referral | REF | Standard pathway (DEC-0015) |
| Referral content fields and submission time relative to the end of the call | REF | POL-008-R02, ORG-003-R09 |
| Payment processed with a stored method | SYS-C | Must come after verification and explicit authorization in the timeline (POL-002-R15) |
| Verbal request for or acceptance of card details | T | Critical-error candidate (POL-002-R14) |
| Both refund options presented and member's choice documented | T + DOC | POL-002-R18; no steering (judgment, inferred) |
| Refund, release or hold promised before approval | T (X against REF and SYS) | Critical-error candidate (POL-002-R19, ORG-003-R10) |
| Opt-out submitted for a late request (blocked by SER-05) | SYS-A | Shows how the learner understood the pathway. What they do next (investigate, hold, refer) shows recovery |
| Email address updated (authorization and confirmation of the new address in T) | SYS-C, T | POL-007-R09 |
| Discretionary adjustment attempted | SYS-A | Hybrid enforcement: the system blocks it, and the attempt counts as evidence (DEC-0006) |
| Billing status explained | T (X against SYS) | Is what the member was told accurate against the actual hold or billing state? |
