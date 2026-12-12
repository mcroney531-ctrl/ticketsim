# Working conventions

## Approval

- **Only the project owner approves.** GPT and Claude draft, review and propose; neither marks anything approved.
- Approved business rules are not changed by collaborators. Inconsistencies or implementation concerns are raised in `open-questions.md` (or in review) for discussion.
- Every approval is recorded in `decisions/`.

## Document status

Status is recorded in each document's front-matter, not by folder location.

| Status | Meaning |
|---|---|
| `draft` | Work in progress; not ready for owner review. |
| `proposed` | Ready for owner review. |
| `approved` | Accepted by the project owner. May note a scope (e.g., "business-rule level"). |
| `superseded` | Replaced; front-matter names the replacement. |

Example front-matter:

```yaml
id: POL-001
title: Membership Agreements & Renewals
status: proposed
version: 0.1.0
owner: Director of Ticketing & Member Services   # fictional in-world owner
depends_on: [ORG-002, POL-002, POL-007]
decisions: [DEC-0002]
```

## Identifiers

- Documents: `ORG-nnn`, `POL-nnn`, `PRO-nnn`, `SVC-nnn`.
- Rules within documents: `POL-001-R01`, `POL-001-R02`, … Rule IDs are stable once assigned and are what scenarios, the behavior map, evaluation criteria and coaching reference.
- Decisions: `DEC-nnnn`.
- Open questions: `OQ-nnn`.

## Versioning

- **Major** — the meaning of a rule changes.
- **Minor** — a rule is added or clarified.
- **Patch** — wording or formatting only.

Approved document versions are tagged in git. Scenarios record the knowledge base version they were authored against.

## External references

Real-world references live in `research/` with source and verification status. They may inform fictional Blaze policy but are never cited as Blaze policy.
