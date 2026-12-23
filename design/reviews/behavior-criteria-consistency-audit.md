---
id: REV-CRIT-AUDIT
title: Behavior criteria — consistency audit report
status: all findings closed (DEC-0042, DEC-0043); for final independent review
date: 2026-12-23
prepared_by: Claude
subject: design/behavior-criteria.md v1.0.0 (DES-CRIT)
---

# Consistency audit report

**Scope:** an audit of the documented criteria against the framework (DES-ASMF), the competency framework, earlier decisions, and the policy and service documents.
- **Substantive findings (A-n)** are raised for owner review. **None were resolved in the documentation.**
- **Editorial changes (E-n)** were made while documenting, and they keep the original meaning.
- **Proposals (P-n)** were *not* added to the criteria.

## 1. Alignment with the framework

| Framework area | Result |
|---|---|
| Observable evidence for behaviors about thinking (DEC-0036) | **Aligned.** DIS-03, RES-01, JUD-02 and RC-02 each name their observable signs, and none require narration. |
| Applicability and opportunity (DEC-0011, DEC-0033 §5, DEC-0038 §3) | **Aligned.** "Despite an applicable/meaningful/reasonable opportunity" appears in every Missed criterion. |
| Task fulfillment vs. demonstration (DEC-0035) | **Aligned.** EXE-01, EXE-03 and JUD-04 state it. DIS-01/02 cover volunteered information. |
| Error recognition and recovery (DEC-0038 §5, DEC-0039) | **Aligned.** EXE-01, JUD-03 and COM-03 refer to the recovery framework. |
| Assistance and independence (DEC-0038 §6) | **Aligned.** RES-02 (consultation isn't dependence), JUD-03 (escalation), JUD-04 (correct outcome ≠ independent judgment). |
| Evidence authority and limits (DEC-0039) | **Aligned.** EXE-01 uses the system log and final state. RC-02 and the new principle cover what the representative could reasonably know. |
| Critical errors (DEC-0038 §9) | **Aligned.** These stay a separate dimension (JUD-03, COM-03, EXE-02). Overlaps are noted in A-3 and A-4. |
| Downstream attribution (DEC-0039) | **Partly aligned.** EXE-01 states it. **See A-2.** The examples attach the same wrong-pathway event to RES-03, JUD-01 and JUD-04. |
| Repeated opportunities (DEC-0038 §7) | **Aligned.** Nothing in the criteria conflicts. DIS-01 and COM-01 treat repetition in context. |
| Distinct vs. redundant findings (DEC-0033 §2, DEC-0037) | **Partly aligned. See A-1, A-3, A-4.** Some Missed criteria share a triggering event across behaviors without saying which one is originating. |
| Scripts and rigidity | **Aligned.** Every behavior disclaims scripts, counts and fixed order. The examples are labeled as illustrations. |
| Classification terms | **Consistent.** All 22 use the five universal terms, and none add a level. |
| Alignment with policy and service documents | **Aligned.** POL-008-R01/R05, SVC-004, SVC-007, POL-007 and DEC-0026 §3 are consistent. A-5 is a possible tension with SVC-006. |

## 2. Substantive findings (owner review)

**A-1. "Unsupported assumption" could be penalized three times.** *Resolved by DEC-0042 (earliest shortfall the evidence supports).*
- The Missed criteria for **DIS-01** ("relies on unsupported assumptions"), **DIS-02** ("proceeds on materially unsupported assumptions") and **RES-01** ("proceeds on unsupported assumptions despite a reasonably identifiable information gap") can all be triggered by the same action.
- DEC-0039 requires identifying the *originating* shortfall, but the criteria don't say which behavior is the origin.
- *Possible rule:* information obtainable by asking → DIS-01; facts available but not established → DIS-02; a gap that needed investigation beyond the conversation → RES-01.
- *Decision needed.*

**A-2. Which behavior is originating when the pathway is wrong?** *Resolved by DEC-0042. The owner refined the proposal from "earliest broken link" to "earliest shortfall the evidence supports", and made it a universal principle, not a hierarchy.*
- DEC-0039's example names **JUD-04** as the originating shortfall when a learner takes the wrong pathway.
- The criteria's examples attach the same P01 event to **RES-03** (the bounced finding not used), **JUD-01** (the notice-related exception overlooked) and **JUD-04** (the wrong course chosen).
- *Possible rule:* attribute to the earliest observable link that broke:
  - didn't access the notice history → RES-02, or RES-01 where recognizing the gap is observable
  - accessed it but didn't apply it → RES-03
  - applied the fact but misread the policy → JUD-01
  - correct facts and policy, but chose wrongly → JUD-04

  This would generalize DEC-0039's example rather than fix the origin at JUD-04.
- *Decision needed. This affects P01 criteria directly.*

**A-3. Promising an outcome that isn't the learner's to give.** *Resolved by DEC-0043 §3: JUD-03 only when an authority shortfall is evidenced; otherwise COM-03.*
- The JUD-03 example ("improperly promises that an exception will be approved") and the COM-03 example ("Your cancellation should be approved") describe the same kind of statement. It may also be a critical-error candidate (an unauthorized commitment).
- Shared evidence for distinct expectations is allowed (DEC-0033 §2). But under DEC-0036 a statement often can't show whether the learner *believed* they had the authority (JUD-03) or just set an unsupported expectation (COM-03).
- *Decision needed:* a default attribution, and how it consolidates with a possible critical error.

**A-4. Inaccurate information falls under several behaviors.** *Resolved by DEC-0043 §4: attribute by the evidenced cause; if the cause is unclear, assess the communication shortfall.*
- **COM-04** Missed includes "materially inaccurate or misleading information". This overlaps **JUD-01** (misreading policy), **COM-03** (inaccurate expectations) and the critical-error category "material misinformation".
- *Possible rule:* when the inaccuracy comes from misreading policy → JUD-01 is originating; an inaccurate expectation about an outcome → COM-03; COM-04 only where the content was right but the explanation itself misled.
- *Decision needed.*

**A-5. Does the DIS-03 example conflict with the service guidance?** *Resolved by DEC-0043 §5: example revised; consent kept; alternatives must not delay a request the member is entitled to make.*
- The DIS-03 example has the representative "investigat[ing] smaller packages rather than immediately initiating cancellation".
- SVC-006 says: "Never use alternatives to talk a member out of a decision they've made, or to delay a request they're entitled to make." DEC-0026 §3 requires consent before alternatives are presented.
- Investigating options internally doesn't conflict with either. Delaying the requested action might.
- *Owner confirmation needed:* the example assumes the member is open, and investigating must not delay or replace a request the member is entitled to make. The example's wording is the approved wording. See P-3.

**A-6. RC-02's Partially and Missed overlap.** *Resolved by DEC-0043 §6, with illustrations.*
- *Partially demonstrated* is "attempts … but inadequately responds to observable signs of confusion". *Missed* is "leaves an observable, consequential misunderstanding unaddressed".
- An attempt that leaves a *consequential* misunderstanding unaddressed fits both.
- *Possible rule:* a consequential misunderstanding left unaddressed → Missed, whether or not there was an attempt. Inadequate handling of a non-consequential one → Partially demonstrated.
- *Decision needed.*

**A-7. COM-01 aspects are now formally defined.** *Confirmed (DEC-0043 §9).*
- The packet treats Clarifies and Responds as formal aspects (DEC-0037 style). DEC-0037 had said only JUD-03's aspects were defined, and DEC-0035 had described COM-01 as "assessed through" them.
- DEC-0041 records this as approved. *Owner confirmation.*

**A-8. How far does the reasonably-available-information principle reach?** *Confirmed (DEC-0043 §9). Critical-error triggers must state knowledge, opportunity and control.*
- It governs *behavioral* classifications.
- **Task fulfillment** records outcomes whatever the representative knew. For example, a requirement can be *Not fulfilled* even when the cause couldn't have been known.
- For **critical errors**, whether a violation counts when the representative couldn't reasonably know (for example, a fraudulent caller passing verification) belongs in each rule's trigger conditions (DEC-0038 §9).
- *Owner confirmation* of this reading.

**A-9. The behavior count (erratum).** *Accepted (DEC-0043 §9).* Recorded in DEC-0041 §3, with an erratum note on DEC-0038. *For acknowledgment.*

## 3. Editorial changes: reverted after review

On owner and GPT review, **DES-CRIT v1.1.0 restores the packet's exact wording throughout**: purposes, the 66 classification criteria, considerations, examples, approval notes and the §2 conventions. A script check confirms every behavior section matches the packet except where an approved addition is marked.

| # | Original change | Status |
|---|---|---|
| E-1 | Canonical titles used for headings, including RC-03's full title | **Kept** (owner instruction) |
| E-2 | Cross-references to decisions added inside behavior text, including the DIS-03 consent sentence | **Removed.** The DIS-03 consent sentence is now proposal P-3. |
| E-3 | "(P01 illustration)" labels | **Removed.** The packet's own wording ("In P01, …") stands. |
| E-4 | "Insufficient evidence:" labels on RES-01 and RES-02 | **Removed** |
| E-5 | Formatting and condensing of considerations and approval notes | **Removed.** Verbatim. |
| E-6 | OQ-070 and "full correction" recommendation not re-recorded | Packet text kept verbatim, with a note that DEC-0040 later decided it |
| E-7 | Pointers to audit findings in the JUD-01 and JUD-03 examples | **Removed.** JUD-01 carries the approved DEC-0042 addition instead. |
| E-8 | Classification criteria restored (v1.0.1) | Superseded by the full restoration in v1.1.0 |

**Approved additions kept, each marked [Approved addition]:**
- the DEC-0041 aspects and quality criteria
- the DEC-0041 reasonably-available-information principle
- the DEC-0042 attribution principle, in the conventions
- the DEC-0042 sentence in the JUD-01 example

## 4. Proposed clarifications (not added)

- *All proposals closed (DEC-0043): P-1 rejected as written (§7); P-2 accepted with refinement (§8); P-3 accepted (§5).*
- **P-1 (RC-02):** *Insufficient evidence* applies where whether the member understood can't be determined from what the representative could observe.
- **P-3 (DIS-03):** add "Presenting an alternative requires the member's openness or consent (DEC-0026 §3)." This restates an approved rule. It was removed from the criteria pending owner decision. Related to A-5.
- **P-2 (RC-05):** when the member disconnects or a technical failure ends the interaction, classify RC-05 as *Not applicable* (no opportunity) or *Insufficient evidence* (an interrupted ending), rather than leaving it unstated.

## 5. Final verification (DES-CRIT v1.2.0, against the packet)

| Check | Result |
|---|---|
| Behaviors | 22 of 22 present, under canonical titles |
| Classification criteria | **66 of 66 identical** to the packet |
| Purposes, considerations, examples | Identical to the packet, except the marked approved additions below |
| Packet lines replaced | 2, both by approved decisions: the DIS-03 "applied understanding" example (DEC-0043 §5) and the JUD-01 example, which is extended (DEC-0042) |
| Packet lines added | All marked **[Approved addition]**: DIS-03 (consent and control); JUD-01 (inaccuracy cause); JUD-03 (unauthorized promises, with 3 illustrations); JUD-04 (undetermined origin); COM-03 and COM-04 (attribution); RC-02 (boundary, with 3 illustrations); RC-05 (interruptions); the conventions section (DEC-0041, DEC-0042, DEC-0043) |
| Unmarked differences | **None** |

## 6. Targeted dependency and consistency review (DEC-0043)

| Area | Result |
|---|---|
| DEC-0042 vs. OQ-077 | Consistent. DEC-0042 covers how to attribute shortfalls when evidence identifies the origin. DEC-0043 §2 covers what to record when it doesn't. |
| DIS-03 vs. SVC-006 and DEC-0026 §3 | **Now consistent.** The example requires consent, and alternatives may not delay a request the member is entitled to make. |
| P01 D2 EV-29 | Updated. JUD-03 [representative authority] applies only when an authority shortfall is evidenced. EV-15's JUD-04 matches DEC-0043 §2. |
| Behavior map critical-error candidates ("promising an unauthorized outcome") | Unchanged. They stay *candidates*, and the behavioral finding is COM-03 unless an authority shortfall is evidenced. |
| DES-ASMF §9 critical-error rule fields | Trigger-condition field now requires knowledge, opportunity and control (A-8). |
| RC-05 interruptions vs. DEC-0038 §3 (absence of evidence is not a shortfall) | Consistent |
| Employee-facing resources (SVC-004, SVC-006, SVC-007, POL-008) | No change needed |
| Historical P01 baseline | Unchanged |

**Remaining discrepancies: none.**
