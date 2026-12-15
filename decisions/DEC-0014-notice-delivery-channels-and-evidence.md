---
id: DEC-0014
title: Notice delivery channels and delivery evidence
status: accepted
date: 2026-12-15
decided_by: Project owner
resolves: [OQ-002]
affects: [POL-001, ARC-001]
related: [DEC-0010]
---

# DEC-0014: Notice delivery channels and evidence

## Decision
- **Email** is the main channel for renewal notices. A copy of each notice is kept in the **member portal**.
- **Postal mail** is not part of the standard notification process. Alternative delivery arrangements may be available when needed; how they work is still open (OQ-047).

| Delivery status | Treatment |
|---|---|
| Email confirmed delivered | Successful delivery |
| Email bounced or failed | Failed delivery |
| Email sent, delivery unconfirmed | Unverified delivery |
| Notice available only in the member portal | Not enough evidence of delivery |
| Email delivered but not opened | Successful delivery |

- Representatives have direct access in the CRM to routine notice history: recipient address, date, delivery status and notice contents. This partly resolves OQ-020.
- Having access to these records does not remove the requirement to verify the caller before disclosing anything specific to the account.

## Interpretation to confirm
For "Notice available only in the member portal," I have applied POL-001-R10's **"successful delivery cannot be verified"** row, so it leads to a notice-related review. Please confirm (OQ-049).
