---
name: code-locality
description: Design, review, and refactor code structure to reduce reading, state-tracking, and change effort. Use when shaping new modules, APIs, or contracts; untangling cycles, field leaks, or shallow abstractions (deslopping); choosing comments, regions, control flow, variables, functions, objects, files, or directories; or judging error, lifetime, batching, and loop/queue boundaries. Skip for formatting-only edits, small scoped fixes, or factual questions.
license: BlueOak-1.0.0
metadata:
  version: "0.20.4"
---

# Code Locality

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. For new code without a broader interface requirement, start flat as a classless procedure in one source file organized around one main function. Introduce functions, objects, or separate files from the initial design—and retain existing boundaries—only when they satisfy a boundary earner below. Keep calculations, state changes, and execution order that must be understood together close together.

Apply these criteria using the target language's own constructs, calling rules, and ownership conventions.

## Decide what to change

Read the target code and its consumers. Identify the meaning, state relationships, or implementation knowledge the reader must track, then compare the current arrangement with the smallest change within scope that relieves that burden—counting the navigation, state transfer, and coordination it adds or removes. Leave code whose meaning and flow are already clear untouched (see Example 1 in [examples.md](references/examples.md)).

When existing code is fragmented into shallow helpers, forwarding layers, mutual-knowledge tangles, or leaky temporal splits, flatten it before judging its boundaries: trace the affected steps as if inlined to expose real state transitions, execution order, and coupling; then, within task scope, collapse unearned splits instead of patching around them, and retain, re-carve, or introduce only boundaries that satisfy an earner below (or lift coordination to a caller when distinct owners remain).

Inspect concentrated or scattered state and branching (including shared fields and captures) and check executable-logic orientation at each zoom level (excluding required inline API docs such as JSDoc/docstrings emitted to type definitions):

- Folding child regions still leaves roughly a screenful of unbroken code (around 40–50 lines).
- Sibling regions, top-level definitions, or directory entries exceed what a reader can scan at a glance (roughly 7–15 items).
- Reaching the code you are changing requires scrolling past unrelated knowledge owners, large static tables, or large test suites in one file.
- Understanding or changing one state transition, execution sequence, or internal rule requires jumping across functions, layers, or files that each forward or hold only a fragment of it.

Treat these cues strictly as inspection triggers—never hard caps or mechanical flattening rules. Never game a count with arbitrary regions, shallow step-splitting helpers, grab-bag `helpers`/`utils` modules, state containers, forwarding calls, or compressed expressions.

Decide from present requirements and live consumers. Before investing refactoring effort in a subsystem or broad audit, verify whether it still has active consumers or live usage—flag dormant or abandoned subsystems as retirement candidates rather than polishing dead contracts. A real boundary can earn its place before a second consumer exists, but never build speculative interfaces, hooks, or configuration layers for hypothetical variants—and, within task scope, collapse thin 1:1 pass-through wrappers, abstract base classes, or always-constant options unless concrete evidence establishes one of the boundary earners below (see [contracts and data choices](references/contracts-and-data.md)).

Read the matching reference when a decision goes deeper:

- [Decision examples](references/examples.md): close calls on expression naming, variable retention, regions, locality vs. extraction, branching, callables/adapters, temporal splits, multiplexers, error swallowing, non-local flow, ambient state/DI, boundary parsing/states, tangles, field leaks, file/directory layout, or tests.
- [Contracts and data choices](references/contracts-and-data.md): finite-vs-open kind exhaustiveness, boundary parsing vs. validation, wire-vs-domain models, valid construction, state variants, paired runtime integrity checks, Pure DI and startup config, types/signatures/policies, data shape, easy-to-delete features vs. somewhat general-purpose mechanisms, or slow-boundary vs. measured optimization.
- [Execution boundaries](references/execution-boundaries.md): lazy/deferred work, resource cleanup scopes and explicit lifecycle owners, structured concurrency, locks, cancellation safety across `await`/yield, externally driven loops/queues/retries/recursion, callbacks, event buses, or partial-effect/timeout/error/atomicity/logging boundaries.

Respect the user's scope and required interfaces. Ask when missing domain meaning or scope would change the result.

