# Changelog

All notable changes to the `portal` plugin are documented in this file. The plugin has its own version and is tagged `portal-vX.Y.Z`. Changes up to 0.9.4, when both plugins shared one version, are in the repository's root [`CHANGELOG.md`](../../CHANGELOG.md).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.10.0] - 2026-12-21

### Removed

- **Breaking:** the `perspective` and `brainstorm` skills are removed, and `/portal:perspective` and `/portal:brainstorm` no longer exist. The plugin ships one skill, `using-companions`, which now covers a second opinion, a critique, several independent views and a brainstorm. A brainstorm runs as rounds in the conversation, with a stop for the user after each round; it no longer writes the charter and idea files under `docs/companions/brainstorm/<slug>/` and has no charter checkpoint. Migration: ask for any of them in plain words; the `using-companions` skill starts and follows the right path. Portal 0.13.3 or later is needed: an older Portal still looks for the two removed skills.

### Added

- The `using-companions` skill has a section "How to speak to a Companion": one register, a colleague who owns the situation; a prompt of one to three settled sentences with the outcome, context and constraints, the material as it is, one open question about what could happen, and a freedom clause; nothing about who the Companion is, how to answer, or a verdict; what to do when an answer turns to auditing or echoes the material's words; and how to run rounds in separate threads. A critique or second opinion is asked forward.
- The skill judges the user's input before a consultation. It sends the user's original material and words when the input states the outcome, holds the material and needs no context only the agent has; otherwise it helps the user write the message and shows any part it wrote itself before consulting.
- The skill tells the agent how to present and read answers: keep each Companion's coined nouns and disagreement, show several answers side by side with shared ground, tensions and a labelled synthesis; one run is a hypothesis about a Companion, agreement is weak evidence, and the Companion that argues best is a reason to check harder. It offers a settling test on a closed case with a known outcome, with each Companion run at least twice.

### Changed

- The `using-companions` skill no longer repeats what the server instructions and the tool descriptions already tell the agent (choosing `main` and `participants`, paging the directory, billing and collecting runs, declaring tools, cancelling), and the protocol reference keeps only how to continue a thread, the statuses `ambiguous`, `decision` and `failed`, the error format and partial answers.
- **Breaking:** the protocol reference no longer names `cost` and `balance_after` in partial, failed and cancelled results, which API 0.11.0 and Portal 0.12.0 removed, no longer quotes the partial-answer hints and says to act on `partial_reason`. It no longer names the partial reason `pause_cycle_cap`, which API 0.12.0 removes, and names `content_withheld`. The `discover` and `setup` commands no longer promise a price band or an expected cost. Migration: none for users; an account that turns on `show_cost` still sees the cost of a run.

[Unreleased]: https://github.com/morfa-ai/companions/compare/portal-v0.10.0...HEAD
[0.10.0]: https://github.com/morfa-ai/companions/releases/tag/portal-v0.10.0
