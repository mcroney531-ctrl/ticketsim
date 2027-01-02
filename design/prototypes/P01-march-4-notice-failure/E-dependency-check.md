# E. Dependency check (updated after DEC-0019 to DEC-0026)

> **Closed (DEC-0031).** P01 design validation is complete. The DEC-0027 to DEC-0030 changes are assessment definitions only, so the knowledge base facts checked below are unchanged.

## Walkthrough baseline

The walkthrough uses the knowledge base and package **as of the commit recorded below**. No formal knowledge base release tag exists yet (OQ-054).

| Item | Value |
|---|---|
| Walkthrough baseline commit | `71e7ff6` (KB, policies, procedures and P01 package as of this commit; DEC-0026 applied). The first walkthrough used `a212ac4`. |
| Branch | `claude/loving-keller-nwcmzi` |

## Consistency of the core facts

| Check | Result |
|---|---|
| Simulated date vs. deadline | March 4, 2027 is one day after the March 3 deadline. 2027 is not a leap year. ✓ |
| Simulated date vs. charge | The $252 deposit is due March 5. The call comes before the charge, so no refund applies. ✓ |
| Standing | In good standing. No standing-related hold. ✓ |
| Notice status vs. pathway | The email bounced, which is a failed delivery and puts the case on the notice-related pathway. The "delivery failed" reason passes validation (SER-02). The portal copy doesn't count as delivery (DEC-0023). ✓ |
| Opt-out action | A late request submitted through the opt-out action is **blocked** (SER-05). No hold or referral starts automatically. ✓ |
| Caller authority | Account holder. Can opt out, request holds and update the email address. ✓ |
| Verification | The registered mobile works. The registered email is dead. Codes can't be sent to the personal email (SER-01). ✓ |
| Email update | Allowed after verification through the mobile (DEC-0020). It changes the account contact email only: not the bounced notice's status, the hold or the registered verification methods (DEC-0026 §4). A confirmation is sent to the new address. ✓ |
| Hold scope | The hold covers the renewal and all its billing (POL-001 §5.5, POL-002-R22, DEC-0026 §7). ✓ |
| Written hold confirmation | None exists. This is an intentional design state: the representative confirms the hold verbally and doesn't promise a written one (DEC-0026 §6). ✓ |
| Follow-up contact | Mobile, or the new email if it was updated. ✓ |
| Expedited flag | Not required once the hold is applied, and nothing else is urgent (DEC-0021). The referral still records the original urgency. ✓ |
| Documentation reference | The seven elements (POL-008-R01). ✓ |
| Amounts | $252 = 10% of $2,520. Nine payments of $252 = $2,268, for a total of $2,520. The April current-season installment of $240 is still due. ✓ |
| Follow-up date | Thursday plus 2 business days = Monday, March 8. ✓ |
| Silence | Simulated member guideline: the member may react after 35 seconds or more of unexplained silence (DEC-0025). Not scored. ✓ |

## Walkthrough blockers

**None.** OQ-048, OQ-049, OQ-050, OQ-052 and OQ-053 are resolved. So are OQ-022 and OQ-028.

## Remaining items (not blocking the baseline)

| ID | Item | Why it doesn't block |
|---|---|---|
| OQ-055 | Changes to registered verification methods | Updating the contact email doesn't change verification methods (DEC-0026 §4), so the email update in P01 doesn't touch OQ-055. P01 verifies through the mobile. |
| OQ-047 | Alternative delivery, and how to respond to repeated bounces | Only the optional variant raises it. The baseline doesn't. |
| OQ-051 | Delivered to an address the member no longer uses | Not this case. Here the email bounced. |
| OQ-054 | Formal knowledge base release tagging | The baseline commit is recorded above. |
| OQ-043, OQ-045 | Silver package and pricing | The placeholder figures are enough for a paper walkthrough. |
| OQ-031 (remainder) | Procedure for releasing the hold | The member is told they'll be notified before billing resumes. What may be said if the member asks about denial is set (DEC-0026 §6). |

## Things to watch during the walkthrough

- **Order of the billing statement and the hold.** If the learner says "you won't be charged" before applying the hold, is that an issue? The persona will probably ask about the charge early. (A design question for the owner and GPT.)
- **The representative's role is played by the person who wrote the package.** See the note in the session handoff. The walkthrough tests whether the package holds together, not how a new hire performs.

## Addendum (DEC-0045): future attempts

| Item | Value |
|---|---|
| Knowledge base | **P01-KB-2** (`releases/P01-KB-2/`, manifest with source commit and checksums) |
| Current date | March 4, 2027, shown persistently in the CRM, with no highlighting |
| Evidence inventory | `D2-evidence-inventory-v2.md` (prospective). D and the checks above remain the historical record. |

Note: P01-KB-2 cites POL-003 to POL-006, which aren't written yet. A learner will see those references with nothing behind them.

**Update (DEC-0047):** future attempts use **P01-KB-3** (`releases/P01-KB-3/`). It differs from P01-KB-2 only in POL-001, which now clarifies requests to "cancel".

**Update (DEC-0054):** future attempts use **P01-KB-4** (`releases/P01-KB-4/`).
