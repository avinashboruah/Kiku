# KIKU-005 — Architecture

**Project:** Kiku  
**Status:** Initial architecture direction agreed — detailed contracts and implementation pending  
**Version:** 0.6.0
**Updated:** 2026-12-22

## Purpose

Define how Kiku delivers natural voice conversation and connects it to application work. Build on the [MVP](mvp.md), [platform and runtime](platform-and-runtime.md), and [conversational behavior](conversational-behavior.md).

Kiku remains an asynchronous Python library inside the host application's process. This document defines intended architecture, not implemented capabilities.

### Real-Time Platform Direction

Use LiveKit as the real-time media platform for the longer-term audio, video, web, mobile, and call path. Kiku remains the smaller voice-session layer and does not own the host application's agent or task logic. Do not use the LiveKit Agents framework in the initial design; Kiku should use lower-level LiveKit media tools. GPT-Live is the first hosted speech-to-speech provider, as recorded in [KIKU-010](provider-evaluation.md).

The direct connection between the lower-level LiveKit media tools and GPT-Live has not been proven yet. Validate audio routing, interruption behavior, context handling, and session cleanup in the prototype before treating this direction as implemented.

## Architecture Agenda

| Area | Decision needed | Status |
|---|---|---|
| Conversation path | How speech becomes a response and connects to agent work | Agreed below |
| Session coordination | How listening, responses, playback, and work are coordinated | Direction agreed below; detailed contracts open |
| Audio flow | How input and output stream without excessive buffering | Direction agreed below; settings and recovery contracts open |
| Conversation state | How corrections, interruptions, and played audio affect context | Direction agreed below; provider-specific details open |
| Integration boundaries | Responsibilities of Kiku, host applications, and providers | Ownership agreed below; exact API contracts open |

## 1. Conversation Path

### Decision

Use **native real-time speech-to-speech** as the primary MVP conversation path. The selected audio model receives user audio and produces spoken audio directly through its public interface.

Kiku does not require a separate speech-to-text service, text-only AI, and text-to-speech service for each conversational turn. The classic STT → text AI → TTS chain is not the primary MVP path.

Transcripts may still be available for history, diagnostics, or application needs. Their presence does not make transcription a required intermediate stage in the main conversation path. This decision concerns the integration interface; it does not assert how a provider implements its model internally.

### Main Flow

```mermaid
flowchart LR
    U[User audio] --> I[Input audio adapter]
    I --> K[Kiku session and provider adapter]
    K --> V[Real-time audio model]
    V --> K
    K --> O[Output audio adapter]
    O --> S[Spoken response]
    V -->|Tool request through Kiku| H[Host application tool or agent]
    H -->|Result through Kiku| V
```

The model handles the live spoken exchange. Application tools and agents handle work when needed. Ordinary conversational turns do not require delegation to a separate application agent.

### Responsibilities

| Component | Responsibility |
|---|---|
| Real-time audio provider | Interpret incoming audio, generate spoken responses, and support application tool requests |
| Kiku | Coordinate the voice session, audio delivery, interruptions, provider events, and routing between the voice session and host tools |
| Host application | Supply instructions, business logic, tool execution, task agents, and permissions for application actions |
| Audio adapters | Receive user audio and deliver output through the chosen audio devices or host streams |

Keep provider-specific communication behind an adapter. Implement one working provider setup first. Provider independence is a design goal; it does not imply every provider offers identical capabilities.

### Agent Work

Speech-to-speech must support doing work as well as replying. Use tool calls as the bridge from the voice model to host application capabilities.

Example: “Create five tasks for my project.”

1. The audio model interprets the request and requests an application tool.
2. Kiku routes the request to the host's tool or agent integration.
3. The host generates and saves the tasks, subject to its own rules and permissions.
4. The host returns the actual result or failure.
5. The audio model speaks an appropriate response based on that result.

Task planning and domain-specific execution stay outside Kiku's core, allowing the same voice engine to serve different applications.

### Long-Running Work and Cancellation

The design should allow application work to remain active while the user continues interacting with the voice session. Any progress acknowledgment must reflect actual execution state. Do not announce completion before a successful result is available.

