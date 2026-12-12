# Code Locality

An [Agent Skills](https://agentskills.io)-compatible skill for designing, reviewing, and refactoring code so related flow stays close together while complexity is hidden behind deep, narrow boundaries.

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. A classless procedure in one source file, organized around one main function, is the default starting arrangement when a broader interface is not required. Introduce functions, objects, files, or subdirectories from the initial design—and retain existing boundaries—when their depth, state ownership, checkable contracts, verification needs, or synchronized rules provide a net benefit.

## Installation and version pinning

Releases use Semantic Versioning git tags (`v0.20.2`, etc.) documented in [CHANGELOG.md](CHANGELOG.md). Codex (`--ref`), Pi (`@tag`), and `git clone --branch <tag>` support direct tag pinning; marketplace and `npx skills` installs track `main` by default.

### Claude Code

Install from this repository's marketplace manifest (tracks `main`):

```bash
claude plugin marketplace add jungbl33/code-locality
claude plugin install code-locality@code-locality
```

For a pinned release or standalone skill install, clone at a tag and copy `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project):

```bash
git clone --depth 1 --branch v0.20.2 https://github.com/jungbl33/code-locality
cp -r code-locality/skills/code-locality ~/.claude/skills/code-locality
```

Invoke with `/code-locality` or let Claude Code activate it automatically.

### Codex

Install with Codex's bundled skill installer (pin `--ref v0.20.2` or pass `main`):

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo jungbl33/code-locality \
  --path skills/code-locality \
  --ref v0.20.2
```

Or copy `skills/code-locality` into `${CODEX_HOME:-$HOME/.codex}/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`. (Note: symlinking directly into a cloned repository that contains `.claude-plugin/plugin.json` causes Codex to namespace the skill as `$code-locality:code-locality`; copy `skills/code-locality` if you want bare `$code-locality`.)

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Global install pinned to a release tag
pi install git:github.com/jungbl33/code-locality@v0.20.2

# Project-local install into .pi/
pi install -l git:github.com/jungbl33/code-locality@v0.20.2
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest. Clone at a release tag and install from the local directory:

```bash
git clone --depth 1 --branch v0.20.2 https://github.com/jungbl33/code-locality
agy plugin install ./code-locality
```

Or register a local clone's `skills` directory in `~/.gemini/config/skills.json` (or `.agents/skills.json`), or copy `skills/code-locality` into `.agents/skills/code-locality` in your workspace.

### Cross-agent standard (`agentskills.io`)

Install via the open `skills` CLI (tracks `main`):

```bash
npx skills add jungbl33/code-locality
```

Or copy [skills/code-locality/](skills/code-locality/) (keeping its `references/` and `LICENSE.md` together) into `.agents/skills/code-locality` or `~/.agents/skills/code-locality`.

## Example prompts

> Use code-locality to reduce reading and state-tracking effort in this module, removing shallow wrappers, two-phase setup, and leaked field access while preserving behavior and public contracts.

> Use code-locality while designing this new service and its public API. Keep the main flow clear, wire dependencies explicitly (Pure DI), and choose deep boundaries for the state and invariants they own.

> Use code-locality to review this PR for circular dependencies, mutual tangles, overly wide interfaces, hidden ambient state, and unclear error or return contracts.

> Use code-locality to audit this worker's concurrency scopes, lock boundaries, retry loop, unbounded recursion, N+1 queries, and test readability.

## Core principles

The skill applies across languages, to new code and existing code. Snippets use Python notation for illustration; apply the same roles using the target language's syntax, documentation, and ownership conventions.

### Local flow, comments, and orientation

Name an expression at the end of its line when the name saves repeated interpretation:

```python
if total >= threshold and domestic:  # Eligible for free shipping
    waive_shipping_fee()
```

Use paired `region` markers (where appropriate for the codebase) to expose meaningful task boundaries and nested subtasks without marking every section uniformly:

```python
# region Calculate order amounts
subtotal = sum(item.price * item.quantity for item in items)
discount = calculate_discount(items)
total = subtotal + shipping_fee - discount
# endregion
```

Never use comments to excuse fixable flaws or substitute for checkable mechanisms—encode preconditions, invariants, and synchronization rules in types, valid construction, tests, or lint rules, and delete stale or apology comments while preserving public docs, helpful expression names, external cautions, and required safety proofs (such as Rust `// SAFETY:`). Check executable-logic orientation at each zoom level (~40–50 folded lines, ~7–15 sibling items, long-file navigation) strictly as **inspection triggers**, never as hard caps.

### Deep boundaries, duplication, and explicit control flow

Judge a boundary by depth: the internal representation, invariants, edge cases, algorithms, or cleanup it lets callers forget should clearly exceed the contract callers must know to use it safely. Reject shallow decomposition, shared-format temporal splits, flag-stuffed multiplexers, per-field getter/setter facades over leaked state, mutual-knowledge tangles, and tangled internals behind narrow entry points. Keep coincidental duplication separate—share duplicated rules only when they must move in lockstep (re-inlining diverging shared helpers while keeping lockstep rules shared), merge unnecessary forwarding layers, collapse speculative 1:1 wrappers, and group fast-changing features to be **easy to delete** while keeping stable foundational mechanisms **somewhat general-purpose**.

Keep control flow traceable from the call site: centralize orchestration branching and workflow mutation in parents while pushing pure calculations and genuine batch loops into leaves; keep query/predicate operations free of observable mutations (practical CQS); and avoid in-process event buses for ordered/fallible workflows, exceptions for normal branching, stacked order-sensitive decorators, import-time auto-registration, and deep inheritance hook ping-pong.

### Contracts, state, execution, and tests

- **Parse, don't validate & valid construction:** Parse untrusted external input once at trust boundaries into precise domain types, construct objects ready for use (avoiding two-phase init), and replace mutually exclusive boolean/nullable soup with explicit state variants.
- **Explicit dependencies (Pure DI) & disciplined config:** Avoid hidden process-global state, parse and validate config once at startup (or command entry) without soft-coded constants or silent unsafe defaults, and wire dependencies explicitly in plain code at the composition root.
- **Return dimensionality & error boundaries:** Eliminate unnecessary absence/error states without fake `void`, boolean blindness, sentinels, or silent swallowing; separate programmer bugs (fail fast) from operating errors (explicit contract, never debug-stripped `assert`); narrow `try`/`catch` blocks, add domain context with preserved cause across boundaries, and log once at the boundary that handles, recovers, or translates the failure (plus top-level background workers or FFI/protocol boundaries where cause details would otherwise be lost).
- **Structured concurrency, locks, and bounds:** Bind concurrent child tasks to lexical scopes (or explicit application-lifetime worker pools—never fire-and-forget orphan tasks or bare `Promise.all` as a structured scope), keep locks short and free of external I/O or callbacks, guard invariants across `await`/yield suspension points, enforce atomic check-and-act (no TOCTOU), compute live derived values from their source of truth, and put explicit upper bounds on externally driven loops, queues, retries, and recursion.
- **Clean refactors & locally readable tests (DAMP):** Delete obsolete internal paths and half-migrated fallbacks once callers switch; expose relevant inputs and concrete expectations inside each test (using thin boilerplate factories rather than hidden fixtures) and assert observable behavior rather than mocking private call order.

## Included guidance

| Resource | Covers |
| --- | --- |
| [Skill entrypoint](skills/code-locality/SKILL.md) | Orientation triggers, unified boundary earners, boundary depth, return dimensionality, anti-excuse comments, regions, values/naming, Pure DI/config, CQS, functions, objects, files, feature directories, local/explicit control flow, DAMP tests, and fresh-eyes audit. |
| [Decision examples](skills/code-locality/references/examples.md) | Fifteen concrete contrasts covering locality, regions, coincidental vs. synchronized duplication (de-DRY), extraction, inlining, early exits vs. positive bounds, callables, tangles, field leaks, temporal splits, multiplexers, error swallowing, batch control flow, traceable flow/Pure DI, boundary parsing/state variants, and DAMP tests. |
| [Contracts and data choices](skills/code-locality/references/contracts-and-data.md) | Finite-vs-open kind exhaustiveness, boundary parsing, wire-vs-domain models, valid construction, state variants, paired always-on integrity checks, Pure DI and startup config, call-site clarity, data processing units, easy-to-delete features vs. somewhat general-purpose mechanisms, and slow-boundary vs. measured optimization. |
| [Execution boundaries](skills/code-locality/references/execution-boundaries.md) | Lazy/deferred results, callback captures, resource cleanup scopes, structured concurrency (including JS/TS `Promise.all` caveats), lock locality, `await` cancellation safety, explicit upper bounds on external loops/queues/retries/recursion, indirect event-bus boundaries, narrow catches, error context/logging ownership, multi-step atomicity, and atomic whole-state replacement with stale-write guards vs. conditional updates/deduplicated deltas. |

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
