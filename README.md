# Code Locality

Coding agents fail in two opposite directions: they either pile on **AI slop** (shallow step helpers, 1:1 pass-through wrappers, flag-stuffed "DRY" helpers, boolean soup, tangled state) or fall into **defensive ceremony** (treating overbuilt workarounds and internal rituals as fixed requirements, stacking ledger-grade guards and stub-simulator tests onto low-risk code across audit rounds).

Code Locality is an [Agent Skills](https://agentskills.io)-compatible judgment framework for designing, reviewing, and refactoring software across **every zoom level**. Rather than prescribing line-count caps or an 80 KB rulebook, it teaches one recursive inquiry:

> **If the only reason to keep X is that Y needs it, imagine removing both. Who would lose what?**

Start from a real use, change, or failure; follow consequences outward until you reach an independent user outcome or external obligation; compare real competing owners (deletion, platform/OS/database primitives, upstream fixes, simpler designs) and **check the fact most likely to reverse your preference**; calibrate rigor **per concern** rather than per repository; and keep what stays flat, clear, and local.

## How it works

1. **Follow consequences outward before polishing inward.** Count the full enduring footprint—runtime code, glue, diagnostics, migrations, and test doubles. Live callers do not prove worth if they exist only to support a workaround. Separate proven external contracts from self-invented internal rituals, and check history or upstream behavior before condemning a workaround.
2. **Trace rivals back inward and test what would reverse you.** A cache can justify its locks, invalidation, and simulator—until you check whether direct reads already meet required latency, availability, and cost. Verify cheap rivals before recommending replacement; keep a complex mechanism deliberately when alternatives fail a real requirement.
3. **Calibrate rigor per concern.** Judge each failure by consequence, visibility, reversibility, and recovery cost. A personal setup script can protect an irreplaceable secret (high consequence); a production service can hold disposable derived state (low consequence). Low-consequence paths prefer simple idempotent execution and visible retryable failures; high-consequence paths load [consequential-boundaries.md](skills/code-locality/references/consequential-boundaries.md) for trust-boundary parsing, lifetimes, structured concurrency, atomic writes, and idempotent retries.
4. **Stop the defensive ratchet and cut slop.** When successive edits mostly add guards or stub simulators around a workaround, stop and reconsider the design. Within what stays, read fragmented flows as if inlined first and eliminate shallow step helpers, pass-through wrappers, flag-stuffed DRY helpers, multiplexers, boolean soup, hidden inputs, swallowed/multi-logged errors, vacuous tests, and apology comments—while keeping deep boundaries where callers can forget more than they must learn.
5. **Separate thinking scope from execution authority.** Never censor an outer simplification finding, restructure decisively within authorized internal scope even when the diff is large, and surface user-visible or contract-changing simplifications with the decisive evidence and single unresolved question instead of silently polishing or unilaterally dropping live capability.

## When to use it

- **Use when** auditing a codebase or subsystem, questioning overbuilt workarounds or test harnesses, designing modules/APIs/contracts, deslopping shallow wrappers/helpers/boolean soup/tangles, or reviewing error, concurrency, lifetime, and atomicity boundaries.
- **Skip for** formatting-only edits, routine fixes with no design choice, or factual questions.

Example prompts:

> Use `$code-locality` to audit this subsystem across all zoom levels: question whether the mechanism earns its full cost before proposing local fixes.

> Review this PR with `$code-locality`. Flag shallow wrappers, flag-stuffed helpers, or unnecessary ceremony, and leave proportionate code alone.

> Design the persistence and retry boundaries for this settlement worker with `$code-locality`.

## Installation and version pinning

Releases use Semantic Versioning git tags (`v0.21.0`, etc.) documented in [CHANGELOG.md](CHANGELOG.md). Codex (`--ref`), Pi (`@tag`), and `git clone --branch <tag>` support direct tag pinning; marketplace and `npx skills` installs track `main` by default.

### Claude Code

Install from this repository's marketplace manifest (tracks `main`):

```bash
claude plugin marketplace add jungbl33/code-locality
claude plugin install code-locality@code-locality
```

For a pinned release or standalone skill install, clone at a tag and copy `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project):

```bash
git clone --depth 1 --branch v0.21.0 https://github.com/jungbl33/code-locality
cp -r code-locality/skills/code-locality ~/.claude/skills/code-locality
```

Invoke with `/code-locality` or let Claude Code activate it automatically.

### Codex

Install with Codex's bundled skill installer (pin `--ref v0.21.0` or pass `main`):

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo jungbl33/code-locality \
  --path skills/code-locality \
  --ref v0.21.0
```

Or copy `skills/code-locality` into `${CODEX_HOME:-$HOME/.codex}/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`. (Note: symlinking directly into a cloned repository that contains `.claude-plugin/plugin.json` causes Codex to namespace the skill as `$code-locality:code-locality`; copy `skills/code-locality` if you want bare `$code-locality`.)

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Global install pinned to a release tag
pi install git:github.com/jungbl33/code-locality@v0.21.0

# Project-local install into .pi/
pi install -l git:github.com/jungbl33/code-locality@v0.21.0
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest. Clone at a release tag and install from the local directory:

```bash
git clone --depth 1 --branch v0.21.0 https://github.com/jungbl33/code-locality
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
| [SKILL.md](skills/code-locality/SKILL.md) | Core judgment framework (~7.6 KB): recursive obligation unwinding, rival verification, per-concern risk calibration, anti-hardening brake, compact AI-slop tests, and thinking-vs-execution authority. |
| [consequential-boundaries.md](skills/code-locality/references/consequential-boundaries.md) | Optional specialist reference (~6.9 KB) loaded only for high-consequence concerns: trust-boundary parsing, exhaustiveness, deferred lifetimes, structured concurrency, locks, atomic writes, and idempotent retries. |
| [evals/premise-flip-cases.md](evals/premise-flip-cases.md) | Repo-level paired premise-flip, anti-ratchet convergence, and ablation evaluation suite (not installed with the skill). |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Skill-size budget and eval-driven anti-ratchet governance. |

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
