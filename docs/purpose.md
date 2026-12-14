# Purpose

Status: Initial draft for discussion. The scope below is proposed and does not represent shipped functionality.

## Why Kiku exists

Adding voice to a project can require connecting audio input, speech services, application logic, and audio output. Repeating that integration across projects creates duplicated code and ties each implementation to its original application.

Kiku exists to make natural, real-time AI conversation reusable across projects, including conversational timing, interruptions, and spoken responses. Its direction is defined in [KIKU-001 — Project Vision](vision.md).

## Who it serves

The first intended host application is Poiesis. Kiku serves developers building AI agents and applications, and the people who converse with them. The host application owns the end-user experience; Kiku supplies the shared integration layer.

## Proposed responsibility

Kiku should coordinate a configurable voice flow and expose a clear interface for the host application to start, stop, observe, and handle it.

One possible implementation uses this conversational flow:

1. Receive audio from the host application or an input adapter.
2. Convert speech into text through a configured provider.
3. Pass the result to application logic and receive a response.
4. Convert the response into speech through a configured provider.
5. Return audio for the host application to play or deliver.

This flow is an implementation option, not a required architecture. A speech-to-speech provider may offer a different path. Natural real-time conversation is the goal; architecture and initial release scope remain open.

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

Start with one documented conversational voice flow for Poiesis in one target environment. Demonstrate it in a minimal example, then integrate the same core into a second project to check that the abstraction is reusable.

The first milestone should show that a developer can configure the supported services, complete the flow, stop it cleanly, and understand failures without inspecting provider-specific internals.

## Decisions still needed

- Which Poiesis conversation scenario defines the first end-to-end milestone?
- Where will the first pipeline run: browser, backend, mobile, or another environment?
- What language and packaging format will the initial plugin use?
- Which providers and audio formats will be supported first?
- What streaming, turn-taking, and interruption behaviors must the first release demonstrate?
- What latency, cost, and data-handling requirements must the first release meet?

These decisions should shape the first release without changing the broader purpose: reusable voice capabilities across projects.
