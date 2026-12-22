# KIKU-012 — Decision Register and Open Questions

**Project:** Kiku  
**Status:** Register complete — implementation value not yet proven  
**Version:** 0.1.0  
**Updated:** 2026-12-22  
**Related issue:** [#12 — Create decision register and open-question list](https://github.com/avinashboruah/Kiku/issues/12)

## Purpose

Keep agreed product choices separate from settings that still need evidence. Link every open question to an issue and say what evidence should answer it.

## Accepted product decisions

| Decision | Source |
|---|---|
| Kiku is intended as a reusable voice component for applications. Poiesis is one possible host. | [Vision](vision.md), [Purpose](purpose.md) |
| The first target is a Linux desktop/Python application. Kiku is planned as an asynchronous library in the host process. | [Platform and Runtime](platform-and-runtime.md), [MVP](mvp.md) |
| Native real-time speech-to-speech is the MVP conversation path. GPT Voice is an experience reference, not a quality guarantee. | [Architecture](architecture.md), [Conversational Behavior](conversational-behavior.md) |
| Kiku handles voice-session coordination. The host app owns its agent, permissions, tasks, and application storage. | [Architecture](architecture.md) |
| User interruptions stop spoken output; they do not automatically cancel host work. | [Conversational Behavior](conversational-behavior.md), [Architecture](architecture.md) |
| Context is temporary within one session. Kiku does not keep persistent conversation memory across sessions. The host may supply relevant app memory when allowed. | [Architecture](architecture.md), [Privacy and Retention](privacy-consent-retention.md) |
| No persistent audio, transcripts, or diagnostic log files by default. The host owns permission and explains external processing. | [Privacy and Retention](privacy-consent-retention.md) |
| After connection loss, capture stays paused until the user explicitly resumes. | [Privacy and Retention](privacy-consent-retention.md), [Architecture](architecture.md) |
| Evaluate English first with natural human speech. Mixed-language evaluation comes later. | [Prototype Evaluation](prototype-evaluation.md) |
| The first prototype measures voice response-start time. Task completion time is outside this first timing measure. | [Prototype Evaluation](prototype-evaluation.md) |

## Selected direction; not yet proven

| Direction | State and source |
|---|---|
| Use GPT-Live as the first hosted speech-to-speech provider. | Selected for the prototype; implementation and provider behavior remain untested. [Provider Evaluation](provider-evaluation.md) |
| Keep Haru as a local feasibility experiment, not the MVP provider. | Selected as an experiment; hardware fit remains untested. [Provider Evaluation](provider-evaluation.md) |
| Use LiveKit as the real-time media platform. Do not use the LiveKit Agents framework in the initial Kiku design; keep the host's custom agent in the host. | Chosen direction; direct LiveKit/GPT-Live connection remains unproven. [Architecture](architecture.md) |
| Aim for 300–400 ms from user turn end to first audible response. | Aspiration only, not an acceptance target. The 300–500 ms silence window is a separate starting point for turn-end evaluation. [Conversational Behavior](conversational-behavior.md), [Prototype Evaluation](prototype-evaluation.md) |

## Open questions and required evidence

| Open question | Issue | Evidence needed |
|---|---|---|
| Does Kiku make integration easier than using LiveKit directly? | [#17 — Build a native-audio provider experiment](https://github.com/avinashboruah/Kiku/issues/17), then [#30 — Validate reuse in a second Python host](https://github.com/avinashboruah/Kiku/issues/30) | Compare the same small host app built directly on LiveKit and through Kiku. Record setup steps, code/config needed, custom-agent connection, and behavior gaps. If Kiku adds no useful reduction, pause the Kiku layer. |
| Can the lower-level LiveKit media path connect GPT-Live without the LiveKit Agents framework? | [#17](https://github.com/avinashboruah/Kiku/issues/17) | Run the audio path end to end; demonstrate a host-owned custom agent request/result and record integration limits. |
| What does GPT-Live and the chosen LiveKit setup receive, retain, or use? | [#17](https://github.com/avinashboruah/Kiku/issues/17), [#24 — Build Linux desktop demo with privacy controls](https://github.com/avinashboruah/Kiku/issues/24) | Review current provider/service terms and settings for audio, transcripts, context, retention, training use, and deletion. Verify the host disclosure and no-recording defaults. |
| Which Linux distribution, Python version, audio devices, and setup should Kiku support first? | [#13 — Specify Linux environment, Python version, and audio test setup](https://github.com/avinashboruah/Kiku/issues/13) | Check dependency compatibility, then test the chosen laptop microphone with headphones and speakers separately. Record requirements and limits. |
| Does the 300–400 ms aspiration fit real use? | [#27 — Run English spontaneous-speech baseline evaluation](https://github.com/avinashboruah/Kiku/issues/27), [#28 — Set acceptance targets and prioritize prototype fixes](https://github.com/avinashboruah/Kiku/issues/28) | Measure end-of-user-speech to first audible response across repeated human-speech scenarios. Use the baseline to set realistic targets. |
| How should explicit voice-session ending differ from an ordinary interruption? | [#15 — Define session states, failures, and recovery rules](https://github.com/avinashboruah/Kiku/issues/15), [#17](https://github.com/avinashboruah/Kiku/issues/17) | Test a clear spoken end request, an ordinary interruption, ambiguous wording, and the manual End control. Verify capture stops and the provider session closes. |
| How does the host give its own memory/context to the active voice session? | [#14 — Draft public Python API and event contracts](https://github.com/avinashboruah/Kiku/issues/14), [#23 — Implement host tool request and result routing](https://github.com/avinashboruah/Kiku/issues/23) | Define a host-supplied context/request interface; prove relevant app memory can be supplied without Kiku storing it across sessions. |

## Current product conclusion

We have not found a strong, proven reason to build Kiku on top of LiveKit. Keep broad implementation paused until issue #17 compares Kiku with direct LiveKit use. Continue only if evidence shows Kiku makes a reusable app integration meaningfully simpler or adds a needed session contract.
