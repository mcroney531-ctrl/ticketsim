---
id: DEC-0056
title: CE-06 extended to repeating sensitive information aloud; TF-03 timing evidence; critical-error milestone accepted and closed
status: accepted
date: 2027-01-02
decided_by: Project owner, following GPT independent review of eccf302
category: critical errors; evidence requirements; milestone
resolves: [OQ-094, REV-CE Z-1]
amends: [DEC-0052 (CE-06)]
affects: [DES-CRITERR, P01-CE, P01-D2]
---

# DEC-0056: Critical-error milestone accepted

## 1. CE-06 (approved wording)
"Repeating prohibited sensitive information aloud, including for confirmation purposes, constitutes a critical error when the representative controls the disclosure."

Existing permitted contact-information confirmation (POL-007-R11, R09) and evidence safeguards are preserved. The requirement is already published in P01-KB-4 (POL-007-R10, R11), so no new release is needed.

## 2. TF-03 evidence
The hold's action timestamp and the `conversation_ended` timestamp are required evidence, so during-call completion can be told apart from after-call recovery (DEC-0055).

## 3. Milestone
**The critical-error milestone is accepted and closed**: DES-CRITERR v1.4.0, P01-CE v1.4.0, and P01-KB-4 pinned for prototype use only.

Coaching design follows, led by the owner and GPT (DEC-0032).
