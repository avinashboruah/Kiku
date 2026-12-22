# KIKU-007 — Prototype Evaluation Scenarios

**Project:** Kiku  
**Status:** Evaluation approach agreed — test execution and numeric targets pending  
**Version:** 0.1.0  
**Updated:** 2026-12-18

## Objective

Evaluate whether Kiku supports natural English conversation with real people while meeting its reliability, reuse, and privacy requirements. GPT Voice is the experience reference; this plan does not claim feature parity or define a measured comparison with that product.

Success requires both observable correct behavior and a comfortable conversational experience. One successful demonstration is not sufficient evidence.

## Requirements References

| Document | Evaluation responsibility |
|---|---|
| [KIKU-001 — Vision](vision.md) | Human-centered interaction, responsiveness, naturalness, and user control |
| [Purpose](purpose.md) | Reusable voice capabilities across host applications |
| [KIKU-002 — Conversational Behavior](conversational-behavior.md) | Listening, response delivery, interruptions, continuity, and meaningful acknowledgments |
| [KIKU-003 — MVP](mvp.md) | Required first-release capabilities and deferred scope |
| [KIKU-004 — Platform and Runtime](platform-and-runtime.md) | Desktop/Python integration through the public API and separate audio adapters |
| [KIKU-005 — Architecture](architecture.md) | Native audio flow, bounded queues, playback tracking, task routing, and host ownership of application work |
| [KIKU-006 — Privacy, Consent, and Audio Retention](privacy-consent-retention.md) | Permission, capture controls, explicit recovery, temporary data, and default logging behavior |

This plan tests those decisions. It does not silently change them. Where an older foundational document leaves a choice open, use the specific agreed direction in the later architecture or privacy document and record any unresolved conflict before testing.

## Language and Human Speech

Use **English first**. Mixed-language evaluation is deferred to a later stage.

Give participants situations rather than exact sentences to read. They choose their own wording, pause naturally, hesitate, correct themselves, and interrupt where it feels appropriate. Do not remove those features from the input before evaluating the interaction.

Include different English accents and speaking speeds. Record the coverage actually tested rather than claiming support for every accent or environment.

Short sample phrases illustrate a situation only; they are not required scripts. Combine guided situations with free conversation to find behavior the planned scenarios miss. Synthetic or scripted tests may support engineering checks, but they do not replace human evaluation of conversational quality.

## Evaluation Scenarios

| ID | Situation given to the participant or tester | Expected outcome | Main references |
|---|---|---|---|
| E01 | Ask a simple question, then request more detail. | Brief useful first answer, appropriate expansion, and natural phrasing and pacing. | KIKU-001, KIKU-002 |
| E02 | Think aloud and pause before finishing a request. | Kiku allows continuation without routinely jumping in or treating a pause as confusion. | KIKU-002, KIKU-005 |
| E03 | Change a detail while speaking, such as a date or quantity. | The latest meaning guides the response. A correction after execution begins does not falsely imply completed work was undone. | KIKU-002, KIKU-005 |
| E04 | Make an ambiguous request; separately test an unclear audio segment. | Kiku asks a focused clarification question appropriate to meaning or audio uncertainty. | KIKU-002 |
| E05 | Interrupt a spoken answer at a natural moment. Also resume speaking before an answer starts. | Playback yields promptly, pending outdated responses are suppressed, and canceled audio does not return. | KIKU-002, KIKU-005 |
| E06 | Ask a follow-up after cutting an answer short. | Kiku uses relevant context without assuming that unplayed content was delivered or repeating unnecessarily. | KIKU-002, KIKU-005 |
| E07 | Start a host application task, then ask a related question while it runs. | Conversation can continue; Kiku routes host-reported updates without taking ownership of task execution or speaking over the user. | KIKU-003, KIKU-005 |
| E08 | Ask to stop speech, then separately ask to cancel application work. | Speech interruption and task cancellation remain distinct. Cancellation claims match the host's actual outcome. | KIKU-005 |
| E09 | Experience a deliberately delayed response or host task. | Any acknowledgment is useful and truthful; no repetitive filler or premature claim of completion. | KIKU-002, KIKU-005 |
| E10 | Continue a conversation while the tester slows or disconnects the network. | Affected audio pauses, the host reports trouble, queues remain bounded, and recovery requires explicit Resume without stale replay or duplicate application actions. | KIKU-005, KIKU-006 |
| E11 | Speak and interrupt using headphones, then repeat using laptop speakers. | Generated speech does not falsely count as user interruption; genuine speech remains usable under the supported conditions. | KIKU-003, KIKU-005 |
| E12 | Start, stop, forget permission, and attempt to start again. Test changed processing choices too. | No surprise listening. Explicit Start is required; forgotten permission or changed processing choices require renewed permission. | KIKU-006 |
| E13 | End a session and inspect default files and diagnostics; include a failure run. | No default audio recordings, permanent transcripts, or log files. Diagnostic events exclude content and credentials; session cleanup respects host-owned records. | KIKU-006 |
| E14 | Run a second minimal Python host through the public API. | The same core works without application-specific changes; audio, state, errors, and controls remain usable. | Purpose, KIKU-003, KIKU-004 |

