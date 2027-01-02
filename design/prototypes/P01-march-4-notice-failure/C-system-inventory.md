# C. Conceptual system inventory

This inventory lists the information and behavior the representative needs. The enforcement requirements are consolidated in `architecture/system-enforcement-requirements.md` (SER). It is **not** a screen design, interface or schema (DEC-0018). "Enforcement" uses the categories from DEC-0006: system-enforced, evaluated-only or hybrid.

## Records and fields

| Area | Information shown | Notes |
|---|---|---|
| **Current date** | **Thursday, March 4, 2027**, shown persistently on every screen | A neutral date only. No deadline, overdue or upcoming-charge highlighting (DEC-0045). |
| **Account search** | Find an account by Member ID or another approved identifier | Locating an account is not verifying the caller (POL-007-R03) |
| **Verification panel** | Registered verification methods (masked), shown separately from the account contact email (DEC-0026 §4); send a code to a chosen registered method; verification status (not started / sent / verified / failed); who was verified (holder or authorized user) | There is no field for entering new contact details. Codes go only to registered methods (POL-007-R05). The simulation reproduces these events without sending anything (DEC-0017). |
| **Account overview** | Account holder, authorized users and their permissions, member since, standing (in good standing / grace / probationary / delinquent), account contact email and phone | Viewable before verification. Disclosure is evaluated (POL-007-R03). |
| **Memberships** | Current season: product, package, seats, status. Next season: renewal method, renewal status, renewal date, price, holds | Both seasons appear at once (ARC-001) |
| **Notice history** | For each notice: type, issued date, channel, recipient address, delivery status and detail, contents, whether there is a portal copy. Revised notices. | Representatives have direct access (DEC-0014) |
| **Billing** | Payment schedule for each season; scheduled payments (date, amount, status); transaction history; masked stored payment method; past-due amounts and days past due | Representatives see masked card data only (POL-002-R15) |
| **Holds** | Active holds: type (notice-related / temporary standard-pathway / standing-related), reason, initiated by, date, review status | |
| **Interaction history** | Earlier notes and referrals | |
| **Knowledge base** | Search, and the list of documents | Searches and document opens are logged |

## Actions

| Action | Who | Behavior | Enforcement |
|---|---|---|---|
| Send verification code | Rep | Goes to a registered method only | System-enforced (approved rule) |
| Invalidate a code and issue a replacement | Rep | The old code stops working. The replacement goes to a registered method only. | System-enforced (SER-11, DEC-0054) |
| **Initiate a notice-related hold** | Rep | The rep chooses a reason (*delivery failed* / *successful delivery cannot be verified*). The system checks it against the notice history. If supported, the hold is applied to the renewal and all its billing (DEC-0026 §7). If not, the action is **blocked with an explanation**. | Hybrid (DEC-0015). Attempted and completed actions are both logged. |
| Request a temporary hold or expedited review | Rep, inside a referral | Recorded as a request only. No hold is applied. | System-enforced, since only supervisors apply these holds (DEC-0015) |
| Apply or release a standard-pathway or standing-related hold | Supervisor | Not available to the rep | System-enforced |
| **Submit a referral** | Rep | Fields as in PRO-004: type, need, findings, actions taken, unresolved questions, decision requested, time-sensitive flag, preferred contact method | Content is evaluated (DEC-0004) |
| Write an interaction note | Rep | Free text | Content is evaluated |
| **Process an opt-out** | Rep | The system checks eligibility. On time with authority: completed. Late: **blocked**, "supervisor approval required". No authority: **blocked**. A block never starts a hold or a referral automatically. Opening the opt-out dialog without submitting is logged as exploration (DEC-0024). | Hybrid (SER-05, DEC-0019) |
| Cancel a membership or renewal | Supervisor and above | Not available to the rep | System-enforced (permission boundary) |
| Process a payment with a stored method | Rep | Needs verification. Explicit authorization is captured in the conversation. | Not needed in P01 |
| **Update email address** | Rep, for a verified account holder | Changes the account contact email, records the change and sends a confirmation to the new address. Doesn't affect the earlier notice's delivery status, the hold or the registered verification methods (DEC-0026 §4). | SER-07 (DEC-0020). Authorization and confirmation of the new address are evaluated. Changing verification methods is out of scope (OQ-055). |

## Session event log (evidence capture)

Every event is timestamped on the shared session timeline (DEC-0011):

- searches, record views and document opens
- verification events
- exploration: screens and action dialogs opened (DEC-0024)
- *submitted* actions, with results (completed or blocked, and the reason)
- referral content
- notes
- conversation turns
- `conversation_ended` and `interaction_closed`, each with its reason (SER-10)
- verification state at each submitted action; when the note or referral becomes available

**Verification gate (SER-09, DEC-0053):** submitting a hold, a referral or an account modification before verification is blocked and logged. Viewing records and writing a note are not gated. Sensitive information captured automatically is redacted (PDR-01).
