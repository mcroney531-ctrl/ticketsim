# Document register

**Independent review (GPT):** this records which version was reviewed and at which commit. A review is not approval of the document wording.

| Document | Reviewed version / commit | Result |
|---|---|---|
| POL-001, POL-002, ORG-002, behavior map, document register, open-question register, POL-007 outline | as of `9f2c610` | Findings applied (DEC-0012) |
| ORG-003 | v0.2.0 at `57942ba` | No material concerns for the baseline prototype |
| PRO-007 | v0.1.0 at `57942ba` | Reviewed. v0.2.0, which adds the seven elements, is not yet reviewed |
| P01 README | at `57942ba` | Reviewed |
| DES-COV-P01 | v0.1.0 at `432fd14` | Ten questions resolved (DEC-0033) |
| DES-CRIT (behavior criteria) v1.0.0 | at `5786351` | Reviewed. Wording restored; findings resolved (DEC-0042, DEC-0043) |
| DES-CRIT v1.2.0 | at `fdbf3a9` | **Accepted** (DEC-0044) |
| P01-L3 (Layer 3 criteria) v1.0.0 | at `31ade6b` | Reviewed; I-1 to I-10 resolved (DEC-0049) |
| P01-L3 v1.1.0 | at `8e0febd` | Reviewed by GPT; N-1 to N-5 resolved (DEC-0050) |
| P01-L3 v1.2.0 | at `c8dcba3` | Verified by GPT; M-1, M-2 resolved (DEC-0051) |
| P01-L3 v1.3.0 and D2 v2.6.0 | — | **Accepted** (DEC-0051) |
| DES-CRITERR and P01-CE v1.0.0 | at `5f4a92f` | Reviewed; C-1 to C-15 resolved (DEC-0053) |
| DES-CRITERR and P01-CE v1.1.0 | at `ba5bb5a` | X-1 to X-4 resolved (DEC-0054) |
| DES-CRITERR and P01-CE v1.2.0; P01-KB-4 | at `723c5c1` | Y-1, Y-2 resolved; connecting wording approved (DEC-0055) |
| DES-CRITERR and P01-CE v1.3.0; DES-ASMF v1.6.0 | at `eccf302` | Reviewed by GPT |
| DES-CRITERR and P01-CE v1.4.0; D2 v2.10.0; P01-KB-4 | — | **Accepted** (DEC-0056) |
| DES-COACH, DES-COACHX, DES-COACHMAP v1.0.0 | — | **Pending independent review and owner acceptance** (REV-COACH) |
| All other documents, versions after those listed, P01 files A–E | — | **Not yet reviewed** |

This register lists every organizational document, both existing and planned. "Prototype" marks documents the March 4 bounced-notice paper prototype is expected to need (DEC-0008).

**Status values:** draft · proposed · approved · planned

## Organizational (ORG)

| ID | Title | Status | Prototype |
|---|---|---|---|
| ORG-001 | Organization & Department Overview | planned | |
| ORG-002 | Membership Product Guide | draft v0.1.0 | ✓ |
| ORG-003 | Representative Authority & Escalation Matrix | draft v0.2.0 (independently reviewed at 57942ba) | ✓ |

## Policies (POL)

| ID | Title | Status | Prototype |
|---|---|---|---|
| POL-001 | Membership Agreements & Renewals | proposed v0.4.1 (rules approved) | ✓ |
| POL-002 | Payments & Financial Commitments | proposed v0.4.0 (rules approved) | ✓ |
| POL-003 | Membership Modifications & Cancellations | planned | |
| POL-004 | Ticket Exchanges & Transfers | planned | |
| POL-005 | Seating & Accessibility Accommodations | planned | |
| POL-006 | Exceptions & Discretionary Adjustments | planned | |
| POL-007 | Account Verification & Information Security | proposed v0.4.0 (V-1 to V-3 and email updates approved; contact email vs verification methods clarified, DEC-0026; V-4 to V-7 open) | ✓ |
| POL-008 | Member Service & Documentation Standards | partial draft v0.4.0 (follow-up, expediting, documentation and closing standards approved) | ✓ |

## Procedures (PRO)

| ID | Title | Supports | Prototype |
|---|---|---|---|
| PRO-001 | Verifying a Caller (**draft v0.2.0**) | POL-007, POL-002-R16 | ✓ |
| PRO-002 | Processing a Renewal Opt-Out | POL-001-R04, R05 | |
| PRO-003 | Investigating Notice Delivery and Initiating a Notice-Related Hold (**draft v0.3.0**) | POL-001-R10, POL-002-R22 | ✓ |
| PRO-004 | Referring a Request for Review (**draft v0.3.0**) | ORG-003-R09, POL-001 §7 | ✓ |
| PRO-005 | Resolving a Past-Due Payment | POL-002-R09 to R15 | |
| PRO-006 | Processing an Authorized Refund or Account Credit | POL-002-R17 to R19 | |
| PRO-007 | Documenting an Interaction (**draft v0.4.0**) | POL-008 | ✓ |
| PRO-009 | Updating a Member's Email Address (**draft v0.2.0**) | POL-007-R09 | ✓ |
| PRO-008 | Consulting Ticketing Operations | ORG-003-R05, R08 | depends on OQ-020 |

## Service guidance (SVC)

| ID | Title | Supports | Prototype |
|---|---|---|---|
| SVC-001 | Explaining Financial Commitments and Payment Plans | POL-002 §3, R01 to R06 | |
| SVC-002 | Refund and Credit Conversations (presenting options without steering) | POL-002-R18, R19 | |
| SVC-003 | Recommending the Right Membership | ORG-002 §4 | |
| SVC-004 | Communicating Next Steps When a Decision Is Pending (**draft v0.3.0**) | ORG-003-R10, POL-001 §7 | ✓ |
| SVC-005 | Conversations About Missed Payments | POL-002 §5.3 | |
| SVC-006 | Handling Renewal Disputes (**draft v0.2.0**) | POL-001-R08, R10 | ✓ |
| SVC-007 | Closing an Interaction (**draft v0.1.0**) | POL-008-R05 | |

All other PRO and SVC entries are planned. The P01 design-validation milestone is complete (DEC-0031), so the pause on policy development in DEC-0018 has ended.
