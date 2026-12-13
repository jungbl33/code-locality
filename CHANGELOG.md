# Changelog

All notable changes to Code Locality are documented here. Release tags use Semantic Versioning (`v0.x.y`).

## [0.22.0] - 2026-12-13

### Added & Changed
- **Paired existence inquiry with open-ended representation inquiry (`skills/code-locality/SKILL.md`, 7.93 KB, strictly ≤ 8 KB):**
  - Unified four-face locality framing across **readers, state, callers, and the machine**, resolving conflicts by consequence.
  - Added discrepancy-driven open view shifting (*"Named levels and concerns are samples, not the list... What does this view lump together or pull apart, and what disappears if we change owner, representation, or timing?"*) paired with concrete axis inversions, `No discrepancy, no redesign`, and decisive-only reporting (*"report a view only if it changed the decision or ruled out a rival"*).
  - Restored scannable everyday craft cues without reopening the defensive-hardening ratchet: single-owner state & derived live values vs. historical snapshots / justified indexes; parent-sequenced workflow decisions & pure/batch leaves vs. caller-owned I/O/commit/cancellation loops; named mutating reads (`pop`, `claim`); misuse-resistant call-site shape (*"Read calls without declarations—could a plausible mistake run?"*, distinct types only when swaps are plausible **and costly**) explicitly separated from runtime guards, locks, and defensive copies (which remain governed by rigor calibration); and `wrapper types` added to ceremony-as-slop alongside restored `untrusted scale` and `deferred/streaming lifetimes` high-consequence triggers.
  - Promoted design-time cost awareness (`network ≫ disk ≫ memory ≫ CPU` and latency-critical threads) into `SKILL.md` so equally simple structural fixes land without profiler paralysis (and without unmeasured speed claims), paired with a self-contained conditional measurement workflow (`Locate`, `Compare`, `Decide`, `Guard`) covering waits vs. CPU/allocs, actual layout checks, diagnosis vs. tuning goals, semantically equivalent optimized builds, output consumption, cold vs. steady state, interleaved repeated runs without profiler overhead, end-to-end confirmation, displaced costs, unmeasured fallback, and stable work-bound regression checks.
- **Sharpened `references/consequential-boundaries.md` (6.92 KB, −11 B):** Replaced the misplaced general slow-boundary bullet at line 44 with **Preserve the unit of failure** (checking independent commit, failure, cancellation, retry, ordering, and streaming guarantees before batching or reordering).
- **Expanded repo-level evaluation & governance (`evals/premise-flip-cases.md`, `CONTRIBUTING.md`):** Added single-variable premise-flip Pairs 9–16 (processing unit, hidden temporal revision, unenumerated stroke/undo dimension, garbage-benchmark trap, attribution & scale, stable work-bound guards, everyday call-site shape vs. public positional API, derived state & lifecycle interaction), measurement ablation, multi-tier scannability, and pure-profiling trigger gates, plus `CONTRIBUTING.md` Rule 5 gating any future flat peer skill extraction on eval evidence of a distinct trigger.
- Updated `skills/code-locality/agents/openai.yaml`, `README.md`, `package.json`, and Claude/Antigravity plugin manifests to `0.22.0` while preserving single-skill standalone installation parity (`skills/code-locality/`, 14.85 KB combined).

## [0.21.0] - 2026-12-13

### Changed (Breaking architectural redesign)
- **First-principles rewrite of `skills/code-locality/SKILL.md` (26.2 KB → 7.6 KB; installed skill 87.4 KB → 14.6 KB, −83%):** Replaced the prescriptive rulebook and 8-item local boundary-earner checklist (which caused multi-round audits to act as local defensive-hardening linters on overbuilt workarounds) with an inquiry-driven judgment framework:
  - Recursive obligation-chain unwinding (*"If the only reason to keep X is that Y needs it, imagine removing both. Who would lose what?"*) scaling from expressions to subsystems and test harnesses without a fixed zoom checklist or mandatory report template.
  - Outward-and-inward rival comparison paired with a disconfirming-fact check (*"Find the fact most likely to reverse your preference and check it"*) so unverified rivals trigger verification or conditional recommendations rather than armchair deletionism.
  - Explicit **per-concern** risk calibration (consequence, visibility, reversibility, recovery cost), ceremony-as-slop symmetry, an anti-hardening brake across audit rounds, and decoupled thinking scope vs. interactive/autonomous execution authority.
  - Compact one-line anti-slop tests paired with an explicit anti-god-procedure counterweight and flatten-first reading.
