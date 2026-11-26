# Contracts and data choices

Read this when shaping finite-vs-open kind policies, boundary parsing, wire-vs-domain models, valid construction, state variants, paired runtime integrity checks, Pure DI and startup configuration, types, signatures, data representations, easy-to-delete features vs. somewhat general-purpose mechanisms, or slow-boundary vs. measured optimization. Compare the guarantees gained along construction, mutation, and consumption paths against the costs of reading, changing, and running the code.

## Match policies to finite and open kinds

When the kinds are A, B, and C, `kind != A` and `kind in (B, C)` produce the same current result but express different contracts. Decide whether the intent is to apply a policy only to B and C or to make A the sole exception, and distinguish an intentional default policy for new kinds from requiring an explicit decision per kind. Silently omitting a kind from an inclusion list is also a bug, so do not rank the two forms by safety.

Widening a finite set of kinds to an unrestricted string destroys static checking, and a catch-all default branch hides missing policies for new kinds. Use exhaustiveness checks whenever every kind requires a decision. In Python notation, `assert_never` marks an unreachable branch for a declared finite type:

```python
match kind:
    case "A":
        pass
    case "B" | "C":
        apply_effect()
    case _:
        assert_never(kind)
```

Use the target language's exhaustiveness mechanism and verify that adding a kind without a policy exposes the omission. Preserve comparisons that express an intentional default policy, and check whether policy tables enforce total coverage—a finite key type alone still permits missing entries.

For an open set where runtime plugins add arbitrary kinds, validate required policies at the registration boundary and distinguish compile-time plugin checks from runtime registration checks. When the current set is closed, use a finite type with exhaustiveness checks.

## Match the guarantee to the consumer

Identify the error or relationship the consumer should stop checking, then pick the smallest representation that enforces it—counting conversion, navigation, copying, and ownership costs.

| Current need | Candidate | Check the claimed guarantee |
| --- | --- | --- |
| Pass one result without remembering positional meanings or arbitrary keys. | A record or named result. | Required fields and their roles are clear. Grouping fields alone does not validate their values. |
| Prevent exchanging IDs or units that share a primitive representation. | Distinct domain or unit types. | The connection rejects the wrong meaning. A renamed primitive or forced conversion may erase the distinction. |
| Let consumers trust a condition such as `start <= end`. | A validating operation or a value type with controlled construction. | Other constructors, deserialization, field changes, and aliases preserve the condition. A `ValidatedRequest` name or type assertion performs no validation. |
| Permit different data or operations in different states. | A finite variant or stage-specific type. | Impossible combinations are excluded and required handling is checked. Several independent flags may still admit invalid combinations. |
| Give a consumer access without modification authority. | Narrow inputs or a read-only view. | The permitted access restricts changes to the required data, including relevant nested values. Other aliases may still change what it observes. |
| Preserve contents from one point in time. | A snapshot or immutable result. | Later changes cannot affect the required contents, including nested values. A stored reference or read-only view may remain live. |
| Maintain related values across several calls. | An owner with permitted operations. | Construction and every permitted transition preserve the relationships. Collecting public fields in an object—or exposing mutable fields through per-field getters and setters—does not protect invariants. |

A one-use range that validates bounds and blocks mutation can earn a value boundary; a request builder that finishes validation before returning may need only local state and a completed result. Choose by the consumer's guarantee rather than stacking builders and validated wrappers by reflex.

**Parse, don't validate at trust boundaries.** Checking raw input and discarding the proof leaves downstream code doing shotgun parsing and defensive re-checks. Parse untrusted external input (HTTP, CLI, files, environment variables, untrusted storage) once at the trust boundary into a precise domain type or structured value without manufacturing wrapper types for primitives that carry no real misuse or re-validation risk. Similarly, avoid 1:1 DTO/Entity/Model duplicates for simple pass-through CRUD whose external and domain shapes agree, but separate wire or legacy storage schemas at the boundary once their nullability, formatting, or compatibility quirks would pollute domain invariants.

**Make valid construction and explicit states the default.** Construct objects ready for use (using factories for fallible or async setup and confining framework-mandated late binding to thin adapters), and model mutually exclusive lifecycle stages as tagged state variants while leaving genuinely orthogonal independent attributes as separate fields (see Example 14 in [examples.md](examples.md)).

