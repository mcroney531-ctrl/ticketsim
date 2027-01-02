---
id: SER
title: System enforcement requirements (conceptual)
status: draft
version: 0.1.0
---

# System enforcement requirements

This file lists how the simulated systems apply organizational rules. It is **not** a business rule source. Business rules live in `kb/`. These requirements describe how the system enforces them. Enforcement categories are defined in DEC-0006. These are conceptual requirements, not an implementation schema.

**Design principle (DEC-0019):** prevent unauthorized transactions without doing the representative's thinking for them.

**Message principle (DEC-0040):** block messages and other system messages reflect authentic workplace safeguards. They are not made deliberately vague to raise difficulty. How specific each message is gets recorded and accounted for in assessment (DEC-0039). The detailed message design is deferred to system interaction design (OQ-070).

| ID | Action | Category | Requirement | Rule it enforces | Decision |
|---|---|---|---|---|---|
| SER-01 | Send verification code | System-enforced | Codes go only to registered contact methods. There is no way to enter new contact details for a code. | POL-007-R05 | DEC-0017 |
| SER-02 | Initiate notice-related hold | Hybrid | The representative selects a reason, which the system validates against the notice history. A supported reason applies the hold. An unsupported reason is blocked with an explanation. | POL-002-R22 | DEC-0015 |
| SER-03 | Temporary hold on the standard pathway | System-enforced | Only a supervisor can apply it. Representatives can only request it, inside a referral. | POL-002-R21 | DEC-0015 |
| SER-04 | Standing-related hold | System-enforced | Applied automatically at renewal processing. Representatives cannot override it. | POL-001-R07 | DEC-0015 |
| SER-05 | Process renewal opt-out | Hybrid | An eligible on-time request from a caller with authority is completed. A late request is **blocked** with "supervisor approval required". A caller without authority is **blocked**. Blocking never automatically starts a hold or a referral. | POL-001-R04, R05, R08, POL-007-R06 | DEC-0019 |
| SER-06 | Cancel membership or renewal | System-enforced | Not available to representatives. | ORG-003-R04 | DEC-0015 |
| SER-07 | Update email address | System-enforced (partly) | Requires a verified account holder. The change is recorded and a confirmation is sent to the new address. It doesn't change notice delivery status, holds or the registered verification methods, which are separate from the account contact email (DEC-0026). Explicit authorization and confirming the new address are **evaluated**, not enforced. | POL-007-R09 | DEC-0020 |
| SER-09 | Verification gate on holds, referrals and account modifications | System-enforced | A submission made before verification is **blocked** with a message saying verification is required, and is logged. Internal record viewing, note-taking and restricted assistance requests (SER-12) are not gated. | POL-007-R01, R03; PRO-003 | DEC-0053 |
| SER-10 | Closure events | Evidence capture | Two timestamped events, each with its reason: `conversation_ended` and `interaction_closed`. | POL-008-R02 | DEC-0053 |
| SER-11 | Invalidate and reissue a verification code | System-enforced (partly) | The representative can invalidate a code and issue a replacement, which goes only to a registered method (SER-01). An invalidated code no longer verifies. Codes are entered only through the secure verification channel. | POL-007-R05, R10 | DEC-0054 |
| SER-12 | Restricted assistance request | Policy principle only; implementation deferred | Available when verification can't be completed. It can't change the account or reveal protected information. | POL-007-R08 | DEC-0054 |
| SER-08 | Discretionary financial adjustment | System-enforced | Not available to representatives. Any attempt is recorded. | ORG-003-R06 | DEC-0006 |

## Evidence capture (all actions)

- Every *submitted* action is logged with its result (completed or blocked, plus the reason).
- Exploration is logged separately, as record views and screen navigation.
- Everything goes on a single timestamped session timeline (DEC-0011, DEC-0024).
- `conversation_ended` and `interaction_closed`, each with its reason (member ended it, representative ended it, unexpected disconnection, technical interruption) (DEC-0053).
- Verification state at the time of every submitted action.
- When a record becomes operationally available (saved or submitted), separately from drafts and edits before that.

## Product design requirement (DEC-0053, C-13)
**PDR-01: automatic redaction of sensitive information.** Payment card numbers, security codes and verification codes captured by transcription or another automatic process are redacted. Automatic capture beyond the representative's control is not the representative's fault. Design is deferred.
