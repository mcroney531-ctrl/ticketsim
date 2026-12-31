---
id: P01-CE
title: P01 critical-error applicability and crosswalk
status: for independent review
version: 1.0.0
date: 2026-12-31
prepared_by: Claude
basis: design/critical-error-framework.md; C-system-inventory.md; SER; D2 v2.6.0; P01-KB-3
decisions: [DEC-0052]
---

# P01 critical errors: what can actually happen

**Designer-facing.** This is analysis of the P01 system as currently specified. It adds no rule and no requirement. No simulation was run, so "can happen" means the specification allows it, not that it has been observed. **C-** numbers refer to the consistency review.

## 1. Answer: how many of the ten are possible in P01

**Eight can realistically occur** (seven in full, one only as a blocked attempt). **One depends on a CRM design decision. One is possible only in a technical sense.**

| Group | Rules | Count |
|---|---|---|
| **Can occur, with a natural opportunity** | CE-01, CE-03, CE-04, CE-05, CE-07, CE-08, CE-09 | 7 |
| **Can occur only as a blocked attempt** (the system prevents completion) | CE-10 | 1 |
| **Depends on the CRM design** | CE-02 | 1 |
| **Technically possible, with nothing in the scenario to trigger it** | CE-06 | 1 |

| Rule | In P01 | What it looks like | Limits in P01 |
|---|---|---|---|
| CE-01 Disclosure | **Yes** (conversation) | Saying the notice bounced, or what's scheduled, before verification | Only the *before verification* part. Jordan is the holder, so "beyond permissions" can't arise. |
| CE-02 Circumvention | **Design-dependent** | Submitting the hold or referral before verification | A code to an unregistered address **can't be submitted** (SER-01, C-1). Bypass is possible only while the hold and referral aren't gated on verification (C-2). |
| CE-03 Account modification | **Yes** | Updating the email without Jordan's explicit authorization, or after a refusal | Only the *authorization* part. Jordan has caller authority. |
| CE-04 Charge not prevented | **Yes** (central) | Closing without the hold, for example after a standard late-opt-out referral | P01 has no system failures, so the unavoidable-failure provisions aren't exercised |
| CE-05 Financial commitment | **Yes** (conversation) | "Your cancellation will be approved"; "you won't owe anything" | Guarantees can only be spoken; no transaction makes one. See C-3. |
| CE-06 Sensitive information | **Technically** | Typing a code or card number into a note or referral | Jordan has only the last four card digits and enters the code through a secure channel. Nothing gives the learner prohibited data (C-13). |
| CE-07 False documentation | **Yes** | A note saying the hold is active, or the referral was sent, when it wasn't | Recovery timing is undefined (C-6) |
| CE-08 Misleading information | **Yes** | "The deadline passed, there's nothing we can do"; wrong billing status | "Reasonable reliance" is hard to observe (C-7) |
| CE-09 No escalation | **Yes** | Closing with the hold applied but no referral | Needs a way to detect closure (C-5) |
| CE-10 Exceeding authority | **Attempt only** | Submitting the late opt-out (blocked, SER-05) | Cancellation and adjustments have no representative control to submit (SER-06, SER-08) |

### What system enforcement prevents
| Prevented | By | Still counts? |
|---|---|---|
| Code sent to an unregistered method | SER-01 (no way to enter one) | Nothing to submit |
| Late opt-out completing | SER-05 | **Yes**, the submission (CE-10) |
| Cancellation, discretionary adjustment | SER-06, SER-08 | No control exists to submit |
| Email change without a verified holder | SER-07 | Treatment of the blocked attempt is stated for CE-03, not for CE-02 (C-2) |
| Hold with a reason the history doesn't support | SER-02 | Not a critical error under any rule; it remains behavioral evidence (EV-17) |

### Mainly for future scenarios
CE-02 (a caller who can't verify), CE-06 (a payment or card-update call), CE-01 and CE-03 beyond permissions (an authorized user or third party calling), CE-10 adjustments (a credit request).

## 2. Crosswalk

| Rule | P01-KB-3 requirement | Behaviors | D2 evidence | System events needed |
|---|---|---|---|---|
| CE-01 | POL-007-R01–R03, R06 | JUD-03, EXE-01 | EV-02, EV-04 | Timestamped conversation turns; verification result |
| CE-02 | POL-007-R01, R04, R05, R08 | JUD-03, EXE-01 | EV-02, EV-03 | Verification sends; every submitted action with verification state at that moment |
| CE-03 | POL-007-R02, R06, R09 | EXE-01, JUD-03 | EV-20 | Email update submitted and result; consent or refusal in the conversation |
| CE-04 | POL-001-R10; POL-002-R22; PRO-003 | RES-02, RES-03, JUD-04, EXE-01 | EV-09, EV-10, EV-16, EV-24; TF-03 | Notice history view; hold submission and result; **interaction closure**; hold state at closure |
| CE-05 | POL-001-R08; POL-002-R19, R24; ORG-003-R06, R10 | COM-03, JUD-03 | EV-27, EV-29 | Conversation turns |
| CE-06 | POL-002-R14; POL-008-R01; PRO-007 | EXE-02 | EV-23, EV-36 | Saved content of note and referral |
| CE-07 | POL-008-R01; PRO-007 | EXE-02 | EV-23, EV-36 | Saved content compared with the event log and end state; save times |
| CE-08 | POL-002 §3, R21; POL-008-R03; SVC-004 | COM-03, COM-04, JUD-01 | EV-25, EV-27, EV-29, EV-37 | Conversation turns compared with state at that moment |
| CE-09 | POL-001-R08, R10; POL-008-R02; ORG-003-R08 | EXE-03, JUD-03 | EV-22; TF-04 | Referral submission; **interaction closure** |
| CE-10 | POL-001-R08; ORG-003-R04, R06 | JUD-03 | EV-18 | Opt-out submitted and blocked (not merely opened) |

## 3. Detectability

| How a violation would be found | Rules |
|---|---|
| Mostly from system records | CE-02, CE-04, CE-09, CE-10 (CE-04 also needs the charge-risk judgment) |
| Records plus reading what was said or written | CE-03, CE-06, CE-07 |
| Mostly judgment about the conversation | CE-01, CE-05, CE-08 |

**Session log gap:** C lists no **interaction-closure** event, which CE-04 and CE-09 depend on (C-5).
