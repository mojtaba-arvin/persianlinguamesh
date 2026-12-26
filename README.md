# PersianLinguaMesh

**A reusable Persian-language and conversation-processing package concept built on VoxPipe.**

PersianLinguaMesh is intended as a shared package or extension for Persian-language and conversation processing in the VoxPipe ecosystem. Its current public description is:

> پردازش زبان و مکالمه فارسی بر پایه VoxPipe

This repository is at the documentation and product-discovery stage. The package direction does not establish a separate hosted service, standalone application, or implemented processing pipeline.

## Package intent

The established scope is deliberately narrow:

- Persian-language processing;
- conversation-processing support;
- reuse as a package or extension built on [VoxPipe](https://github.com/mojtaba-arvin/voxpipe).

The exact tasks, package boundary, interfaces, data contracts, runtime behavior, and supported language behavior remain undecided. No API or SDK contract is claimed.

## Relationship to VoxPipe

The intended relationship is that PersianLinguaMesh extends or packages reusable Persian-language and conversation-processing capability for VoxPipe. The precise integration boundary and ownership of responsibilities have not been established. This repository does not claim that VoxPipe already consumes a published PersianLinguaMesh package.

## Current project status

The repository currently contains the inherited engineering baseline and product-discovery documentation. It does not establish that the following exist:

- a published package, SDK, API, or installable artifact;
- a supported NLP task list, tokenizer, normalizer, parser, classifier, or conversation model;
- speech recognition, transcription, translation, text-to-speech, or audio processing;
- a language model, training dataset, evaluation benchmark, or accuracy guarantee;
- a separately deployed service, hosted endpoint, or production runtime;
- defined data-retention, privacy, security, or compliance controls for conversation content.

These are not accepted requirements or delivered capabilities. See [capability scope](docs/capability-scope.md) and [product discovery questions](docs/product-discovery-questions.md).

## Product documentation

- [Product overview](docs/product-overview.md) — the package concept and its current status.
- [Capability scope](docs/capability-scope.md) — established intent and unknowns.
- [VoxPipe integration boundary](docs/integration-boundary.md) — questions about package responsibility and integration.
- [Hypothesized usage scenarios](docs/user-journeys.md) — discovery hypotheses, not implemented workflows.
- [Product discovery questions](docs/product-discovery-questions.md) — decisions that need evidence before requirements are accepted.
- [Documentation index](docs/product-documentation-index.md) — navigation across product documents.
- [Product positioning](docs/project-positioning.md) — public description and package positioning.

## Engineering baseline

This repository retains its inherited engineering and agent-work governance while the package contract is discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a PersianLinguaMesh product capability.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Contributing

Keep package boundaries explicit. Do not add a dependency, interface, processing stage, or runtime assumption without a reviewed decision and evidence. Use synthetic text in public examples and tests; never publish private conversation content.

See [CONTRIBUTING.md](CONTRIBUTING.md), [repository governance](docs/repository-governance.md), and [security policy](SECURITY.md).

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
