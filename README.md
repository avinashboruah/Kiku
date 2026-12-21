# Kiku

A modular, reusable real-time voice engine for natural conversations between humans and AI.

Initially intended to power Poiesis, Kiku aims to support other agents and applications independently of any single model, framework, or provider.

Kiku is currently in the planning stage. These documents describe its intended direction, not implemented capabilities.

## Project foundations

- [Vision](docs/vision.md): the future Kiku aims to enable and the principles that guide it.
- [Purpose](docs/purpose.md): the problem Kiku exists to solve, its proposed scope, and how to judge its usefulness.
- [Conversational behavior discussion](docs/conversational-behavior.md): completed agenda decisions for listening, responding, interruptions, continuity, and success criteria.
- [MVP](docs/mvp.md): desktop/Python scope, package and demo structure, validation goals, and deferred capabilities.
- [Initial platform and runtime](docs/platform-and-runtime.md): asynchronous Python library, host integration, audio boundaries, and runtime decisions.
- [Architecture](docs/architecture.md): native speech-to-speech conversation path, application agent integration, and remaining architecture decisions.
- [Privacy, consent, and audio retention](docs/privacy-consent-retention.md): agreed voice-data defaults, ownership, cleanup, and remaining provider checks.
- [Prototype evaluation scenarios](docs/prototype-evaluation.md): English-first human conversation tests, technical measurements, participant feedback, and acceptance planning.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance. [AGENTS.md](AGENTS.md) gives coding agents project rules. [.gitignore](.gitignore) excludes local Python output and secrets from Git.

The MVP targets a Linux desktop/Python application, with Kiku running as an asynchronous library inside the host process. It uses native real-time speech-to-speech; Kiku is reusable across host applications, with Poiesis as one possible example. The supported Python version, provider, and detailed API contracts remain to be selected.

## License

Kiku is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
