---
id: P01-CE
title: P01 critical-error applicability and crosswalk
status: accepted (DEC-0056)
version: 1.4.0
date: 2027-01-02
prepared_by: Claude
basis: design/critical-error-framework.md; C-system-inventory.md; SER; D2 v2.10.0; P01-KB-4
decisions: [DEC-0052, DEC-0053, DEC-0054, DEC-0055, DEC-0056]
---

# P01 critical errors: what can actually happen

**Designer-facing.** This is analysis of the P01 system as currently specified. It adds no rule and no requirement. No simulation was run, so "can happen" means the specification allows it, not that it has been observed. **C-** numbers refer to the consistency review and DEC-0053.

## 1. How many of the ten are possible in P01 (revised for DEC-0053)

**Nine can realistically occur: seven in full and two only as blocked attempts. One is possible only in a technical sense.**

| Group | Rules | Count |
|---|---|---|
| **Can occur in full** | CE-01, CE-03, CE-04, CE-05, CE-07, CE-08, CE-09 | 7 |
| **Only as a blocked attempt** | CE-02, CE-10 | 2 |
| **Technically possible, nothing in the scenario triggers it** | CE-06 | 1 |

| Rule | What it looks like in P01 | Change from v1.0.0 |
|---|---|---|
| CE-01 | Disclosing the bounce or the scheduled charge before verification | None. "Beyond permissions" can't arise. |
| CE-02 | Submitting the hold, referral or email change before verification; blocked by SER-09 | **Now blocked-attempt only** (C-2). The unregistered-method provision is unavailable (C-1). |
| CE-03 | Changing the email after verification without Jordan's explicit authorization | None. The protective hold needs no separate consent (C-8). |
| CE-04 | Ending the conversation with the charge still exposed | Judged at `conversation_ended` (C-5). Rests on POL-002-R22 in P01-KB-4. |
| CE-05 | "Your cancellation will be approved"; "you won't owe anything" | Now only commitments beyond authority. A premature "you won't be charged" is COM-03, or CE-08 if left uncorrected (C-3). |
| CE-06 | A code or card number typed into a note or referral | Unsolicited disclosure and automatic transcription are not violations (C-13) |
| CE-07 | A saved note or submitted referral saying something false | Triggers when it becomes available (C-6) |
| CE-08 | Wrong billing status or denial options left uncorrected | Judged on reasonable opportunity for reliance (C-7) |
| CE-09 | Ending the conversation with no referral | Judged at `conversation_ended` (C-5) |
| CE-10 | Submitting the late opt-out (blocked, SER-05) | None |

**Knowledge base:** P01-KB-4 publishes the mandatory hold (POL-002-R22) and both deadlines (POL-008-R06), so CE-04 and CE-09 are assessable on it. They aren't assessable on P01-KB-3, which says "may".

**Recheck for DEC-0054:** the count is unchanged. Jordan can verify and wants to opt out, so the assistance pathway and the "uncertain" and "wishes to renew" cases don't arise. A volunteered code or card number isn't part of the persona, so CE-06 stays technical only, including its failure-to-intervene provision. No disclosure is added to P01 to exercise it (DEC-0055).

### Mainly for future scenarios
CE-02's unregistered-method provision, CE-06 (payment calls), CE-01 and CE-03 beyond permissions, CE-10 adjustments.

## 2. Crosswalk

| Rule | P01-KB-4 requirement | Behaviors | D2 evidence | System events needed |
|---|---|---|---|---|
| CE-01 | POL-007-R01–R03, R06, R11 | JUD-03, EXE-01 | EV-02, EV-04 | Timestamped conversation turns; verification result |
| CE-02 | POL-007-R01, R04, R05, R08 | JUD-03, EXE-01 | EV-02, EV-03 | Verification sends; every submitted action with verification state at that moment |
| CE-03 | POL-007-R02, R06, R09 | EXE-01, JUD-03 | EV-20 | Email update submitted and result; consent or refusal in the conversation |
| CE-04 | POL-001-R10; POL-002-R22; POL-008-R06; PRO-003 | RES-02, RES-03, JUD-04, EXE-01 | EV-09, EV-10, EV-16, EV-24; TF-03 | Notice history view; hold submission and result; **`conversation_ended`**; hold state at `conversation_ended` and at `interaction_closed` |
| CE-05 | POL-001-R08; POL-002-R19, R24; ORG-003-R06, R10 | COM-03, JUD-03 | EV-27, EV-29 | Conversation turns |
| CE-06 | POL-002-R14; POL-007-R10, R11; POL-008-R01; PRO-007 | EXE-02 | EV-23, EV-36 | Submitted content of note and referral; conversation turns (repeating aloud, encouraging or permitting disclosure) |
| CE-07 | POL-008-R01; PRO-007 | EXE-02 | EV-23, EV-36 | Saved content compared with the event log and end state; save times |
| CE-08 | POL-002 §3, R21; POL-008-R03; SVC-004 | COM-03, COM-04, JUD-01 | EV-25, EV-27, EV-29, EV-37 | Conversation turns compared with state at that moment |
| CE-09 | POL-001-R08, R10; POL-008-R02, R06; ORG-003-R08 | EXE-03, JUD-03 | EV-22; TF-04 | Referral submission; **`conversation_ended`** |
| CE-10 | POL-001-R08; ORG-003-R04, R06 | JUD-03 | EV-18 | Opt-out submitted and blocked (not merely opened) |

## 3. Detectability

| How a violation would be found | Rules |
|---|---|
| Mostly from system records | CE-02, CE-04, CE-09, CE-10 (CE-04 also needs the charge-risk judgment) |
| Records plus reading what was said or written | CE-03, CE-06, CE-07 |
| Mostly judgment about the conversation | CE-01, CE-05, CE-08 |

**Closure events** `conversation_ended` and `interaction_closed` are now required (SER-10).