- **Consolidated `references/` into one risk-gated specialist file (`skills/code-locality/references/consequential-boundaries.md`, 6.9 KB):** Merged the non-obvious high-consequence distinctions from `contracts-and-data.md` and `execution-boundaries.md` behind an explicit applicability gate, and removed `contracts-and-data.md`, `execution-boundaries.md`, and `examples.md` (36.4 KB) from the installed skill to eliminate micro-zoom anchoring.
- **Added repo-level governance and evaluation harness:** Added `evals/premise-flip-cases.md` (paired premise-flipping, multi-round anti-ratchet convergence, and reference ablation specs outside `skills/`) and `CONTRIBUTING.md` (skill-size discipline and one-in/one-out policy).
- Updated `README.md`, `agents/openai.yaml`, `package.json`, and Claude/Antigravity plugin manifests to `0.21.0`.

## [0.20.4] - 2026-12-13

### Added
- **Active-usage / liveness gate (`SKILL.md`, `README.md`):** Before investing refactoring effort in a subsystem or broad audit, verify whether it still has live consumers or active usage, and flag dormant or abandoned subsystems as retirement candidates instead of polishing dead contracts.
- **Non-vacuous behavioral test guard (`SKILL.md`, `README.md`):** Clarified under `## Finish the change` that newly added regression tests must fail when the guarded regression is introduced (non-vacuous fixtures, no implementation-coupled checks or masked assertions), preventing churn between structural audits and test-pruning passes.
- Bumped `SKILL.md`, `README.md`, and platform manifests to `v0.20.4`.

## [0.20.3] - 2026-12-12

### Changed
- **Two-way flatten-first workflow in `SKILL.md`:** Made the greenfield vs. brownfield structural workflow explicit in `SKILL.md` (`# Code Locality` and `## Decide what to change`): start new code flat when no broader interface is required, and when existing code within scope is fragmented into shallow helpers, forwarding layers, mutual-knowledge tangles, or leaky temporal splits, trace the affected steps as if inlined first, collapse unearned splits instead of patching around them, and retain, re-carve, or introduce only boundaries that satisfy an earner (or lift coordination to a caller when distinct owners remain). Count both added and removed navigation/coordination costs (`adds or removes`) while keeping small-change restraint and `"within task scope"` consistent across wrapper, helper, and file collapse rules.
- **Symmetric inspection cues and bidirectional closing audit (`SKILL.md`):** Added a fragmentation cue alongside concentration cues (`## Decide what to change`) guarded against mechanical flattening, aligned `## Judge boundary depth` and `## Make functions hide useful complexity` with inlining/flattening symmetry, and updated the closing `Caller-side audit` to verify that removing or reorganizing boundaries neither drops required guarantees nor exposes internals while removing splits defended only by habit or hypothetical future use.
- **Canonical earner pointers and in-place example links (`SKILL.md`, `references/examples.md`):** Replaced the stale partial earner summary in `SKILL.md` opening and the narrower exception list in Example 9 (`references/examples.md`) with pointers to `## What earns a boundary`, and added in-place links to Examples 1, 6, 9, 11, and 12 at their exact decision points.
- **Rewritten `README.md` aligned with `SKILL.md`:** Opened with concrete before/after examples (flattening shallow splits, separating diverging "DRY" helpers, and explicit state variants), aligned the two-way principle and summary points with all eight boundary earners and `v0.20.2` caveats (loop ownership, stale-write protection, permission isolation, caller-side audit), and bumped `SKILL.md`, `README.md`, and platform manifests to `v0.20.3`.

## [0.20.2] - 2026-12-12

### Fixed
- **Atomicity and stale-write preconditions for state replacement (`references/execution-boundaries.md`, `references/examples.md`):** Clarified that whole-state replacement prevents partial writes and lost updates only when paired with atomic commits (such as temp-file + `fsync` + rename or a single transaction) and stale-write protection (monotonic revision/ETag or serialization); added conditional updates (`If-Match` / CAS) and ordering caveats for non-commutative events alongside RFC 9110 §9.2.2, §9.3.4, and §13.1.1, and stated the rollback/idempotence premise on the retry loop in Example 13.
- **Restored two `v0.20.0` caveats in `SKILL.md`:** Restored the two-site lockstep-invariant unification rule and keeping genuinely lockstep rules shared when re-inlining diverging helpers (`## What earns a boundary`), and restored the *"where cause details would otherwise be lost"* qualifier on top-level worker/FFI logging in `SKILL.md` and `README.md`.
- **Codex symlink namespacing note (`README.md`):** Documented that symlinking directly into a cloned repository with `.claude-plugin/plugin.json` causes Codex to namespace the skill as `$code-locality:code-locality` (copy `skills/code-locality` for bare `$code-locality`).
- Updated `README.md`, `SKILL.md`, and platform manifests to `v0.20.2`.