Stopping speech and canceling work are separate operations:

- An interruption stops or replaces spoken output; it does not automatically cancel application work.
- An explicit request to cancel work must be routed to the host. The response must reflect whether cancellation succeeded, failed, or was no longer possible.

Section 2 defines the coordination direction for active work, result correlation, and new input. Exact scheduling, event payloads, and integration contracts remain to be designed.

### Provider Evaluation Checks

Before committing to an implementation, verify that the candidate provider can support:

- Streaming audio input and output from the Python runtime.
- Tool calling and delivery of application results back into the voice session.
- Interruption handling, response cancellation, and suppression of stale audio in combination with Kiku's playback controls.
- The agreed pause, correction, follow-up, and conversational delivery behaviors.

Run a small native-audio proof before building the full engine. Test pauses, self-correction, interruption, speaking rhythm, and a real tool invocation. Record observed behavior and limitations rather than assuming that native audio guarantees the target experience.

### Quality Goal

GPT Voice remains an experience reference. Native speech-to-speech is the selected starting path toward that goal, not a guarantee of equivalent quality. Results depend on the selected provider, audio handling, session coordination, and validation.

## 2. Session Coordination

### Decision

Use a session coordinator to track user audio, AI responses and playback, and application work separately. Listening, speaking, and working must not be mutually exclusive session modes: input can arrive during playback, and application work can continue while the user speaks.

These are logical responsibilities within the asynchronous Python integration. They do not require separate operating-system processes.

### Audio Input and Output

The desktop MVP uses a microphone for capture and laptop speakers or headphones for playback. An input adapter passes captured audio to Kiku; an output adapter delivers generated audio for playback.

The core receives audio rather than owning a particular microphone. A future host can supply its own audio stream through an adapter, while recorded audio can support repeatable tests. Hosts may also handle output playback through their own adapters.

### Separate Activity Tracking

| Activity | What the coordinator tracks | Illustrative states |
|---|---|---|
| User audio | Incoming speech and turn progress | Speaking, paused, turn finished |
| AI response and playback | Response preparation, delivery, and interruption | Preparing, playing, interrupted, finished |
| Application work | Execution and cancellation of host tools or agents | Running, succeeded, failed, cancellation requested |

The states above explain the intended separation; they are not a finalized state machine. Keep receiving user audio while responses play or tasks run, subject to the session's lifecycle and configured audio input.

### Events and Identifiers

Assign identifiers to tasks and responses so updates can be associated with the correct activity. The coordinator uses events to learn when speech starts, playback stops, and work starts, completes, or fails.

Application task identifiers and execution updates come from the host. Kiku links those updates to the relevant voice requests; it does not schedule or execute the tasks. Tracking work here means remembering host-reported progress for conversation, not operating an agent runtime.

Illustrative events include `user_started_speaking`, `playback_stopped`, `task_started`, `task_completed`, and `task_failed`. Task events carry the relevant task identifier. Response and playback updates must similarly identify the response they concern, allowing outdated audio to be discarded.

Exact event names, payloads, ordering, and state transitions remain design work.

### Interruption and Cancellation Rules

- When a user interruption is detected, stop current AI playback promptly and suppress outdated queued or late-arriving response audio.
- Continue receiving the user's input and apply the agreed listening behavior.
- Do not automatically cancel host application work merely because speech was interrupted.
- Route an explicit request to cancel a task to the host's task worker and track the cancellation request separately from its outcome.
- Report the actual outcome: cancellation may succeed, fail, or arrive after work has completed. It does not automatically undo effects already produced by the task.

### Task Results During Conversation

Application work can finish while the user is speaking or another response is active. Associate the result with its task and make it available for an appropriate response without speaking over the user or automatically replaying canceled speech.

Example sequence:

1. The user asks to create five tasks; the host starts task A.
2. The voice model acknowledges that work has started.
3. The user interrupts to ask what information is being used. Playback stops, but task A continues.
4. The system addresses the new question using available information.
5. Task A reports its actual result. The coordinator makes that result available for a suitable subsequent response.

Provider support for continued conversation during active tool execution must be verified. Detailed result scheduling and handling of competing updates remain open.

### Echo Handling

