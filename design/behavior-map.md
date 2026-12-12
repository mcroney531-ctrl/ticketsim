---
id: DES-BMAP
title: Policy-to-behavior map
status: draft
version: 0.1.0
---

# Policy-to-behavior map

This map links organizational rules to observable representative behaviors and the evidence that could show them. It grows as each policy is written. Rows are **draft** and illustrative until the observable behaviors and evaluation criteria are developed. Approving a policy does not approve its rows here.

Evidence codes are defined in `design/evidence-vocabulary.md`. Shorthand used below: **T** conversation · **KB** resource search, access and application · **SYS** account investigation and transactions, attempted or completed · **DOC** documentation · **REF** escalation submission · **X** cross-source.

## POL-001 — Membership Agreements & Renewals

| Behavior (draft) | Competency | Rule(s) | Evidence | Candidate critical error |
|---|---|---|---|---|
| Verifies identity and authority before acting on a renewal or opt-out request | Discovery | R05 (POL-007) | T, SYS | Acting on an unverified request |
| Asks when the member received the notice and when they decided, so the request is placed correctly as on-time or late | Discovery | R04, R08 | T | — |
| Checks the notice and renewal status in the system rather than relying on the member's account | Resourcefulness | R03, R10 | SYS, KB | — |
| Identifies whether the membership renews automatically or by active renewal, based on the product | Judgment | R01, R02 | T, X | Telling a Bronze member they were auto-renewed, or the reverse |
| States the correct opt-out deadline and renewal date for the member's situation | Communication | R04, R11 | T, X | Materially incorrect deadline |
| Processes an on-time opt-out completely and correctly | Execution | R04, R05 | SYS, DOC | — |
| Refers late opt-outs rather than approving or denying them | Judgment | R08 | REF, SYS, X | Processing a late opt-out without approval |
| Refers the renewal when the notice can't be verified, rather than enforcing the commitment | Judgment | R10 | REF, SYS | Enforcing a commitment whose notice is unverified |
| Writes a referral that states the need, the findings, unresolved questions and the decision requested | Execution | §7 (ORG-003) | REF | — |
| Explains next steps, who decides and the timeframe, without implying an outcome | Resolution & Closure | §7, R08, R10 | T | Promising an unauthorized outcome |
| Explains that playoff tickets are a separate purchase when the topic comes up | Communication | R09 | T | Saying playoff tickets are included |
| Does not promote renewal at the expense of fit, and recognizes when the member's needs favor another product or not renewing | Judgment | (ORG-002, service philosophy) | T | — |
