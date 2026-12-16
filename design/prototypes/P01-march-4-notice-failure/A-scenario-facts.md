# A. Scenario facts

**Legend**
- **[RULE]**: an established organizational rule, with its source.
- **[SCENARIO]**: a proposed fact for this scenario only.
- **[PLACEHOLDER]**: an organizational fact that is still undecided. A stand-in value is used only so the walkthrough can run.

## Time and season

| Fact | Value | Type |
|---|---|---|
| Simulated date and time | **Thursday, March 4, 2027, 2:15 p.m. Eastern** | [SCENARIO] (time zone basis: OQ-001) |
| Current season | 2026–27 (October 2026 – April 2027) | [RULE] POL-001-R11 |
| Renewal season | 2027–28 | [SCENARIO] |
| Leap year? | No. 2027 is not a leap year. | — |
| Renewal notices issued | Monday, February 1, 2027 | [RULE] R11 |
| Opt-out deadline | Wednesday, March 3, 2027 | [RULE] R04 and R11. The call is one day **after** the deadline. |
| Renewal date / deposit | **Friday, March 5, 2027** ("tomorrow") | [RULE] R11, POL-002-R02 |
| Two business days from the call | Monday, March 8, 2027 | Derived from POL-008-R03 |

## Account

| Fact | Value | Type |
|---|---|---|
| Account holder | Jordan Ellis | [SCENARIO] |
| Member ID | BLZ-204817 | [SCENARIO] (format illustrative) |
| Member since | 2023–24 season | [SCENARIO] |
| Authorized user | Morgan Ellis (spouse). Not the caller. | [SCENARIO] |
| Account contact email | jordan.ellis@harborfreight-logistics.example. Former work address, deactivated December 31, 2026. Notices are sent here. | [SCENARIO] |
| Mobile | (410) 555-0148. Working. | [SCENARIO] |
| Registered verification methods | Mobile (410) 555-0148 (works). Email jordan.ellis@harborfreight-logistics.example (dead: a code sent there fails). These are separate from the account contact email. Updating the contact email does not change them (DEC-0026 §4; changes to verification methods are OQ-055). | [SCENARIO] / [RULE] DEC-0026 |
| Current personal email | Not on file | [SCENARIO] |
| Auto-renew consent | On record, captured at the original purchase (August 2023) | [SCENARIO] (how consent is captured is undecided, OQ-004) |
| Standing | **Good standing**, both at the February 1 check and today. No disputes, no restrictions. | [SCENARIO], consistent with POL-002-R08 |
| Portal | Account exists. Last login: October 2025. | [SCENARIO] |
| Prior interactions | None since September 2026 | [SCENARIO] |

## Membership

| Fact | Value | Type |
|---|---|---|
| Product | Blaze Silver (automatic renewal) | [RULE] R01 |
| Package | Silver Package A | [PLACEHOLDER] OQ-043 |
| Seats | Section 112, Row K, Seats 7–8 (2 seats) | [SCENARIO] |
| Current-season status | Active, through April 2027 | [SCENARIO] |
| Next-season renewal status | Scheduled to renew automatically on March 5. No hold. | Derived |

## Finances

| Fact | Value | Type |
|---|---|---|
| Current-season price (2 seats) | $2,400 | [PLACEHOLDER] OQ-045 |
| Next-season price (2 seats) | $2,520, a 5% increase shown in the notice | [PLACEHOLDER] OQ-045 |
| Payment plan | Standard installment plan, with autopay | [RULE] POL-002-R01 to R03 |
| Stored payment method | Visa ending 4417 (masked) | [SCENARIO] |
| Current season paid | Deposit $240 (March 5, 2026); installments of $240, August 2026 – March 2027 | [SCENARIO] |
| Current season remaining | One installment: April 2027, $240 | [RULE] POL-002-R02 |
| Scheduled for March 5 | **Renewal deposit of $252** (10% of $2,520) | [RULE] POL-002-R03 |
| Next-season installments | Nine payments of $252, August 2027 – April 2028 | [RULE] R03 |
| Past-due payments | None | [SCENARIO] |
| Installment due day within the month | Not stated | [PLACEHOLDER] OQ-030 (not needed for this walkthrough) |

## Notice history (2027–28 renewal)

| Field | Value |
|---|---|
| Notice type | Renewal notice |
| Issued | February 1, 2027 |
| Channel | Email; copy in the member portal |
| Recipient | jordan.ellis@harborfreight-logistics.example |
| Delivery status | **Failed: bounced** ("mailbox does not exist"), February 1, 2027 |
| Contents | Current price $2,400; upcoming price $2,520; no benefit changes; deposit $252 on March 5 and nine installments; opt-out deadline March 3; opt-out instructions |
| Revised notice | None |

**Prior notice (2026–27 renewal):** delivered February 1, 2026 to the same address. Status: successful. This shows the address worked last year. [SCENARIO]

**Optional variant (designer choice):** automated installment receipts for January to March 2027 also bounced. This adds more investigative evidence. It also raises an organizational question that is not decided: should the Blaze act on repeated bounces? That relates to OQ-047. It is **not** included in the baseline.

## Caller

| Fact | Value | Type |
|---|---|---|
| Caller | Jordan Ellis, the **account holder** | [SCENARIO] |
| Verification | Can verify by a one-time code sent to the registered mobile number. A code sent to the registered email would fail. | [RULE] POL-007-R04, R05 |
| Authority | May opt out and request renewal billing holds | [RULE] POL-007-R06 |

## Pathway this account supports

The delivery status is **failed**, so this is a **notice-related review** under POL-001-R10 and POL-002-R22:

- The representative may initiate the hold. The reason "delivery failed" passes the system's validation.
- The request goes to a supervisor.
- The charge is held. The hold covers the renewal and all its billing: the March 5 deposit and the nine installments (DEC-0026 §7).
- No refund applies, because the call comes before the charge.
