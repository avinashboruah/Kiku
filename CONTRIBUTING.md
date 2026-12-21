# Contributing to Kiku

Thanks for helping with Kiku. Kiku is a reusable voice engine. Keep changes aligned with the [project documents](README.md#project-foundations), especially the MVP, architecture, privacy, and evaluation plans.

## Before starting

- Pick an existing GitHub issue when the work is already planned. For new work, describe the problem and expected result in an issue first.
- Check the issue's milestone and dependencies. Ask before changing an agreed product decision or expanding scope.
- Keep Kiku focused on voice. Host applications own their agents, permissions, and application work.

## Making a change

- Keep the change focused on the issue and explain the user or developer problem it solves.
- Write code that is small, clear, and easy to change. Avoid repeated logic, unnecessary abstractions, unused dependencies, and features added “just in case.”
- Do not combine different responsibilities just to reduce line count.
- Update relevant documentation when behavior or a project decision changes.
- Do not commit credentials, private user data, audio recordings, or conversation transcripts.

## Checks and pull requests

The project is still defining its first implementation and test setup. Until setup instructions and checks are documented, do not invent commands or claim checks passed. Report what you changed and any checks you could not run.

When code checks are available, run the checks relevant to your change. Open a pull request with a short explanation, link the issue, summarize checks and results, and call out any behavior or privacy impact. Keep unrelated changes out of the pull request.

## Voice data and privacy

Follow [KIKU-006 — Privacy, Consent, and Audio Retention](docs/privacy-consent-retention.md). Kiku must not start capture without the host's explicit Start, save recordings or transcripts by default, or resume listening after connection recovery without the user's explicit Resume.
