# Code Locality

An [Agent Skills](https://agentskills.io)-compatible skill for designing, reviewing, and refactoring code so related flow stays close together while complexity is hidden behind deep, narrow boundaries.

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. A classless procedure in one source file, organized around one main function, is the default starting arrangement when a broader interface is not required. Introduce functions, objects, files, or subdirectories from the initial design—and retain existing boundaries—when their depth, state ownership, checkable contracts, verification needs, or synchronized rules provide a net benefit.

## Installation and version pinning

Releases use Semantic Versioning git tags (`v0.19.3`, etc.) documented in [CHANGELOG.md](CHANGELOG.md). Codex (`--ref`), Pi (`@tag`), and `git clone --branch <tag>` support direct tag pinning; marketplace and `npx skills` installs track `main` by default.

### Claude Code

Install from this repository's marketplace manifest (tracks `main`):

```bash
claude plugin marketplace add JaybinL33/code-locality
claude plugin install code-locality@code-locality
```

For a pinned release or standalone skill install, clone at a tag and copy `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project):

```bash
git clone --depth 1 --branch v0.19.3 https://github.com/JaybinL33/code-locality
cp -r code-locality/skills/code-locality ~/.claude/skills/code-locality
```

Invoke with `/code-locality` or let Claude Code activate it automatically.

### Codex

Install with Codex's bundled skill installer (pin `--ref v0.19.3` or pass `main`):

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo JaybinL33/code-locality \
  --path skills/code-locality \
  --ref v0.19.3
```

Or copy `skills/code-locality` into `${CODEX_HOME:-$HOME/.codex}/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`.

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Global install pinned to a release tag
pi install git:github.com/JaybinL33/code-locality@v0.19.3

# Project-local install into .pi/
pi install -l git:github.com/JaybinL33/code-locality@v0.19.3
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest. Clone at a release tag and install from the local directory:

```bash
git clone --depth 1 --branch v0.19.3 https://github.com/JaybinL33/code-locality
agy plugin install ./code-locality
```

Or register a local clone's `skills` directory in `~/.gemini/config/skills.json` (or `.agents/skills.json`), or copy `skills/code-locality` into `.agents/skills/code-locality` in your workspace.

### Cross-agent standard (`agentskills.io`)

Install via the open `skills` CLI (tracks `main`):

```bash
npx skills add JaybinL33/code-locality
```

Or copy [skills/code-locality/](skills/code-locality/) (keeping its `references/` and `LICENSE.md` together) into `.agents/skills/code-locality` or `~/.agents/skills/code-locality`.

## Example prompts

> Use code-locality to reduce reading and state-tracking effort in this module, removing shallow wrappers and leaked field access while preserving behavior and public contracts.

> Use code-locality while designing this new service and its public API. Keep the main flow clear and choose deep boundaries for the state and invariants they own.

> Use code-locality to review this PR for circular dependencies, mutual tangles, overly wide interfaces, and unclear error or return contracts.

> Use code-locality to audit this worker's retry loop, unbounded recursion, N+1 queries, and resource cleanup boundaries.

## Core principles

The skill applies across languages, to new code and existing code. Snippets use Python notation for illustration; apply the same roles using the target language's syntax, documentation, and ownership conventions.

### Local flow and orientation

Name an expression at the end of its line when the name saves repeated interpretation:

```python
if total >= threshold and domestic:  # Eligible for free shipping
    waive_shipping_fee()
```

Use paired `region` markers to expose meaningful task boundaries and nested subtasks without marking every section uniformly:

```python
# region Calculate order amounts
subtotal = sum(item.price * item.quantity for item in items)
discount = calculate_discount(items)
total = subtotal + shipping_fee - discount
# endregion
```

Keep intent, reasons, and constraints in ordinary comments before the relevant code, and leave already-clear code untouched. Check orientation at each zoom level—folded-region outlines (~40–50 lines), sibling counts (~7–15 items), file length, and directory listings—strictly as **inspection triggers**, never as hard caps to game with meaningless regions, wrapper folders, or forwarding helpers. Check `region` folding syntax in the editor you use.

### Deep boundaries and control flow

Judge a boundary by depth: the internal representation, invariants, edge cases, algorithms, or cleanup it lets callers forget should clearly exceed the contract callers must know to use it safely. Reject shallow decomposition, shared-format temporal splits, flag-stuffed multiplexers, per-field getter/setter facades over leaked state, mutual-knowledge tangles, and tangled internals behind narrow entry points. Keep coincidental duplication separate—share duplicated rules only when they must move in lockstep (re-inlining shared helpers that accumulate caller-specific flags while keeping lockstep rules shared), merge unnecessary thin pass-through files and layers, and collapse speculative 1:1 pass-through wrappers.

When splitting a procedural workflow, centralize orchestration branching (`if`/`match`) and workflow state mutation in the parent and push pure calculations or genuine batch loops into leaf helpers—while keeping domain-decision and representation-hiding branches inside leaves and caller-owned I/O or transaction loops in the parent.

### Contracts, errors, and execution bounds

- Eliminate unnecessary absence or error states from return contracts by design, without faking simplicity through out-parameters, boolean blindness, ambiguous sentinels, silent error swallowing, or undocumented exceptions.
- Separate programmer bugs (impossible internal states → fail fast at the appropriate isolation boundary) from operating errors (bad external inputs or I/O failures → report explicitly, never via debug-stripped `assert`).
- Keep local condition checks close to their use, enforce concurrent or external checks atomically with the action rather than trusting a separate pre-check (TOCTOU), and compute cheaply derived live values from their source of truth instead of syncing duplicate mutable fields (distinct from point-in-time snapshots or justified materialized indexes).
- Put explicit upper bounds and limit-exceeded policies on externally driven loops, queues, retries, and untrusted-input recursion; avoid obvious slow-boundary round trips (`network → disk → memory → CPU`) at design time while reserving invasive low-level optimizations for measured bottlenecks.
- Preserve behavior, evaluation order, short-circuiting, and resource cleanup beyond requested changes.

## Included guidance

| Resource | Covers |
| --- | --- |
| [Skill entrypoint](skills/code-locality/SKILL.md) | Orientation triggers, boundary depth, return dimensionality, comments, regions, variables, control flow, functions, objects, files, directories, and tangles. |
| [Decision examples](skills/code-locality/references/examples.md) | Twelve concrete contrasts covering locality, regions, coincidental vs. synchronized duplication (and de-DRY), extraction, inlining, early exits vs. positive bounds, callables, tangles, field leaks, temporal splits, multiplexers, error swallowing, and batch control flow. |
| [Contracts and data choices](skills/code-locality/references/contracts-and-data.md) | Checkable guarantees, policy omissions, call-site parameter clarity and safety options, representation coupling, always-on integrity checks, data processing units, and slow-boundary design vs. measured optimization. |
| [Execution boundaries](skills/code-locality/references/execution-boundaries.md) | Lazy/deferred results, captured state, resource ownership, explicit upper bounds on external loops/queues/retries/recursion, multi-step atomicity, and effects left after failure. |

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
