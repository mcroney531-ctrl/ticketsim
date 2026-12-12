---
id: DEC-0006
title: Knowledge base rule architecture, system enforcement categories and version pinning
status: accepted
date: 2026-12-12
decided_by: Project owner
resolves: [OQ-017]
---

# DEC-0006: Rule architecture, enforcement and versioning

## Approved principles

### Knowledge base and rules
- **Hybrid approach.** Each fact has one authoritative source, but not everything has to use the same format.
- Organizational documents stay authentic and readable by people. Structured representations support the knowledge base. They do not force documents into unnatural formats.
- Rule IDs are stable. They are identifiers and say nothing about where a rule sits in a document. POL-001 keeps its current numbering.
- **Rule classes:** parameter · deterministic rule · judgment guidance · informational.
- Shared parameters are used where appropriate.
- Prompts load the canonical policy content. They do not paraphrase it separately.
- Worked examples in documents are expected to become test cases later.
- Evaluation compares what the learner communicated with what they actually did.
- Deliberate policy discretion is kept distinct from policy gaps that haven't been resolved.
- Every structured representation must trace back to its authoritative source. Traceability alone does not guarantee consistency, so validation and testing will be needed eventually.

### System enforcement categories
| Category | Meaning |
|---|---|
| **System-enforced** | Real permission boundaries, technical limits and required system safeguards. |
| **Evaluated-only** | Actions that are technically possible but may go against policy or service expectations. |
| **Hybrid** | The system blocks unauthorized execution, but the learner can still show poor judgment through recommendations, promises, communication or attempted actions. |

- Real workplace safeguards are not removed just to create chances for assessment.
- Where it is meaningful, attempted actions are captured as evidence alongside completed actions.

### Version pinning
- Scenarios and evaluation sessions refer to a fixed, approved knowledge base version. They do not automatically use the latest approved text.
- The same interaction must not be evaluated differently just because a policy changed after the scenario was written or the session started.
- A substantive change to a rule that something depends on triggers a dependency review, whatever the document's version number says.

## Not decided
- Implementation schema (none needed yet).
- Validation and test tooling.