**Match enforcement to where invariants can break.** Rely on boundary parsing and constructors for immutable domain invariants—never re-assert tautologies already guaranteed by types. For external or concurrent conditions (availability, permissions, inventory), enforce checks atomically with the action (locks, conditional updates, transactions, or attempt-and-handle) rather than trusting a separate pre-check. On corruption-sensitive internal paths (storage, financial ledgers, consensus, simulation/fuzz targets), use always-on runtime integrity checks—never debug-stripped `assert`—paired across internal boundaries (before serializing and after deserializing internal state, while treating untrusted external reads as operating errors).

Information hiding is distinct from error detection: a completed result lets callers forget calculation mechanics, while hidden mutations, alias changes, and required call ordering remain part of the interface. Audit the external contract and internal state coupling separately.

## Clarify signatures, dependencies, and substitution contracts

Design each interface for what its consumer must know and do. A single implementation can justify a read-only view or isolation from an external SDK/representation, provided the consumer actually depends on that narrow contract rather than receiving the concrete owner. Conversely, delete 1:1 pass-through interfaces, abstract base classes, or always-constant parameters unless concrete evidence proves external-contract or required-signature compatibility, real dependency/permission isolation, or a genuine verification seam (such as substituting external I/O or varying a deterministic test parameter—distinct from mock-everything boilerplate).

**Compose dependencies explicitly (Pure DI).** Wire dependency graphs with plain constructors and function calls at the composition root so wiring, startup order, and cycles stay visible to readers and static checkers rather than hidden inside reflection or auto-scanning DI containers. When a framework mandates a DI container, scoped lifecycle, or top-level UI tree context, keep container/context reads at the boundary adapter and pass plain explicit parameters into core domain logic (never service-locator lookups). Pass domain-affecting inputs explicitly without prop-drilling purely observational diagnostics (log timestamps) or operational cross-cutting context (cancellation tokens, trace IDs) into *pure calculations* (effectful workflows may propagate cancellation/trace context idiomatically); if a domain value must thread through four or five layers, check whether intermediate layers are shallow or the decision belongs higher.

**Keep startup configuration disciplined.** Externalize only values that legitimately vary across environments or operations—do not soft-code fixed constants into config files or environment variables where readers cannot tell what values run. Parse and validate external configuration once at startup (or command entry for multi-command CLIs so unrelated subcommands do not fail on secrets they never use) into immutable values, swapping snapshots atomically only when hot reload is an explicit requirement, and fail fast on missing required secrets, targets, or bounds rather than installing silent unsafe defaults.

Distinguish returning a plain value or immutable copy (coupling callers only to meaning) from exposing a mutable field or representation-specific handle (shifting invariant maintenance onto callers). Keep call sites self-evident: replace adjacent same-primitive parameters (`(int, int)`, `(str, str)`) or cryptic bare `None`/`bool` arguments with distinct types, keyword parameters, or a small focused options record (never a command multiplexer). Pass safety- or correctness-critical options (`strict=True`, timeouts, encodings) and arithmetic rounding intent (floor, ceil, exact) explicitly where they matter, without silently breaking external contracts during refactors.

For one varying decision, weigh a function parameter against a multi-method interface; for a closed set of alternatives, weigh explicit variants against dynamic dispatch. Use generics only to preserve a real input-output type relationship, and evaluate inheritance by its subtype/override contract (including inherited state and override call order) against composition or shared functions. Verify compatibility at the connection point—a typed callback proves nothing if the receiving API ignores it—and include propagated callee failures, effects, and call order in the caller's substitution contract.

## Fit data shape to actual processing units

Choose representations from actual input scale and distribution, read order and frequency, units processed together, and lifetimes—never judge data orientation by class count or map usage.