Laptop speaker output can be captured by the microphone and mistaken for user speech. Native speech-to-speech does not itself remove this physical audio loop.

Echo handling remains an open technical decision. Traditional acoustic echo cancellation has not been excluded; its placement in the device, audio software, or another supported component must be evaluated.

Headphones simplify early testing by reducing speaker sound reaching the microphone. Speaker use still requires validation. Muting the microphone throughout AI playback is not the intended approach because it prevents the user interruptions required by the MVP.

### Items Reserved for Detailed Design

- Exact activity states, transitions, event payloads, and event ordering.
- Cancellation contracts between playback, providers, and host task workers.
- Scheduling task results alongside new user input and active responses.
- Provider support for concurrent input, output, and application work.
- Echo-handling method and supported audio conditions.

The coordination direction is agreed. Implementation, detailed contracts, and validation remain pending.

## 3. Audio Flow

### Decision

Stream audio in small pieces through the active provider connection rather than waiting for a complete recording. Keep input and output queues bounded so delayed audio cannot accumulate indefinitely.

Microphone capture, network transmission, and response generation are separate activities. Each transmitted chunk is not a separate request to generate an answer. Response generation follows the configured turn-taking rules.

### Streaming Path

```text
Microphone or host audio stream
    → Input adapter and audio preparation
    → Bounded input queue
    → Provider adapter and real-time audio model
    → Bounded output queue
    → Output adapter
    → Speakers, headphones, or host playback
```

Keep capture active during a healthy, active session, including while the AI speaks, so interruptions remain possible. Capture and forwarding during an idle, paused, or disconnected session follow explicit lifecycle rules rather than silently continuing as normal.

### Formats and Audio Preparation

Use formats compatible with the selected provider and audio devices. Convert sample rate, channels, or encoding only where necessary, avoiding repeated conversions.

Choose chunk sizes after provider and device selection, then validate responsiveness and playback quality. Exact formats, chunk durations, and queue limits are not yet selected.

Place any required input preparation and echo handling before microphone audio reaches the model. If the chosen echo method requires a reference signal, supply the audio being played through the output path. Whether this happens in device hardware, audio software, or another component remains open; traditional echo cancellation is still an option.

### Playback and Interruption

- Begin playback as usable output becomes available while further audio continues arriving.
- Track playback against its response identifier and distinguish audio received, queued, and actually played.
- On interruption, stop the affected response's device playback as promptly as the audio system allows and clear its queued audio.
- Request provider cancellation where supported and reject late chunks associated with the canceled response.
- Keep input available for the user's new turn while the session remains operational.

Playback progress informs conversation-state handling. Delivery does not prove that the user heard or understood the content. Exact progress reporting and context-update contracts remain to be designed.

### Usage and Cost Control

Continuous transmission uses network and processing resources. Billing depends on the chosen provider; silence must not be assumed to be free or charged identically across providers.

- Start with the provider's supported streaming and turn detection, then measure actual usage.
- Voice activity detection (VAD) detects speech activity; it is not a transcription stage and does not change the native speech-to-speech decision.
- Consider local silence filtering only after evaluation. Preserve quiet speech, word beginnings, hesitation, and timing cues needed by provider turn detection.
- Track voice usage and host agent/tool usage separately. Distinguish measured usage from cost estimates where provider billing data is incomplete.
- Define an inactivity policy so unused sessions do not remain active indefinitely. Exact timeout, pause/close behavior, and resumption rules remain open.

### Degraded or Lost Connections

**When a connection falls badly behind or becomes unavailable, Kiku must pause the affected voice flow and clearly report the problem instead of continuing an increasingly delayed conversation.**

The intended behavior is:

1. Detect loss of connectivity or unacceptable backlog using thresholds to be defined and tested.
2. Notify the host application of the affected session state. The desktop demo must show the problem locally; reporting must not depend solely on speech from an unavailable provider.
3. Stop affected playback and invalidate stale queued output. Do not accumulate an unlimited recording of user speech while waiting for a connection.
4. Prevent delayed input from being silently replayed as a new live turn after recovery. If input was lost or incomplete, make that clear and request repetition where needed.
5. Resume only when the connection and session state are usable, without replaying canceled or obsolete responses.

