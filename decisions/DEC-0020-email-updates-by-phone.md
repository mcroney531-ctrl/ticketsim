---
id: DEC-0020
title: Verified account holders may update their email address through a representative
status: accepted
date: 2026-12-15
decided_by: Project owner (with GPT)
category: business rule
partially_resolves: [OQ-048]
affects: [POL-007, PRO-009, SVC-006, P01]
---

# DEC-0020: Email updates by phone

**Category:** business rule.

## Decision
A verified account holder may update their email address through a representative. Requirements:
- Verification uses a contact method that is already registered.
- The member explicitly authorizes the change.
- The representative confirms the new address with the member.
- The system records the change and sends a confirmation to the new address.

Further rules:
- An email update does **not** retroactively make an earlier renewal notice count as successfully delivered, and it does **not** remove an existing billing hold.
- Representatives should deal with outdated contact information where it is relevant. Completing the update is not required if the member declines.
- This approval covers **email address updates only**. Changes to registered *verification methods* are a separate security decision (OQ-055).
