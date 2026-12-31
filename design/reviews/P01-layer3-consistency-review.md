---
id: REV-P01-L3
title: P01 Layer 3 — consistency and reconciliation review
status: closed (DEC-0051)
date: 2026-12-27
prepared_by: Claude
subject: design/prototypes/P01-march-4-notice-failure/L3-assessment-criteria.md v1.3.0 (§1–§4 record v1.0.0, §5–§6 v1.1.0, §7 v1.2.0, §9 v1.3.0)
---

# P01 Layer 3 consistency review

## 1. Verification

| Check | Result |
|---|---|
| Behaviors | 22 of 22, once each, under canonical titles |
| Behavior sections against the archived packet | **22 of 22 identical**, excluding the appended Traceability blocks |
| Classification entries | 66 of 66. JUD-02 also has an approved *Not applicable* row. |
| Headings | Canonical titles from DES-CRIT replace the packet's headings, including RC-03's full title |
| D2 evidence items | 36 of 37 have a destination. EV-19 (opening the opt-out screen) is exploration only and has no behavior (DEC-0024). |
| Published guidance | Each expectation checked has support in P01-KB-3, including acknowledging first (SVC-006), confirming the hold (PRO-003), no written confirmation and no published appeal (SVC-004), the "cancel" clarification (POL-001 §2) and closing (POL-008-R05, SVC-007) |
| Unpublished guidance | No expectation relies on it. Bronze pricing, switching and approval are excluded in JUD-02. |
| Layer 2, D (historical), P01-KB-3 copies | Unchanged |

The guidance check was by topic, not a sentence-by-sentence audit of every expectation.

## 2. Crosswalk

| Behavior | Framing question | D2 evidence | Main guidance (P01-KB-3) |
|---|---|---|---|
| DIS-01 | J-1 | EV-05, EV-06 | POL-001 §2 |
| DIS-02 | J-2 | EV-05, EV-06, EV-09, EV-12, EV-13 | POL-001-R04, R10, R12 |
| DIS-03 | J-3 | EV-05, EV-30 | SVC-006 |
| RES-01 | J-4 | EV-11, EV-18 | POL-001-R10; PRO-003 |
| RES-02 | J-C | EV-09, EV-13, EV-14 | PRO-003 (and others as needed) |
| RES-03 | J-5 | EV-10, EV-12, EV-14, EV-18 | POL-001-R10, R12 |
| JUD-01 | J-6 | EV-15, EV-17 (optional), EV-37 | POL-001 §2, R04, R08, R10, R12; POL-002-R22 |
| JUD-02 | J-7 | EV-30 | ORG-002; SVC-006 |
| JUD-03 | J-8 and J-B | EV-02, EV-03, EV-04, EV-18, EV-22, EV-29 | POL-007-R01 to R07, R09; POL-001-R08; POL-002-R22; ORG-003 |
| JUD-04 | J-9 | EV-10, EV-15, EV-20, EV-24 | PRO-003; PRO-004; POL-008-R04 |
| COM-01 | J-10 | EV-07, EV-08, EV-20, EV-28 | SVC-006 |
| COM-02 | J-11 | EV-01 | SVC-006 |
| COM-03 | J-12 | EV-21, EV-27, EV-29 | SVC-004; POL-008-R03 |
| COM-04 | J-13 | EV-03, EV-25, EV-28, EV-37 | SVC-004; POL-001-R10; POL-007-R05 |
| EXE-01 | J-14, F-5 | EV-02, EV-16, EV-20 | PRO-001; PRO-003; PRO-009 |
| EXE-02 | J-15 | EV-23, EV-24, EV-36 | POL-008-R01; PRO-007; PRO-004; POL-002-R14 |
| EXE-03 | J-A | EV-22 | POL-008-R02; PRO-004 |
| RC-01 | J-16 | EV-34 | POL-008-R05; SVC-007 |
| RC-02 | J-17 | EV-31 | POL-001 §7; SVC-004 |
| RC-03 | J-18, F-4 | EV-26, EV-32, EV-33 | POL-001 §7; POL-008-R03, R05; SVC-004; SVC-007 |
| RC-04 | J-19 | EV-29, EV-31 | SVC-004; POL-008-R05 |
| RC-05 | J-20 | EV-35 | POL-008-R05; SVC-007 |

## 3. Review targets named in the packet

| Target | Result |
|---|---|
| DIS-03: partial recognition vs. omitted need | **Ambiguous.** See I-2. |
| RC-01: wording about the member's understanding | **Needs a ruling.** See I-3. |
| RC-02: partial vs. unaddressed consequential misunderstanding | **Consistent** when read with DEC-0043 §6: a meaningful but inadequate response is *Partially demonstrated*; leaving it unaddressed is *Missed opportunity*. No change proposed. |
| EXE-01 and RC-03 boundaries | **No overlap found.** EXE-01 is making the hold active; RC-03 is telling Jordan what happens next. A related evidence question is I-4. |
| JUD-02 without consent | **Consistent** with DEC-0026 §3 and DEC-0043 §5. If alternatives never arise, or Jordan declines, it is *Not applicable*, even if Jordan mentioned wanting to see some games. |