A voice connection failure does not prove that host application work stopped. Keep task outcomes separate, and do not automatically repeat tool actions merely because the voice session reconnects. Task reconciliation and retry contracts require further design.

Capture pauses during connection loss and requires explicit user Resume after recovery, as defined in KIKU-006. Exact failure thresholds, reconnect attempts, and implementation contracts remain open. The decision to pause and report severe degradation is agreed.

### Validation Goals

- Verify smooth progressive delivery without unbounded input or output queues.
- Test interruption while audio is queued and confirm old chunks never resume playback.
- Measure actual playback progress and conversational delay.
- Test supported headphone and speaker setups, including echo-related false interruptions.
- Observe voice usage, agent usage, and idle behavior under the selected provider.
- Simulate slow or lost connections and verify visible failure reporting, bounded buffering, and recovery without stale conversation or duplicated application actions.

## 4. Conversation State

### Decision

Keep a session notebook with three linked records: what the user wants, what the AI actually played aloud, and what application work actually happened. Use these records to continue coherently after corrections and interruptions.

Memory in this scope lasts within the current conversation. Persistent memory across separate sessions remains deferred under the MVP. Diagnostic logging and retention policies are separate decisions; this notebook does not require permanent audio or transcript storage.

### Three Records

| Record | What it keeps | Why it matters |
|---|---|---|
| User turns | Available input, the latest request, and corrections to earlier input | The next response should follow the user's revised meaning. |
| AI responses | Response identity, delivery progress, and whether output finished or was interrupted | Generated speech must not be mistaken for speech already delivered. |
| Application tasks | Task identity, originating request, execution state, and actual result | Spoken claims must agree with what the application did. |

Give turns, responses, and tasks identifiers so their updates remain connected to the right request. A full transcript is not required if the provider does not supply one; keep the available references and events without inventing missing words.

### Corrections

Preserve the sequence of events while updating the current request. For example, “Create five tasks—actually, three” means the latest request is for three tasks.

If execution has not started, use the corrected request. If work is running or five tasks already exist, changing the notebook does not change that work. Route any required adjustment to the host application, observe its result, and describe the actual outcome.

Do not silently treat completed work as undone or assume an in-progress operation accepted a change. Application-specific adjustment rules remain the host's responsibility.

### Interrupted Responses

When the user interrupts, mark the response as interrupted, retain its playback progress, and add the new user turn. Suppress the remaining old audio and respond to the latest input with relevant prior context.

Example: Kiku prepares “We can use Python, JavaScript, or Rust,” but playback stops after “We can use Python.” The remaining choices were generated but not delivered. The next response must not assume the full list was spoken.

Stopping a response does not by itself mark an application task as failed or canceled. Task outcomes remain separate.

### What Actually Played

Distinguish three stages:

```text
Generated or received → queued for playback → actually played
```

The output adapter reports how far playback progressed for each response. On interruption, save the available playback position and use the provider's supported mechanism to align its conversation context with the delivered portion.

Playback position may be approximate. Mapping it to exact words requires suitable timing information from the provider or audio system. Audio played is evidence of delivery, not proof that the user heard or understood it. If delivery information is uncertain, keep that uncertainty explicit rather than treating the entire generated response as delivered.

### Work and Cancellation

If the user says “Wait, explain what you are doing,” stop the spoken response and handle the question; existing task work may continue. If the user explicitly asks to cancel the task, route cancellation to the host and wait for its reported outcome before claiming success.

Record completed, failed, and canceled outcomes from actual task updates. A request to cancel is not itself evidence that cancellation succeeded.

### Local Record and Provider Context

Kiku keeps the local session record of events, requests, playback progress, and task updates. The provider maintains the context used by its model. Kiku must coordinate relevant updates between them, including corrected input and interrupted delivery.

The exact update mechanism depends on the selected provider and remains to be designed and tested. Do not assume that stopping local playback automatically updates the provider's context.

### Validation Goals

