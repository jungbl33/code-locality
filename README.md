# Code Locality

An [Agent Skills](https://agentskills.io)-compatible skill for keeping related calculations, state changes, and execution order close together, and choosing boundaries that genuinely reduce what a reader must track.

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. A classless procedure in one source file, organized around one main function, is the default starting arrangement when a broader interface is not required. Introduce functions, objects, files, or subdirectories from the initial design—and retain existing boundaries—when their depth, state ownership, checkable contracts, verification needs, or synchronized rules provide a net benefit.

## Install and version pinning

Releases are tracked with Semantic Versioning git tags (`v0.19.1`, etc.) and [CHANGELOG.md](CHANGELOG.md). Omit the tag/ref to track `main`, or pin a tag for reproducible installs.

### Claude Code

Install as a versioned plugin from this repository's marketplace manifest:

```bash
claude plugin marketplace add JaybinL33/code-locality
claude plugin install code-locality@code-locality
```

Or install directly as a standalone skill directory by copying `skills/code-locality` into `~/.claude/skills/code-locality` (global) or `.claude/skills/code-locality` (project). Invoke with `/code-locality` or automatic activation.

### Codex / OpenAI Agents

Install with Codex's skill installer (pin `--ref v0.19.1` or use `main`):

```bash
python3 "$CODEX_HOME/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo JaybinL33/code-locality \
  --path skills/code-locality \
  --ref v0.19.1
```

Or copy `skills/code-locality` into `~/.codex/skills/code-locality` or `.agents/skills/code-locality`. Invoke with `$code-locality`.

### Pi (`pi-coding-agent`)

This repository is a Pi package (`package.json` exposes `skills/`):

```bash
# Pin a release tag
pi install git:github.com/JaybinL33/code-locality@v0.19.1

# Or install project-locally into .pi/
pi install -l git:github.com/JaybinL33/code-locality@v0.19.1
```

Or copy `skills/code-locality` into `~/.pi/agent/skills/code-locality` (global) or `.pi/skills/code-locality` (project).

### Antigravity (`agy`)

This repository includes a native `.antigravity-plugin/plugin.json` manifest (as well as `.claude-plugin/marketplace.json`):

```bash
agy plugin install https://github.com/JaybinL33/code-locality
```

Or register a local clone's `skills` directory in `~/.gemini/config/skills.json` (or `.agents/skills.json`), or copy `skills/code-locality` into `.agents/skills/code-locality` in your workspace.

### Cross-agent standard (`agentskills.io`)

Copy [skills/code-locality](skills/code-locality/SKILL.md) (keeping its `references/` and `LICENSE.md` together) into any Agent Skills directory such as `.agents/skills/code-locality` or `~/.agents/skills/code-locality`, or use:

```bash
npx skills add JaybinL33/code-locality
```

## Example prompts

> Use code-locality to reduce the reading and state-tracking effort in this module. Preserve its behavior and public contracts.

> Use code-locality while implementing this feature. Keep the main flow clear and choose boundaries for the knowledge or state they contain.

The skill applies across languages, to new code and existing code. The snippets below use Python notation to illustrate the choices. Apply the same roles through the target language's comment syntax, documentation, and ownership rules.

## Comments and boundaries

Name an expression at the end of its line when the name saves repeated interpretation:

```python
if total >= threshold and domestic:  # Eligible for free shipping
    waive_shipping_fee()
```

Use regions to expose useful task boundaries and their nested subtasks:

```python
# region Calculate order amounts
subtotal = sum(item.price * item.quantity for item in items)
discount = calculate_discount(items)
total = subtotal + shipping_fee - discount
# endregion
```

Keep intent, reasons, and constraints in ordinary comments before the relevant code. Leave already-clear code as it is, and avoid marking every section uniformly. Check orientation at each zoom level—folded-region outlines, sibling counts, file length, and directory listings—as inspection triggers rather than hard caps. Region folding depends on the editor and language tooling; check the notation and nesting in the tool you use.

Judge boundaries by depth: the internal representation, invariants, edge cases, algorithms, or cleanup a boundary lets callers forget should clearly exceed the contract callers must know to use it safely. Reject shallow decomposition, shared-format temporal splits, flag-stuffed multiplexers, silent error swallowing, per-field getter/setter facades over leaked state, mutual-knowledge tangles, and tangled internals behind narrow entry points.

## Included guidance

| Resource | Use it for |
| --- | --- |
| [Skill entrypoint](skills/code-locality/SKILL.md) | Orientation triggers, boundary depth, comments, regions, variables, control flow, functions, objects, files, directories, and tangles. |
| [Decision examples](skills/code-locality/references/examples.md) | Twelve concrete contrasts covering locality, regions, extraction, inlining, early exits, callables, tangles, field leaks, and depth traps. |
| [Contracts and data costs](skills/code-locality/references/contracts-and-data.md) | Checkable guarantees, policy omissions, representation coupling, data processing units, extension requirements, and performance costs. |
| [Execution boundaries](skills/code-locality/references/execution-boundaries.md) | Lazy/deferred results, captured state, resource ownership, completion, multi-step atomicity, and effects left after failure. |

Restructuring preserves behavior and contracts beyond the requested changes, including evaluation order, short-circuiting, and resource cleanup. Choose data representations for actual consumers and processing units. Add performance complexity when current requirements and relevant costs justify it.

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
