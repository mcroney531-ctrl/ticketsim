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

Approved document versions are tagged in git.

**Approved for prototype use** is a status of a *knowledge base release*, not of a document (DEC-0046). It means the pinned wording is the operating reference for a named prototype. It does **not** make any document approved organizational policy. Unpublished guidance and missing policy references never become assessment expectations; if a prototype depends on one, resolve it first. Releases are pinned by their commit and a checksum manifest, with a git tag when practical (DEC-0047), and are never altered.

Scenarios and evaluation sessions refer to a fixed, approved knowledge base version, never automatically the latest one (DEC-0006). Whether that means pinning to a whole-knowledge-base release tag is still open (OQ-024).

When a rule that other material depends on changes in substance, that material must be reviewed, whatever the version number says (DEC-0006).

## Learner-facing knowledge base

Project question IDs, drafting placeholders (`⟦…⟧`), drafting notes and anything written for designers are removed before a knowledge base document is released to learners (DEC-0008).

## External references

Real-world references live in `research/` with source and verification status. They may inform fictional Blaze policy but are never cited as Blaze policy.