## [0.20.1] - 2026-12-12

### Added
- **Unified `## What earns a boundary` section in `SKILL.md`:** Consolidated the previously scattered, drifting boundary-justification lists across `SKILL.md` and `references/contracts-and-data.md` into one canonical set of internal and external earners, eliminating wording drift without moving load-bearing rules out of the entrypoint.
- **In-place reference pointers across `SKILL.md`:** Added contextual links directly at error boundaries, `region` placement, boundary parsing/derived state, Pure DI/config, synchronized rules (wrong abstractions), valid construction/state variants, early exits, and DAMP tests so agents open the matching reference at the point of decision.
- **Whole-state replacement vs. deduplicated deltas (`references/execution-boundaries.md`):** Added guidance to prefer idempotent whole-state replacement when a single owner holds the target state and deduplicated deltas/events when multiple concurrent writers contribute independently, citing RFC 9110 §9.2.2.
- **`default_prompt` in `agents/openai.yaml`:** Aligned Codex/T3 UI metadata with the standard `openai.yaml` interface contract.

### Changed
- Aligned `SKILL.md` single-point logging wording with `references/execution-boundaries.md` (explicitly covering translation, top-level background worker, and FFI/protocol boundaries).
- Updated `README.md` and platform manifests (`package.json`, `.claude-plugin/{plugin,marketplace}.json`, `.antigravity-plugin/plugin.json`) to `v0.20.1`.

## [0.20.0] - 2026-11-26

### Added
- **Local and explicit control flow (`## Keep control flow local and explicit`):** Reject in-process event buses/pub-sub for ordered or fallible workflows, exceptions for normal domain branching, stacked order-sensitive decorators or import-time auto-registration, and deep inheritance hook ping-pong—reserving indirect dispatch for proven open-extension, observation-only, async-broker, language/pure-search, or thin framework boundaries.
- **Explicit dependencies (Pure DI), ambient state ban, and startup config discipline:** Reject hidden process-global state mutations and deep `now()`/`environ`/service-locator lookups; parse and validate configuration once at startup (or command entry for multi-command CLIs) without soft-coded constants or silent unsafe defaults; wire dependencies in plain code at the composition root while confining framework DI containers/UI contexts to boundary adapters and keeping observational diagnostics and cancellation/trace context out of pure calculations.
- **Trust-boundary parsing, valid construction, and explicit state variants:** Codified *Parse, don't validate* (separating wire/storage schemas once quirks pollute domain invariants without duplicating simple 1:1 CRUD DTOs), valid-from-construction factories over two-phase initialization, and tagged state variants over boolean/nullable soup.
- **Structured concurrency, lock locality, and `await` cancellation safety (`references/execution-boundaries.md`):** Bind concurrent tasks to lexical scopes or explicit application-lifetime worker pools (explicitly warning that JS/TS bare `Promise.all` is not a structured scope); keep locks short, encapsulated, and free of external I/O or callbacks; preserve invariants across suspension points and async microtask boundaries.
- **Error catch scope, failure context, and single-point logging:** Narrow `try`/`catch` blocks to expected operating errors, attach domain context with preserved cause across abstraction boundaries (never leaking secrets), and follow *handle or propagate, not both* (log once at the handling/isolation boundary).
- **Easy-to-delete features vs. somewhat general-purpose mechanisms:** Group fast-changing features by domain/feature boundary rather than technical-role folders, while designing stable foundational mechanisms with narrow, orthogonal interfaces that strip away caller-specific quirks.
- **Practical CQS, naming locality, refactoring hygiene, and DAMP tests:** Keep query/predicate/property operations free of observable mutations (explicitly naming atomic mutating reads like `pop`/`claim`), maintain consistent terminology and positive booleans (respecting idiomatic ecosystem names), delete obsolete internal paths and half-migrated fallbacks, keep tests locally readable (DAMP) and bound to observable behavior, and apply a fresh-eyes deletion audit that pushes recurring constraints into types, tests, or lint rules.
- **Anti-excuse comment guardrails and existing-repo `region` conventions:** Never use comments to excuse fixable flaws or replace checkable mechanisms (while preserving public contract docs, expression-naming comments, external cautions, and required safety proofs like Rust `// SAFETY:`), and respect established repositories that do not use `region` markers.
- **Examples 13–15 in `references/examples.md`** and expanded primary sources in `references/contracts-and-data.md` and `references/execution-boundaries.md`.

