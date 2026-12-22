# KIKU-010 — Initial Voice Provider Evaluation

**Project:** Kiku  
**Status:** Initial provider selected — prototype validation pending  
**Version:** 0.1.0  
**Updated:** 2026-12-22  
**Related issue:** [#10 — Evaluate and select initial voice provider](https://github.com/avinashboruah/Kiku/issues/10)

## Purpose

Choose one provider setup for the Linux/Python MVP. Kiku's agreed conversation path is native real-time speech-to-speech. The provider must support a natural live conversation, while Kiku keeps control of session behavior and the host keeps control of application agents and work.

This document records candidates and what must be checked. It does not claim that any provider already meets Kiku's quality or latency goals.

## What we compare

- English speech support and natural conversation.
- Live audio input and spoken output.
- User interruption, stopping output, and keeping session context correct.
- Python integration on Linux.
- Host-controlled tools or application work, where supported.
- Price, service limits, privacy, and provider-specific restrictions.

Published latency claims are not enough to prove Kiku's performance. Measure the chosen setup using the same Kiku scenarios, machine, audio setup, and network. Current prices and service terms can change; check the linked provider pages before use.

## Candidates

| Candidate | Why it is worth checking | Main concern for Kiku |
|---|---|---|
| **Haru-4B, run locally** | Open weights and code under Apache 2.0; native full-duplex speech; useful for learning and a local experiment without a per-minute cloud bill. | The project describes Haru-4B as a research model, and says it is not a reliable source of facts or instruction-following assistant. Its published quick start asks for about 12 GB NVIDIA GPU memory, above the project's currently reported 6 GB laptop GPU. It may not suit the host-tool flow or run well on the current laptop. |
| **OpenAI GPT-Live** | OpenAI's live voice API. It supports full-duplex conversation and can send application work to a separate backend agent, which matches Kiku's host-owns-work boundary. Selected as the first hosted model for the prototype. | GPT-Live is an API product, separate from the ChatGPT/GPT Voice app. Check Linux/Python fit for Kiku's audio adapters, session and interruption controls, billing, and data behavior. |
| **OpenAI Realtime API** | Native speech-to-speech, conversation state, interruptions, and tools. It is a close alternative from the same provider. | This is a separate API from GPT-Live, with different session and agent arrangements. Check whether its direct session model gives Kiku and the host the control boundaries they need. Usage is metered; review current pricing and data controls. |
| **Google Gemini Live API** | Google's Live family includes a turn-based dialogue model and a full-duplex model; it offers tools and Python/server integration options. Useful cloud alternative. | Features differ by model and API surface. Check interruption/context behavior, tool flow, account and regional availability, current prices, quotas, and data terms. Do not assume the free tier has production-like privacy or limits. |
| **Amazon Nova 2 Sonic** | Native bidirectional speech conversation, tool support, and controllable turn-taking through Bedrock. | Requires AWS/Bedrock setup and billing. Check region availability, Python integration, stream limits, actual latency from the user's location, and data settings. |

### Cost shape

| Candidate | How cost works | Kiku note |
|---|---|---|
| Haru-4B | No model API bill when run locally; needs suitable hardware and power. | Hardware is the current blocker: the published quick start asks for about 12 GB GPU memory. |
| GPT-Live | Session duration is billed separately from backend model and tool work. At the time of this update, OpenAI lists $0.05/minute active and $0.02/minute standby for GPT-Live 1.1. | A live session has a direct time cost, even before backend work. Check the current rate before use. |
| OpenAI Realtime | Audio and text are billed by token use. | Different billing shape from GPT-Live session time. |
| Gemini Live | Token billing; exact rates depend on the chosen model and input/output. | Compare with a measured conversation, because session context and usage affect cost. |
| Nova Sonic | Bedrock token billing for audio and text, with rates depending on model and region. | AWS account and region setup are part of the cost decision. |

Haru on Kaggle is only a possible short experiment if a suitable GPU session is available. Kaggle notebook sessions have limits, so they are not a dependable always-on provider for Kiku.

## Decision

Select **OpenAI GPT-Live as Kiku's first hosted speech-to-speech provider for the MVP prototype**. It matches the real-time voice goal and separates the spoken conversation from backend reasoning and tools. The app still owns its agent and application work.

Keep **Haru-4B as a local feasibility experiment**, not the MVP provider. Its research limitations and current GPU memory requirement make it a poor first MVP choice for the reported laptop.

Keep OpenAI Realtime, Gemini Live, and Nova Sonic as alternatives. Do not build multiple provider integrations for the MVP. LiveKit is the real-time platform, not the voice model. Kiku's initial design uses lower-level LiveKit media tools; it does not use the LiveKit Agents framework.

“GPT Voice” names the experience Kiku wants to approach. It is not the API name. GPT-Live and the Realtime API are two different OpenAI developer products with their own capabilities, controls, pricing, and terms.

## Prototype validation checks

The following checks belong to prototype validation. They do not block this initial provider selection; record results in [KIKU-007 — Prototype Evaluation Scenarios](prototype-evaluation.md):

- Check live input and progressive spoken output through the Linux/Python + LiveKit setup.
- Test normal speech, pauses, self-correction, follow-up questions, and interruption. GPT-Live is model-driven during turn-taking; check whether stopping local playback and its context behavior meet Kiku's requirements.
- Check that the host still owns tool execution and application work.
- Measure response-start time, interruption-stop time, failures, and actual usage. Record model, configuration, network, and limits.
- Review current cost, quotas, availability, retention, training use, and deletion controls against [KIKU-006 — Privacy, Consent, and Audio Retention](privacy-consent-retention.md). Do not promise controls the provider does not offer.
- Check the selected setup against [KIKU-003 — MVP](mvp.md) and the integration boundaries in [KIKU-005 — Architecture](architecture.md).

## Decision record

| Decision | Current state |
|---|---|
| Conversation path | Native real-time speech-to-speech — agreed in KIKU-005 |
| First local experiment | Haru-4B — hardware feasibility only; not the MVP provider |
| First hosted MVP provider | OpenAI GPT-Live — selected for the first prototype |
| LiveKit role | Media/session platform; not a speech model provider |
| LiveKit Agents framework | Excluded from the initial Kiku design; use lower-level media tools |
| Alternatives | OpenAI Realtime, Gemini Live, and Nova Sonic — not selected for the first prototype |
| Multiple providers in MVP | No — start with GPT-Live; add another only when a real need is established |

## Sources

- [Haru project, requirements, limitations, and license](https://github.com/higurashi-ai/Haru)
- [OpenAI GPT-Live guide](https://developers.openai.com/api/docs/guides/live)
- [OpenAI GPT-Live delegation](https://developers.openai.com/api/docs/guides/live-delegation)
- [OpenAI Realtime guide](https://developers.openai.com/api/docs/guides/realtime)
- [OpenAI Realtime conversations](https://developers.openai.com/api/docs/guides/realtime-conversations)
- [OpenAI pricing](https://developers.openai.com/api/docs/pricing)
- [OpenAI voice latency and cost guidance](https://developers.openai.com/api/docs/guides/voice-latency-cost)
- [OpenAI API data controls](https://developers.openai.com/api/docs/guides/your-data)
- [Gemini Live API](https://ai.google.dev/gemini-api/docs/live)
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Amazon Nova 2 Sonic guide](https://docs.aws.amazon.com/nova/latest/nova2-userguide/using-conversational-speech.html)
- [Amazon Nova pricing](https://aws.amazon.com/nova/pricing/)
- [Amazon Bedrock privacy and security](https://aws.amazon.com/bedrock/security-privacy-responsible-ai/)
- [Kaggle notebook session information](https://www.kaggle.com/docs/notebooks)

## Remaining work

Issue #10's comparison and initial selection are recorded here. Prototype, cost-in-use, interruption, privacy, and LiveKit integration checks remain implementation work; report their results in the prototype evaluation and architecture records.
