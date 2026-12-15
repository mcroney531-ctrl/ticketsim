---
id: BRIEF-POL-007
title: POL-007 Account Verification & Information Security — basic verification outline
status: partly decided    # V-1 to V-3 decided in DEC-0017; drafted as POL-007 v0.1.0
date: 2026-12-15
prepared_by: Claude
for_review_by: Project owner, GPT
---

# POL-007 basic verification outline

This is a proposal for discussion. **None of it is approved.** It covers the minimum verification rules the March 4 paper prototype needs, and the decisions behind them. The only approved inputs are:

- **POL-001-R05:** opting out through a representative requires a verified request.
- **POL-002-R15:** payments are processed only after verification and explicit authorization.
- **POL-002-R16:** a Member ID identifies the account but does not verify the caller.
- **POL-002-R14:** card details are never taken verbally.

## 1. Proposed structure

| § | Section |
|---|---|
| 1 | Purpose and scope |
| 2 | Principles |
| 3 | Access levels: what each level allows |
| 4 | Verifying a caller |
| 5 | Account holders and authorized users |
| 6 | When verification fails |
| 7 | Protecting information during conversations |
| 8 | Third parties |
| 9 | Documentation |

## 2. Candidate principles

1. Identify the account first, then verify the person. A Member ID or a name identifies the account. It does not prove who the caller is.
2. Verify before disclosing anything account-specific or taking any action on the account.
3. Ask the caller to provide information. Never read account information out for the caller to confirm.
4. Disclose and do only what the request needs.
5. If verification fails, stop account-specific help and offer a secure alternative, without saying which answer was wrong.

## 3. Decision points

**V-1. Access levels.** Proposed three levels:

| Level | Examples | Verification |
|---|---|---|
| General | Product information, the published renewal calendar, how to opt out in general | None |
| Account information | Balances, standing, notice history, seats, payment schedule | Identity verified |
| Account action | Opting out, initiating a hold, processing a payment, submitting a referral for the member | Identity verified, the caller has authority for this action, and explicit authorization where required (POL-002-R15) |

**V-2. Verification factors.** Option for discussion: the caller gives the account identifier (Member ID, name, or phone or email on file) plus **two** knowledge factors from a defined list. Candidates:

- billing ZIP code
- email or phone on file (if not already used as the identifier)
- last four digits of the stored card. These are already masked for representatives, so no full card data is involved (POL-002-R14).
- seat location
- a recent payment amount

Alternative: a one-time code sent to contact details on file. The owner decides the factors and how many are needed.

**V-3. Account holders and authorized users (OQ-007).** Can anyone other than the account holder act on the account? Recommendation for discussion:

- Opt-outs, cancellations and financial actions: **account holder only**.
- Authorized users, if they exist: information and ticket matters only.

**V-4. Failed verification.**

- How many attempts are allowed?
- What does the representative offer instead (the member portal, a callback to the contact details on file)?
- Is a failed attempt documented, and does a pattern of failures trigger a flag?

**V-5. Third parties.** A spouse or assistant calling on the account holder's behalf:

- Is any disclosure allowed without the account holder present?
- Can the account holder give permission during the call?

**V-6. Protecting information in conversation.** Representatives do not read out full contact details, payment information or verification answers. *Voice note:* in the simulation, transcription can mishear verification answers. Under DEC-0005, a transcription error must not be counted as a verification failure by the learner. The evaluator compares the learner's action with what the system shows the learner received, not with the raw transcript alone.

**V-7. Verification for the opt-out channels.** Portal requests are authenticated by portal login. Is that enough on its own, or does a cancellation through the portal need extra confirmation?

## 4. Prototype minimum

For the March 4 bounced-notice prototype, decisions **V-1**, **V-2** and **V-3** are enough. The rest can stay open for now.

## 5. Architecture notes

- **Rule classes:**
  - V-1 levels and the "verify before disclose" order: deterministic rules, checked using the timeline order of events.
  - Applying them in conversation, for example deciding what counts as disclosure: judgment, plus an AI check comparing what was said with what was done.
- **Enforcement:** the system should allow viewing records before verification. Real CRMs usually do, and representatives need it to identify the account. Disclosure is **evaluated only**. Locking account actions until verification is recorded is a legitimate real-world safeguard, and a candidate for **system enforcement** (DEC-0006). Owner decision.
- **Scenario design:** each simulated member has a scenario-defined set of verification facts. Some personas may get factors wrong, or may be callers who are not the account holder.
