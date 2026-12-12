---
id: ARC-001
title: Conceptual account and season model
status: draft
version: 0.1.0
---

# Conceptual account and season model

This document lists the business entities and relationships that the policies refer to. It is **not** a database schema or an implementation model (DEC-0008). An entity is added only when a policy or a design decision depends on it.

## Entities

| Entity | What it represents | Revealed by | Notes |
|---|---|---|---|
| **Account** | The relationship between a member and the Blaze, spanning seasons. | Brief | Has a standing status (good standing is undecided, OQ-003). |
| **Account holder** | The person legally responsible for the account. | POL-001-R05 | Ties to POL-007. |
| **Authorized user** | A person allowed to act on some parts of the account. | OQ-007 | Whether this exists, and what it allows, is undecided. |
| **Membership** | One product (Gold, Silver or Bronze) for **one season**, with seats or game selections. | DEC-0001, POL-001 | An account can hold **current-season and next-season memberships at the same time** (DEC-0008). |
| **Renewal** | The process that creates next season's membership from this season's. | POL-001 | Has a status that changes over time (see below). |
| **Auto-renew consent** | The member's prior consent to automatic renewal. | POL-001-R01 | When and how it is captured, and whether it carries over, is undecided (OQ-004). |
| **Renewal notice** | A notice issued for a specific renewal, with its contents and delivery history. | POL-001-R03, R10 | Separating issuance from delivery is undecided (OQ-021). Representatives can see it (working preference, DEC-0008). |
| **Payment plan / schedule** | How a membership's cost is paid: in full or in installments. | POL-002 | Each plan belongs to **one membership**, so plans can overlap (OQ-012). |
| **Payment** | A single charge attempt and its result. | POL-002 | Failed payments affect standing (OQ-003). |
| **Balance / obligation** | The amount owed on a membership. | POL-002 | — |
| **Credit / refund** | Money returned or held as credit. | POL-002, POL-006 | Authority thresholds are undecided (OQ-018). |
| **Playoff ticket purchase** | A separate purchase commitment. | POL-001-R09 | Not part of the membership. |
| **Interaction note** | A representative's documentation of an interaction. | POL-008 | Evidence source. |
| **Referral / escalation** | A request for a decision, with its required content. | DEC-0004, POL-001 §7 | Evidence source. Downstream resolution is **not** modeled. |
| **Specialist request** | A request for operational information and the response to it. | DEC-0008 | The mechanism is undecided (OQ-020). |

## Renewal states (illustrative, from POL-001)

```
Current membership active
  → Notice issued (Feb 1)                    R03, R11
  → Opt-out period open                      R04
      → Opted out (on time)                  R05
      → Late opt-out pending review          R08    (Supervisor; not simulated beyond referral)
      → Referred: notice unverified          R10    (status during review undecided: OQ-002)
  → Renewed (Mar 5) / initial payment        R01, R11
  → Ineligible (not in good standing)        R07    (undecided: OQ-003)
Bronze: Renewal offered → Affirmatively renewed / Not renewed     R02 (window undecided: OQ-005)
```

## Time

- Every scenario declares a **simulated date** and its season context (DEC-0008).
- Rules that depend on dates (R04, R08, R11) are evaluated against the simulated date, never the real date.
- **Open:** the timezone and cutoff time used to apply deadlines (OQ-001).
