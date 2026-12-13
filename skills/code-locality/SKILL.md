---
name: code-locality
description: Design, review, or refactor software across all zoom levels to minimize what people must understand, coordinate, and maintain. Use for architecture and codebase audits, overbuilt workarounds or test harnesses, module/API/contract design, deslopping (shallow helpers, pass-throughs, flag-stuffed helpers, boolean soup, tangles), and risk-calibrated failure, concurrency, and atomicity boundaries. Skip for formatting-only edits, routine fixes with no design choice, or factual questions.
license: BlueOak-1.0.0
metadata:
  version: "0.21.0"
---

# Code Locality

Minimize what people must read, track, coordinate, and verify to change a system safely. Ask both **whether this work belongs here at all** and **how to keep what stays clear and local**, using the target language's own idioms and ownership conventions.

## Follow a consequence outward

Start from a real use, change, or failure. On a broad audit, survey major workflows first—counting full enduring cost across runtime code, glue, diagnostics, migrations, and test doubles. **The smallest diff and the smallest enduring system are different optimization objectives.**

**If the only reason to keep X is that Y needs it, imagine removing both. Who would lose what?** Repeat across expressions, helpers, modules, tests, diagnostics, and platform choices until you hit an independent user outcome, an external obligation, or a decisive unknown. Live callers do not prove worth—a caller can exist solely to feed or verify a workaround.

Separate **proven external contracts** (public APIs, persisted user data, formats others read, operator diagnostic promises, security boundaries) from **internal rituals** invented by the code itself. Internal schemas and tests pinning them record past constraints, not permanent requirements—yet still check history, ADRs, upstream behavior, and past incidents before condemning a workaround.

## Compare competing owners and check what would reverse you

If this machinery vanished today, how would you deliver that outcome? Consider concrete rivals: deletion, an OS/platform/database/framework primitive already available, an upstream fix, a manual step, accepting a cheap failure, or a smaller build.

For example, a cache explains its locks, invalidation, and simulator—until you check whether direct reads meet required latency, availability, and cost. If they do, consider retiring the chain; if they fail a real requirement, design around that shortfall and keep the cache deliberately. A justified **keep** is a good outcome.

Trace the strongest rival back inward through the same concrete case to actual platform versions, state transitions, migration cost, and lost capability. **Find the fact most likely to reverse your preference and check it.** Verify cheap rivals before recommending replacement; when verification is expensive or unavailable, name the deciding observation instead of issuing a speculative replacement.

## Calibrate rigor per concern

Judge each concern—not the whole repository—by **consequence, visibility, reversibility, and recovery cost**. A personal script can protect an irreplaceable secret; a production service can hold disposable derived state.

- **Low-consequence, visible, easily undone concerns** (cosmetic output, regenerable caches, interactive local steps): prefer the plainest idempotent path and accept rare, obvious, retryable failures. Ceremony is slop too: a guard, lock, schema, or stub simulator earns its place only when the failure it prevents costs more than the machinery costs to own.
- **High-consequence concerns** (money, persisted or shared user data, secrets/auth, concurrent writers, deferred/streaming resource lifetimes, irreversible external effects): correctness is not negotiable. Read [consequential boundaries](references/consequential-boundaries.md).

**Anti-hardening brake:** If successive edits or audit rounds mostly bolt guards, flags, or stubs onto a workaround against narrower failures, stop and reconsider the design that created them. Never polish or expand tests on machinery you recommend retiring—while still fixing or disclosing serious live security or data-loss defects until replacement lands.

## Make the remaining work local

Start new code flat. Read fragmented flows **as if inlined first** so state transitions, order, and coupling become visible before judging boundaries.

Cut work disguised as abstraction:

- **Shallow step helpers:** signature costs nearly as much to learn as the body → inline.
- **Pass-through wrappers / 1:1 interfaces:** forward without hiding complexity, owning invariants, or protecting an external/platform/permission contract → collapse.
- **Flag-stuffed "DRY" helpers:** callers add flags as policies diverge → split policies; share only lockstep rules.
- **Multiplexers:** action strings, mode flags, or option bags hiding distinct operations → separate entry points.
- **Boolean / nullable soup:** fields admitting impossible combinations → explicit state variants; keep independent facts separate.
- **Leaky splits and tangles:** modules sharing one format/protocol or mutating each other's fields → give one owner, or lift coordination above both.
- **Hidden inputs:** mutable globals, singletons, or deep `now()`/env/service-locator reads → parse config once at entry; pass inputs explicitly.
- **Mishandled failure:** swallowed errors, catch-alls over normal logic, or logging at every layer → fail fast on programmer bugs, report operating errors explicitly, log once where handled.
- **Tests that guard nothing:** assert private choreography, restate tautologies, pass when behavior breaks, or simulate internals at higher cost than the risk → delete or test at a real boundary.
- **Apology comments:** prose excusing a fixable flaw or unenforced rule → fix or encode it; keep only non-obvious *why*, external cautions, and safety proofs.

Watch the opposite failure too: a tangled god-procedure whose state, order, and invariants callers cannot hold. Keep or carve a deep boundary—even for one caller—when callers can forget more than they learn, or when an external contract or lockstep rule requires one owner. Co-locate fast-changing features so deleting one edits one place; keep shared foundations narrow and orthogonal rather than adding speculative hooks.

## Separate thinking scope from execution authority

- **Thinking is never censored by scope.** Keep out-of-scope outer observations to a sentence or two on narrow tasks rather than hijacking them.
- **Within authorized internal scope** (preserving proven external contracts and user-visible behavior), flatten, replace, or delete decisively even when the diff is large.
- **When simplification alters user-visible behavior, public contracts, or operator diagnostics:** never unilaterally drop capability and never silently polish the condemned mechanism.
  - *Interactive:* give the evidence, what changes, and the single unresolved question that decides the direction.
  - *Autonomous:* freeze polish on that mechanism (except serious live defects), surface the recommendation where a human will see it, and continue independent authorized work.

## Close cleanly

Update callers, retire superseded paths, verify through real use sites, and ensure new regression checks fail on the defect at stake. For consequential decisions, state what disappears or remains, why the strongest rival lost, and what you verified versus what stays conditional. Leave clear, proportionate code untouched, and stop when further edits cost more to own than they buy.
