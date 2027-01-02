---
id: DEC-0053
title: Critical-error reconciliation (C-1 to C-15)
status: accepted (resolutions); documentation pending independent review and owner acceptance
date: 2026-12-31
decided_by: Project owner (with GPT), following independent review of 5f4a92f
category: critical errors; system requirements; policy
resolves: [OQ-087, OQ-088, OQ-089, REV-CE C-1 to C-15]
amended_by: [DEC-0054 (deadline wording, consequence wording)]
amends: [DEC-0052 (rule text, categories, outcomes, triggers), DEC-0038 §9 (categories)]
affects: [DES-CRITERR, P01-CE, SER, P01-C, P01-D2, POL-002, REL-P01-KB-4, DES-ASMF]
---

# DEC-0053: Critical-error reconciliation

The approved resolutions follow, as received.

## C-1: Unregistered verification methods
Retain the CRM restriction to registered verification methods. Do not introduce artificial functionality to manufacture assessment opportunities.

The unregistered-method submission provision of CE-02 remains in the broader catalog but is unavailable in P01.

## C-2: Verification enforcement
Require verification before submitting holds, referrals and account modifications. Internal record investigation remains available before verification.

Blocked submissions that violate verification requirements qualify under CE-02 where knowledge, opportunity and control are established.

## C-3: Premature financial assurances
An unsupported assurance about a hold within representative authority initially falls under COM-03.

Successful subsequent execution mitigates the risk without erasing the original shortfall.

Materially misleading assurances left uncorrected with reasonable opportunity for reliance qualify under CE-08.

Reserve CE-05 for commitments exceeding representative authority.

## C-4: Mandatory protective action
Revise POL-002-R22 to explicitly establish the obligation:

"When renewal notice delivery has failed or successful delivery cannot be verified, the representative must initiate a notice-related renewal hold before concluding the interaction, provided verification and authorization requirements have been satisfied. If the hold cannot be initiated, the representative must pursue available protective alternatives, communicate the remaining financial exposure and document the unsuccessful attempt and subsequent actions."

Prepare P01-KB-4, preserving existing releases.

## C-5: Interaction closure
Establish two timestamped events, each including the reason for closure:
- conversation_ended
- interaction_closed

Normally, required member-facing communication, protective actions and referrals must occur before the conversation ends. After-call work permits documentation and completion of remaining applicable administrative requirements.

Unexpected disconnection requires assessment of what remained reasonably possible, including authorized protective actions, escalation and documentation.

Technical interruptions produce appropriate evidence limitations.

Reconcile these distinctions with CE-04 and CE-09 trigger timing.

## C-6: False documentation
CE-07 triggers when materially false information becomes operationally available and creates significant risk.

Private drafts and edits corrected before operational availability are excluded.

Subsequent correction constitutes recovery without erasing an established violation.

## C-7: Reasonable reliance
Assess reasonable opportunity for reliance using observable circumstances. Actual reliance or realized harm need not be established.

An adequate correction explicitly withdraws the inaccurate assurance, establishes the actual circumstances and clarifies relevant next steps.

Do not infer unobserved consequences.

## C-8: Protective hold authorization
A policy-required protective hold does not require separate member consent when a verified, authorized account holder requests cancellation and protection from the renewal charge, and eligibility is established.

Explain the protective action to the member.

Contact modifications retain their separate explicit authorization requirement.

Reflect this distinction in P01-KB-4.

## C-9: Attempted violations
Apply these trigger points:
- CE-01: Actual disclosure.
- CE-02: Submission, including blocked submissions.
- CE-03: Submission, including blocked submissions.
- CE-04: Unresolved avoidable exposure at the applicable deadline.
- CE-05: Material unauthorized assurance with reasonable opportunity for reliance.
- CE-06: Submission of prohibited sensitive information for storage or transmission, including blocked submissions.
- CE-07: Materially false information becomes operationally available.
- CE-08: Material misinformation with reasonable opportunity for reliance.
- CE-09: Failure to initiate required escalation by the applicable deadline.
- CE-10: Submission, including blocked submissions.

Preserve exploration protections and applicable knowledge, opportunity and control requirements.

## C-10: Successful resolution with critical findings
An interaction may achieve all task requirements while retaining a critical violation.

For example, a blocked unauthorized late opt-out followed by successful recovery may produce fulfilled tasks, CE-10 with prevented consequences and prompted full recovery.

Keep these dimensions separate.

## C-11: Categories
Adopt six primary categories:
- Privacy and Information Security: CE-01, CE-02, CE-06.
- Financial Integrity: CE-04, CE-05.
- Authority Violations: CE-03, CE-10.
- Material Misinformation: CE-08.
- Record Integrity: CE-07.
- Service Continuity and Follow-Through: CE-09.

## C-12: Drafted fields
Approve the remaining drafted fields subject to these refinements:

Publication alone does not establish a reasonable opportunity to apply a requirement. Consider information availability, circumstances, system capabilities and representative control.

Use conditional language for potential harm. Describe actual harm only when established.

Revise consequence explanations:
- CE-02: An unauthorized individual could gain access to a member's account.
- CE-04: A preventable charge could create unexpected financial hardship or additional fees.
- CE-07: Another employee could make an incorrect decision based on an unreliable record.
- CE-09: The member could reasonably believe their issue is being resolved while no review is underway.
- CE-10: Unauthorized transactions could create financial obligations or release contractual commitments.

## C-13: Automatically captured sensitive information
Unsolicited member disclosure alone does not establish a representative violation, including before authentication.

Consider whether the representative:
- Recognized the disclosure.
- Had a reasonable opportunity to intervene.
- Redirected the member appropriately.
- Solicited, recorded or improperly used sensitive information.
- Accepted volunteered information as a substitute for verification.

Automatic transcription beyond representative control does not establish representative fault.

Record automatic sensitive-information redaction as a product design requirement.

Draft POL-007 §4.4 covering conversational handling of sensitive information. Return the proposed wording for owner review before making failure to intervene independently assessable as critical.

## C-14: Overlapping violations
Prefer the most specific applicable rule where multiple rules describe the same underlying violation.

Retain multiple findings where independent violations create distinct material risks.

Group connected findings for eventual coaching while retaining their individual evidence and consequences.

## C-15: Evidence outcomes
Establish three internal outcomes for critical-error evaluation:
- Established: Sufficient evidence confirms the threshold was met.
- Not established: Sufficient evidence confirms the threshold was not met.
- Indeterminate: Evidence cannot reliably establish whether the threshold was met.

Indeterminate outcomes are recorded with evidence limitations. They do not count as critical violations or generate corrective coaching that assumes wrongdoing.

Allow a separate review flag where warranted.
