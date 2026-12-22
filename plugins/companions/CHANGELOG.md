# Changelog

All notable changes to the `companions` plugin are documented in this file. The plugin has its own version and is tagged `companions-vX.Y.Z`. Changes up to 0.9.4, when both plugins shared one version, are in the repository's root [`CHANGELOG.md`](../../CHANGELOG.md).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.9.5] - 2026-12-22

### Changed

- **Breaking:** the protocol reference says `list_params` reports `max_companion_steps`, and no longer names `pause_cycle_cap` and `max_tool_iters`, which API 0.12.0 removes from its limits. Migration: none for users; read the step limit from `max_companion_steps`.
- The protocol reference no longer says that a partial result carries `balance_after` and a cancelled result the net `cost`, which API 0.11.0 removed: with `show_cost` on, they are `extra.balance_after` and `extra.cost`.

[Unreleased]: https://github.com/morfa-ai/companions/compare/companions-v0.9.5...HEAD
[0.9.5]: https://github.com/morfa-ai/companions/releases/tag/companions-v0.9.5
