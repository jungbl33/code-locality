---
name: code-locality
description: Design, review, and refactor code structure to reduce reading, state-tracking, and change effort. Use when shaping new modules, APIs, or contracts; untangling cycles, field leaks, or shallow abstractions (deslopping); choosing comments, regions, control flow, variables, functions, objects, files, or directories; or judging error, lifetime, batching, and loop/queue boundaries. Skip for formatting-only edits, small scoped fixes, or factual questions.
license: BlueOak-1.0.0
metadata:
  version: "0.19.3"
---

# Code Locality

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. Use a classless procedure in one source file, organized around one main function, as the default starting arrangement when a broader interface is not required. Introduce functions, objects, or separate files from the initial design—and retain existing boundaries—when their depth, state ownership, checkable contracts, verification needs, or synchronized rules provide a net benefit. Keep calculations, state changes, and execution order that must be understood together close together.

Apply these criteria in the target language and its required calling and ownership conventions. Examples illustrate structural choices; use the language's own constructs for the same roles.

## Decide what to change

Read the target code and its consumers. Identify the meaning, state relationships, or implementation knowledge the reader must track. Compare the current arrangement with the smallest change that relieves that burden, including the navigation, state transfer, and coordination it adds. Preserve code whose meaning and flow are already clear.

Inspect concentrated state and branching, including shared fields and captures, and inspect orientation at each zoom level:

- Folding child regions still leaves roughly a screenful of unbroken code (around 40–50 lines).
- Sibling regions, top-level definitions, or directory entries exceed what a reader can scan at a glance (roughly 7–15 items).
- Reaching the code you are changing requires scrolling past unrelated knowledge owners, large static tables, or large test suites in one file.

Use these scales and diagnostic counts to locate relationships worth inspecting, never as hard caps. Do not add arbitrary or redundant regions, excessive region nesting, shallow step-splitting helpers, grab-bag `helpers`/`utils` modules or directories, state containers, forwarding calls, or compressed expressions just to satisfy a count. Keep uniform flat collections (such as dispatch tables or peer command files) flat when grouping adds no domain meaning. Decide from present requirements and consumers: a useful boundary can earn its place before an incident or a second consumer exists, but do not add speculative interfaces, hooks, or configuration layers for hypothetical future variants—and collapse existing thin 1:1 pass-through wrappers or always-constant options that protect no external contract, required interface, dependency/permission/state isolation, or genuine verification need.

Read the relevant reference under these conditions:

- When a choice about naming, regions, variables, extraction, inlining, early exits, callables, boundary depth, tangles, field leaks, or file and directory layout is unclear, consult the matching [decision example](references/examples.md) and compare its inputs and consumers with the current code.
- When considering types, signatures, call-site safety options, interfaces, object boundaries, always-on integrity checks, policies for each kind, data representation, speculative extensibility, or performance-motivated structure, read [contracts and data choices](references/contracts-and-data.md) and inspect the affected contracts and processing paths.
- When returning lazy iterators/streams or deferred/concurrent work, writing or changing externally driven loops, queues, retries, or recursion, changing callback captures or resource ownership, or designing failure, retry, or multi-step atomicity/rollback boundaries, read [execution boundaries](references/execution-boundaries.md). Trace when work finishes, who retains it, and what effects remain after failure.

Respect the user's scope and required interfaces. Ask when missing domain meaning or scope would change the result.

## Judge boundary depth

A boundary—whether a function, object, file, or module—is deep when the complexity it absorbs and lets callers forget (internal representation, invariants, edge cases, algorithms, and cleanup) clearly exceeds the contract callers must know to use it safely (inputs, outputs, preconditions, call order, state changes, aliases, failures, and navigation).

When deciding on depth alone, use this split (narrower boundaries require one of the specific operational or interface justifications below):

- **Keep code flat (with `region`s when grouping helps)** when surrounding code still needs the intermediate state, exact ordering, or implementation details to read or change safely.
- **Introduce or retain a deep boundary** (even for one caller) when callers can rely on a small, stable contract without opening the implementation.

