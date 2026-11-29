# Changelog

## [Unreleased]

## [4.1.0] - 2026-11-29

- Support `jooservices/dto` v4 alongside v3; install `ext-mbstring` when using DTO v4.
- Lock the official DTO v4.0.0 release, upgrade PHPMD to v3, and refresh other
  dependencies to their latest compatible releases; Composer audit reports no advisories.
- Document how to pass a generated pool to the optional `jooservices/client`
  integration and how to use the CLI.
- Keep unique batch results unique even when the configured history window is
  smaller than the batch.
- Test DTO v3 in a separate pull-request CI job while the main quality gate
  uses the DTO v4 lock.

## [4.0.0] - 2026-09-09

- Rebuild generation around coherent, checksummed dataset profiles.
- Add deterministic instance-first generation, batch uniqueness, matrix access,
  immutable fluent requests, and a stable non-interactive CLI.
- Remove the archived 1.x template, bot, global state, and class-string APIs.
- Add generator-bound fluent builders, string pools, stable profile identities,
  and complete control-character validation.

The 1.x repository history is archived and is not an ancestor of this rebuild.