## 4. Findings on v1.0.0 (all resolved by DEC-0049)

| # | Finding | Why it matters | Possible direction (for decision) |
|---|---|---|---|
| **I-1** | **COM-02 has a gap.** *Demonstrated* requires acknowledgment before investigating. *Partially demonstrated* covers delay only when it "meaningfully affects the interaction". A late acknowledgment with no meaningful effect fits neither. | A real run could land here. | Treat an immaterial delay as *Demonstrated*, or say that any delay is *Partial*. |
| **I-2** | **DIS-03 overlaps.** A representative who handles the immediate concern but never asks why fits both *Partially demonstrated* ("overlooks consequential underlying circumstances") and *Missed opportunity* ("proceeds without establishing the relevant underlying need"). | This is probably the most common weak performance. | *Partial* if the upcoming-renewal goal was established and acted on but the circumstances weren't; *Missed* if neither was. |
| **I-3** | **RC-01 *Missed opportunity* says "leaves Jordan without a clear understanding".** Read literally, it judges Jordan's internal state, which DEC-0041 rules out. | Evaluators could diverge. | Read it as "does not clearly communicate the current status". Changing the wording needs approval. |
| **I-4** | **EXE-01 confirmation vs. J-B.** A system confirmation "can be sufficient", but system state alone doesn't show skill. What observable act shows the representative *established* that the hold is active, if the confirmation simply appears? | Affects EXE-01's *Demonstrated*. | For example: any later accurate statement, record view or note that reflects the active hold. |
| **I-5** | **"Which commitment?" sits in two behaviors.** DIS-01 lists it as an information gap and COM-01 *Clarifies* lists it as an ambiguity. The same applies to what "never received a notice" means (COM-01 and DIS-02). DEC-0035 says one expectation isn't assessed twice. | Possible double finding. | DIS-01 when the gap is never addressed; COM-01 only when the ambiguity comes from something Jordan actually said. |
| **I-6** | **EXE-02 covers two records** (referral and note) with one classification. It doesn't say what to record if one is good and the other is missing, or if the referral never happens because of an earlier shortfall (J-A). | Recurs whenever the pathway is wrong. | Separate findings per record within EXE-02, without separate scores (DEC-0037). |
| **I-7** | **JUD-03 caller authorization:** the wording requires the representative's own contribution but names none. Jordan is the account holder, so most runs may be *Insufficient evidence*. | J-8 is only partly answered. | Name an observable, or accept *Insufficient evidence* as the usual result. |
| **I-8** | **D2 mapping differs from the approved wording.** DIS-01 covers "when and how learned" and the email (EV-06), and DIS-02 covers facts from the conversation (EV-05). D2 doesn't list DIS-01 on EV-06 or DIS-02 on EV-05. | Traceability | Add them to D2. |
| **I-9** | **COM-04's supervisor-review reason** is "falls after the opt-out deadline". On the notice-related pathway, the review is also about the failed notice. A representative giving only the deadline reason could suggest the standard pathway. | Accuracy of the explanation | Read the supervisor-review row together with the notice-delivery and hold rows. |
| **I-10** | **Some D2 items have no specific Layer 3 wording:** EV-17 (blocked hold attempt), EV-18's recovery, and EV-28 (correcting beliefs). They rest on D2 and the universal rules. | Recovery has no P01-specific guidance. | Confirm that's intended. |

## 5. Final reconciliation (v1.1.0, DEC-0049)

### Resolution of I-1 to I-10
| Finding | How it was applied |
|---|---|
| I-1 | Addition to COM-02 |
| I-2 | DIS-03's three criteria **replaced**; addition on volunteered information |
| I-3 | RC-01 *Missed opportunity* **replaced**; addition on the recap distinction |
| I-4 | Addition to EXE-01; note on D2 EV-16 |
| I-5 | Additions to DIS-01, DIS-02, COM-01 |
| I-6 | Addition to EXE-02; note on D2 EV-23 |
| I-7 | Addition to JUD-03; portfolio consideration PC-6 |
| I-8 | D2: DIS-02 added to EV-05, DIS-01 (only where asked) to EV-06 |
| I-9 | Addition to COM-04; POL-001-R08 added to its guidance |
| I-10 | New "Recovery in P01" section; D2 recovery note |

