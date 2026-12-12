---
id: DEC-0003
title: Repository structure and collaboration workflow approved
status: accepted
date: 2026-12-12
decided_by: Project owner
---

# DEC-0003 — Repository structure and collaboration workflow

## Decision

The project owner approved the repository structure (README.md) and the working conventions (CONTRIBUTING.md). The owner also approved the collaboration workflow below. The owner noted that further architectural and instructional design refinements will follow; when they arrive, they will be recorded as new decisions.

## Approved workflow (per policy)

1. **Framing.** Claude prepares a short brief covering dependencies, related decisions, open questions and calculation checks.
2. **Drafting.** GPT drafts the rules and service guidance from the instructional design perspective.
3. **Review.** Claude checks the draft against approved documents and the glossary, checks date and calculation logic and authority boundaries, and identifies data implications.
4. **Decision.** The owner resolves the open items. Each significant decision is recorded in `decisions/`.
5. **Authoring.** Claude writes the formal document with `status: proposed`. Once the owner approves it, it is tagged.
6. **Mapping.** The behavior map and the open questions are updated.

## Working principle

Document what has been agreed now. Unresolved specifications appear in documents as visible placeholders that reference `open-questions.md`. Documentation does not wait for every dependency to be resolved.
