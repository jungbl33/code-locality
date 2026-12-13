---
name: code-locality
description: Design, review, or refactor software from call sites to architecture. Use for audits, overbuilt workarounds or tests, module/API/state design, deslopping (shallow helpers, wrappers, mode flags, boolean soup, tangles), slow paths (N+1, copies, UI stalls), benchmark claims, and risk-calibrated boundaries. Skip formatting-only edits, routine fixes without design choices, factual questions, or pure profiling with no code decision.
license: BlueOak-1.0.0
metadata:
  version: "0.22.0"
---

# Code Locality

Make correct use obvious, flow clear, and work cheap at scale—keeping together what belongs together across readers, state, callers, and the machine; resolve conflicts by consequence. Question both **whether machinery belongs** and **whether another form makes it unnecessary**, in local idioms. Pursue only what could change the decision.

## Follow a consequence outward

Start from a real use, change, failure, or slow path; on broad audits, survey workflows and enduring cost (code, glue, diagnostics, migrations, test doubles). **The smallest diff and the smallest enduring system are different objectives.**

**If the only reason to keep X is that Y needs it, imagine removing both. Who would lose what?** Repeat to an independent outcome, external obligation, or decisive unknown; callers can exist just to feed a workaround.

Separate **proven external contracts** (public APIs, persisted data, shared formats, operator promises, security boundaries) from **internal rituals**. Check history, ADRs, pinned upstream behavior, and incidents before retiring workarounds.

## Shift views and test what would reverse you

Named levels and concerns are samples, not the list. Follow a discrepancy—facts readers reconstruct, steps callers coordinate, edits rippling across boundaries, or work waiting, repeating, copying, changing owner, or stored twice. **What does this view lump together or pull apart, and what disappears if we change owner, representation, or timing?**

Test rivals on the same case: deletion, a platform primitive, an upstream fix, cheap failure, or inverting an axis (per-item → batch, poll → revision/event, runtime check → construction, branching → data). A cache explains its locks until direct reads meet latency, availability, and cost; otherwise keep it deliberately.

Predict what disappears and where cost moves, then **check what could reverse you** in primary sources or a test (stay conditional and name the deciding check if unverifiable). No discrepancy, no redesign. Keep what wins; report a view only if it changed the decision or ruled out a rival.

## Calibrate rigor per concern

Judge each concern—not the repo—by **consequence, visibility, reversibility, and recovery cost** (a script can guard an irreplaceable secret; a service can hold disposable state).

- **Low-consequence, visible, retryable:** use the plainest idempotent path and accept obvious retryable failures. Ceremony is slop—guards, locks, wrapper types, schemas, or simulators must earn their keep.
- **High-consequence** (money, persisted/shared data, secrets/auth, concurrent writers, untrusted scale, deferred/streaming lifetimes, irreversible effects): read [consequential boundaries](references/consequential-boundaries.md).

**Anti-hardening brake:** If rounds mostly add guards, flags, or stubs to a workaround, reconsider the design. Never polish or add tests to machinery you recommend retiring (still fix or disclose live security/data-loss defects).

## Shape what stays

Start flat. Read fragmented flows **as if inlined first** so state transitions, order, and coupling show up.

- **State & ownership:** Trace who changes a fact; give one owner valid transitions. Derive cheap live values; keep snapshots; materialize indexes only when reuse pays upkeep. Use variants for exclusive states; keep independent facts separate.
- **Control flow & loops:** Sequence decisions and mutation in parents with explicit inputs (no globals, `now()`, or locators). Push pure logic and shared-setup batch loops to leaves; keep per-item I/O, commits, or cancellation in callers. Keep queries pure; name mutating reads (`pop`, `claim`).
- **Call-site shape:** Read calls without declarations—could a plausible mistake run? Fix by shape with the lightest idiom: named args/options for swappable primitives or flags, valid construction and whole-state ops over setters or call order, distinct types only when swaps are plausible **and costly**.
- **Guards vs. shape:** Runtime guards, locks, and defensive copies are not free polish—rigor calibration governs them.
- **Shallow helpers & wrappers:** Inline steps whose signature costs as much as the body; collapse 1:1 wrappers guarding no invariant or external/permission contract.
- **Flags & multiplexers:** Split diverging flag, action-string, or option-bag policies into separate entry points; share only lockstep rules.
- **Leaky splits & tangles:** Give shared formats or mutually mutating peers one owner, or lift coordination above both.
- **Mishandled failure:** Fail fast on programmer bugs; surface operating errors explicitly; log once where handled.
- **Vacuous tests & apology comments:** Drop choreography, tautology, or overbuilt simulator tests; fix excused flaws and keep non-obvious *why*, contract docs, and safety proofs.

Watch the opposite failure: a god-procedure callers cannot hold. Keep or carve a deep boundary—even for one caller—when callers forget more than they learn, or a contract or lockstep rule needs one owner. Co-locate features for single-place deletion; keep shared foundations narrow.

## Eliminate costly work

At real scale, trace **network ≫ disk ≫ memory ≫ CPU** and latency-critical threads (trips, copies, allocs, scans, working sets); let access patterns guide algorithm, layout, and placement. Land equally simple fixes cutting order-of-magnitude waste when ordering, streaming, failure, and transaction semantics hold—no profiler needed, no speed claims until measured.

### When speed or claims decide

- **Locate:** Measure a realistic whole path; separate waits (I/O, locks, UI stalls) from CPU/allocs, check actual layout before tuning it, and bound payoff. Diagnosis can end here; before tuning, set a user metric and worthwhile gain and stop once met.
- **Compare:** Match optimized builds doing identical required work (parsing, validation, ordering, errors); consume outputs; split cold/steady state; interleave repeated runs without profiler overhead and report statistic and spread.
- **Decide:** Confirm microbenchmark wins end to end, check displaced costs (memory, startup, tail, clarity), and keep complexity only if gains beat noise and earn upkeep. If unmeasurable, land simple fixes, name the experiment, and leave speed claims open.
- **Guard:** Prefer stable work bounds (queries, round trips, allocs) catching the defect without pinning choreography; test contractual timing or memory budgets directly.

## Separate thinking from authority

- **Thinking is uncensored.** Keep out-of-scope outer notes to 1–2 sentences on narrow tasks.
- **Within authorized internals** (preserving contracts and visible behavior), flatten, replace, or delete decisively even across large diffs.
- **When simplification alters visible behavior, contracts, or diagnostics:** never drop capability or polish that mechanism.
  - *Interactive:* give evidence, what changes, and the single deciding question.
  - *Autonomous:* freeze polish (except live security/data-loss defects), report prominently, and continue independent work.

## Close cleanly

Update callers, retire superseded paths, verify at real use sites, and confirm new checks fail on the defect. For consequential choices, state what changes, why the strongest rival lost, and what stays conditional. Leave proportionate code alone; stop when edits cost more to own than they buy.
