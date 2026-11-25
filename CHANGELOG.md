# Changelog

All notable changes to Code Locality are documented here. Release tags use Semantic Versioning (`v0.x.y`).

## [0.18.0] - 2026-11-26

### Added
- Unified `Judge boundary depth` criteria across functions, objects, files, and modules, explicitly blocking shallow decomposition, shared-format temporal splits, collapsed flag/action multiplexers, silent error swallowing, and tangled internals behind narrow facades.
- Zoom-level orientation triggers (folded-region line count, sibling item counts, long-file navigation cues) framed strictly as inspection triggers rather than hard caps, with explicit anti-gaming guards and flat uniform-collection exceptions.
- Guidance for mutual-knowledge cycles without file cycles (`tangle`), field leaks vs. per-field getter/setter facades, and directory grouping.
- Numbered index and concrete Examples 11–12 in `references/examples.md`.
- Cross-agent packaging and version metadata (`metadata.version` in `SKILL.md`, `.claude-plugin/plugin.json` & `marketplace.json` for Claude Code, `.antigravity-plugin/plugin.json` for Antigravity, `package.json` for Pi, and `CHANGELOG.md`).

### Changed
- Tightened reference trigger routing in `SKILL.md` to cover inlining, early exits, lazy/streaming results, multi-step atomicity/rollback, and speculative extensibility.
- Deduplicated overlapping guidance between `SKILL.md` and `references/contracts-and-data.md`.
- Restored explicit non-uniform region marking, inferable expression naming, and indentation-only early-exit cautions.

## [0.17.0] - 2026-11-10

### Added
- `references/execution-boundaries.md` covering completed results vs. lazy producers/deferred work, callback captures, resource cleanup lifetimes, concurrency obligations, and failure/retry ambiguity.

### Changed
- Expanded `references/contracts-and-data.md` with consumer-guarantee matching and dependency/substitution contract guidance.
- Refined `SKILL.md` values, state, and reference trigger conditions.

## [0.16.0] - 2026-11-09

### Changed
- Clarified in `SKILL.md` and `README.md` that the classless single-file procedure is a default starting arrangement subordinate to actual reading, state-tracking, and contract benefits from initial design.

## [0.15.0] - 2026-11-09

### Added
- Initial repository release of the language-independent `code-locality` skill (`SKILL.md`, `references/examples.md`, `references/contracts-and-data.md`, `agents/openai.yaml`, and `LICENSE.md`).
