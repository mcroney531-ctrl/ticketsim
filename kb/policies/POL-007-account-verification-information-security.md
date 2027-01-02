---
id: POL-007
title: Account Verification & Information Security
status: proposed           # V-1 to V-3 approved (DEC-0017); V-4 to V-7 open; document text under review
version: 0.4.0
owner: Director of Ticketing & Member Services
applies_to: Ticketing & Member Services staff
effective: ⟦TBD⟧
depends_on: [POL-001, POL-002, POL-008]
decisions: [DEC-0009, DEC-0012, DEC-0017, DEC-0020, DEC-0054]
---

<!--
DRAFTING NOTE (remove before approval of document text)
- Covers approved V-1 to V-3 (DEC-0017) and the approved P2-5 points (DEC-0009). V-4 to V-7 are placeholders.
- Per DEC-0012, identity verification (who the caller is) is kept separate from authorization (what the caller may access or do).
- R03's statement that viewing a record is not disclosing it is wording drawn from V-1. Please review.
-->

# POL-007 — Account Verification & Information Security

## 1. Purpose

This policy protects member accounts and personal information. It sets out how representatives confirm who a caller is and what that caller is allowed to see or do.

## 2. Scope

This policy applies to every interaction where account-specific information is discussed or an account action is taken. Payment card handling is also covered in POL-002-R14.

## 3. Principles

- **Identity and authority are separate questions.** Identity verification establishes who the caller is. Authorization establishes what that person may access or do on this account.
- **Identifying an account is not verifying a caller.** A Member ID or name lets you find the account. It does not prove who you are speaking with (POL-002-R16).
- **Verify before you disclose.** No account-specific information is shared until verification and authorization are in place.

## 4. Policy

### 4.1 Access levels

**POL-007-R01 — Access levels.**

| Level | Examples | Requirements |
|---|---|---|
| General information | Membership products, the published renewal calendar, how renewals and opt-outs work in general | No verification required |
| Account-specific information | Membership and seat details, renewal and notice history, balances, payment schedules, account standing | Verified identity **and** authority to access that information (R06) |
| Account actions | Opting out, requesting or initiating holds, processing payments, submitting requests on the member's behalf | Verified identity, authority for that specific action (R06), and explicit authorization where required (e.g., POL-002-R15) |

**POL-007-R02 — Identity and authorization are separate.**
A verified caller is not automatically authorized for every request. Before disclosing information or taking an action, confirm both:

- the caller's identity is verified
- the caller is authorized for that information or action

### 4.2 Locating and verifying

**POL-007-R03 — Locating records.**
Representatives may locate and review account records internally to help with verification. Viewing a record is not disclosure. Do not share anything from the record with the caller until verification and authorization are in place. This applies even when the information seems harmless or the caller appears to know it already.

**POL-007-R04 — Verification by one-time code.**
The standard verification method is a one-time code:

1. The caller provides their Member ID or another approved account identifier.
2. The representative locates the account.
3. The system sends a one-time code to a contact method registered to that caller.
4. The caller enters the code through the secure verification channel.
5. The CRM confirms that verification succeeded.

> ⟦TO BE SPECIFIED — OQ-046 (V-2 details): the secure verification interface, how long a code remains valid, retry limits, and how a registered contact method is chosen.⟧

**POL-007-R05 — Registered contact methods only.**
Verification codes are sent only to contact methods already registered to the caller. Never send a code to contact details provided during the call.

**POL-007-R08 — When verification cannot be completed.**
If the caller cannot complete verification, do not disclose account-specific information or take account actions. Use the restricted verification assistance pathway:

1. Explain the verification requirement without disclosing protected information.
2. Offer available alternative verification methods.
3. If unsuccessful, initiate an approved restricted assistance request.
4. Document the unsuccessful verification and the reported urgency without recording sensitive information.
5. Explain next steps to the caller.

This pathway does not authorize account modifications or protected disclosures.

> ⟦TO BE SPECIFIED — OQ-046 (V-4): detailed procedure, attempt limits, and which alternative methods are available.⟧

### 4.3 Who may act on an account

**POL-007-R06 — Account holders and authorized users.**
A primary account holder may designate authorized users.

| Action | Account holder | Authorized user |
|---|---|---|
| View membership and ticket details | Yes | Yes |
| Manage eligible ticket exchanges and transfers | Yes | Yes |
| View balances and payment history | Yes | No |
| Authorize payments | Yes | No |
| Modify or cancel the membership | Yes | No |
| Opt out of renewal | Yes | No |
| Request renewal-related billing holds | Yes | No |
| Add or remove authorized users | Yes | No |

Account holders and authorized users each verify with their own registered contact information.

**POL-007-R07 — Relationships do not grant authority.**
Being the account holder's spouse or family member, or a regular recipient of their tickets, does not by itself give anyone authority on the account. Authority comes only from being the account holder or a designated authorized user.

> ⟦TO BE SPECIFIED — OQ-046 (V-5): requests from third parties, including whether an account holder can grant permission during a call.⟧

### 4.4 Protecting information in conversation

**POL-007-R10 — Sensitive information a member volunteers.**
Members sometimes say sensitive information without being asked, such as a card number, a security code or a verification code. When you notice this:

1. Politely stop the member as soon as you can.
2. Don't write it down, repeat it or use it.
3. Point them to the right secure channel: the member portal or another secure payment channel for card details, and the secure verification channel for codes.
4. Don't accept anything they have volunteered as a substitute for verification (R04).

If a verification code is disclosed aloud, invalidate it and issue a replacement through an approved registered method. Verification codes must be entered through the secure verification channel.

Unsolicited disclosure alone does not constitute representative misconduct.

**POL-007-R11 — What you say aloud.**

- Before verification, don't share anything from the account (R03).
- After verification, disclose only information the caller is authorized to receive and that is relevant to the request.
- Never read back a card number, security code or verification code.
- A newly supplied email may be read back to confirm an authorized update (R09).

> ⟦TO BE SPECIFIED — OQ-046 (V-7): verification for member portal requests.⟧

### 4.5 Updating contact information

**POL-007-R09 — Email address updates.**
A verified account holder may update the account's email address through a representative. To do so:

1. Verify the caller using a contact method already registered on the account (R04, R05).
2. Get the member's explicit authorization for the change.
3. Confirm the new address with the member. For example, repeat it back, or ask the member to spell it.
4. Record the change. The system sends a confirmation to the new address.

Updating an email address does not change the delivery status of any notice already sent. It also does not remove an existing hold (POL-001-R12).

Updating the account email changes the contact email only. It does not add, remove or replace a registered verification method.

Where outdated contact information matters to the interaction, bring it up with the member. If the member declines to update it, do not proceed.

> ⟦TO BE SPECIFIED — OQ-055: changes to registered verification methods, including whether an updated email address can receive verification codes. This is a separate security decision.⟧

## 5. Related documents

POL-001, POL-002, POL-008, PRO-001

## 6. Revision history

| Version | Date | Change |
|---|---|---|
| 0.1.0 | 2026-12-15 | First draft covering V-1 to V-3 (DEC-0017). |
| 0.2.0 | 2026-12-15 | R09 email address updates (DEC-0020). |
| 0.4.0 | 2027-01-02 | R08 restricted verification assistance pathway; R10 and R11 added (DEC-0054). |
| 0.3.0 | 2026-12-16 | R09 clarified: the contact email and registered verification methods are separate (DEC-0026). |
