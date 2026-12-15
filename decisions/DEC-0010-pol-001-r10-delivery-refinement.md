---
id: DEC-0010
title: POL-001-R10 refined from verified notice issuance to verified successful delivery
status: accepted
date: 2026-12-15
decided_by: Project owner
amends: [DEC-0002]
resolves: [OQ-021]
change_type: substantive (meaning changed)
---

# DEC-0010: POL-001-R10 refinement

## Decision
POL-001-R10 now depends on verified **successful delivery** of the renewal notice, not verified **issuance**. This is an **authorized substantive change to an approved business rule**, not a wording fix. Under DEC-0006, every scenario, mapping and evaluation criterion that cites R10 needs a dependency review.

| Notice status | Treatment |
|---|---|
| Delivered successfully | Standard renewal rules apply |
| Bounced or failed delivery | Notice-related review (POL-002, P2-8) |
| Successful delivery cannot be verified | Notice-related review |
| Delivered successfully, but the member says they didn't read it | Investigated under the standard late opt-out procedures |

Successful delivery does **not** require proof that the member opened or read the notice.

## Previous wording (DEC-0002, rule 10)
> If required renewal notice issuance cannot be verified, the representative refers the renewal for review rather than automatically enforcing the commitment.

## Dependencies reviewed in this change
- POL-001 R10 rewritten (v0.2.0); R08 cross-references updated.
- Behavior-map rows citing R10 updated.
- No scenarios existed yet.

*Open: delivery channels and what system evidence counts as "successful delivery" (OQ-002).*
