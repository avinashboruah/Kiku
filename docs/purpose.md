# Purpose

Status: Initial draft for discussion. The scope below is proposed and does not represent shipped functionality.

## Why Kiku exists

Adding voice to a project can require connecting audio input, speech services, application logic, and audio output. Repeating that integration across projects creates duplicated code and ties each implementation to its original application.

Kiku exists to make natural, real-time AI conversation reusable across projects, including conversational timing, interruptions, and spoken responses. Its direction is defined in [KIKU-001 — Project Vision](vision.md).

## Who it serves

Kiku is designed for reuse across host applications. Poiesis may be one example; it does not define Kiku’s general-purpose conversation scenario. Kiku serves developers building AI agents and applications, and the people who converse with them. The host application owns the end-user experience; Kiku supplies the shared integration layer.

## Proposed responsibility

Kiku should coordinate a configurable voice flow and expose a clear interface for the host application to start, stop, observe, and handle it.

For the MVP, use the native real-time speech-to-speech path defined in [KIKU-005 — Architecture](architecture.md). Speech-to-text → text AI → speech generation is not the primary MVP conversation path. Provider selection and implementation details remain open.

Across supported implementations, Kiku should coordinate turn-taking, interruptions, cancellation of stale responses, and conversation state. These behaviors need explicit requirements before implementation.

## Boundaries

Kiku's proposed responsibilities include pipeline coordination, provider interfaces, configuration, and consistent state and error reporting.

The host application should own its business logic, user interface, user permissions, and storage decisions. Provider adapters should handle service-specific communication and translate results into the pipeline's agreed interfaces.

## Initial non-goals

- Building a complete voice assistant product or user interface.
- Training speech recognition or speech synthesis models.
- Supporting every language, provider, and runtime in the first release.
- Defining business workflows for applications that integrate Kiku.

## First proof of usefulness

Start with one documented, reusable conversational voice flow in the Linux desktop/Python environment. Demonstrate it in a minimal example, then integrate the same core into a second project to check that the abstraction is reusable.

The first milestone should show that a developer can configure the supported services, complete the flow, stop it cleanly, and understand failures without inspecting provider-specific internals.

## Decisions still needed

- Which general conversation scenario defines the first end-to-end milestone?
- Which Linux audio setup and Python version will the first pipeline support?
- What language and packaging format will the initial plugin use?
- Which audio formats will the first GPT-Live setup support, and when is another provider needed?
- What streaming, turn-taking, and interruption behaviors must the first release demonstrate?
- What latency, cost, and data-handling requirements must the first release meet?

These decisions should shape the first release without changing the broader purpose: reusable voice capabilities across projects.
