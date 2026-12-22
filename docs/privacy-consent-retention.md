# KIKU-006 — Privacy, Consent, and Audio Retention

**Project:** Kiku  
**Status:** Defaults agreed — provider verification and implementation pending  
**Version:** 0.3.0  
**Updated:** 2026-12-18

## Purpose and Existing Decisions

Define how voice data is collected, processed, held temporarily, and released. Users should understand when listening is active, where their data goes, and what remains after a session.

This document builds on:

- [KIKU-001 — Vision](vision.md): respect user data, conversations, and consent.
- [KIKU-002 — Conversational Behavior](conversational-behavior.md): maintain relevant context and distinguish voice interruption from application cancellation.
- [KIKU-003 — MVP](mvp.md): persistent memory across sessions is deferred.
- [KIKU-004 — Platform and Runtime](platform-and-runtime.md): Kiku runs inside the host process; providers may process data elsewhere.
- [KIKU-005 — Architecture](architecture.md): the host owns permissions and application storage; Kiku owns voice coordination and temporary session records.

The sections below define the agreed privacy defaults within those boundaries. They do not expand the MVP to include recording, persistent conversation history, or a general data-deletion service. Provider-specific policies and legal compliance are not established by this document.

## Ownership

| Owner | Responsibility |
|---|---|
| Host application | Explain processing, obtain permission, display listening state and controls, authorize session startup, and govern any application-owned storage. |
| Kiku | Apply supported configuration, expose capture/session state, limit temporary buffers, avoid hidden persistent recording, and clean up its session-owned resources. |
| Provider | Process and retain received data under its own service settings and policies, which must be evaluated during selection. |

Kiku is an in-process library, not an enforcement boundary against the host. It cannot prevent the host from retaining data it receives or erase host-owned copies. The host remains responsible for explaining its full behavior to users.

## Consent and Listening Controls

- The host explains voice processing and obtains user permission before enabling capture. Device permission alone does not explain cloud processing or storage choices.
- Kiku does not start microphone capture merely because the package is imported or configured. The host explicitly starts the authorized session.
- The host makes active, paused, and stopped listening states visible and provides a stop control, using state reported by Kiku.
- Before external processing begins, the host identifies the selected provider or destination and explains that audio and relevant conversation data may leave the device.
- Stopping a voice session stops capture and voice activity owned by Kiku. For host-supplied audio, the host controls its capture source; Kiku stops accepting or forwarding data for the stopped session.
- Permission to conduct a voice session does not implicitly authorize permanent recording or unrelated application actions.

The host remembers permission for the disclosed processing choices, but every new session requires an explicit user Start action. If the provider or data use changes, the host explains the change and obtains permission again. Remembered permission never means automatic listening. An authorized active session may keep listening during AI playback so interruptions work; that behavior must be visible to the user.

The host provides a way to forget remembered permission. After it is forgotten, the next Start requires permission again. If invoked during an active session, stop the voice session and capture controlled by that integration; do not restart automatically. This control does not delete provider-held or application-owned records.

## Agreed Data Defaults

| Data | Kiku default | Lifetime or boundary |
|---|---|---|
| Input and output audio | No persistent audio files; bounded temporary buffers for streaming and playback | Release consumed or invalidated buffers when no longer needed; release session-owned buffers on session end. |
| Conversation context | Keep only what the active voice session needs | Release Kiku-owned context when the session ends; no cross-session memory in the MVP. |
| Transcripts, if available | No permanent transcript storage by Kiku | Treat as conversation content when used within the session; provider and host copies have separate policies. |
| Application requests and results | Hold only the information needed to connect work updates to the conversation | Release Kiku's session copies at session end; application task records remain host-owned. |
| Diagnostics | Errors, states, and timings without raw audio, conversation content, or credentials by default | Emit events to the host; create no persistent log files by default. Any host-enabled storage needs its own retention policy. |
| Provider-held data | No blanket retention or deletion promise | Verify the selected provider's settings and policy independently. |

Temporary buffering is needed for the agreed streaming architecture and is distinct from recording audio files. Buffer limits and maximum operational delay will be specified with the audio implementation.