- Materialize derived data (adjacency lists, lookup indexes, capacity tables, maintained aggregates) only when input scale, lookup frequency, or hot-path invariants justify construction and update cost over computing live from the source of truth—keeping updates consistent inside one owner when the source changes, and distinguishing live derived values from point-in-time historical snapshots.
- Preserve batch-wide units of validation, success, failure, and application (such as capacity constraints across simultaneous moves) rather than hiding them behind per-item object boundaries.
- Strip entity IDs unnecessary for search from state keys and restore them in results so identical states are not treated as distinct merely to preserve object identity.
- Match read/mutation permissions when passing completed results or histories against the cost of repeated copying or exposing a mutable owner.
- Separate lifetimes and update frequencies for input records, working transformation data, completed results, and display caches by comparing storage/precomputation cost against on-demand conversion at actual scale.

When consumers query along opposing axes (e.g., entity log vs. time report), compare conversion and storage costs at current scale. Before proposing a full transpose, SoA, integer IDs, or ECS, identify the concrete bottleneck and verify actual memory layout in the target runtime rather than guessing from collection syntax.

## Weigh future changes and performance boundaries

Change cost includes implementation, review, verification, omission risk, and the ongoing drag of added structure. Build extension contracts for requirements that exist today (such as active plugin support); keep speculative features out until a concrete consumer arrives.

Separate fast-changing **feature and policy code** from stable **foundational mechanisms** (data structures, queues, caches, parsers, protocol framing). Write features to be **easy to delete**—concrete, self-contained, and co-located by feature so retiring or replacing one edits one place instead of untangling a shared extension framework. Design foundational mechanisms to be **somewhat general-purpose** while staying rooted in present needs: unlike speculative YAGNI extensibility (which *adds* unused hooks and options, making contracts heavier), somewhat general-purpose design *strips away* caller-specific quirks so the interface becomes smaller and more orthogonal (one `delete(range)` instead of separate `backspace`, `delete_key`, and `cut` operations—retaining specialized operations when atomicity or batch performance requires them).

At design time, avoid obvious order-of-magnitude blunders across slow boundaries (`network → disk → memory → CPU`) when scale is known—such as per-item remote or disk round trips where simple batching fits (without breaking per-item failure isolation, streaming, or transaction semantics), or accidental quadratic scans where a map or index is just as simple. Reserve invasive low-level optimizations (custom memory layouts, SoA/ECS, startup-only static allocation) for measured bottlenecks or explicit real-time/zero-jitter/no-allocation requirements. When optimizing, define throughput, latency, and memory targets, compare equivalent paths (matching startup, I/O, and validation scope), report inputs, versions, and variability, and keep the simpler design when gains are small relative to added complexity.

## Sources

- [Illustration: Python exhaustiveness checking](https://typing.python.org/en/latest/guides/unreachable.html)
- [Martin Fowler: Yagni](https://martinfowler.com/bliki/Yagni.html): upfront speculative abstractions versus ease of change.
- [Richard Fabian: Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/node2.html): choosing data shapes from real transformations and working conditions.
- [John Ousterhout: Modular Design](https://web.stanford.edu/~ouster/cgi-bin/cs190-spring16/lecture.php?topic=modularDesign): deep interfaces, information hiding, somewhat general-purpose design, and dependencies.
- [Mark Seemann: Referential transparency fits in your head](https://blog.ploeh.dk/2021/07/28/referential-transparency-fits-in-your-head/): completed results and the tracking cost of effects.
- [Mark Seemann: Unit testing private helper methods](https://blog.ploeh.dk/2021/09/13/unit-testing-private-helper-methods/): extracting internal operations while retaining tests through public consumers.
- [Mark Seemann: Pure DI](https://blog.ploeh.dk/2014/06/10/pure-di/): composing dependencies explicitly in plain code at the composition root.
- [Alexis King: Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/): preserving proof of validity in boundary types to prevent shotgun parsing.
- [tef: Write code that is easy to delete, not easy to extend](https://programmingisterrible.com/post/139222674273/write-code-that-is-easy-to-delete-not-easy-to): deletability and low coupling over speculative extensibility.
- [Gary Bernhardt: Boundaries](https://www.destroyallsoftware.com/talks/boundaries): separating pure domain calculations from imperative side-effect shells.
- [TigerStyle](https://tigerstyle.dev/): safety-driven clarity, return dimensionality, check-to-use locality, explicit bounds, and slow-boundary resource sketches.
