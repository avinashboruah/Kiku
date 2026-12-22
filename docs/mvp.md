# KIKU-003 — MVP

**Project:** Kiku  
**Status:** Defined scope — implementation pending  
**Version:** 0.1.0  
**Updated:** 2026-12-16

## Objective

Prove that Kiku can deliver a natural voice conversation and that another application can integrate the same engine through a small, documented API.

The first target is a **desktop/Python application**, delivered through a reusable Python package and a runnable desktop demo. The experience follows [KIKU-001 — Project Vision](vision.md) and the behavior defined in [KIKU-002](conversational-behavior.md).

GPT Voice is the reference for conversational feel. The MVP focuses on the capabilities below; it does not require feature parity with that product.

## MVP Scope

| Include in the MVP | Why it matters |
|---|---|
| One complete voice conversation flow | Proves the core experience works |
| Pauses and self-correction | Makes ordinary speech usable |
| Progressive spoken responses | Reduces waiting where providers support it |
| User interruption with reliable playback stopping | Gives the user control |
| Context across follow-up questions and interruptions | Keeps the conversation coherent |
| A small integration API and runnable demo | Proves Kiku is usable as a plugin |
| Basic error reporting and timing measurements | Lets us diagnose and improve the experience |

## Product Structure

### Reusable Python Package

Provide a voice engine that host applications can import and configure. Keep application-specific prompts, business logic, and interface choices outside the core.

The public API should cover configuration, session start and stop, and access to session state, errors, and timing information. Exact API signatures and internal architecture remain to be designed.

Use clear provider boundaries so more services can be added later without requiring every application to rebuild its integration.

### Runnable Desktop Demo

Provide microphone input, speaker output, start/stop controls, and visible session status. Keep the interface small enough to focus development on the conversation experience.

The demo must use the same public API available to other applications. It should serve as both a working example and a check that the engine can be used without application-specific changes to its core.

### One Working Provider Setup

Integrate one complete native real-time speech-to-speech provider setup for the voice conversation flow. GPT-Live is selected as the first hosted provider; Haru is only a local feasibility experiment. LiveKit integration and provider behavior still need prototype validation.

Evaluate the chosen setup against progressive delivery, interruption handling, context management, and voice quality. Record any limitations against the intended experience explicitly.

## Required Conversational Behavior

- Allow pauses, hesitation, and self-correction. Use the 300–500 ms silence range as an initial turn-ending evaluation window, not an automatic reply trigger or response-time guarantee.
- Deliver brief, conversational answers by default, expanding when the request requires it.
- Provide natural phrasing and pacing, with progressive speech where supported by the selected setup.
- Use meaningful, truthful acknowledgments during noticeable delays when helpful; avoid repeated fillers on a timer.
- Stop playback promptly when the user interrupts and suppress outdated queued or late-arriving output.
- Continue from the latest user input, preserving relevant session context and accounting for partially played responses.
- Ask focused clarification questions when meaning or audio is unclear.

Kiku coordinates the interaction; the connected AI and voice provider also influence response quality and expressiveness. Detailed behavior is defined in KIKU-002.

## Platform and Audio Boundaries

Start on Linux for the desktop MVP. Cross-platform support follows validation of the first environment.

Headphones may simplify early development. Speaker playback must also be an explicit validation scenario because microphone pickup of the AI's own voice can be mistaken for a user interruption.

Validate the ability to distinguish real user speech from playback echo in the supported setup. Document tested devices, conditions, and any restrictions rather than assuming headphone results establish speaker reliability.

## Deferred Scope

- Multiple provider integrations and provider comparison features.
- Broad language and accent coverage beyond the explicitly tested initial support.
- Persistent memory across sessions.
- Advanced voice customization.
- Broad operating-system support.
- A polished desktop product interface beyond the runnable demo.

Keep extension points where useful, while implementing the first complete path before expanding coverage.

## Validation and Completion Criteria

Scenario coverage and the human evaluation approach are defined in [KIKU-007 — Prototype Evaluation Scenarios](prototype-evaluation.md). Numeric release targets remain pending baseline evaluation.

The MVP milestone is:

> A developer can integrate Kiku from its documentation, hold a natural voice conversation, interrupt and correct it, and continue without broken playback or lost conversational context.

Validate that milestone through the following evidence:

| Area | Required evidence |
|---|---|
| Integration | A documented installation and configuration path runs the demo through the public API; a minimal second host example uses the same core. |
| Complete flow | A user starts a session, speaks, receives spoken responses, and stops the session cleanly. |
| Listening | Representative pauses, hesitation, and corrections are handled according to KIKU-002. |
| Responses | Brief replies, requests for detail, and processing delays produce appropriate spoken behavior. |
| Interruptions | Playback yields to new input and canceled output does not resume later. |
| Continuity | Follow-up questions and interrupted turns retain relevant context without assuming unplayed content was delivered. |
| Audio conditions | Headphone and speaker scenarios are evaluated, with supported conditions and limitations recorded. |
| Diagnostics | Failures are visible to the host application, and timing measurements help identify delays. |

Measure time from the end of a user turn to the first substantive audible response and from the onset of an interruption to playback stopping. Record acknowledgment timing separately. Review premature responses, false interruptions, and stale playback alongside participant feedback on naturalness.

Numeric targets and repeatable acceptance tests must be defined before release readiness is declared. This document establishes scope; it does not claim implementation or validation is complete.

## Decisions Needed Before Implementation

- Supported Linux audio setup and Python version.
- GPT-Live integration details for the agreed native speech-to-speech path.
- Initial language support and representative test conversations.
- Public API shape and package configuration.
- Latency targets, expected operating cost, and failure-handling expectations.
- Audio and transcript processing, logging, consent, and retention defaults defined in [KIKU-006](privacy-consent-retention.md).

## Delivery Sequence

1. Select the initial environment and provider setup, and define acceptance targets.
2. Build the complete voice flow behind the Python package API and connect the demo.
3. Implement and validate pauses, corrections, progressive delivery, interruptions, and continuity.
4. Add diagnostics and evaluate headphone and speaker behavior.
5. Verify reuse through a second minimal host example and finish the developer quickstart.