Session cleanup means releasing Kiku-owned resources and references. It is not a guarantee of immediate physical erasure from memory, operating-system artifacts, host copies, or provider systems.

## Data Sent to Providers

Depending on integration needs, the voice provider may receive audio, instructions, conversation context, tool definitions, and application results. Privacy evaluation must cover all of these, not audio alone.

The host should supply only the application information needed for the current interaction. It is responsible for filtering sensitive fields from tool results before handing them to the voice session. Kiku routes supported data; it must not claim to understand and sanitize every application's business data.

For the selected provider, record processing destinations, retention settings, use of data for training where applicable, available deletion controls, and any limits on those controls before making user-facing claims. These are verification items, not assumptions about any provider.

## Diagnostics and Credentials

Default diagnostics should support the MVP's error reporting and timing measurements without recording conversation content. Provider errors, tool arguments, and debug payloads can contain sensitive information; they must not be blindly copied into default logs.

Credentials belong in the host's configured credential mechanism and must not appear in conversation messages or diagnostics. Detailed configuration and redaction mechanisms belong in API and implementation design.

Kiku emits diagnostic events to the host but creates no persistent log files by default. If the host enables persistent diagnostic storage, it owns the destination, access controls, and a documented retention period.

## Stop, Failure, and Cleanup

On normal session end, stop session-owned capture and playback, stop further provider transmission, invalidate pending response audio, and release Kiku-owned session context and buffers. Exact asynchronous cleanup contracts remain implementation work.

A stop request cannot unsend data already delivered to a provider. It also does not automatically cancel host tasks or delete application records, consistent with KIKU-005.

During severe connection problems, pause the affected voice flow and notify the host. Do not accumulate an unlimited recording or silently replay stale input after reconnecting. Suspend Kiku-owned microphone capture while disconnected. After recovery, remain paused until the user explicitly presses Resume. Restoring connectivity alone must not restart listening. For host-supplied audio, the host must pause its capture source; Kiku must stop accepting or forwarding session audio until explicit resumption. The host shows the paused state and when listening actually resumes.

Failure and crash tests must examine cleanup and default file creation. Normal cleanup cannot be assumed to run after every crash; Kiku must not promise secure erasure of operating-system crash dumps or other data outside its control.

Late task results arriving after a voice session ends remain the host's responsibility. They must not silently reopen capture or recreate a closed voice session.

## Recording and Future Features

Permanent audio recording and saved conversation history are outside the agreed MVP. A future recording feature would require its own scope decision and clear choices about purpose, consent, location, access, retention, and deletion.

Recorded audio used for tests does not authorize recording ordinary user sessions. Test material and any diagnostic recordings need their own documented source and handling policy.

## Validation Goals

- Importing or configuring Kiku does not start capture; remembered permission still requires explicit Start.
- Changed processing choices require renewed permission before capture resumes.
- Connection recovery does not restart listening until explicit Resume.
- Forgetting permission stops an active voice session and requires renewed permission at the next Start.
- Starting, pausing, and stopping produce accurate host-visible state.
- Stopping prevents further session audio from being forwarded and releases resources owned by Kiku.
- Default operation does not create audio recordings or permanent transcripts.
- Default diagnostics exclude audio, conversation content, credentials, and unfiltered provider payloads.
- Session cleanup preserves the separation between voice memory and host-owned application records.
- Connection failure does not cause unbounded capture buffering or stale audio replay.
- Provider policy and configuration are reviewed before making user-facing retention claims.

## Remaining Verification and Implementation

- Verify the selected provider's processing destinations, retention settings, training use, and deletion controls before making user-facing claims.
- Define the consent/configuration contract so the host can recognize changed processing choices and expose Start, Stop, and Resume correctly.
- Implement and test pause, cleanup, and resumption for both Kiku-owned microphones and host-supplied streams.
- Define diagnostic redaction and verify that default operation creates no persistent logs. If a host enables storage, document its retention period separately.

No provider retention guarantee or crash-erasure guarantee has been agreed. There is no default Kiku log-file retention period because default diagnostics are emitted to the host rather than saved as files.
