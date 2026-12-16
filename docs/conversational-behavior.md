# KIKU-002 — Conversational Behavior Discussion

**Project:** Kiku  
**Status:** Initial behavior discussion complete — implementation and validation pending  
**Version:** 0.3.0  
**Updated:** 2026-12-16

## Purpose

Define how Kiku should listen, respond, and manage a natural voice conversation across host applications. These decisions develop the experience described in [KIKU-001 — Project Vision](vision.md).

The discussion is independent of a particular persona or Poiesis task. The host application supplies the AI's purpose and domain knowledge; Kiku coordinates the voice interaction with the connected services.

This document records intended behavior. It does not describe implemented capabilities or select an architecture.

GPT Voice serves as the reference for the intended conversational experience. The decisions below define Kiku's own behavior; the reference does not prescribe an architecture or establish feature parity. MVP scope and measurable release targets will be defined separately.

## First Conversation Scenario — Issue #4

This document resolves [issue #4](https://github.com/avinashboruah/Kiku/issues/4), originally titled “Define the first poiesis conversation scenario.” During discussion, the scope was refined to an application-independent voice conversation so Kiku can serve Poiesis and other projects without requiring a particular persona or business task.

**Participant and need:** A person using any host application wants to converse naturally with its connected AI, including thinking aloud, correcting a request, and asking follow-up questions.

**Starting condition:** The host application has started a voice session with its chosen AI and voice services.

**Conversation flow:**

1. The user begins a request, pauses to think, and completes or corrects the thought. Kiku gives them space to finish.
2. Kiku delivers a relevant spoken response, brief by default and paced naturally. If processing is delayed, any acknowledgment is meaningful and truthful.
3. The user interrupts with a correction or new direction. Kiku stops playback and suppresses outdated output.
4. The user finishes the new input. Kiku responds using the updated request and relevant context, accounting for the portion of its earlier answer that was played.
5. The user asks a follow-up without restating the conversation. The reply remains coherent and addresses the latest request.

**Successful outcome:** The user receives an appropriate answer to the revised request and follow-up without being forced into rigid turns, losing context, or hearing canceled output resume. The host application can then end the session when the user is finished; a specific session-ending interface is outside this scenario's scope.

The sections below define expected behavior and evaluation criteria for this flow. This completes the scenario definition, not its implementation or validation.

## Meeting Agenda

| Topic | Questions to resolve | Status |
|---|---|---|
| 1. Listening | How should Kiku handle pauses, hesitation, self-correction, and unclear speech? | Discussion complete; refined decisions below |
| 2. Responding | When should Kiku answer, and how should it handle processing delays? | Discussion complete; refined decisions below |
| 3. Interruptions | What happens when someone speaks while Kiku is replying? | Discussion complete; refined decisions below |
| 4. Continuity | How should the conversation resume after an interruption? | Discussion complete; refined decisions below |
| 5. Success criteria | What must a sample conversation demonstrate, and how will we evaluate it? | Discussion complete; validation plan below |

## 1. Listening — Refined Decisions

### Intended Experience

People should be able to speak naturally, pause to think, hesitate, and correct themselves. Kiku should give them space to finish while remaining attentive. A pause does not, by itself, mean that the speaker has finished or that their speech is unclear.

### Pause Timing

Use **300–500 ms of silence after speech as an initial window for evaluating whether the turn has ended**. This is a prototype starting range to validate, not a fixed deadline for responding.

At that point, Kiku should consider available conversational cues and decide whether to continue listening or move toward a response. It should not automatically speak or insert a filler whenever the window expires.

Allow additional listening time when the speaker appears to be continuing a thought. The amount of additional time and the cues used remain implementation and evaluation decisions. No longer timeout has been agreed.

This listening window is distinct from the time needed to generate and play a response. It is not a promise of audible output within 300–500 ms.

### Distinguishing Listening Situations

| Situation | Example | Intended behavior |
|---|---|---|
| Pause while forming a thought | “I wanted to ask about…” followed by a pause | Give the speaker space to continue; do not immediately request repetition. |
| Hesitation | “Could you… um… help me with this?” | Allow the hesitation without treating it as an error or a completed turn. |
| Self-correction | “Monday—actually, Tuesday.” | Treat the correction as part of the same thought and use the revised meaning. |
| Completed but ambiguous request | A finished request that could reasonably mean two different things | Ask a focused clarification question about the ambiguity. |
| Unintelligible audio | A word or phrase cannot be understood | Ask the speaker to repeat the affected part when possible. |

The example wording illustrates behavior; it is not a required response script.

### Natural Acknowledgments

Kiku may use brief acknowledgments when they help the conversation, but silence is also a valid listening behavior.

- Choose acknowledgments according to context rather than a fixed filler list or timer.
- Avoid acknowledging every pause or repeatedly using the same phrase.
- Do not let acknowledgments cut off a person who is still forming a thought.
- Do not imply understanding when clarification is needed.
- Ask for clarification because meaning or audio is unclear, not merely because the speaker paused.

Naturalness depends on the appropriateness and timing of an acknowledgment, not simply on adding sounds such as “hmm.” Specific generation methods and provider support remain undecided.

### Agreed Behavioral Summary

> Kiku supports pauses, hesitation, and self-correction. It uses silence, brief acknowledgments, or focused clarification according to the conversation, without forcing a reply or filler after every pause.

### Items Reserved for Later Design and Evaluation

- How available audio, transcript, and conversational cues influence turn-ending decisions.
- How long to keep listening when the speaker may be continuing a thought.
- How the initial timing range should be configured and validated across speaking styles.
- How to detect resumed speech reliably and apply the interruption behavior in Section 3.

These details do not reopen the listening experience decision; they identify the work needed to implement and test it.

## 2. Responding — Refined Decisions

### Intended Experience

Kiku should deliver natural, responsive spoken conversation consistent with the experience reference and listening decisions above.

### Response Timing and Delivery

- Start promptly once the user has finished, using the listening decisions above to determine when to respond.
- Deliver speech progressively when supported, so the user does not have to wait for an entire answer to be prepared.
- Use clear spoken language, natural phrasing, and pauses that fit the meaning.
- Adapt tone, pace, and emphasis to the context of the response.

Listening time, response generation, and playback contribute separately to perceived delay. Numeric response-time targets remain to be defined and tested.

### Response Length

Use brief, conversational answers by default. Keep simple replies short and provide longer explanations when the user requests detail or the topic needs it. The response should be complete enough to be useful without unnecessary elaboration.

### Processing Delays

When a delay becomes noticeable, offer a brief, meaningful acknowledgment if it helps the conversation. Choose it according to context rather than inserting a repeated filler or speaking on a fixed timer.

Only describe progress that is actually happening. An acknowledgment must not imply that an action has completed when it has not. The threshold for a useful delay acknowledgment remains an evaluation decision.

### Uncertainty and Clarification

Express uncertainty when needed and ask a focused clarification question when the request cannot be answered confidently. Apply the listening section's distinction between a thinking pause, ambiguous meaning, and unintelligible audio.

### Responsibility and Provider Capabilities

Kiku coordinates response timing and playback. The connected AI, host application, and voice provider also determine response content, quality, and expressiveness. Kiku's integration interfaces should support the agreed behavior while making relevant provider limitations explicit.

### Agreed Behavioral Summary

> Kiku delivers timely, context-appropriate spoken responses with natural phrasing, pacing, and tone. Responses adapt in length to the conversation, and meaningful acknowledgments help manage noticeable delays.

### Items Reserved for Later Design and Evaluation

- Response-time targets and how to measure perceived delay.
- Provider support for progressive speech delivery and expressive output.
- When delay acknowledgments are helpful and how to avoid repetitive feedback.
- Provider mechanisms for canceling or discarding output when new user speech arrives, following Section 3.

## 3. Interruptions — Refined Decisions

### Intended Experience

The user can interrupt at any time without waiting for Kiku to finish speaking. Kiku should promptly yield and listen to the new input.

### Expected Behavior

- Stop current playback promptly when a user interruption is detected.
- Cancel outdated response generation where supported and discard queued or late-arriving output belonging to the interrupted response.
- If the user resumes speaking before playback begins, hold back the pending response and listen to the additional input.
- Preserve the new input and apply the listening rules, including allowing pauses and self-correction.
- Respond to the updated turn rather than automatically continuing the canceled answer.

Stopping spoken output does not by itself cancel an external action initiated by the host application. Action cancellation semantics must be defined by that application and exposed explicitly where needed.

### Agreed Behavioral Summary

> Kiku yields promptly to a user interruption, suppresses outdated output, and listens to the new input before continuing the conversation.

### Items Reserved for Later Design and Evaluation

- Interruption detection, including distinguishing user speech from background noise and playback echo.
- The target time from interruption to playback stopping.
- Provider cancellation support and handling of buffered or late-arriving audio.

## 4. Continuity — Refined Decisions

### Intended Experience

The conversation should remain coherent across follow-up questions, corrections, and interruptions. Users should not need to restart the conversation or repeat relevant information unnecessarily.

### Expected Behavior

- Preserve relevant context within the active conversation and prioritize the user's latest correction or request.
- Account for the portion of a response actually played before an interruption. Do not treat an entire generated answer as delivered when only part was played.
- Continue from the new input without automatically restarting the previous answer or repeating it in full.
- Resume or repeat earlier content when the user asks for it or when clarification makes it necessary.
- Ask a focused question when the intended continuation is ambiguous.

Playback progress is evidence of delivery, not proof that the user heard or understood the words. Persistent memory across sessions and its retention policy are separate scope decisions.

### Agreed Behavioral Summary

> Kiku continues from the latest user input with relevant conversational context, accounting for interrupted delivery and avoiding unnecessary repetition.

### Items Reserved for Later Design and Evaluation

- How playback progress is represented and shared with the connected AI or host application.
- How interrupted responses and user corrections are reflected in conversation state.
- Context limits and responsibilities for session history across supported providers.

## 5. Success Criteria — Refined Decisions

### Evaluation Approach

Demonstrate a complete, application-independent conversation that includes pauses, corrections, interruptions, follow-up questions, and processing delays. Evaluate observable behavior as well as whether the interaction feels natural to participants.

| Scenario | Expected outcome |
|---|---|
| User pauses or hesitates mid-thought | Kiku allows continuation without routinely jumping in or requesting repetition. |
| User corrects a detail | The response uses the corrected meaning. |
| User finishes a straightforward request | Kiku gives a relevant, brief spoken answer with natural phrasing and pacing. |
| User asks for more detail | Kiku expands its answer appropriately. |
| A request is ambiguous or audio is unclear | Kiku asks a focused clarification question instead of guessing or using a generic filler. |
| Processing takes noticeably longer | Any acknowledgment is useful, context-appropriate, and truthful about progress. |
| User resumes while a response is being prepared | The pending response does not speak over the new input. |
| User interrupts during playback | Playback stops promptly and outdated audio does not resume later. |
| User follows up after an interruption | The next answer reflects the latest input and relevant context without assuming unplayed content was delivered. |

### Measurements and Review

- Measure time from the end of the user's turn to the first audible substantive response; record acknowledgment timing separately.
- Measure time from the onset of a user interruption to playback stopping.
- Review premature responses, missed turn endings, false interruption detections, and stale audio after cancellation.
- Review whether corrections and follow-up references are handled coherently.
- Gather participant feedback on pacing, tone, relevance, repetition, and acknowledgment usefulness.
- Repeat scenarios across explicitly supported speaking styles and operating conditions, including longer processing delays. Record provider and configuration details so results can be compared.

Numeric thresholds and release pass criteria remain to be established during MVP planning and prototype evaluation. Completing this discussion does not mean these behaviors have been implemented or validated.

## Next Step — Define MVP Scope

Select the first supported environment, providers, and capabilities from these decisions. Define measurable acceptance targets and document any initial limitations before treating the prototype as ready for integration.
