---
id: DEC-0004
title: Escalation is a valid interaction endpoint; downstream case resolution is not simulated
status: accepted
date: 2026-12-12
decided_by: Project owner
resolves: [OQ-014]
---

# DEC-0004 — Escalation endpoint

## Decision

- The simulation assesses how the representative handles the **member interaction**. It does not assess the full lifecycle of a service case.
- When supervisor or director approval is required, a successful interaction can end with appropriate investigation, documentation, escalation and closing communication with the member. The approval decision and case resolution that follow are **not** simulated.
- The learner communicates next steps, responsibilities and expected timelines **without promising an unauthorized outcome**.
- **Specialist consultation is different from escalation for approval.** In-session access to specialist information may be appropriate when it lets the representative continue resolving the inquiry.
- **The initial experience has no supervisor AI agents and no downstream case-resolution workflow.**

## Consequences

**Instructional**
- For approval-based scenarios, assessment ends at closure. The evidence is the investigation, the referral content, the documentation and what the learner tells the member.
- "Promising or implying an unauthorized outcome" is a candidate critical error.
- Behaviors in Resolution & Closure that involve timelines need organizational sources. Documents therefore have to specify the review timeframes representatives communicate (see OQ-019).

**Architectural**
- The **escalation or referral submission is a primary evidence artifact.** It records the member's need, the findings, the unresolved issues and the requested decision. It must be captured as structured or semi-structured content, not just a button click.
- Approval-based scenarios don't need simulated approvers, case queues or follow-up states. This greatly reduces scope.
- A mechanism for in-session specialist information is still needed. Its form is open (OQ-020).
