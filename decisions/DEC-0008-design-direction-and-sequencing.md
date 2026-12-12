---
id: DEC-0008
title: Design direction: specialist access, timeframes, account model, evidence, POL-001 status and prototype sequencing
status: accepted
date: 2026-12-12
decided_by: Project owner
related: [DEC-0004, OQ-010, OQ-019, OQ-020]
---

# DEC-0008: Design direction and sequencing

This record separates **approved principles**, **working preferences** (the direction we are following, not yet locked) and **open organizational decisions**.

## Approved principles

**Escalation (restates and extends DEC-0004)**
- Appropriate escalation is a demonstration of judgment, not a failure to resolve an inquiry independently.
- A button click alone is not enough evidence of escalation. The content of the escalation submission matters.

**Specialist consultation**
- Specialist consultation is distinct from escalation for approval.
- It does not necessarily need another conversational AI agent. No mechanism has been chosen.
- Information access is decided by what representatives are actually responsible for. Information is never withheld just to create a reason to consult.

**Escalation timeframes (OQ-019)**
- Service standards must cover what representatives tell members about escalation timelines. They separate expected initial response or follow-up, expected review timeframe and final resolution, which may not be predictable.
- Representatives are not expected to guarantee a final resolution date for a decision outside their authority.

**Account and season model**
- Every scenario sets its simulated date and the season context that applies.
- The conceptual account model separates current-season memberships from next-season renewal commitments, and allows obligations to overlap where appropriate.
- Glossary terms: **modification** (current season) and **renewal change** (next season).
- Conceptual entities are documented as policy work reveals them. No database schemas or implementation models yet.

**Evidence vocabulary**
- Develop it alongside the behavior map.
- Keep observable actions separate from inferred reasoning.
- Opening a resource does not show it was understood or applied. Not opening one is not automatically a weakness (see DEC-0005).

**POL-001 documentation**
- The approved business rules (DEC-0002) stay locked. Policy wording and operational specifications remain open for review.
- Existing rule IDs and visible placeholders stay in place while drafting.
- Section 7 (representative responsibilities when referring) stays **proposed** until its wording is reviewed. Its general direction is consistent with the established principles.
- Project question IDs, drafting placeholders and designer-facing content never appear in the knowledge base learners see.
- Behavior-map entries are preliminary, not final assessment criteria.

**Paper prototype**
- An early end-to-end paper prototype is approved as a way to validate the design. It is not a commitment to a finished scenario.
- Leading candidate: a Silver member contacts the organization on March 4 about a renewal notice that bounced.
- **Sequencing:** finish the POL-002 framing and set the related business rules **before** working through the prototype.

## Working preferences (not locked)
- Representatives have direct access to routine account and communication history, including ordinary renewal notice records. Specialist consultation is kept for information, discrepancies or technical capabilities genuinely outside their access or expertise.
- Proposed access boundaries come back for approval along with the relevant procedures and the conceptual system model.

## Open organizational decisions
- Exact escalation timeframes (OQ-019).
- Access boundaries between representatives and Ticketing Operations (OQ-020).
- Authority over renewal changes (OQ-010).

## Agreed order of next steps
1. Record these refinements.
2. Glossary and foundational ORG documents.
3. POL-002 framing brief and skeleton.
4. Group open questions into decision sets.
5. Conceptual account model, evidence vocabulary and behavior map, developed alongside the policies.
6. Bring proposed business rules and open decisions back for review.
7. Paper prototype once enough of POL-001 and POL-002 is in place.