Judge depth at the level of the whole boundary relative to its contract, not by counting exports or private helpers: a module or type with several orthogonal, self-contained operations can be deep, while a single-function facade over leaky flags is shallow. Eliminate unnecessary absence or error states from a boundary's contract by design (preferring a total value over an optional or error wrapper when the boundary can guarantee a valid result), because extra caller-side branches propagate up the call chain. Never fake a simpler return type by mutating out-parameters to return `void`, collapsing structured meaning into a bare `bool`, returning ambiguous sentinels, silently swallowing failures, or hiding them behind undocumented unchecked exceptions. Reject or revise boundaries that fall into these traps:

- **Shallow decomposition.** Learning the contract costs nearly as much as reading the body, or callers must still open the definition to use it safely. This does not rule out short operations justified by synchronized changing rules, direct verification, checkable contracts, or small interface operations that expose a permitted domain operation of a deeper enclosing object or module without leaking internal representation (not shallow internal step-splitting helpers).
- **Information leakage and temporal splits.** Separate boundaries share knowledge of the same internal format, protocol, or invariant—or split sequential steps that still depend on the same internal representation—so changing one design decision forces edits in both (unlike pipeline stages separated by a stable, representation-hiding domain contract, such as parser → solver).
- **Collapsed multiplexers.** Reducing entry-point count by stuffing mode flags, action strings, option bags, or unrelated commands into one function—or bolting caller-specific flags onto a diverging shared helper—only hides width and coupling inside parameters. True narrowing eliminates concepts and steps callers previously had to coordinate.
- **Pushed-up complexity (without silent error swallowing).** Requiring callers to handle internal invariants, boilerplate ordering, or edge cases the boundary can absorb makes the interface shallow. Separate programmer bugs (impossible internal states → fail fast at the appropriate isolation boundary, such as aborting the failing request, task, or transaction in a shared service, or halting a replicated/storage process when continuing risks silent corruption) from operating errors (expected bad external inputs, disk/network corruption, or I/O failures → report explicitly through the contract, never via debug-stripped `assert`). Absorb an edge case only when one domain-valid total behavior fits callers without silent data loss, corruption, masked misuse, or dropped effects.
- **Tangled internals behind a narrow facade.** A narrow external entry point does not excuse tangled shared state or mutual coupling inside the boundary; inspect internal ownership, state isolation, and completed-result flows separately from the outer contract.

## Use comments to expose meaning and tasks

Use the format appropriate to the comment's purpose, with the target language's comment syntax and documentation conventions.

| Purpose | Format and role |
| --- | --- |
| Expression naming | Put the concept represented by an expression at the end of its line. For multiline expressions or several expressions on one line, make the target unambiguous. |
| Structure | Use paired `region` markers for tasks spanning several lines, nesting them to show task hierarchies. Use the notation supported for the target language and editor. |
| Explanation | Put intent, reasons, and cautions on separate lines before the relevant code. |
| Contracts and constraints | Put preconditions and conditions that must remain true before the relevant code. Use the interface's documentation convention for public contracts. |
| Work markers | Follow the project's `TODO` and `FIXME` conventions on separate lines. |
| Tool directives | Follow the checker's or linter's required markers and placement. |
| Disabled code | Check why the code was retained temporarily and whether it is still needed. Remove it when that need has ended; obtain missing usage or background information when it affects the decision. |

Name an expression when the reader would otherwise repeatedly infer its meaning—even if the meaning is technically inferable from the code. Let already-clear names and structure speak for themselves. Explanation, contract, and work comments can share a standalone-line format, so assess their content and target together.

Place a region where dependencies and execution order form one task and the boundary or folding benefit outweighs its two markers and maintenance cost. Do not mark every section uniformly; marking everything with equal weight blurs important boundaries. Nest regions by the same criteria when expanding a parent reveals useful subtasks, and check that the folded outline at each depth remains scannable without splitting uniform lists or adding arbitrary wrapper layers. Remove markers that repeat a function, control statement, or clear assignment over the same range.

Check that both markers belong to the intended task and scope. When folding matters to the task, confirm marker syntax and nested fold ranges in the target editor.

