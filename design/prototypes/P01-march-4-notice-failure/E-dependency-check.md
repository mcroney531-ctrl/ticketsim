# E. Dependency check

## Consistency of the core facts

| Check | Result |
|---|---|
| Simulated date compared with the deadline | March 4, 2027 is one day after the March 3 deadline. 2027 is not a leap year, so OQ-001 doesn't affect this case. ✓ |
| Simulated date compared with the charge | The renewal deposit is due March 5, the next day. The call comes **before** the charge, so no refund is involved (POL-002-R20). ✓ |
| Standing | Good standing on Feb 1 and today. No standing-related hold applies, so only the notice-related pathway is in play. ✓ |
| Notice status compared with the pathway | Bounced, which means failed delivery (POL-001-R12). That leads to the notice-related review (R10, POL-002-R22). The "delivery failed" reason passes the system's check. ✓ |
| Caller authority | The account holder can opt out and request renewal holds (POL-007-R06). ✓ |
| Verification possible | The registered mobile number works. The registered email doesn't. A code sent by email would fail, which is realistic. ✓ |
| Amounts | 10% of $2,520 = $252. Nine payments of $252 = $2,268, for a total of $2,520. ✓ The current season's April installment ($240) is still due. Overlap is expected (POL-002-R06). ✓ |
| Follow-up date | Thursday March 4 plus 2 business days = Monday March 8. ✓ |
| Auto-renewal | Silver renews automatically, and consent is on record. ✓ (How consent is captured is still open, OQ-004, but that doesn't affect P01.) |

## Items that could stop a clear walkthrough

| ID | Issue | Effect on P01 | Needs |
|---|---|---|---|
| **OQ-052** | **Can a representative process an opt-out after the deadline?** POL-001-R08 says representatives can't approve or deny late opt-outs. But it isn't decided whether the system *blocks* a late opt-out (system-enforced), allows it and evaluates it, or uses the reason-check approach (hybrid). | Defines what happens if the learner tries to "just cancel it." This is the most likely error. | Owner decision |
| **OQ-048** | **Updating registered contact details by phone.** May a verified account holder update their email during the call? Does it take effect immediately? Can the new email be the preferred contact for follow-up? | The member's real email is not on file. The learner is likely to offer to update it, and the follow-up method depends on the answer. | Owner decision (POL-007 V-6/V-7 area) |
| **OQ-053** | **Expedited flag after a hold.** POL-008-R04 calls for expedited review when a charge is imminent. Once the notice-related hold is applied, the charge is no longer imminent. | Does flagging apply here? | Owner + GPT |
| **OQ-050** | **Minimum content of an interaction note.** | Documentation evidence has no agreed reference. PRO-007 lists proposed content. | Owner |

## Not blocking, but worth noting
- **Pricing and the Silver package (OQ-045, OQ-043):** the figures are placeholders, and that's fine for a paper walkthrough.
- **Silence behavior (OQ-028):** the persona proposes asking "are you still there?" after about 10 seconds. Confirm or change it.
- **Attempted action (OQ-022):** this package assumes an *attempt* means a submitted action that the system blocked. Opening a screen is not an attempt. Confirm.
- **Version pinning:** no knowledge base release tag exists yet. For the walkthrough, pin to the commit this package is delivered in. A first `kb-` tag would need the owner to approve the document wording.
- **Rest of OQ-031:** how holds are released doesn't matter to the representative in P01. The member is told they'll be informed before billing resumes.
- **Process note:** ORG-003 has not yet had an independent review (DEC-0012), and P01 relies on it.
