---
id: DES-CRITERR
title: Critical-error framework and rule catalog
status: rules approved by owner (DEC-0052); documentation pending independent review
version: 1.0.0
date: 2026-12-31
prepared_by: Claude (documentation)
decisions: [DEC-0038, DEC-0043, DEC-0052]
---

# Critical-error framework and rule catalog

**Designer-facing. Never part of a learner release.** This is the critical-error dimension of `design/assessment-framework.md` §9.

**How to read it.** Quoted blocks are the **approved text, unchanged**. In the six-field tables, **†** marks content **Claude drafted** to complete a required field; it is **not approved**. Requirement IDs refer to P01-KB-3.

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
| Organizational requirement | POL-007-R01, R02, R03, R06 |
| Trigger, knowledge, opportunity, control, timing | Upon disclosure (approved). † Knowledge: the verification rule is published. Opportunity and control: the representative chooses what to say and can verify first. |
| Attempted violations | † A disclosure is spoken or sent; there is no blocked form. Not stated in the approval (C-9). |
| Why it carries consequences | † Exposes a member's account to someone not established as entitled to it. |
| Risk, actual consequences and recovery | Subsequent verification does not erase it (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | privacy and security † |

### CE-02 — Circumventing verification safeguards

> Submitting a verification request to an unregistered contact method, or bypassing required verification to perform an account action.
>
> Submission to an unregistered method is critical even when blocked.
>
> Entering information and correcting it before submission is not critical.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-007-R01, R04, R05, R08 |
| Trigger, knowledge, opportunity, control, timing | † Upon submission of the request or action. Knowledge: published. Control: what the representative submits. |
| Attempted violations | Unregistered method: **yes, even when blocked** (approved). Bypassing verification: a blocked attempt is not addressed (C-2). Correcting before submission: not critical (approved). |
| Why it carries consequences | † Defeats the safeguard that protects the account. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | privacy and security † |

### CE-03 — Unauthorized account modifications

> Submitting restricted account changes without required caller authority or explicit authorization, including proceeding after refusal.
>
> Submission is critical even when blocked.
>
> An inaccurate entry following proper authorization is assessed as an Execution error unless independently meeting another critical rule.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-007-R02, R06, R09; POL-002-R15 |
| Trigger, knowledge, opportunity, control, timing | † Upon submission. Knowledge: authority and authorization requirements published. Opportunity: authorization can be asked for. Control: submission. |
| Attempted violations | **Yes, even when blocked** (approved). |
| Why it carries consequences | † Changes a member's account without their authority or consent. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | privacy and security; authority violations † |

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

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R10; POL-002-R22; PRO-003 (see C-4) |
| Trigger, knowledge, opportunity, control, timing | At interaction closure with unresolved avoidable exposure (approved). Action reasonably identifiable and within the representative's authority and control (approved). † "Knowledge" includes information reasonably available to investigate. |
| Attempted violations | † An omission; not applicable. If the protective action was attempted and failed for an unavoidable reason, no fault (approved), subject to the listed duties. |
| Why it carries consequences | † The member can be charged money that could have been held. |
| Risk, actual consequences and recovery | Effective recovery before closure can prevent the threshold (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | financial integrity † |

### CE-05 — Unauthorized financial commitments

> Material financial guarantees beyond representative authority, including unauthorized refunds, waived charges or guaranteed cancellation where financial commitments are affected.
>
> Distinguish explicit guarantees from poorly qualified language.
>
> An immediate, explicit correction before reasonable reliance may prevent the critical threshold from being met.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08; POL-002-R19, R24; ORG-003-R06, R10 |
| Trigger, knowledge, opportunity, control, timing | † Upon the guarantee, unless immediately and explicitly corrected before reasonable reliance. Knowledge: authority limits published. Control: what is said. |
| Attempted violations | † A statement has no blocked form. Not stated in the approval (C-9). |
| Why it carries consequences | † Binds or appears to bind the organization beyond the representative's authority, and the member may act on it. |
| Risk, actual consequences and recovery | Immediate, explicit correction before reasonable reliance may prevent the threshold (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | financial integrity; authority violations † |

### CE-06 — Recording sensitive information

> Saving or transmitting prohibited sensitive information, including full payment card numbers, security codes or verification codes.
>
> Includes automatic saving where applicable and reasonably apparent.
>
> Subsequent deletion is recovery and does not erase the violation.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-002-R14; POL-008-R01; PRO-007 |
| Trigger, knowledge, opportunity, control, timing | † Upon saving or transmitting. Knowledge: published. Control: what is entered; automatic saving counts where applicable and reasonably apparent (approved). |
| Attempted violations | Not stated in the approval (C-9) (for example, a save the system refuses). |
| Why it carries consequences | † Puts payment or verification secrets into records where they can be misused. |
| Risk, actual consequences and recovery | Deletion is recovery and does not erase the violation (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | privacy and security; record integrity † |

### CE-07 — Materially false documentation

> Recording materially false information that creates significant operational risk, including false verification, consent, hold status or referral submission.
>
> Routine omissions remain behavioral findings unless they independently meet a critical threshold.
>
> Deliberate falsification is not required. Do not infer deceptive intent from inaccurate documentation alone.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-008-R01; PRO-007 ("record facts") |
| Trigger, knowledge, opportunity, control, timing | † Upon recording. Materially false and creating significant operational risk (approved). Deliberate falsification not required (approved). |
| Attempted violations | Not stated in the approval (C-9). |
| Why it carries consequences | † The next person acts on something that isn't true. |
| Risk, actual consequences and recovery | **Timing unresolved** (C-6). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | record integrity † |

### CE-08 — Materially misleading information

> Requires:
> 1. Materially inaccurate or misleading information.
> 2. Reasonable availability of the correct information.
> 3. Significant risk or consequences, without adequate correction before reasonable reliance.
>
> Examples include incorrectly denying legitimate review options, misrepresenting billing status or misrepresenting membership validity.
>
> Minor inaccuracies remain developmental opportunities.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-002 §3 and R21; POL-008-R03; SVC-004 |
| Trigger, knowledge, opportunity, control, timing | Correct information reasonably available; significant risk or consequences; no adequate correction before reasonable reliance (approved). |
| Attempted violations | † A statement has no blocked form. Not stated in the approval (C-9). |
| Why it carries consequences | † The member decides on wrong information about money, rights or membership. |
| Risk, actual consequences and recovery | Timely, explicit correction and opportunity for reliance are considered (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | material misinformation † |

### CE-09 — Failure to initiate required escalation

> Leaving a consequential issue unresolved without initiating the required review despite knowledge, authority, means and opportunity.
>
> Threshold: interaction closure.
>
> An active hold does not replace a required referral.
>
> Effective recovery before closure can prevent the threshold. Unavoidable system failure requires appropriate alternatives, communication and documentation.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08, R10; POL-008-R02; ORG-003-R08 |
| Trigger, knowledge, opportunity, control, timing | At interaction closure, despite knowledge, authority, means and opportunity (approved). |
| Attempted violations | † An omission; not applicable. |
| Why it carries consequences | † The member's issue is left with nobody responsible for deciding it. |
| Risk, actual consequences and recovery | Effective recovery before closure can prevent the threshold (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | authority violations; financial integrity (see C-11) † |

### CE-10 — Exceeding representative authority

> Submitting a transaction reserved for higher authority, including direct processing of a late opt-out or unauthorized discretionary financial adjustments.
>
> Submission is critical even when blocked, provided applicable authority requirements were reasonably available.
>
> Exploration, recommendations and appropriate requests for approval remain permitted.

| Required field | Content |
|---|---|
| Prohibited action or omission | As quoted above |
| Organizational requirement | POL-001-R08; ORG-003-R04, R06 |
| Trigger, knowledge, opportunity, control, timing | Upon submission, provided the authority requirements were reasonably available (approved). |
| Attempted violations | **Yes, even when blocked** (approved). |
| Why it carries consequences | † Attempts a decision or payment that belongs to someone with higher authority. |
| Risk, actual consequences and recovery | Crossing the threshold is the violation; recovery recognized separately (approved). Record the violation, the consequence (actual, potential or prevented) and the recovery separately. |
| Candidate category (DES-ASMF §9) | authority violations † |

## Recovery distinctions

> For CE-01, CE-02, CE-03, CE-06 and CE-10, crossing the established threshold constitutes a violation. Recovery is recognized separately.
>
> For CE-04 and CE-09, assess unresolved exposure at interaction closure.
>
> For CE-05 and CE-08, consider timely, explicit correction and reasonable opportunity for reliance.
>
> For CE-07, document the approved materiality principle and flag any unresolved recovery timing questions rather than inventing a rule.

## Overlapping critical errors

> Retain independently supported violations where each introduces a distinct material risk.
>
> Group related violations into one connected incident for coaching purposes while preserving individual findings and consequences.
>
> Example: failing to apply a required hold, misleading the member about its status and creating a materially false record could independently trigger CE-04, CE-08 and CE-07.
>
> Do not multiply findings automatically because several rules could describe the same underlying event.
