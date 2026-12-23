---
id: REV-CRIT-RECON
title: Behavior criteria — coverage and reconciliation matrix
status: for independent review
date: 2026-12-23
prepared_by: Claude
compares: Working-session packet (22 IDs) with design/competency-framework.md v1.3.0 (canonical) and design/behavior-criteria.md v1.0.0
---

# Coverage and reconciliation matrix

## 1. Inventory

| Source | DIS | RES | JUD | COM | EXE | RC | Total |
|---|---|---|---|---|---|---|---|
| Original brief (DEC-0001) | 3 | **4** | 4 | 4 | 3 | 5 | **23** |
| Canonical framework after DEC-0033 (v1.0.0 onward) | 3 | **3** | 4 | 4 | 3 | 5 | **22** |
| Working-session packet | 3 | 3 | 4 | 4 | 3 | 5 | 22 |
| DES-CRIT v1.0.0 | 3 | 3 | 4 | 4 | 3 | 5 | 22 |

**Finding:** the "23" was a **counting error**. No behavior was omitted. DEC-0033 §4 reduced Resourcefulness from four behaviors to three, folding the old "identifies when specialist expertise is needed" into RES-01 (recognizing the need) and RES-02 (consulting). Claude's `430deab` commit message and summary kept the pre-revision count, and it carried into DEC-0038 §4. The correction is recorded in DEC-0041 §3. Every canonical ID has approved criteria, and the packet has no ID that isn't canonical.

## 2. Behavior-by-behavior matrix

Column key:
- **Title:** ✓ means the packet title matches the canonical title.
- **P / D / Pa / M:** purpose, and criteria for Demonstrated, Partially demonstrated and Missed opportunity.
- **Cons.:** assessment considerations.
- **Ex.:** examples.
- **Asp./Q:** aspects or quality criteria.
- **NA/IE:** handling of *Not applicable* and *Insufficient evidence*. "Inh." means inherited from the universal definitions; "+" means the behavior adds its own guidance.

| ID | Title | P | D | Pa | M | Cons. | Ex. | Asp./Q | NA/IE | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| DIS-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | Inh. | Volunteered information; repetition counts under COM-01 |
| DIS-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | Separated from identity verification (JUD-03/EXE-01) |
| DIS-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (revised, DEC-0043) | — | Inh. | Final revised version kept. Consent and control added (DEC-0043) |
| RES-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | Inh. + IE (habitual vs purposeful) | Audit A-1 |
| RES-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. + IE (routine navigation) | |
| RES-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (P01) | — | Inh. | Audit A-2 |
| JUD-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (P01) | — | Inh. | Approved DEC-0042 addition in the example. Audit A-4 |
| JUD-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | |
| JUD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 3 aspects (DEC-0037) | Inh. | Audit A-3 |
| JUD-04 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (P01) | — | Inh. | Audit A-2 |
| COM-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 2 aspects (**newly defined**, DEC-0041) | Inh. | Audit A-7 |
| COM-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | |
| COM-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | Premature assurances (DEC-0037). Audit A-3, A-4 |
| COM-04 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | Audit A-4 |
| EXE-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | Downstream attribution (DEC-0039) |
| EXE-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Quality criteria (not aspects) | Inh. | |
| EXE-03 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | |
| RC-01 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | Inh. | |
| RC-02 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (+ boundary illustrations) | — | Inh. | Final revised version kept. Boundary added (DEC-0043); P-1 rejected |
| RC-03 | **Abbreviated in packet** | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | Inh. | Canonical title and scope kept, as the packet instructs |
| RC-04 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | Inh. | |
| RC-05 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | **+ interruption guidance** (DEC-0043) | Avoids double penalties with RC-01 to RC-04 |

**Coverage result:** 22 of 22 canonical behaviors have every required element. No missing approvals.

**Wording (DES-CRIT v1.2.0):** every behavior section is the packet text verbatim, under canonical headings. 66 of 66 classification criteria are identical. Every other difference is a marked approved addition (DEC-0041, DEC-0042, DEC-0043). See audit §5.
