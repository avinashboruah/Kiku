# Instructions for coding agents

Read the relevant project documents in the README before changing product behavior. Use the GitHub issue as the task boundary. If instructions conflict, stop and report the conflict instead of silently changing an agreed decision.

## Kiku decisions to preserve

- Kiku is a reusable voice engine; Poiesis is one possible host application.
- The MVP targets a Linux desktop/Python application.
- Native real-time speech-to-speech is the MVP conversation path. Provider choice is still open.
- Kiku owns voice-session behavior. The host owns application agents, permissions, task execution, and application storage.
- User interruption stops speech; it does not automatically cancel host work.
- After connection loss, capture stays paused until the user explicitly resumes.
- No persistent audio recordings, transcripts, or diagnostic log files by default.
- Persistent conversation memory across sessions is outside the MVP.

## Code quality

- Write the smallest clear change that solves the current issue.
- Reuse existing code when it truly shares the same behavior. Do not copy logic unnecessarily.
- Avoid speculative features, unnecessary abstraction layers, unused dependencies, dead code, and duplicate configuration.
- Keep responsibilities clear. Do not compress separate jobs into one confusing component just to reduce line count.
- Match established project style once code and conventions exist. Do not invent broad conventions for code that does not exist yet.

## Work and reporting

- Inspect the relevant files and issue before editing.
- Keep changes scoped; update documentation when agreed behavior changes.
- Protect credentials and user data. Never add raw audio or conversation content to default logs.
- Run only checks that are defined and available. Do not claim a check passed unless it ran successfully.
- In the final report, state what changed, checks run, and remaining questions or limitations.
