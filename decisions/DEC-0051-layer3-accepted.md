---
id: DEC-0051
title: M-1, M-2 and EXE-01 evidence sources; Layer 3 (P01) accepted and closed
status: accepted
date: 2026-12-31
decided_by: Project owner, following GPT independent verification of c8dcba3
category: assessment criteria (scenario layer); milestone
resolves: [OQ-086, REV-P01-L3 M-1, M-2]
amends: [DEC-0050 (N-2 wording, N-3 list)]
affects: [P01-L3, P01-D2, REV-P01-L3, DES-ASMF]
---

# DEC-0051: Layer 3 accepted

## M-1: unobservable confirmation
When consequential confirmation can't be established, classify **EXE-01 as *Insufficient evidence*** and retain the positive execution evidence. No "qualified *Demonstrated*" classification is introduced.

## M-2: partial evidence in a multi-part behavior
- Assess independently observable shortfalls even when another component has insufficient evidence.
- If the missing evidence prevents reliable consolidation, classify the overall behavior as *Insufficient evidence*, retaining the individual findings.
- A materially unreliable record can warrant *Missed opportunity* just as a missing record can, depending on its operational consequences.

Applied in the P01 Layer 3 criteria. It isn't added to Layer 1.

## Traceability
Conversation and documentation are potential EXE-01 evidence sources for recognizing successful execution.

## Milestone
**Layer 3 (P01 scenario-specific assessment criteria) is accepted and closed**, subject to accurate documentation. The accepted documents are `L3-assessment-criteria.md` v1.3.0 with its evidence inventory `D2-evidence-inventory-v2.md` v2.6.0.

The acceptance covers assessment criteria only. P01-KB-3 remains approved for prototype use, not as organizational policy (DEC-0046). P01 is still not an approved production scenario.

## Deferred
Further hypothetical edge cases wait until evaluator testing shows they need resolving.

## Not started
Critical-error rules, scoring, coaching design, simulations and implementation.