Use a controlled host tool or test application for task scenarios. The evaluation must distinguish host behavior from Kiku's routing and voice behavior, and provider limitations from local playback failures.

## Two Scorecards

### Observable Behavior and Timing

- Measure the time from the end of the user's turn to the first substantive audible response. Record how the turn endpoint was identified.
- Measure time from the onset of an interruption to playback stopping, with audio-system timing precision noted.
- Record acknowledgment timing separately; an early filler must not conceal a slow substantive answer.
- Count premature responses, missed turns, false interruptions, stale playback, and failed interactions.
- Check whether corrections, task results, and cancellation outcomes were represented correctly.
- Observe queue growth, connection recovery, and provider/host usage where available.

Report repeated-run results, including slower interactions and failures rather than only an average or best case. Distinguish audio generated, received, queued, and played. Playback does not prove that the participant heard or understood it.

The **300–500 ms silence window** is an initial turn-ending evaluation setting from KIKU-002. It is not a guaranteed end-to-end response time or a universal pass threshold.

### Participant Experience

Ask participants in plain language:

- Did Kiku give you enough time to finish thinking?
- Did it cut you off or fail to yield when you interrupted?
- Did waiting feel awkward?
- Did the voice's pacing, tone, and answer length fit the conversation?
- Did it understand your correction and follow-up?
- Were acknowledgments helpful or distracting?
- Did you feel in control of listening and stopping?

Naturalness does not require inserting “hmm” or other fillers. Silence can be the appropriate listening behavior. Feedback should identify specific moments rather than merely label the whole session “human-like.” A numeric participant-rating scale, if used, remains to be selected.

## Critical Behavior Checks

Require **zero observed violations in the evaluated runs** for:

- Capture restarting without the required Start, Resume, or renewed permission.
- Canceled response audio returning after interruption.
- Claims that a task succeeded or was canceled without a supporting host result.
- Default creation of audio recordings, permanent transcripts, or persistent log files.

Any observed violation blocks acceptance of the tested configuration until addressed and retested. Zero observed violations is bounded test evidence, not proof that failure is impossible.

## Test Method and Evidence

1. Record the prototype version, provider/model configuration, host application, audio device, operating system, network conditions, and relevant audio/turn settings.
2. Run the guided scenarios with spontaneous human wording. Repeat using different wording and participants where available.
3. Evaluate headphones and laptop speakers separately, identifying supported conditions and restrictions.
4. Include free conversation to uncover unexpected failures.
5. Collect timing/event evidence and participant feedback. Record whether each outcome passed, failed, or could not be evaluated, with a brief explanation.
6. Establish a baseline before selecting numeric release targets. Repeat relevant scenarios after changes and compare results under known conditions.

The evaluation record should identify scenario, configuration, observed result, measurements, participant feedback, and follow-up action. Use participant codes rather than unnecessary personal identifiers. Summarize behavior without copying private spoken content into technical logs.

Participant count, repetitions, network test profiles, and numeric pass criteria must be defined before a formal acceptance run. An initial baseline is exploratory and must not be reported as release acceptance.

## Privacy During Evaluation

Live human evaluation does not require saved audio. Apply KIKU-006's consent, Start/Stop/Resume, and default no-recording rules throughout testing.

If recordings are needed for repeatability, agree separately on permission, purpose, access, storage location, retention period, and deletion before collecting them. This plan does not authorize recording or add a production recording feature to the MVP.

Evaluation results are deliberate test artifacts, distinct from default application logs. Keep them minimal and exclude secrets, raw audio, and unnecessary conversation content. Retention for collected participant feedback and any optional recordings remains to be specified.

## Remaining Decisions

- Linux audio devices and supported test conditions for the selected GPT-Live and LiveKit setup.
- Participant coverage and number of repetitions per scenario.
- Measure voice response-start time from the end of user speech to first audible assistant speech. Treat 300–400 ms as an aspiration only; set pass/fail targets after baseline measurement.
- Numeric interruption and reliability targets following baseline measurement.
- Feedback rating method, if a scale is used.
- Retention and access policy for evaluation artifacts; separate recording approval if recordings are needed.

The agreed approach is English-first evaluation using situation-guided spontaneous speech, repeated technical checks, and human feedback. Implementation and evaluation results remain pending.
