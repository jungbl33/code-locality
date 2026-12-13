# Code Locality

Coding agents fail in three ways: they pile on **AI slop** (shallow step helpers, 1:1 pass-through wrappers, flag-stuffed helpers, multiplexers, boolean soup, tangled state), fall into **defensive ceremony** (stacking ledger-grade guards, wrapper types, and stub simulators onto low-risk workarounds across audit rounds), or accept **expensive representations of real obligations** (N+1 crossings, quadratic copies, drifting mutable state, and swappable positional calls that slip past local cleanup).

Code Locality is an [Agent Skills](https://agentskills.io)-compatible judgment framework for designing, reviewing, and refactoring software from call sites to architecture. Rather than a rulebook or a fixed zoom checklist, it pairs two recursive inquiries:

> **If the only reason to keep X is that Y needs it, imagine removing both. Who would lose what?**
>
> **What does this view lump together or pull apart, and what disappears if we change owner, representation, or timing?**

Start from a real use, change, failure, or slow path; follow consequences outward until you hit an independent user outcome or external obligation; follow observable discrepancies across unenumerated boundaries and **check what could reverse you**; calibrate rigor **per concern**; shape what stays so correct use is obvious by form rather than defensive ceremony; eliminate order-of-magnitude waste structurally; and measure rigorously before trading clarity for speed.

## How it works

1. **Follow consequences outward before polishing inward.** Count full enduring cost—runtime code, glue, diagnostics, migrations, and test doubles. Live callers do not prove worth if they exist only to feed a workaround. Separate proven external contracts from internal rituals, and check history, ADRs, pinned upstream behavior, and incidents before retiring workarounds.
2. **Shift views from real discrepancies and test what would reverse you.** Any zoom level named in the skill is a sample, not the list. Follow facts readers reconstruct, steps callers coordinate, edits rippling across boundaries, or work waiting, repeating, copying, changing owner, or stored twice. Compare real rivals (deletion, platform primitives, upstream fixes, cheap failure, or inverting an axis like per-item → batch or poll → revision/event), check primary sources for what could reverse your preference, keep what wins, and report a view only when it changed the decision or ruled out a rival.
3. **Calibrate rigor per concern.** Judge each concern by consequence, visibility, reversibility, and recovery cost. A personal script can guard an irreplaceable secret (high consequence); a production service can hold disposable state (low consequence). Low-consequence paths prefer simple idempotent execution and visible retryable failures; high-consequence concerns load [consequential-boundaries.md](skills/code-locality/references/consequential-boundaries.md) for trust-boundary parsing, exhaustiveness, deferred lifetimes, structured concurrency, locks, atomic writes, idempotent retries, and preserving failure units when batching.
4. **Shape what stays for readability, ownership, and misuse-resistant calls.** Read fragmented flows as if inlined first. Give state one owner of valid transitions (deriving cheap live values while preserving snapshots and justified indexes), sequence orchestration and mutation in parents while pushing pure logic and shared-setup batch loops to leaves (keeping caller-owned I/O/commit/cancellation loops), name mutating reads (`pop`, `claim`), fix plausible call-site mistakes by shape rather than defensive runtime guards, and cut shallow helpers, 1:1 wrappers, flag/action multiplexers, tangles, vacuous tests, and apology comments—while keeping deep boundaries where callers forget more than they learn.
5. **Eliminate costly work structurally and measure when speed decides.** At real scale, trace **network ≫ disk ≫ memory ≫ CPU** and latency-critical threads. Land equally simple fixes that cut order-of-magnitude waste without profiler paralysis (and without claiming speedups until measured). When tuning complexity or evaluating benchmark claims, locate the real bottleneck first (waits vs. CPU/allocs; check actual layout), compare optimized builds doing identical required work with outputs consumed and interleaved repeated runs, confirm gains end to end against displaced costs, and guard regressions with stable work bounds rather than flaky timers.
6. **Separate thinking scope from execution authority.** Never censor outer findings, restructure decisively within authorized internals even across large diffs, and surface user-visible or contract-changing simplifications with decisive evidence and a single deciding question instead of silently polishing or unilaterally dropping live capability.

## When to use it

- **Use when** auditing a codebase or subsystem, questioning overbuilt workarounds or test harnesses, designing modules/APIs/state/contracts, deslopping (shallow helpers, pass-through wrappers, mode flags, boolean soup, tangles), fixing slow paths (`N+1`, excess copies, UI stalls), evaluating benchmark claims, or reviewing failure, concurrency, lifetime, and atomicity boundaries.
- **Skip for** formatting-only edits, routine fixes without design choices, factual questions, or pure profiling with no code or design decision.

Example prompts:

> Use `$code-locality` to audit this subsystem across all zoom levels: question whether the mechanism or its current representation earns its full cost before proposing local fixes.

> Review this PR with `$code-locality`. Flag shallow wrappers, drifting derived state, swappable call sites, or unnecessary ceremony, and leave proportionate code alone.

> Audit this slow dashboard refresh path and benchmark claim with `$code-locality`: cut structural waste without breaking failure isolation, and check whether the proposed layout rewrite is justified.

> Design the persistence and retry boundaries for this settlement worker with `$code-locality`.

## Installation and version pinning

Releases use Semantic Versioning git tags (`v0.22.0`, etc.) documented in [CHANGELOG.md](CHANGELOG.md). Codex (`--ref`), Pi (`@tag`), and `git clone --branch <tag>` support direct tag pinning; marketplace and `npx skills` installs track `main` by default.

### Claude Code

Install from this repository's marketplace manifest (tracks `main`):

```bash
claude plugin marketplace add jungbl33/code-locality
claude plugin install code-locality@code-locality
```

For a pinned release or standalone skill install, clone at a tag and copy `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project):

```bash
git clone --depth 1 --branch v0.22.0 https://github.com/jungbl33/code-locality
cp -r code-locality/skills/code-locality ~/.claude/skills/code-locality
```

Invoke with `/code-locality` or let Claude Code activate it automatically.

### Codex

Install with Codex's bundled skill installer (pin `--ref v0.22.0` or pass `main`):

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo jungbl33/code-locality \
  --path skills/code-locality \
  --ref v0.22.0
```

Or copy `skills/code-locality` into `${CODEX_HOME:-$HOME/.codex}/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`. (Note: symlinking directly into a cloned repository that contains `.claude-plugin/plugin.json` causes Codex to namespace the skill as `$code-locality:code-locality`; copy `skills/code-locality` if you want bare `$code-locality`.)

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Global install pinned to a release tag
pi install git:github.com/jungbl33/code-locality@v0.22.0

# Project-local install into .pi/
pi install -l git:github.com/jungbl33/code-locality@v0.22.0
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest. Clone at a release tag and install from the local directory:

```bash
git clone --depth 1 --branch v0.22.0 https://github.com/jungbl33/code-locality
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
| [SKILL.md](skills/code-locality/SKILL.md) | Core judgment framework (~7.9 KB): twin existence & representation inquiries, discrepancy-driven open view shifting, per-concern risk calibration, everyday state/flow/call-site craft, anti-slop tests, structural cost awareness, and a self-contained empirical measurement gate. |
| [consequential-boundaries.md](skills/code-locality/references/consequential-boundaries.md) | Optional specialist reference (~6.9 KB) loaded only for high-consequence concerns: trust-boundary parsing, exhaustiveness, deferred lifetimes, structured concurrency, locks, atomic writes, idempotent retries, and preserving failure units when batching or reordering. |
| [evals/premise-flip-cases.md](evals/premise-flip-cases.md) | Repo-level paired premise-flip, anti-ratchet convergence, ablation, multi-tier scannability, and trigger-routing evaluation suite (not installed with the skill). |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Skill-size budget, peer-skill trigger threshold, and eval-driven anti-ratchet governance. |

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
