---
id: DES-COACHX
title: Learner coaching experience
status: content approved by owner (DEC-0057); documentation pending independent review and owner acceptance
version: 1.0.0
date: 2027-01-02
prepared_by: Claude (documentation)
decisions: [DEC-0001, DEC-0005, DEC-0038, DEC-0057]
related: [design/coaching-framework.md]
---

# Learner coaching experience

**Designer-facing. Instructional design, not interface design.** What the learner goes through after the conversation ends.

**How to read it.** The numbered sections are the **approved wording of DEC-0057, unchanged**, with its section numbers. Blocks marked **Annotation** are Claude's. They separate three kinds of content, based on the approved wording itself:
- **Approved principle:** the rule for any scenario.
- **Working default:** approved as flexible; a starting point that design or testing may adjust.
- **Deferred:** named, but not decided or built.

## The sequence at a glance

> **Annotation.** Steps are from section 8; the last column links each step to a system event or document.

| Step | Section | Linked to |
|---|---|---|
| 1. Conversation ends | 8 | `conversation_ended` (SER-10) |
| 2. After-call work | 8 | POL-008-R06; DEC-0055 |
| 3. Interaction closes | 8 | `interaction_closed` (SER-10) |
| 4. Post-interaction recap | 9 | No findings shown |
| 5. Introduction and optional reflection | 10, 4 | Before findings |
| 6. Feedback and discussion | 10, 11, 12; 5 and 7 | Assessment outputs (crosswalk) |
| 7. Next step and optional commitment | 6 | P01-KB-4 resources |
| 8. Coaching recap | 13 | Persistent |

## 8. Experience sequence

Default sequence:

1. Conversation ends.
2. Learner completes after-call work.
3. Interaction closes.
4. Post-interaction recap.
5. Coaching introduction and optional reflection.
6. Personalized feedback and discussion.
7. Actionable next step and optional commitment.
8. Personalized coaching recap.

Do not reveal findings during independent after-call work.

Future guided practice may permit deliberate instructional intervention.

> **Annotation.** *Working default:* The eight-step order ("Default sequence"). *Deferred:* Instructional intervention during guided practice ("Future guided practice may…"). Everything else in this section is an approved principle.

## 9. Post-interaction recap

Create a neutral transition between performance and coaching.

Include:
- Clear confirmation of interaction completion.
- Factual interaction summary.
- Relevant completed actions.
- Neutral, dynamically selected coaching discussion topics.
- Preview of the initial reflection prompt.
- Reassurance about the developmental purpose of coaching, particularly for new learners.

Do not reveal classifications, assessment conclusions or scores.

Give learners time to collect their thoughts without a countdown or required response.

The purpose is to reduce apprehension and impression management while supporting meaningful reflection.

> **Annotation.** *Deferred:* How discussion topics are "dynamically selected". Everything else in this section is an approved principle.

## 10. Coaching introduction and flow

Introduce the coach as a development partner.

Explain that the coach reviewed the interaction and is interested in the learner's perspective.

Offer reflection or direct progression to feedback.

Shorten introductory language on subsequent visits.

Use the following flexible conversational structure:

- Reflect
- Reinforce
- Explore
- Apply
- Commit

Do not enforce a rigid sequence. Respond naturally to the learner's concerns and interests.

> **Annotation.** *Working default:* The five-part structure ("flexible conversational structure"). Everything else in this section is an approved principle.

## 11. Interaction modalities

Use hybrid conversational and visual coaching.

Support voice and text, including switching between them.

Use visual evidence where beneficial, including relevant conversation excerpts, CRM actions, timestamps and resources.

Consider contextual suggested prompts:
- Show me where that happened.
- Why does that matter?
- What could I have said differently?
- Can we practice that?
- Show me the relevant resource.
- Let's move on.

Preserve free-form conversation.

> **Annotation.** *Working default:* The suggested prompts ("Consider…"). *Deferred:* How voice, text and visual evidence are delivered. Everything else in this section is an approved principle.

## 12. Targeted rehearsal

Allow optional, on-demand rehearsal of specific moments within coaching.

The coach may temporarily role-play the member, provide an example, allow a retry and deliver targeted feedback.

Clearly distinguish role-playing from coaching.

Maintain consistency with the established account facts and organizational guidance.

Rehearsal does not alter the original assessment.

Assisted rehearsal and independent application are distinct forms of evidence.

> **Annotation.** *Deferred:* How role-play is delivered. Everything else in this section is an approved principle.

## 13. Personalized coaching recap

Provide a persistent, revisitable summary containing, where applicable:

- Meaningful strengths.
- Primary development priority.
- Why it matters.
- Critical findings, recovery and outstanding concerns.
- Personalized practice commitment.
- Relevant resources.
- Strategies developed during coaching.
- Behaviors rehearsed.
- Recommended next practice opportunity.

Reflect the actual coaching conversation.

> **Annotation.** *Deferred:* How the recap is stored. Everything else in this section is an approved principle.

## 14. Completion

Coaching is complete when:
- Prioritized feedback has been presented.
- Required critical-error engagement has occurred.
- An actionable next step has been established.
- The personalized recap is available.

Initial reflection, extended discussion, targeted rehearsal and personalized commitments remain optional.

Allow pause and resume.

Distinguish:
- Interaction completed.
- Coaching completed.
- Learning demonstrated through subsequent performance.

Completion does not establish learning or workplace transfer.

> **Annotation.** *Deferred:* How pause and resume works. Everything else in this section is an approved principle.
