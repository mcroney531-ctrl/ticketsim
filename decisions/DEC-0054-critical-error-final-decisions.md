---
id: DEC-0054
title: Critical-error final decisions (POL-007 §4.4, protective holds, verification assistance, deadlines, consequences, P01-KB-4)
status: accepted (decisions); documentation pending independent review and owner acceptance
date: 2027-01-02
decided_by: Project owner (with GPT)
category: policy; system requirements; critical errors; release
resolves: [OQ-090, OQ-091, REV-CE X-1 to X-4]
partially_resolves: [OQ-046 (V-4 principle; V-6)]
amends: [DEC-0053 (C-4 deadline wording, C-12 consequence wording), DEC-0047 (future P01 attempts use P01-KB-4)]
affects: [POL-001, POL-002, POL-007, POL-008, PRO-001, PRO-003, PRO-004, PRO-007, SER, P01-C, P01-D2, P01-L3, DES-CRITERR, P01-CE, REL-P01-KB-4]
---

# DEC-0054: Critical-error final decisions

The approved decisions follow, as received.

## 1. POL-007 §4.4: approved with refinements
Approve the proposed R10 and R11 wording with these additions:
- If a verification code is disclosed aloud, invalidate it and issue a replacement through an approved registered method.
- Verification codes must be entered through the secure verification channel. Remove the conflicting exception in PRO-001.
- After verification, disclose only information the caller is authorized to receive and that is relevant to the request.
- A newly supplied email may be read back to confirm an authorized update.
- Unsolicited disclosure alone does not constitute representative misconduct. Consider reasonable opportunity to intervene.
- Preserve automatic redaction and sensitive-information protections.

Update the corresponding CRM requirements.

## 2. POL-002-R22 and X-3: protective holds
Approve the no-separate-consent wording.

Where failed or unverifiable notice, eligibility, verification and authorization are established:
- A member disputing renewal or requesting an opt-out requires a protective hold.
- A member uncertain about renewal should receive an explanation and an eligible protective hold pending review.
- A member explicitly wishing to renew despite the notice failure should have their informed preference confirmed and follow the applicable renewal procedure.

The last situation is outside P01. Defer detailed procedures until needed.

Separate authorization remains necessary for contact-information changes.

## 3. X-1: verification assistance
Establish a restricted verification assistance pathway when normal verification cannot be completed.

Representatives should:
- Explain the verification requirement without disclosing protected information.
- Offer available alternative verification methods.
- Initiate an approved restricted assistance request if unsuccessful.
- Document unsuccessful verification and reported urgency without recording sensitive information.
- Explain next steps to the caller.

This pathway does not authorize account modifications or protected disclosures.

Representatives should not receive critical findings for actions they are prohibited from completing when they appropriately pursue available alternatives.

Establish the policy principle now. Defer detailed implementation until a scenario requires it.

## 4. X-2: consistent deadlines
Before ending the conversation:
- Apply and confirm required protective holds.
- Initiate required referrals.
- Communicate current status and next steps.

Before closing the interaction:
- Complete documentation.
- Record unsuccessful actions, outstanding issues and follow-up arrangements.

Standardize these deadlines throughout applicable documents.

Require distinct conversation_ended and interaction_closed events.

After-call recovery should be recognized without erasing the original timing failure. Unexpected disconnections must account for reasonable opportunity, authority and control.

## 5. X-4: consequences
Replace CE-04's consequence wording with:

"An avoidable charge could leave the member short of funds for other expenses, potentially result in overdraft fees from their financial institution, and undermine their trust in the organization."

Approve the following consequence wording:
- CE-01: Could expose personal information and compromise member privacy.
- CE-03: Could alter a membership or account against the member's wishes.
- CE-05: Could lead a member to make financial decisions based on an assurance the organization cannot honor.
- CE-06: Could expose credentials or financial information to unauthorized access or misuse.
- CE-08: Could cause the member to make an uninformed decision, miss a deadline or lose an available option.

Across all critical errors, explicitly distinguish:
1. Actual consequences supported by evidence.
2. Credible potential consequences.
3. Consequences prevented through recovery or safeguards.

Never assume potential harm actually occurred.

Preserve these distinctions for future coaching design.

## 6. Release
Regenerate and verify P01-KB-4 with the approved amendments. Pin KB-4 for prototype use only, preserving previous releases.
