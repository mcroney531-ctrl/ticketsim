---
id: DEC-0032
title: Product roadmap sequence after P01; instructional design led by the owner and GPT
status: accepted
date: 2026-12-18
decided_by: Project owner (with GPT)
category: roadmap and roles
amended_by: [DEC-0057 §16 (worked coaching examples are newly constructed)]
related: [DEC-0018, DEC-0031]
---

# DEC-0032: Roadmap sequence and design leadership

## Sequence
1. Foundational design and P01 validation: **complete**, based on the reported results (DEC-0031). The owner has not independently audited commit 630a575 or the three baseline runs.
2. **Competency coverage analysis:** current milestone.
3. Reusable assessment framework.
4. Learner-facing feedback and coaching experience.
5. P01-specific assessment criteria.
6. Worked coaching examples using existing runs.
7. End-to-end experience design.
8. Technical architecture and implementation.

## Roles
- **The owner and GPT lead** the instructional design: assessment framework, classification criteria, scoring, critical errors, and the coaching experience.
- **Claude** documents, challenges and contributes as a design and technical partner. Claude later implements decisions that have been made. Claude does not draft criteria, scoring, critical-error classifications or coaching specifications unless asked.

## Principles
- One scenario does not need to exercise every competency equally. Coverage is designed across the scenario portfolio.
- Build a reusable assessment framework **before** P01-specific criteria.
- Design the learner-facing coaching experience (what the learner sees and takes away, and how it prepares them for the next interaction) **before** specifying how the AI generates it.
- **Don't expand the remaining policies** until we know what P02 needs to achieve instructionally.
- No additional QA runs are authorized.