## What earns a boundary

Introduce or retain a function, object, wrapper, or file boundary only when concrete evidence satisfies at least one of these earners; otherwise prefer inline code, a local `region` (where the codebase uses regions), or merging cohesive peers:

- **Information hiding (deep boundary):** a completed result lets callers forget non-trivial calculation decisions or mechanics, even with one caller and no separate direct test.
- **State isolation (deep boundary):** encapsulates non-trivial intermediate state and invariants that local placement and `region`s leave exposed, returning only needed results and permitted changes.
- **Direct verification:** concrete error or boundary cases must be exercised directly because testing through the outer procedure makes setup or failure diagnosis costly, or a genuine verification seam substitutes external I/O or a deterministic parameter/clock (distinct from mock-everything boilerplate or merely preserving an existing test's direct call).
- **Checkable contracts:** prevents plausible invalid states, incompatible connections, or omitted updates beyond existing checks.
- **Synchronized rules:** sites express the same domain policy, format, or invariant that must move in lockstep—distinct from coincidental repetition that shares shape while changing for different reasons (weigh distribution, change frequency, and missed-update severity against indirection cost; leave low-risk nearby repetitions in place; unify tightly coupled rules whose drift breaks invariants even across two sites; and when a shared helper accumulates caller-specific flags or branches as callers diverge, duplicate and inline it back into separate policies—keeping only genuinely lockstep rules shared—rather than defending the wrong abstraction; see Example 5 in [examples.md](references/examples.md)).
- **External or required interface:** protects a proven external import/API contract, required signature, or an explicitly required staged-rollout compatibility shim (stating when it can be removed).
- **Dependency, permission, or platform boundary:** enforces real dependency-direction or permission isolation, or satisfies a framework, language, loading, packaging, or build requirement.
- **Permitted domain operation on a deeper owner:** a short operation belonging to a deeper enclosing owner's contract (never step-splitting helpers).

## Judge boundary depth

A boundary—function, object, file, or module—is deep when the complexity it absorbs and lets callers forget (internal representation, invariants, edge cases, algorithms, cleanup) clearly exceeds the contract callers must know to use it safely (inputs, outputs, preconditions, call order, state changes, aliases, failures, navigation).

When judging on depth alone:

- **Keep code flat or flatten existing splits (with `region`s when grouping helps)** when surrounding code still needs the intermediate state, exact ordering, or implementation details to read or change safely.
- **Introduce or retain a deep boundary** (even for one caller) when callers can rely on a small, stable contract without opening the implementation.

Judge depth across the whole boundary relative to its contract, not by counting exports or private helpers: a type with several orthogonal, self-contained operations can be deep, while a single-function facade over leaky flags is shallow.

Eliminate unnecessary absence or error states from a boundary's contract by design—prefer a total value over an optional or error wrapper when the boundary can guarantee a valid result, because caller-side branches propagate up the call chain. Never fake a simpler signature by mutating out-parameters to return `void`, collapsing structured meaning into a bare `bool`, returning ambiguous sentinels, silently swallowing failures, or hiding them behind undocumented unchecked exceptions.

Reject or revise boundaries that fall into these traps (see Example 12 in [examples.md](references/examples.md)):

- **Shallow decomposition.** Learning the contract costs nearly as much as reading the body, or callers must still open the definition to use it safely. Short operations remain valid only when justified by a boundary earner above (never step-splitting helpers).
- **Information leakage and temporal splits.** Separate boundaries share knowledge of the same internal format, protocol, or invariant—or split sequential steps coupled to the same representation—so changing one decision forces edits in both (unlike stages separated by a stable domain contract, such as parser → solver).
- **Collapsed multiplexers.** Stuffing mode flags, action strings, option bags, or unrelated commands into one entry point—or bolting caller-specific flags onto a diverging shared helper—only hides width and coupling inside parameters. True narrowing removes concepts and steps callers had to coordinate.
- **Pushed-up complexity.** Forcing callers to enforce internal invariants, boilerplate call order, or edge cases the boundary can cleanly absorb makes the interface shallow. Absorb an edge case only when one domain-valid total behavior fits callers without silent data loss, corruption, masked misuse, or dropped effects.
- **Tangled internals behind a narrow facade.** A narrow outer entry point never excuses tangled shared state or mutual coupling inside; inspect internal ownership, state isolation, and completed-result flows separately from the outer contract.

Separate **programmer bugs** (impossible internal states or failed always-on integrity checks on corruption-sensitive internal state/storage → fail fast at the isolation boundary, aborting the failing request/task/transaction or halting storage/replicated processes when continuing risks silent corruption) from **operating errors** (expected bad external inputs, I/O failures, or untrusted/external data corruption → report explicitly through the contract, never via debug-stripped `assert`). Narrow failure catches to the minimal failing operation and expected operating errors; when crossing an abstraction boundary, attach domain context while preserving the underlying cause (never secrets); handle or propagate—log once at the boundary that handles, recovers, or translates the failure (plus top-level background workers or FFI/protocol boundaries where cause details would otherwise be lost), never at every layer (see [contracts and data choices](references/contracts-and-data.md) and [execution boundaries](references/execution-boundaries.md)).

## Use comments to expose meaning and tasks

Match comment format to purpose using the target language's comment and documentation conventions:

| Purpose | Format and role |
| --- | --- |
| Expression naming | Put the concept represented by an expression at the end of its line, keeping the target unambiguous on multiline or compound lines. |
| Structure | Use paired `region` markers for multi-line tasks, nesting them to show task hierarchies in the editor's supported syntax. |
| Explanation | Put intent, reasons, and non-obvious constraints on separate lines before the relevant code. |
| Contracts and constraints | Put preconditions and required invariants before the relevant code; use the interface's documentation convention for public contracts. |
| Work markers | Follow the project's `TODO` and `FIXME` conventions on separate lines (never defer fixable in-scope flaws into `TODO`/`FIXME`). |
| Tool directives | Follow the checker's or linter's required markers and placement. |
| Disabled code | Verify why it was kept temporarily; delete it once that need ends. |

Name an expression when readers would otherwise repeatedly infer its meaning, even if it is technically inferable; let already-clear names and structure speak for themselves. Explanation, contract, and work comments share a standalone-line format, so assess their content and target together.

**Never use a comment as an excuse for a fixable flaw or a substitute for a checkable mechanism.** When a precondition, invariant, call order, synchronization rule, or workaround can be enforced by a type, valid construction, runtime integrity check, test, lint rule, or clean boundary, encode it there instead rather than apologizing for it in prose. **Delete** stale comments, redundant narration of already-clear names, and enforcement-substitute/apology comments once encoded in code—while preserving public contract documentation, helpful expression-naming comments, non-obvious design intent, external-constraint cautions, and required proof comments at uncheckable boundaries (such as Rust `// SAFETY:`).

Place a `region` where dependencies and execution order form one task and the boundary or folding benefit outweighs its two markers and maintenance cost. Follow existing project conventions in established codebases—do not introduce `region` markers into a repository that does not use them unless the user asks or folding clearly outweighs the style mismatch. Never mark every section uniformly; nest regions only when expanding a parent reveals useful subtasks and the folded outline stays scannable, remove markers that merely repeat a function or clear statement, and confirm paired scope and folding syntax in the target editor (see Example 4 in [examples.md](references/examples.md)).

## Follow values and state

Prefer an expression in place with an end-of-line naming comment when seeing expression and use together is clearer and the value has no tracking role. Introduce a variable when you need reuse, inspection, preservation of an earlier value, or clearer downstream reading. Compare the value's role against the cost of tracking its declaration and uses.

Create and consume temporaries near their first use. Check local mutable conditions close to their use; for concurrent or external state, enforce checks atomically with the action rather than trusting an adjacent pre-check. Pass values needed later as results. Parse untrusted external input once at trust boundaries into precise domain types rather than shotgun-validating raw primitives downstream, separating wire/storage schemas once their quirks would pollute domain invariants. Compute cheaply derived live values (counts, totals, summary flags) from their source of truth rather than manually syncing duplicate mutable fields—distinct from point-in-time snapshots (such as a recorded invoice total) or owner-maintained indexes justified by scale or lookup frequency. A mutable reference preserves identity; take a snapshot when a consumer needs earlier contents (see [contracts and data choices](references/contracts-and-data.md)).

Distinguish `index` (0-based position), `count` (item quantity, valid `0 <= index < count`), and `size` (unit magnitude such as bytes) alongside units, directions, and points in time where ambiguity can arise (while respecting idiomatic ecosystem/API names such as `Set.size` or `batch_size`). Keep one term per concept across boundaries, distinguish distinct meanings or refinement stages instead of overloading names, prefer positive booleans unless a domain state or external contract is inherently negative, and scale name specificity to scope without vague names (`process`, `data`, `manager`).

Do not read or mutate hidden process-global state (mutable globals, singletons, runtime `chdir`/`environ`/seed mutations, or deep `now()`/`environ`/service-locator lookups). Parse and validate external configuration once at startup (or command entry)—failing fast without silent unsafe defaults or soft-coded constants—and wire dependencies in plain code at the composition root (Pure DI), passing domain-affecting inputs (`now`, seeded RNG, validated config, repositories, actor/permissions) explicitly. Keep framework DI containers and UI context lookups confined to boundary adapters, and avoid prop-drilling purely observational diagnostics or operational cross-cutting context (cancellation, trace IDs) into *pure calculations* (while propagating them idiomatically across effectful workflows; see [contracts and data choices](references/contracts-and-data.md) and Example 13 in [examples.md](references/examples.md)).

Preserve evaluation timing, count, order, short-circuiting, and async microtask/scheduling boundaries when rearranging code. Use a local block when only name visibility needs restricting, and inspect name scope, aliases, and actual lifetime separately—`region`s do not isolate state, and returned values or callbacks can extend object lifetimes beyond a call.

## Make functions hide useful complexity

Extract a function only when it satisfies a boundary earner above, and extract only the scope that delivers that benefit; inline step-splitting helpers within scope that satisfy no earner (see Example 6 in [examples.md](references/examples.md)), and use `region`s (where appropriate for the codebase) when a section only gains a name and grouping. If a helper takes every intermediate value or a generic state container, count the state its caller still coordinates. To share a decision rule, extract the decision and keep surrounding processing order at each use site.

When splitting a procedural workflow into helpers, push orchestration branching (`if`/`match`) and workflow state mutation up into the parent (distinct from domain transitions on a stateful object), and push pure calculations—or genuine batch loops that amortize setup, share lookups, or enforce batch-wide invariants—down into leaf helpers. Keep branches inside a leaf when they express a pure domain decision or hide internal representation/invariants, and keep a loop in the parent when each iteration owns caller-level I/O, transactions, or cancellation.

Every extracted standalone function or internal helper must meet these criteria and carry a clear contract (distinct from a deep owner's interface operations or API-required callables). Keep query, predicate, and property operations free of observable domain mutations or external writes; when an operation must mutate or consume while returning a value atomically, name that mutation explicitly (`pop`, `claim`, `get_or_create`). Keep private helpers that serve one principal operation near it (grouped in a named `region` when the codebase uses regions and navigation benefits), and include them in file-boundary decisions.

Provide a callable only when an API requires one—reusing an existing fitting callable when available, choosing visibility, captures, and execution contract separately, and keeping definitions and registrations close enough to read together.

## Give objects, files, and directories a role

- **Objects.** Use objects to enforce valid construction, invariants, permitted transitions, resource ownership, or a real object protocol. Construct objects ready for use (factories for fallible or async setup, avoiding two-phase initialization outside thin framework-mandated adapters) and replace mutually exclusive boolean/nullable combinations with explicit state variants (see [contracts and data choices](references/contracts-and-data.md) and Example 14 in [examples.md](references/examples.md)). When external code mutates or drives internal fields of a state owner, consolidate those patterns into narrow domain operations instead of wrapping fields in getters/setters or pass-throughs. Plain value reads and invariant-free data records need no artificial accessors.
- **Files.** Split files when a cohesive knowledge owner can be read and changed through a limited contract worth the navigation and dependency cost, or when a platform/packaging/build earner requires it. Within task scope, merge fragmented files that share internal knowledge and collapse forwarding-only layers unless a boundary earner above proves they must stay separate—never defend pass-through layers from habit (see Example 9 in [examples.md](references/examples.md)). Before splitting a long cohesive file, check whether mixed knowledge owners, large static tables, or large test suites drive its length. In new files or deliberate reorganizations within scope, order definitions top-down (public contracts and principal operations above supporting helpers) while respecting project and language ordering rules, and keep supporting definitions with their knowledge owner unless they supply an independent contract.
- **Dependencies and tangles.** Define each split's knowledge, contract, and one-way dependency direction. Sequential stages may span files only across a stable, representation-hiding domain contract—never across shared format rules or unfinished state. Eliminate circular imports and mutual-knowledge cycles (even without a file cycle) by uniting small cohesive peers or lifting coordination to a caller above both (see Example 11 in [examples.md](references/examples.md)).
- **Directories.** In new codebases, feature areas, or directory reorganizations within scope, group code by domain or feature boundary rather than technical-role folders (`models/`, `services/`, `controllers/`, `utils/`) so changing or deleting a feature stays in one place, while respecting framework-required paths and leaving uniform peer sets (such as independent commands, handlers, or migrations) flat unless sub-grouping clarifies their roles.

## Keep control flow local and explicit

Use an early exit when it clarifies the main path and cuts conditions readers must hold across a long block—never merely to reduce indentation. Keep the natural in-bounds condition (`if index < count`) when inversion obscures the boundary, split compound booleans into explicit branches or a `match` when negative cases need distinct handling, and preserve shared follow-up work, cleanup, and `break`/`continue` semantics (see Example 7 in [examples.md](references/examples.md)).

Keep execution traceable and bounded from the call site: use direct calls, explicit returns, explicit registration, and composition instead of in-process event buses or pub-sub for ordered/fallible workflows, exceptions for normal domain branching, stacked order-sensitive decorators or import-time auto-registration, or deep inheritance hook ping-pong (reserving indirect dispatch for proven open-extension, observation-only, async-broker, language/pure-search, or thin framework boundaries). Bound externally driven loops, queues, retries, and untrusted-input recursion explicitly, and keep concurrent tasks scoped to their owner with short, I/O-free critical sections (see [execution boundaries](references/execution-boundaries.md)).

## Finish the change

Preserve behavior and external contracts beyond the requested changes. Update affected internal calls and tests within scope while preserving regression inputs, expected results, and failure invariants—and **delete** obsolete paths, unused aliases, and half-migrated fallbacks once callers switch (keep a compatibility shim only for a proven external contract or an explicitly required staged rollout, stating when it can be removed). Separate substantial structural refactors from behavioral changes where practical, and verify paths where equivalence is uncertain.

Choose checks from the change's effects and run relevant project checks across affected code, tool directives, and executable docs. Keep tests locally readable (DAMP): expose the inputs and concrete expected outcomes that matter inside each test, hide only irrelevant boilerplate in thin factories rather than burying premises in shared fixtures or nested setup, prefer straight-line flows (except invariant/property checks), and assert observable behavior at public or genuine verification boundaries rather than mocking internal helpers or pure domain code—ensuring newly added tests fail when the guarded regression is introduced (non-vacuous fixtures, no implementation-coupled checks or masked assertions) (see Example 15 in [examples.md](references/examples.md)).

Before closing, audit the finished change:

- **Caller-side audit:** Trace changed flows through their use sites; revisit any boundary that lacks a boundary earner above or forces readers to reconstruct state changes, execution order, or shared decisions across splits, and verify that removing or reorganizing a boundary neither drops a required guarantee nor exposes internals callers should not track.
- **Fresh-eyes internal & contract audit:** Inspect internal state coupling and test new contracts against plausible misuse. Re-read every comment, wrapper, flag, and fallback you added or kept as if you did not write it: delete comments that excuse fixable flaws or repeat code, remove boundaries defended only by habit or hypothetical future use, and push recurring structural constraints down into types, tests, or lint rules where supported.
- **Completion report:** Finish once the structure relieves the targeted burden, works at use sites, and affected checks pass. Report consequential choices and separate structural judgments from executed behavior checks, explicitly noting any checks that could not run.
