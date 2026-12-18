# KIKU-004 — Initial Platform and Runtime

**Project:** Kiku  
**Status:** Direction agreed — implementation pending  
**Version:** 0.1.0  
**Updated:** 2026-12-17  
**Related issue:** [#6 — Choose initial platform and runtime](https://github.com/avinashboruah/Kiku/issues/6)

## Decision

Kiku initially runs as an **asynchronous Python library inside the host application's process**. A host imports the package, configures its providers and audio integration, creates a voice session, and starts or stops that session through the public API.

The first demonstration environment is a desktop/Python application. This establishes where the engine runs and how applications integrate it, while preserving the reusable scope defined in [KIKU-003 — MVP](mvp.md).

## Platform and Runtime Boundaries

| Area | Initial direction |
|---|---|
| Language and runtime | Python; supported version to be selected |
| Execution model | Asynchronous library running in the host application's process |
| First environment | Desktop/Python application; initial operating system to be selected |
| Integration | Import the package, configure providers and audio adapters, create and control a session |
| Desktop audio | Microphone input and speaker output through device adapters |
| Provider setup | One initial setup behind replaceable provider adapters |
| Application control | The host supplies its instructions, application logic, and configuration |
| Observability | Session state changes, errors, and timing events exposed to the host |

The asynchronous design should allow ongoing audio, provider communication, and session control without forcing the host to wait for a complete response before it can act. Event-loop ownership, scheduling, and callback details remain API design decisions.

## Local Execution and AI Processing

The Python engine runs locally with the desktop host. This does not imply that speech recognition, AI inference, or speech generation must run on the same machine.

The selected provider setup may send audio or text to external services. Local versus cloud processing, provider selection, credentials, and data-handling policies remain open decisions. Offline operation is not established by this runtime choice.

## Integration Flow

1. The host imports Kiku and supplies configuration for its selected services and audio integration.
2. The host supplies application instructions and connects any required application logic through the supported integration interfaces.
3. The host creates a voice session and subscribes to session state, error, and timing events.
4. The host starts the session. Kiku coordinates audio and conversational behavior with the configured providers.
5. The host uses emitted events to update its interface and respond to failures.
6. The host stops the session; Kiku stops session activity and releases resources owned by that session.

This flow defines API responsibilities, not final method names or signatures. Detailed configuration, event payloads, cancellation, and cleanup contracts belong in the public API design.

## Separation of Responsibilities

| Component | Responsibility |
|---|---|
| Host application | User interface, application purpose, instructions, business logic, configuration, and user-controlled session lifecycle |
| Kiku core | Voice session coordination, conversational timing, interruption handling, and reporting state, errors, and timings |
| Audio adapters | Receiving input audio and delivering output audio through the host's chosen audio path |
| Provider adapters | Service-specific communication mapped to the interfaces used by Kiku |

Device access must remain separate from the core. The desktop demo uses microphone and speaker adapters; another Python host can supply audio and consume output through its own integration. The engine should not require every host to open a local microphone or speaker.

Audio formats, buffering, playback progress reporting, and cancellation support remain to be specified. Those contracts must support the behavior in [KIKU-002](conversational-behavior.md), including suppressing outdated output after an interruption.

## Desktop Demo

Build a small desktop demo with microphone input, speaker output, start/stop controls, and visible session status. It must use the same public API exposed to other applications, making it a practical integration reference.

Select one operating system for initial validation. Headphones may simplify early development, but speaker use must also be evaluated because microphone pickup of generated audio can cause false interruptions. Record supported audio conditions and limitations.

## Reuse and Future Integration

The first direct integration path is for Python applications. A second minimal Python host should validate that the core can be reused without application-specific modifications.

Non-Python applications may later connect through a separate service interface or another bridge. Such a bridge is deferred from the initial scope; choosing a Python library does not itself provide direct browser, mobile, or JavaScript integration.

Running inside the host process keeps the initial integration and deployment model simple. It also means Kiku shares the host's process lifetime and resources rather than operating as an independently isolated service. Session cleanup and integration with the host's asynchronous execution need explicit design and testing.

## Open Decisions

- Initial desktop operating system and supported Python version.
- Audio device library, formats, buffering, and supported hardware conditions.
- Provider setup and the choice between separate speech/text/speech stages and speech-to-speech processing.
- Public API signatures, event contracts, and event-loop integration.
- Package distribution and dependency strategy.
- Credentials, audio and transcript handling, logging, consent, and retention defaults; see the agreed defaults in [KIKU-006](privacy-consent-retention.md).

These decisions refine the selected platform direction. They must be resolved as needed before implementation and release validation; this document does not claim compatibility with untested environments.

## Validation Goals

- Run the complete desktop demo using the documented public API.
- Keep application controls responsive during active conversation and speech output.
- Stop sessions without continued playback or abandoned session activity.
- Surface session state, errors, and timing information to the host.
- Reuse the same core in a second minimal Python host with its own configuration and audio integration.

The platform decision is complete for issue #6's scope: where Kiku runs and how applications integrate it. Implementation and compatibility validation remain pending.
