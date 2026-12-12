---
id: DES-EVID
title: Evidence vocabulary
status: draft
version: 0.1.0
---

# Evidence vocabulary

This document defines the kinds of evidence an evaluation can draw on. The codes are used in the behavior map. Evaluation criteria are preliminary until the policies, procedures and observable behaviors exist (DEC-0008).

## Principles

1. **Keep observed and inferred separate.** An *observed* event is recorded directly: something said, a search, a transaction. An *inferred* judgment is drawn from evidence: the learner understood the policy, the learner considered alternatives. Every inferred judgment must cite the observed events it relies on.
2. **Opening a resource shows access, not application** (DEC-0005). Application shows up in what the learner then says or does.
3. **Not opening a resource is not a weakness by itself** (DEC-0005). If the learner's statements and actions are correct, resourcefulness was not required.
4. **Attempted and completed actions both count** (DEC-0006). An attempt the system blocked can show a judgment error, as in the hybrid enforcement category.
5. **A gap in the evidence is not poor performance** (DEC-0005, DEC-0007). Transcription failures and missing recordings lead to *Insufficient evidence*.
6. **Everything goes on one timeline.** Because voice is the primary modality and conversation runs alongside system use (DEC-0007), every event needs a timestamp on a single session timeline. Questions about order depend on this, for example "did they verify before disclosing?".

## Evidence types

| Code | Evidence | Observed content | Typical use | Limits |
|---|---|---|---|---|
| **T** | Conversation | Timestamped transcript of what the learner and the member said | Discovery, communication, commitments made, accuracy of what was told to the member | Transcription errors; meaning drawn from it needs an AI judgment |
| **KB-S** | Resource search | Search terms and results | Recognizing knowledge gaps | Searching does not mean the learner applied what they found |
| **KB-A** | Resource access | Documents and sections opened, with times | Locating the right resource | Shows access only |
| **KB-X** | Resource application (inferred) | Links between a rule the learner accessed and their later statements or actions | Applying a resource | Inferred; must cite T, SYS or DOC |
| **SYS-V** | Account investigation | Records and screens viewed | Verifying information, investigating | Viewing is not interpreting |
| **SYS-A** | Attempted transaction | Actions attempted, including ones the system blocked | Hybrid enforcement: judgment shown through attempts | Depends on what counts as an attempt (OQ-022) |
| **SYS-C** | Completed transaction | Actions executed and their parameters | Execution | — |
| **DOC** | Documentation | Text of interaction notes | Execution (documentation) | Quality judgment needs AI |
| **SPC** | Specialist consultation | Content of the request and the response | Resourcefulness (knowing when to consult) | Mechanism undecided (OQ-020) |
| **REF** | Escalation submission | States the need, findings, unresolved issues and decision requested | Judgment, execution (DEC-0004) | — |
| **END** | Final account state | Simulated account state at session end, compared with the valid end states | Execution, critical errors | Several valid end states may exist |
| **X** | Cross-source (inferred) | Comparison of what was said (T) with what was done (SYS, DOC, REF) | Accuracy, promises vs. actions | Inferred |