## Follow values and state

Choose an expression in place with an end-of-line naming comment when seeing the expression and its use together is clearer and a separate value has no tracking role. Introduce a variable for reuse, inspection, preserving a result from a particular time, or clearer reading of later flow through its name. Both comments and variables provide names; compare the value's role and the cost of tracking its declaration and uses.

Create and consume temporary values near their first use in the owning task. Check local mutable conditions close to their use so intervening code cannot stale them; for concurrent or external state (files, permissions, databases, shared memory), enforce the check atomically with the action—via locks, conditional updates, transactions, or attempting the operation and handling failure—rather than trusting an adjacent pre-check. Pass on values needed by later work as results. Compute cheaply derived live values (such as counts, totals, or summary flags) from their source of truth instead of storing duplicate mutable fields that must be kept in sync manually—distinct from point-in-time snapshots (such as a recorded invoice total) or materialized aggregates/indexes maintained inside one owner when scale or lookup frequency justifies them. Distinguish `index` (0-based position), `count` (item quantity, valid `0 <= index < count`), and `size` (unit magnitude such as bytes) alongside units, directions, and points in time. A reference to mutable data preserves its identity; use a snapshot when the consumer needs its earlier contents.

Preserve evaluation timing, count, order, and short-circuiting when rearranging code. Use a local block where the language supports one if only name visibility needs restricting. Compare function extraction when it also hides implementation or intermediate state. Inspect name scope, aliases, and actual lifetime separately; regions only mark tasks, and returned values or callbacks can retain objects beyond a call.

## Make functions hide useful complexity

Extract a function either to establish a deep boundary (passing the depth bar above) or to satisfy a specific operational boundary need:

- **Information hiding (deep boundary).** A completed result lets the caller forget non-trivial calculation decisions or mechanics. A single-use pure function can provide this benefit without a separate direct test.
- **State isolation (deep boundary).** A boundary contains non-trivial intermediate state and invariants that local placement, names, and regions leave exposed, handing consumers only the results and permitted changes they need.
- **Direct verification.** Concrete error or boundary cases need to be supplied directly to this unit, and verification through the outer procedure makes setup or failure diagnosis costly. Distinguish a current verification need from an existing test's direct call.
- **Checkable contracts.** The boundary catches plausible incompatible connections, invalid states, or omitted changes beyond existing annotations and checks. A low-cost guarantee against a real misuse risk can justify one use.
- **Rules that must change together.** Keep coincidental duplication separate: code that merely looks alike while changing for different reasons does not earn a shared abstraction on repetition alone, regardless of how many sites share its shape (distinct from general-purpose deep operations that hide real complexity behind a stable contract). Share a duplicated rule only when sites express the same domain policy, format, or invariant that must move in lockstep—weighing distribution, change frequency, and missed-update severity against navigation and indirection cost (leaving low-risk nearby repetitions in place, while unifying tightly coupled rules whose drift breaks invariants even across two sites). If a shared helper accumulates caller-specific flags or branches as callers diverge, duplicate and inline it back into separate policies—keeping any genuinely lockstep rules shared—rather than defending the wrong abstraction.

Extract only the scope that provides the benefit. Use regions when a section only gains a name and grouping. If a helper receives every intermediate value or a generic state container, count the state its caller still coordinates. To share a decision rule, extract that decision and keep surrounding processing order at each use site. When splitting a procedural workflow into helpers, centralize orchestration branching (`if`/`match`) and workflow state updates in the parent (distinct from domain transitions on a stateful object), and push pure calculations—or batch loops that amortize setup, share lookups, or enforce batch-wide invariants—into leaf helpers; keep branches inside a leaf when they express a pure domain decision or hide internal representation/invariants, and keep a loop in the parent when each iteration owns caller-level I/O, transactions, or cancellation.

