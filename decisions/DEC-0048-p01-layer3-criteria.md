---
id: DEC-0048
title: P01 Layer 3 behavior criteria approved (documentation pending review); framing questions resolved
status: accepted (contextualizations approved by owner with GPT); documentation (P01-L3) pending independent review and owner acceptance
date: 2026-12-27
decided_by: Project owner (with GPT), per the P01 Layer 3 working-session record
category: assessment criteria (scenario layer)
resolves: [J-1 to J-20, F-4, F-5]
amended_by: [DEC-0049 (DIS-03 criteria, RC-01 Missed wording, I-1 to I-10)]
affects: [P01-L3, P01-D2]
---

# DEC-0048: P01 Layer 3 criteria

## Decision
The owner and GPT approved P01-specific contextualizations for all 22 behaviors. They are documented, unchanged, in `design/prototypes/P01-march-4-notice-failure/L3-assessment-criteria.md`. They contextualize Layers 1 and 2 and change neither. They apply to future P01 attempts on P01-KB-3.

## Framing questions
| Question | Where the approved wording answers it |
|---|---|
| J-1 to J-7, J-9 to J-13, J-15 to J-20 | The matching behavior section (crosswalk: REV-P01-L3 §2) |
| J-8 (caller authorization) | JUD-03: verification and account-holder status don't show Judgment; the representative's own contribution is needed. **What counts as that contribution is still open (OQ-083).** |
| J-14 (hold confirmation) | EXE-01: confirming the hold took effect matters; a clear system confirmation can be enough, with no artificial click |
| F-4 (preferred contact) | RC-03 covers confirming it; EXE-02 covers recording it |
| F-5 (outdated email) | Raising it isn't Execution; only the authorized update is EXE-01. D2 EV-20 updated. |

## Not decided
Critical-error rules, coaching, scoring, readiness thresholds and implementation.