### Changed
- Reorganized `SKILL.md`, `references/contracts-and-data.md`, and `references/execution-boundaries.md` to reduce wall-of-text density, separate distinct principles into focused paragraphs, and deduplicate overlapping guidance across files (verified via independent adversarial re-audit and controlled real-OSS A/B refactors on `sindresorhus/p-queue` and `bottlepy/bottle`).
- Updated repository ownership and install URLs from `JaybinL33/code-locality` to `jungbl33/code-locality`.

## [0.19.3] - 2026-11-26

### Changed
- Sharpened the skill's stance on duplication and wrong abstractions in `SKILL.md` and `references/examples.md`: keep coincidental duplication separate on repetition alone (distinct from general-purpose deep operations), share duplicated rules only when they must move in lockstep (weighing missed-update risk against locality cost), and re-inline/duplicate shared helpers that accumulate caller-specific flags while keeping any lockstep rules shared.
- Added symmetric collapse/merge rules across `SKILL.md`, `references/contracts-and-data.md`, and `references/examples.md`: reject speculative extension layers, collapse thin 1:1 pass-through wrappers and always-constant options that protect no external contract, required signature, dependency/permission/state isolation, or genuine verification seam, and merge fragmented or forwarding-only files/layers within task scope unless import, dependency-direction, convention, framework, language, loading, packaging, or build boundaries warrant keeping them separate.
- Made computing cheaply derived live values from their single source of truth the default over storing duplicate mutable fields in `SKILL.md` and `references/contracts-and-data.md`, explicitly preserving point-in-time snapshots and owner-maintained materialized indexes/aggregates when scale or lookup frequency justifies them.
- Updated `README.md` and platform manifests to `v0.19.3`.

## [0.19.2] - 2026-11-26

### Fixed
- Corrected the Antigravity install command in `README.md` to clone locally before `agy plugin install ./code-locality`, removed the inaccurate `.claude-plugin/marketplace.json` note under Antigravity, used `${CODEX_HOME:-$HOME/.codex}` in the Codex install command, clarified which install methods support direct tag pinning, and fixed the `skills/code-locality/` folder link.
- Updated `README.md` headings, core principle summaries, example prompts, and guidance table to reflect all `v0.19` additions.
- Aligned headings and titles across `SKILL.md` and `references/*.md` (consistent `Contracts and data choices` title/links, `## Judge early exits and branching`, dedicated `## Bound externally driven loops, queues, and recursion`, parallel imperative headings in `contracts-and-data.md` and `examples.md`, and consistent Trap-vs.-Deep contrasts in Example 12).

## [0.19.1] - 2026-11-26

### Changed
- Improved `SKILL.md` discovery `description` to cover initial module/API design, structural reviews, deslopping (cycles, field leaks, shallow abstractions), and error/lifetime/batching/loop-bound judgments—with explicit negative exclusions for formatting-only edits, small scoped fixes, and factual questions, and without leaking workflow rules into the description.
- Aligned `agents/openai.yaml` (`short_description`) and plugin/package manifests to highlight both local flow and deep boundaries.

## [0.19.0] - 2026-11-26

### Added
- Sharp default + concrete escape-hatch rules drawn from TigerStyle and matklad's control-flow guidance:
  - Centralize orchestration branching (`if`/`match`) and workflow state mutation in parents while pushing pure calculations and genuine batch loops into leaf helpers (preserving domain-decision and representation-hiding leaves and caller-owned I/O loops).
  - Eliminate unnecessary absence or error states from boundary contracts by design, explicitly prohibiting out-param `void` faking, boolean blindness, ambiguous sentinels, silent error swallowing, and undocumented unchecked exceptions.
  - Separate programmer bugs (fail fast at the appropriate isolation boundary) from operating errors (explicit contract errors, never debug-stripped `assert`), plus always-on paired integrity checks on corruption-sensitive internal paths.
  - Local check-to-use locality paired with atomic check-and-act for concurrent/external state (preventing TOCTOU races), and concrete `index` / `count` / `size` distinctions.
  - Explicit upper bounds and limit-exceeded policies for externally driven loops, queues, retries, and untrusted-input recursion in `references/execution-boundaries.md`.
  - Call-site parameter clarity (distinct types, named args, focused options), explicit safety-critical options and rounding intent, and design-time slow-boundary resource awareness (`network → disk → memory → CPU`) vs. measured low-level optimization in `references/contracts-and-data.md`.
  - Top-down file reading order scoped to new files and deliberate reorganizations within task scope, and natural in-bounds / explicit compound-boolean contrasts in `Invert conditions` and Example 7.
  - Concrete top-down batch-netting contrast in Example 12 and source links for TigerStyle and matklad.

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