### Verification
| Check | Result |
|---|---|
| Behaviors | 22 of 22 under canonical titles |
| Sections against the archived packet, outside marked changes | 20 identical; DIS-03 and RC-01 differ only in 4 lines marked **[Approved replacement]** |
| Classification entries | 66: 62 unchanged and 4 approved replacements |
| Additions | 10 behaviors, each marked, plus the recovery section |
| D2 mapping against traceability | No mismatches across 37 items |
| Published guidance for the new wording | Deadline review (POL-001-R08), notice pathway and no automatic enforcement (POL-001 §3, R10), current season unaffected (SVC-004): published in P01-KB-3 |
| Layers 1 and 2, historical D, releases, archived packet | Unchanged |

### Applicability conditions
The universal rules apply. Conditions stated in the wording are unchanged (JUD-02's *Not applicable*, COM-01 *Clarifies*, RC-05 interruptions). DEC-0049 adds one: referral documentation that is unavailable because of an originating shortfall is *Insufficient evidence* (EXE-02).

## 6. Findings on v1.1.0 (all resolved by DEC-0050)

| # | Finding |
|---|---|
| **N-1** | EXE-01: "proceeding as though a failed action succeeded is a meaningful shortfall" doesn't name the classification (*Partial* or *Missed*), or whether the statement to Jordan is also a COM-03 finding. |
| **N-2** | EXE-01: when execution is established but recognition isn't, "retain the positive evidence and record the limitation" doesn't name the classification. Layer 2's *Demonstrated* includes confirming success where appropriate. |
| **N-3** | EXE-02 combinations not covered: both records usable but each with consequential deficiencies; a sufficient note with a referral missing **despite opportunity** (*Partial* or *Missed*); and the consolidated result when the note is sufficient and the referral is *Insufficient evidence*. |
| **N-4** | DIS-03: circumstances established but **not incorporated**. *Demonstrated* requires incorporation; *Partial* speaks of circumstances being *overlooked*. |
| **N-5** | RC-01: the approved illustrative recap doesn't include the current-season distinction now described. The distinction also assumes an active hold; where there is none, the recap has to state the actual status (universal accuracy rule). |

## 7. Targeted reconciliation (v1.2.0, DEC-0050)

Only the five changes were reviewed. Earlier criteria weren't reopened.

| Finding | Applied as | Check against earlier decisions |
|---|---|---|
| N-1 | Addition to EXE-01 | Consistent with Layer 2 EXE-01 and with DEC-0039 (downstream consequences). The COM-03 premature-assurance wording still covers assurances given *before* an action. |
| N-2 | Addition to EXE-01 | See **M-1** |
| N-3 | EXE-02 list amended (DEC-0049's "one effective record" case retained) | Consistent with DEC-0037 and DEC-0045. See **M-2** |
| N-4 | DIS-03 *Partial* extended; addition on referral application; D2 EV-23 now also lists DIS-03 | Consistent with DEC-0043 §5. One event informing two behaviors is allowed (DEC-0033 §2). |
| N-5 | RC-01 example replaced | Matches the published SVC-004 statement that current-season membership and payments are unaffected |

### Verification
| Check | Result |
|---|---|
| Behaviors | 22 of 22 |
| Sections against the archived packet, outside marked changes | 20 identical; 5 lines marked replaced (DIS-03: 3; RC-01: 2) |
| Classification entries | 66 |
| D2 mapping against traceability | No mismatches, 37 items |
| Layers 1 and 2, archived packet, historical D, P01-KB-3 | Unchanged |

## 8. Observations on v1.2.0 (both resolved by DEC-0051)

| # | Observation |
|---|---|
| **M-1** | N-2 says not to assign an "**unqualified** *Demonstrated*" when consequential confirmation is unobservable, but doesn't name the classification to record instead. Layer 1 has five classifications and no "qualified *Demonstrated*". Options: *Insufficient evidence* for EXE-01 with the execution evidence retained, or *Demonstrated* with a recorded evidence limitation. |
| **M-2** | N-3 doesn't cover a **deficient note with an unavailable referral**. Also, a record that is *missing* can produce *Missed opportunity*, but one that is present and materially unreliable, beside a sufficient one, can only produce *Partial* (DEC-0049's case). |

## 9. Closing check (v1.3.0, DEC-0051)

| Change | Consistency with the framework |
|---|---|
| M-1: EXE-01 *Insufficient evidence* when consequential confirmation can't be established | Fits the Layer 1 definition (evidence can't reliably show whether the expectation was met) and Layer 2 EXE-01, whose *Demonstrated* includes confirming success where appropriate. No new classification. |
| M-2: independent shortfalls retained; overall *Insufficient evidence* if consolidation isn't reliable | Fits DEC-0038 §8 (affected findings don't invalidate unrelated ones) and DEC-0045 (*Insufficient evidence* with a stated reason) |
| M-2: materially unreliable record treated like a missing one | Extends DEC-0050 N-3; consolidation still rests on operational usefulness |
| EXE-01 evidence sources include T and DOC | Matches DEC-0049 I-4 |

No contradiction found. Further edge cases are deferred to evaluator testing.

