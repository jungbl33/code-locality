# Code Locality

Coding agents tend to split straightforward flows into shallow step helpers, wrap single clients in 1:1 pass-through interfaces, bolt caller-specific flags onto "DRY" helpers, and scatter state across nullable booleans and implicit globals.

Code Locality is an [Agent Skills](https://agentskills.io)-compatible judgment framework for designing, reviewing, and refactoring code across languages. Rather than prescribing line-count caps or mechanical style rules, it works in both directions: **start new code flat unless a broader interface is required; when existing code is over-fragmented into shallow helpers, pass-through layers, or leaky temporal splits, flatten it first (by tracing the affected steps as if inlined, then collapsing unearned splits within scope) so the real state transitions, execution order, and coupling become visible; then introduce, retain, or re-carve a boundary only when it earns its place**—whether by hiding complexity or state behind a simpler contract or by satisfying another [boundary earner](skills/code-locality/SKILL.md#what-earns-a-boundary). If existing code is already clear, the skill leaves it untouched.

## What it changes in practice

### Flatten shallow splits first

When thin service wrappers, forwarding layers, or single-use step helpers scatter one linear flow without hiding complexity, owning an invariant, or satisfying another boundary earner, collapse them first so the real state changes and execution order sit in one place—and only extract a boundary afterward if one genuinely earns its place. Here `OrderService` is internal and every caller can pass `repo` directly:

```python
# Before: a one-operation service wrapper and single-use step helper scatter one linear sequence
class OrderService:
    def __init__(self, repo: OrderRepo) -> None:
        self._repo = repo

    def _mark_confirmed(self, order: Order, total: int) -> None:
        order.total = total
        order.status = "confirmed"

    def finalize(self, order: Order, total: int) -> None:
        self._mark_confirmed(order, total)
        self._repo.save(order)
        publish_confirmation(order.id)

# After: flatten to expose state transitions and order directly
def finalize_order(order: Order, total: int, repo: OrderRepo) -> None:
    order.total = total
    order.status = "confirmed"
    repo.save(order)
    publish_confirmation(order.id)
```

### Carve boundaries where they earn their place

Conversely, when distinct policies were prematurely merged under caller-specific flags, separate the diverging policies and share only rules that must move in lockstep:

```python
# Before: a "DRY" helper accumulating caller-specific flags
def format_order_summary(
    order: Order,
    *,
    for_invoice: bool = False,
    include_internal_notes: bool = False,
) -> str:
    ...

# After: separate policies, one shared tax rule
def format_invoice_summary(order: Order) -> str:
    tax = calculate_vat(order)
    return f"Invoice #{order.id}: subtotal={order.subtotal}, vat={tax}"

def format_admin_summary(order: Order) -> str:
    tax = calculate_vat(order)
    return f"Order #{order.id} ({order.status}): vat={tax}, notes={order.internal_notes}"
```

Model mutually exclusive lifecycle stages as explicit variants so consumers stop defending against impossible flag combinations:

```python
# Before: 4 fields admit invalid combinations (e.g. is_loading=True with error="timeout")
@dataclass
class FetchState:
    is_loading: bool
    is_error: bool
    payload: Payload | None
    error: str | None

# After: each stage carries only the fields valid in that stage
@dataclass(frozen=True)
class Idle: pass

@dataclass(frozen=True)
class Loading: pass

@dataclass(frozen=True)
class Ready:
    payload: Payload

@dataclass(frozen=True)
class Failed:
    error: str

type FetchState = Idle | Loading | Ready | Failed
```

## How the skill guides decisions

1. **Every boundary must earn its place.** Decide from live consumers first—flag dormant or abandoned subsystems as retirement candidates rather than polishing dead contracts. Start new code from a flat procedure in one file when no wider interface is required; when refactoring fragmented flows, trace and flatten obscured splits within scope first to expose real state and order. Introduce or retain a function, object, wrapper, or file only when concrete evidence satisfies an earner in [SKILL.md](skills/code-locality/SKILL.md#what-earns-a-boundary) (information hiding, state isolation, direct verification, checkable contracts, synchronized rules, an external/required interface, a dependency/permission/platform boundary, or a permitted domain operation on a deeper owner). Otherwise inline, group locally, or merge.
2. **Judge depth, never line count.** Both concentration cues (~40–50 folded lines, ~7–15 sibling items, scrolling past unrelated owners or test suites) and fragmentation cues (jumping across functions, layers, or files that each forward or hold only a fragment of one state transition, sequence, or internal rule) are inspection triggers—never hard caps or mechanical flattening rules. The skill explicitly blocks five common failure modes: shallow decomposition, shared-format temporal splits, flag-stuffed multiplexers, pushed-up complexity, and narrow facades hiding tangled internals.
3. **Keep flow, state, and failure boundaries explicit.** Push orchestration branching and workflow mutation up to callers and pure calculations or genuine batch loops down to leaves (keeping loops that own per-item I/O, transactions, or cancellation in the parent). Parse untrusted input once at trust boundaries, wire dependencies explicitly (Pure DI), separate programmer bugs from operating errors, and keep concurrency scopes, locks, retries, and atomic, stale-write-guarded state replacement explicit.
4. **Close with a caller-side audit.** Trace changed flows through their use sites, verify that collapsed or reorganized splits neither drop required guarantees nor expose internals, and delete obsolete internal paths and apology comments once constraints are enforced in types, checks, or tests (using end-of-line expression names or `region` markers only when the codebase benefits). Keep tests locally readable and tied to observable behavior (DAMP) with non-vacuous fixtures that fail on the guarded regression, and separate structural judgments from executed checks.

## When to use it

- **Use when** designing new modules, APIs, or contracts; reviewing a PR for shallow abstractions, cycles, or leaky state; or refactoring over-fragmented helpers and layers, tangled control flow, or concurrency, retry, and error boundaries.
- **Skip for** formatting-only edits, small scoped fixes, or factual questions.

Example prompts:

> Review this PR with code-locality. Flag shallow wrappers, leaky state, or unnecessary indirection, and leave clear code alone.

> Use code-locality to design the module boundaries and error/retry contracts for this worker before writing code.

> Refactor this service with code-locality so the main flow reads top-to-bottom without breaking external callers.

## Installation and version pinning

Releases use Semantic Versioning git tags (`v0.20.4`, etc.) documented in [CHANGELOG.md](CHANGELOG.md). Codex (`--ref`), Pi (`@tag`), and `git clone --branch <tag>` support direct tag pinning; marketplace and `npx skills` installs track `main` by default.

### Claude Code

Install from this repository's marketplace manifest (tracks `main`):

```bash
claude plugin marketplace add jungbl33/code-locality
claude plugin install code-locality@code-locality
```

For a pinned release or standalone skill install, clone at a tag and copy `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project):

```bash
git clone --depth 1 --branch v0.20.4 https://github.com/jungbl33/code-locality
cp -r code-locality/skills/code-locality ~/.claude/skills/code-locality
```

Invoke with `/code-locality` or let Claude Code activate it automatically.

### Codex

Install with Codex's bundled skill installer (pin `--ref v0.20.4` or pass `main`):

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo jungbl33/code-locality \
  --path skills/code-locality \
  --ref v0.20.4
```

Or copy `skills/code-locality` into `${CODEX_HOME:-$HOME/.codex}/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`. (Note: symlinking directly into a cloned repository that contains `.claude-plugin/plugin.json` causes Codex to namespace the skill as `$code-locality:code-locality`; copy `skills/code-locality` if you want bare `$code-locality`.)

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Global install pinned to a release tag
pi install git:github.com/jungbl33/code-locality@v0.20.4

# Project-local install into .pi/
pi install -l git:github.com/jungbl33/code-locality@v0.20.4
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest. Clone at a release tag and install from the local directory:

```bash
git clone --depth 1 --branch v0.20.4 https://github.com/jungbl33/code-locality
agy plugin install ./code-locality
```

Or register a local clone's `skills` directory in `~/.gemini/config/skills.json` (or `.agents/skills.json`), or copy `skills/code-locality` into `.agents/skills/code-locality` in your workspace.

### Cross-agent standard (`agentskills.io`)

Install via the open `skills` CLI (tracks `main`):

```bash
npx skills add jungbl33/code-locality
```

Or copy [skills/code-locality/](skills/code-locality/) (keeping its `references/` and `LICENSE.md` together) into `.agents/skills/code-locality` or `~/.agents/skills/code-locality`.

## Included files

| File | Role |
| --- | --- |
| [SKILL.md](skills/code-locality/SKILL.md) | Entrypoint loaded by the agent: boundary earners, depth traps, local flow, naming/comments, and closing audit. |
| [examples.md](skills/code-locality/references/examples.md) | Fifteen before/after contrasts for close calls on extraction, wrong abstractions, control flow, Pure DI, state variants, and tests. |
| [contracts-and-data.md](skills/code-locality/references/contracts-and-data.md) | Deep reference for boundary parsing, consumer guarantees, Pure DI/config, data shape, and deletability vs. general-purpose mechanisms. |
| [execution-boundaries.md](skills/code-locality/references/execution-boundaries.md) | Deep reference for lifetimes, structured concurrency, locks, bounded loops, error/logging ownership, and atomic state updates. |

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