Every extracted standalone function or internal helper must satisfy these criteria and carry an understandable contract (distinct from a deep owner's interface operations or API-required callables). Keep private helpers that support one principal operation near it in a region named for that work, and include helpers in the file-boundary assessment.

Provide a callable when an API requires one. Choose its definition's visibility, captured environment, and execution contract separately. Prefer an existing callable that already fits, and keep definitions and registrations close enough to read their contracts together.

## Give objects, files, and directories a role

- **Objects.** Choose objects to protect valid construction, invariants, permitted transitions, resource ownership, or an actual object protocol. When outside code mutates, indexes, or drives operations on fields of a state-owning type—or orchestrates many fine-grained steps against one owner—do not wrap each field or step in a getter, setter, or pass-through; consolidate callers' usage patterns into a narrower set of permitted domain operations. Plain value reads that only depend on what the data is, and plain data records without protected invariants, do not need artificial accessors.
- **Files.** Split files when a cohesive body of knowledge can be read and changed through a limited contract worth the navigation, initialization, and dependency costs, or when external packaging, loading, or builds require it. Within task scope, merge fragmented files that share internal knowledge—or thin pass-through layers that merely forward calls—unless public import compatibility, dependency-direction isolation, project-wide conventions, or framework, language, loading, packaging, or build requirements warrant keeping them separate. Before splitting a single cohesive owner in a long file, check whether mixed knowledge owners, large static tables, or large test suites drive its size. In new files or deliberate file-layout reorganizations within task scope, arrange definitions top-down—public contracts or principal operations above their supporting helpers—while respecting existing project conventions and language declaration or type-definition order. Keep supporting functions, shared types, and policies with their knowledge owner unless a group supplies an independently useful contract.
- **Dependencies and tangles.** For each split, define its knowledge, contract, and permitted dependency direction. Sequential stages can span files when each hides its representation behind a stable domain contract, not when stages share internal format rules or unfinished state. Revise boundaries that expose unfinished state, create circular imports, or leave components in a mutual-knowledge cycle even without a file cycle (such as parent and child modules or peer types). Resolve a tangle by uniting peers only when they are small and form one cohesive concept; otherwise lift coordination to a higher-level caller or isolate state owners so dependencies flow one way.
- **Directories.** Group files into subdirectories by domain or knowledge boundary when a directory grows too wide to scan as a list, while leaving uniform peer sets (such as independent commands, handlers, or migrations) flat unless sub-grouping clarifies their roles.

## Judge early exits and branching

Apply an early exit when it exposes the important path and reduces the conditions a reader must remember through a long block. Do not invert conditions merely to reduce indentation depth. Compare the original flow with the cost of understanding the inverted condition, comparing equivalent branches, and tracking exit points. Keep the natural in-bounds condition (such as `if index < count`) when inversion makes a boundary harder to read, and split compound booleans into explicit branches or a `match` when negative combinations require distinct handling or verification. Preserve common follow-up work, state updates, resource cleanup, and the effects of `break` and `continue`. Retain the original branching structure when inversion would duplicate or skip follow-up work.

## Finish the change

Preserve behavior and contracts beyond the requested changes. Adapt affected internal calls and tests within scope while retaining regression inputs, expected results, and failure invariants. Preserve interfaces required by external consumers and frameworks. Where equivalence is uncertain, check inputs or paths that expose the difference.

Choose checks from the change's effects. Compare comments with their targets; verify affected code, tool directives, and executable documentation such as doctests. Use relevant existing project checks. Exercise internal operations through public calls when they cover the required behavior, or choose a direct boundary when it materially improves verification.

After applying the task's constraints, audit the finished change before closing:

- **Caller-side depth:** Trace changed flows through their use sites and compare the implementation knowledge and intermediate state callers can now skip against the contract knowledge, definition lookups, state coordination, and cleanup obligations that remain or were added. Revisit boundaries that only relocate those burdens without one of the explicit verification, contract, synchronized-rule, required-interface, or enclosing-owner justifications—or that leak shared design decisions across splits.
- **Internal quality and contracts:** Inspect internal state coupling inside any boundary you kept or introduced, and test added contracts against plausible misuse or omissions.
- **Completion report:** Finish when the chosen structure addresses the identified reading or state-tracking burden, works at its use sites, and affected checks pass. Report consequential choices and distinguish structural judgments from behavior checks, including checks that could not run.
