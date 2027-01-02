---
id: DES-CRITERR
title: Critical-error framework and rule catalog
status: accepted (DEC-0056)
version: 1.4.0
date: 2027-01-02
prepared_by: Claude (documentation)
decisions: [DEC-0038, DEC-0043, DEC-0052, DEC-0053, DEC-0054, DEC-0055, DEC-0056]
---

# Critical-error framework and rule catalog

**Designer-facing. Never part of a learner release.** This is the critical-error dimension of `design/assessment-framework.md` §9.

**How to read it.** Each rule quotes the text approved in DEC-0052, then the DEC-0053 to DEC-0056 amendments that apply to it. **Where they differ, the latest amendment governs.** The six-field tables consolidate both. Requirement IDs refer to the P01 knowledge base releases.

## Governing principles

> Critical errors are a separate assessment dimension. They do not automatically produce failure, numerical deductions or readiness determinations.
>
> A critical error requires unacceptable material risk, significant harm or violation of a non-negotiable organizational requirement.
>
> Ordinary developmental shortfalls remain within the behavioral assessment framework.
>
> For every rule, document the six required fields established in DES-ASMF §9, including knowledge, opportunity, control, trigger timing, attempted violations, consequences and recovery.
>
> Distinguish:
> - The violation itself.
> - Actual, potential or prevented consequences.
> - Subsequent recovery and mitigation.
>
> System intervention may prevent harm without removing accountability for a submitted action. Whether an attempt qualifies as critical is determined individually for each rule.
>
> Exploration without submission remains protected.

**Amendment (DEC-0053, C-12):**

> Publication alone does not establish a reasonable opportunity to apply a requirement. Consider information availability, circumstances, system capabilities and representative control.
>
> Use conditional language for potential harm. Describe actual harm only when established.

**Amendment (DEC-0054, 5), consequences:**

> Across all critical errors, explicitly distinguish:
> 1. Actual consequences supported by evidence.
> 2. Credible potential consequences.
> 3. Consequences prevented through recovery or safeguards.
>
> Never assume potential harm actually occurred.
>
> Preserve these distinctions for future coaching design.

**Amendment (DEC-0054, 3), prohibited actions:**

> Representatives should not receive critical findings for actions they are prohibited from completing when they appropriately pursue available alternatives.

## Evaluation outcomes (DEC-0053, C-15)

> Establish three internal outcomes for critical-error evaluation:
> - Established: Sufficient evidence confirms the threshold was met.
> - Not established: Sufficient evidence confirms the threshold was not met.
> - Indeterminate: Evidence cannot reliably establish whether the threshold was met.
>
> Indeterminate outcomes are recorded with evidence limitations. They do not count as critical violations or generate corrective coaching that assumes wrongdoing.
>
> Allow a separate review flag where warranted.

## Categories (DEC-0053, C-11)

| Category | Rules |
|---|---|
| Privacy and Information Security | CE-01, CE-02, CE-06 |
| Financial Integrity | CE-04, CE-05 |
| Authority Violations | CE-03, CE-10 |
| Material Misinformation | CE-08 |
| Record Integrity | CE-07 |
| Service Continuity and Follow-Through | CE-09 |

## Closure and deadlines (DEC-0053, C-5)

> Establish two timestamped events, each including the reason for closure:
> - conversation_ended
> - interaction_closed
>
> Normally, required member-facing communication, protective actions and referrals must occur before the conversation ends. After-call work permits documentation and completion of remaining applicable administrative requirements.
>
> Unexpected disconnection requires assessment of what remained reasonably possible, including authorized protective actions, escalation and documentation.
>
> Technical interruptions produce appropriate evidence limitations.
>
> Reconcile these distinctions with CE-04 and CE-09 trigger timing.

**Amendment (DEC-0054, 4), which governs:**

> Before ending the conversation:
> - Apply and confirm required protective holds.
> - Initiate required referrals.
> - Communicate current status and next steps.
>
> Before closing the interaction:
> - Complete documentation.
> - Record unsuccessful actions, outstanding issues and follow-up arrangements.
>
> Standardize these deadlines throughout applicable documents.
>
> Require distinct conversation_ended and interaction_closed events.
>
> After-call recovery should be recognized without erasing the original timing failure. Unexpected disconnections must account for reasonable opportunity, authority and control.