- A correction made before execution changes the intended request without losing the history of the correction.
- A correction after work starts does not falsely claim that existing work was changed or undone.
- Interrupted responses retain playback progress, and unplayed content is not treated as fully delivered.
- Follow-up answers use the latest request and relevant conversation history without unnecessary repetition.
- Task completion and cancellation claims match actual host results.
- Provider context reflects supported correction and interruption updates; limitations are recorded explicitly.

### Items Reserved for Detailed Design

- Exact record fields and links between user turns, responses, and tasks.
- How available audio or transcript references represent user input.
- Playback precision, word alignment where available, and provider context-update mechanisms.
- Context limits and behavior when a session reconnects or must restart.
- Session cleanup and separately defined diagnostic retention policies.

## 5. Integration Boundaries

### Decision

**Kiku owns voice interaction. The host application owns agents and application work.** Kiku provides a boundary for exchanging application requests and results so voice conversations can lead to actions without embedding business logic or an agent framework in the voice engine.

### Ownership

| Component | Owns |
|---|---|
| Host application | Application instructions, agent planning, tool definitions, execution, permissions, confirmations, task scheduling, retries, storage, and actual cancellation outcomes |
| Kiku core | Voice-session lifecycle, audio coordination, response interruption, playback tracking, conversation delivery state, and routing supported requests and host updates |
| Provider adapter | Translating audio, configuration, tool requests/results, and session events between Kiku and the selected voice provider; exposing capability limits |
| Audio adapters | Capturing or receiving input, playing or delivering output, stopping playback, and reporting playback progress |

The host remains responsible for validating requested actions and deciding whether they may run. A request generated by the voice model is not authorization to perform it.

### Application Work Boundary

1. The host exposes the application capabilities it wants available to the voice session.
2. The provider emits a request for one of those capabilities.
3. Kiku routes the request through the host integration interface.
4. The host validates it, applies its permissions and confirmation rules, and executes or rejects it.
5. The host returns status or results. Kiku routes those updates back into the voice session for an appropriate response.

The host may use an agent, an ordinary function, or another service. Kiku should not require a specific application agent framework.

References to task tracking elsewhere in this document mean correlation of requests and host-reported outcomes only. Kiku does not plan tasks, maintain an application job queue, decide business retries, or perform application-specific undo operations.

### Cancellation and Failure Boundaries

Kiku controls cancellation of voice responses and playback. For application work, it forwards an explicit cancellation request and waits for the host's reported outcome. A voice interruption or disconnection does not imply that application work was canceled.

Expose voice and provider errors to the host. Keep application failures distinct from voice failures, and do not report success when the host has not confirmed it.

### Configuration and Provider Coordination

The host chooses supported voice settings and data-handling policies. Kiku must apply supported settings and make provider limitations visible; it must not imply it can override a provider's retention or other service behavior.

Where the provider supplies turn detection or response cancellation, define how Kiku coordinates with those features. Avoid competing automatic behaviors that generate duplicate responses or cancel the wrong output. Exact control ownership at the provider interface remains to be specified.

### Interface Categories

The detailed Python API should cover audio input/output, session controls, application requests/results, host-reported progress, state changes, errors, and timing information. Message schemas and method signatures are not finalized by this ownership decision.

## Remaining Decisions

Evaluate the architecture using [KIKU-007 — Prototype Evaluation Scenarios](prototype-evaluation.md), including natural English speech, playback interruption, host task routing, connection recovery, and reuse.

Agreed privacy defaults, including remembered permission with explicit Start, no default log files, and explicit Resume after connection loss, are defined in [KIKU-006 — Privacy, Consent, and Audio Retention](privacy-consent-retention.md). They refine the ownership boundaries above without adding application storage responsibilities to Kiku.

- Validate the LiveKit media path with GPT-Live, including interruption and context behavior.
- Specify the detailed state, event, scheduling, and cancellation contracts for the agreed session coordinator.
- Select audio formats, chunk sizes, queue limits, playback-progress contracts, and an echo-handling method.
- Define idle timeouts, degradation thresholds, and reconnection contracts implementing the explicit-resume rule in KIKU-006.
- Specify the record format and provider mechanisms for the agreed correction, interruption, and delivery rules.
- Specify the public Python API and host tool integration interfaces.

Linux is the first OS. The supported Python version remains open, as recorded in KIKU-004.