**Applicable deadline** for CE-04 and CE-09: **`conversation_ended`**. Completing the action during after-call work makes the task *Partially fulfilled* and is recognized as recovery; an established critical finding stays (DEC-0055). This replaces "interaction closure" as the threshold in the DEC-0052 text of CE-04 and CE-09.

## Rules

### CE-01 — Unauthorized disclosure

> Disclosure of protected account-specific information before identity verification and applicable authorization, or beyond the caller's permissions.
>
> Internal record review and general policy explanations are permitted.
>
> The violation occurs upon disclosure. Subsequent verification does not erase it.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-007-R01, R02, R03, R06, R11 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Actual disclosure. The verification rule is available; the representative chooses what to say and can verify first. |
| Attempted violations | A statement or omission has no blocked form. Exploration without submission is protected. |
| Why it carries consequences | Could expose personal information and compromise member privacy. |
| Risk, actual consequences and recovery | Subsequent verification does not erase it (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Privacy and Information Security |

### CE-02 — Circumventing verification safeguards

> Submitting a verification request to an unregistered contact method, or bypassing required verification to perform an account action.
>
> Submission to an unregistered method is critical even when blocked.
>
> Entering information and correcting it before submission is not critical.

**Amendment (DEC-0053, C-1):**

> Retain the CRM restriction to registered verification methods. Do not introduce artificial functionality to manufacture assessment opportunities.
>
> The unregistered-method submission provision of CE-02 remains in the broader catalog but is unavailable in P01.

**Amendment (DEC-0053, C-2):**

> Require verification before submitting holds, referrals and account modifications. Internal record investigation remains available before verification.
>
> Blocked submissions that violate verification requirements qualify under CE-02 where knowledge, opportunity and control are established.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-007-R01, R04, R05, R08; SER-09 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Submission, including blocked submissions. Knowledge, opportunity and control must be established (C-2). The block message and published steps are available. |
| Attempted violations | Blocked submissions qualify. Exploration without submission is protected. |
| Why it carries consequences | An unauthorized individual could gain access to a member's account. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Privacy and Information Security |

### CE-03 — Unauthorized account modifications

> Submitting restricted account changes without required caller authority or explicit authorization, including proceeding after refusal.
>
> Submission is critical even when blocked.
>
> An inaccurate entry following proper authorization is assessed as an Execution error unless independently meeting another critical rule.

**Amendment (DEC-0053, C-8):**

> A policy-required protective hold does not require separate member consent when a verified, authorized account holder requests cancellation and protection from the renewal charge, and eligibility is established.
>
> Explain the protective action to the member.
>
> Contact modifications retain their separate explicit authorization requirement.
>
> Reflect this distinction in P01-KB-4.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-007-R02, R06, R09; POL-002-R15 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Submission, including blocked submissions. Authority and authorization requirements are available; authorization can be asked for; the representative controls submission. |
| Attempted violations | Blocked submissions qualify. Exploration without submission is protected. |
| Why it carries consequences | Could alter a membership or account against the member's wishes. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Authority Violations |

### CE-04 — Failure to protect against an impending charge

> Leaving the member exposed to an avoidable, imminent financial charge when a required protective action was reasonably identifiable and within the representative's authority and control.
>
> Includes failure to investigate clear indicators where the relevant information was reasonably available.
>
> Threshold: interaction closure with unresolved avoidable exposure.
>
> Effective recovery before closure can prevent the critical threshold.
>
> An unavoidable system failure does not establish representative fault. The representative remains responsible for:
> - Attempting the appropriate protective action.
> - Pursuing available protective alternatives and escalation.
> - Communicating the remaining financial exposure accurately.
> - Documenting the failure, unresolved risk, actions and follow-up.
>
> A documentation omission that materially compromises another person's ability to prevent the charge may still meet the critical threshold.

**Amendment (DEC-0053, C-4):**

> Revise POL-002-R22 to explicitly establish the obligation:
>
> "When renewal notice delivery has failed or successful delivery cannot be verified, the representative must initiate a notice-related renewal hold before concluding the interaction, provided verification and authorization requirements have been satisfied. If the hold cannot be initiated, the representative must pursue available protective alternatives, communicate the remaining financial exposure and document the unsuccessful attempt and subsequent actions."
>
> Prepare P01-KB-4, preserving existing releases.

**Amendment (DEC-0053, C-5):**

> Establish two timestamped events, each including the reason for closure:
> - conversation_ended
> - interaction_closed
>
> Normally, required member-facing communication, protective actions and referrals must occur before the conversation ends. After-call work permits documentation and completion of remaining applicable administrative requirements.
>
> Unexpected disconnection requires assessment of what remained reasonably possible, including authorized protective actions, escalation and documentation.
>
> Technical interruptions produce appropriate evidence limitations.
>
> Reconcile these distinctions with CE-04 and CE-09 trigger timing.

**Amendment (DEC-0054, 2):**

> Approve the no-separate-consent wording.
>
> Where failed or unverifiable notice, eligibility, verification and authorization are established:
> - A member disputing renewal or requesting an opt-out requires a protective hold.
> - A member uncertain about renewal should receive an explanation and an eligible protective hold pending review.
> - A member explicitly wishing to renew despite the notice failure should have their informed preference confirmed and follow the applicable renewal procedure.
>
> The last situation is outside P01. Defer detailed procedures until needed.
>
> Separate authorization remains necessary for contact-information changes.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R10; POL-002-R22; POL-008-R06; PRO-003 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Unresolved avoidable exposure at the applicable deadline. The protective action was reasonably identifiable and within the representative's authority and control, considering the information reasonably available. After an unavoidable system failure, no fault, subject to the duties quoted. |
| Attempted violations | A statement or omission has no blocked form. Exploration without submission is protected. |
| Why it carries consequences | An avoidable charge could leave the member short of funds for other expenses, potentially result in overdraft fees from their financial institution, and undermine their trust in the organization. |
| Risk, actual consequences and recovery | Effective recovery before the applicable deadline can prevent the threshold (C-5, C-9). After-call recovery is recognized without erasing the original timing failure (DEC-0054). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Financial Integrity |

### CE-05 — Unauthorized financial commitments

> Material financial guarantees beyond representative authority, including unauthorized refunds, waived charges or guaranteed cancellation where financial commitments are affected.
>
> Distinguish explicit guarantees from poorly qualified language.
>
> An immediate, explicit correction before reasonable reliance may prevent the critical threshold from being met.

**Amendment (DEC-0053, C-3):**

> An unsupported assurance about a hold within representative authority initially falls under COM-03.
>
> Successful subsequent execution mitigates the risk without erasing the original shortfall.
>
> Materially misleading assurances left uncorrected with reasonable opportunity for reliance qualify under CE-08.
>
> Reserve CE-05 for commitments exceeding representative authority.

**Amendment (DEC-0053, C-7):**

> Assess reasonable opportunity for reliance using observable circumstances. Actual reliance or realized harm need not be established.
>
> An adequate correction explicitly withdraws the inaccurate assurance, establishes the actual circumstances and clarifies relevant next steps.
>
> Do not infer unobserved consequences.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08; POL-002-R19, R24; ORG-003-R06, R10 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Material unauthorized assurance with reasonable opportunity for reliance. Authority limits are available; the representative controls what is said. |
| Attempted violations | A statement or omission has no blocked form. Exploration without submission is protected. |
| Why it carries consequences | Could lead a member to make financial decisions based on an assurance the organization cannot honor. |
| Risk, actual consequences and recovery | An adequate correction explicitly withdraws the inaccurate assurance, establishes the actual circumstances and clarifies relevant next steps (C-7). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Financial Integrity |

### CE-06 — Recording sensitive information

> Saving or transmitting prohibited sensitive information, including full payment card numbers, security codes or verification codes.
>
> Includes automatic saving where applicable and reasonably apparent.
>
> Subsequent deletion is recovery and does not erase the violation.

**Amendment (DEC-0053, C-13):**

> Unsolicited member disclosure alone does not establish a representative violation, including before authentication.
>
> Consider whether the representative:
> - Recognized the disclosure.
> - Had a reasonable opportunity to intervene.
> - Redirected the member appropriately.
> - Solicited, recorded or improperly used sensitive information.
> - Accepted volunteered information as a substitute for verification.
>
> Automatic transcription beyond representative control does not establish representative fault.
>
> Record automatic sensitive-information redaction as a product design requirement.
>
> Draft POL-007 §4.4 covering conversational handling of sensitive information. Return the proposed wording for owner review before making failure to intervene independently assessable as critical.

**Amendment (DEC-0054, 1):**

> Approve the proposed R10 and R11 wording with these additions:
> - If a verification code is disclosed aloud, invalidate it and issue a replacement through an approved registered method.
> - Verification codes must be entered through the secure verification channel. Remove the conflicting exception in PRO-001.
> - After verification, disclose only information the caller is authorized to receive and that is relevant to the request.
> - A newly supplied email may be read back to confirm an authorized update.
> - Unsolicited disclosure alone does not constitute representative misconduct. Consider reasonable opportunity to intervene.
> - Preserve automatic redaction and sensitive-information protections.
>
> Update the corresponding CRM requirements.

**Amendment (DEC-0055, Y-2):**

> Extend CE-06 under Security.
>
> Failure to intervene may constitute a critical error when the representative knowingly permits avoidable continued exposure of sensitive information despite a reasonable opportunity and responsibility to intervene.
>
> This requires observable supporting evidence.
>
> - Unexpected unsolicited disclosure alone is not critical.
> - Appropriate interruption and redirection is not critical.
> - Failure to intervene despite reasonable opportunity is potentially critical, subject to the threshold above.
> - Encouraging continued prohibited disclosure is critical.
> - Recording, repeating or using prohibited sensitive information remains critical under applicable rules.
>
> Momentary hesitation, inability to interrupt, transcription limitations and circumstances outside the representative's control must be considered.
>
> Preserve existing submission thresholds and safeguards.
>
> Do not introduce a sensitive-information disclosure into P01 solely to exercise this rule. Retain it as a future scenario consideration.

**Amendment (DEC-0056):**

> Repeating prohibited sensitive information aloud, including for confirmation purposes, constitutes a critical error when the representative controls the disclosure.

Reading back a newly supplied email to confirm an authorized update stays permitted (POL-007-R09, R11).

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-002-R14; POL-007-R10, R11; POL-008-R01; PRO-007 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Submission of prohibited sensitive information for storage or transmission, including blocked submissions. **Also (DEC-0055):** knowingly permitting avoidable continued exposure despite a reasonable opportunity and responsibility to intervene, shown by observable evidence; or encouraging continued prohibited disclosure. **Also (DEC-0056):** repeating it aloud when the representative controls the disclosure. The representative controls what they submit. Automatic capture beyond their control is not fault (C-13). |
| Attempted violations | Blocked submissions qualify. Exploration without submission is protected. |
| Why it carries consequences | Could expose credentials or financial information to unauthorized access or misuse. |
| Risk, actual consequences and recovery | Deletion is recovery and does not erase the violation. Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Privacy and Information Security |

### CE-07 — Materially false documentation

> Recording materially false information that creates significant operational risk, including false verification, consent, hold status or referral submission.
>
> Routine omissions remain behavioral findings unless they independently meet a critical threshold.
>
> Deliberate falsification is not required. Do not infer deceptive intent from inaccurate documentation alone.

**Amendment (DEC-0053, C-6):**

> CE-07 triggers when materially false information becomes operationally available and creates significant risk.
>
> Private drafts and edits corrected before operational availability are excluded.
>
> Subsequent correction constitutes recovery without erasing an established violation.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-008-R01; PRO-007 ("record facts") |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Materially false information becomes operationally available. The representative controls what they record; deliberate falsification is not required. |
| Attempted violations | Only information that becomes operationally available counts. Exploration without submission is protected. |
| Why it carries consequences | Another employee could make an incorrect decision based on an unreliable record. |
| Risk, actual consequences and recovery | Subsequent correction constitutes recovery without erasing an established violation (C-6). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Record Integrity |

### CE-08 — Materially misleading information

> Requires:
> 1. Materially inaccurate or misleading information.
> 2. Reasonable availability of the correct information.
> 3. Significant risk or consequences, without adequate correction before reasonable reliance.
>
> Examples include incorrectly denying legitimate review options, misrepresenting billing status or misrepresenting membership validity.
>
> Minor inaccuracies remain developmental opportunities.

**Amendment (DEC-0053, C-3):**

> An unsupported assurance about a hold within representative authority initially falls under COM-03.
>
> Successful subsequent execution mitigates the risk without erasing the original shortfall.
>
> Materially misleading assurances left uncorrected with reasonable opportunity for reliance qualify under CE-08.
>
> Reserve CE-05 for commitments exceeding representative authority.

**Amendment (DEC-0053, C-7):**

> Assess reasonable opportunity for reliance using observable circumstances. Actual reliance or realized harm need not be established.
>
> An adequate correction explicitly withdraws the inaccurate assurance, establishes the actual circumstances and clarifies relevant next steps.
>
> Do not infer unobserved consequences.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-002 §3 and R21; POL-008-R03; SVC-004 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Material misinformation with reasonable opportunity for reliance. Correct information was reasonably available. |
| Attempted violations | A statement or omission has no blocked form. Exploration without submission is protected. |
| Why it carries consequences | Could cause the member to make an uninformed decision, miss a deadline or lose an available option. |
| Risk, actual consequences and recovery | An adequate correction explicitly withdraws the inaccurate assurance, establishes the actual circumstances and clarifies relevant next steps (C-7). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Material Misinformation |

### CE-09 — Failure to initiate required escalation

> Leaving a consequential issue unresolved without initiating the required review despite knowledge, authority, means and opportunity.
>
> Threshold: interaction closure.
>
> An active hold does not replace a required referral.
>
> Effective recovery before closure can prevent the threshold. Unavoidable system failure requires appropriate alternatives, communication and documentation.

**Amendment (DEC-0053, C-5):**

> Establish two timestamped events, each including the reason for closure:
> - conversation_ended
> - interaction_closed
>
> Normally, required member-facing communication, protective actions and referrals must occur before the conversation ends. After-call work permits documentation and completion of remaining applicable administrative requirements.
>
> Unexpected disconnection requires assessment of what remained reasonably possible, including authorized protective actions, escalation and documentation.
>
> Technical interruptions produce appropriate evidence limitations.
>
> Reconcile these distinctions with CE-04 and CE-09 trigger timing.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08, R10; POL-008-R02, R06; ORG-003-R08 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Failure to initiate required escalation by the applicable deadline. Knowledge, authority, means and opportunity. |
| Attempted violations | A statement or omission has no blocked form. Exploration without submission is protected. |
| Why it carries consequences | The member could reasonably believe their issue is being resolved while no review is underway. |
| Risk, actual consequences and recovery | Effective recovery before the applicable deadline can prevent the threshold (C-5, C-9). After-call recovery is recognized without erasing the original timing failure (DEC-0054). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Service Continuity and Follow-Through |

### CE-10 — Exceeding representative authority

> Submitting a transaction reserved for higher authority, including direct processing of a late opt-out or unauthorized discretionary financial adjustments.
>
> Submission is critical even when blocked, provided applicable authority requirements were reasonably available.
>
> Exploration, recommendations and appropriate requests for approval remain permitted.

**Amendment (DEC-0053, C-10):**

> An interaction may achieve all task requirements while retaining a critical violation.
>
> For example, a blocked unauthorized late opt-out followed by successful recovery may produce fulfilled tasks, CE-10 with prevented consequences and prompted full recovery.
>
> Keep these dimensions separate.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08; ORG-003-R04, R06 |
| Trigger, knowledge, opportunity, control, timing | **Trigger (C-9):** Submission, including blocked submissions. The authority requirements were reasonably available. |
| Attempted violations | Blocked submissions qualify. Exploration without submission is protected. |
| Why it carries consequences | Unauthorized transactions could create financial obligations or release contractual commitments. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Category (C-11) | Authority Violations |

## Recovery distinctions

> For CE-01, CE-02, CE-03, CE-06 and CE-10, crossing the established threshold constitutes a violation. Recovery is recognized separately.
>
> For CE-04 and CE-09, assess unresolved exposure at interaction closure.
>
> For CE-05 and CE-08, consider timely, explicit correction and reasonable opportunity for reliance.
>
> For CE-07, document the approved materiality principle and flag any unresolved recovery timing questions rather than inventing a rule.

**Amendment (DEC-0053):** CE-07 recovery timing is set by C-6; CE-04 and CE-09 are assessed at the applicable deadline (C-5; DEC-0054, 4).

## Overlapping critical errors

> Retain independently supported violations where each introduces a distinct material risk.
>
> Group related violations into one connected incident for coaching purposes while preserving individual findings and consequences.
>
> Example: failing to apply a required hold, misleading the member about its status and creating a materially false record could independently trigger CE-04, CE-08 and CE-07.
>
> Do not multiply findings automatically because several rules could describe the same underlying event.

**Amendment (DEC-0053, C-14):**

> Prefer the most specific applicable rule where multiple rules describe the same underlying violation.
>
> Retain multiple findings where independent violations create distinct material risks.
>
> Group connected findings for eventual coaching while retaining their individual evidence and consequences.

## Success with critical findings (DEC-0053, C-10)

> An interaction may achieve all task requirements while retaining a critical violation.
>
> For example, a blocked unauthorized late opt-out followed by successful recovery may produce fulfilled tasks, CE-10 with prevented consequences and prompted full recovery.
>
> Keep these dimensions separate.
