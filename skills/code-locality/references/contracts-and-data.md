# Contracts and data choices

Read this when changing types, signatures, call-site safety options, interfaces, object boundaries, always-on integrity checks, policies for each kind, data representations, speculative extensibility, or performance-motivated structure. Choose boundaries by comparing the guarantees gained along the affected construction, mutation, and consumption paths with the costs of reading, changing, and running the code.

## Match policies to finite and open kinds

When the kinds are A, B, and C, `kind != A` and `kind in (B, C)` produce the same current result but express different contracts. Determine whether the intent is to apply a policy only to B and C or to make A the sole exception, then choose the expression accordingly. Distinguish between applying a default policy to new kinds and explicitly deciding the policy for each kind. Silently leaving a kind out of an inclusion list is also an omission, so do not rank the two expressions by safety.

Widening a finite set of kinds to an unrestricted string loses information previously available to the checker. Even if a closed enumeration or variant type preserves the set, a default branch that catches everything remaining can hide missing policies for new kinds. Use exhaustiveness checks where each kind requires a decision. The following illustration uses Python notation; `assert_never` marks a branch that should be unreachable for the declared finite type:

```python
match kind:
    case "A":
        pass
    case "B" | "C":
        apply_effect()
    case _:
        assert_never(kind)
```

Use the target language's way of detecting unhandled variants, and verify that adding a kind without its required policy exposes the omission. Preserve comparisons that express an intentional default policy. Check whether a policy table requires every kind to be present; a finite key type alone can still permit missing entries.

For an open set to which runtime plugins can add arbitrary kinds, validate required policies at the registration boundary. Distinguish the omissions caught by plugin type checking from those caught by runtime validation. If the current procedure has only a closed set of kinds, use a finite type and the exhaustiveness checks it needs.

## Match the guarantee to the consumer

Identify the error or relationship the consumer should stop checking. Choose the smallest representation that provides that guarantee, and include conversions, navigation, copying, and ownership rules in its cost.

| Current need | Candidate | Check the claimed guarantee |
| --- | --- | --- |
| Pass one result without remembering positional meanings or arbitrary keys. | A record or named result. | Required fields and their roles are clear. Grouping fields alone does not validate their values. |
| Prevent exchanging IDs or units that share a primitive representation. | Distinct domain or unit types. | The connection rejects the wrong meaning. A renamed primitive or forced conversion may erase the distinction. |
| Let consumers trust a condition such as `start <= end`. | A validating operation or a value type with controlled construction. | Other constructors, deserialization, field changes, and aliases preserve the condition. A `ValidatedRequest` name or type assertion performs no validation. |
| Permit different data or operations in different states. | A finite variant or stage-specific type. | Impossible combinations are excluded and required handling is checked. Several independent flags may still admit invalid combinations. |
| Give a consumer access without modification authority. | Narrow inputs or a read-only view. | The permitted access restricts changes to the required data, including relevant nested values. Other aliases may still change what it observes. |
| Preserve contents from one point in time. | A snapshot or immutable result. | Later changes cannot affect the required contents, including nested values. A stored reference or read-only view may remain live. |
| Maintain related values across several calls. | An owner with permitted operations. | Construction and every permitted transition preserve the relationships. Collecting public fields in an object—or exposing mutable fields through per-field getters and setters—does not protect invariants. |

A one-use range that validates its bounds and prevents later changes can earn a value boundary. A request-building operation that finishes all validation before returning may instead need only local working state and a completed result. Choose by the consumer's guarantee rather than adding both a builder object and a validated wrapper automatically.

State which conditions hold at construction and which must remain true during use. Validate immutable domain invariants once at construction or trust boundaries and rely on the contract thereafter; for external or concurrent conditions (such as availability or permissions), enforce the check atomically with the action (via locks, conditional updates, transactions, or handling operation failure) rather than trusting a separate pre-check. Do not re-assert tautologies or guarantees already enforced by types or constructors. On corruption-sensitive internal paths (such as storage, financial ledgers, consensus, or fuzz/simulation targets), use always-on runtime integrity checks—not debug-stripped `assert`—paired across internal boundaries (such as before serializing internal state and after deserializing it, while treating untrusted external reads as operating errors).

Information hiding is a separate gain from error detection. A caller can forget a calculation once it has a completed result. Hidden mutations, alias changes, and required call ordering remain part of the interface. Review that external contract and the implementation's internal state coupling separately.

## Clarify signatures, dependencies, and substitution contracts

Choose an interface for what its consumer must be allowed to know and do. A single implementation can justify a read-only contract or independence from an external representation. Check that the consumer actually uses that limited contract; giving that consumer the concrete owner can restore the coupling or authority the boundary was meant to remove. Conversely, remove 1:1 pass-through interfaces, abstract base classes, or parameters that always receive the same value when they add neither external-contract or required-signature compatibility, real dependency or permission isolation, nor a genuine verification seam (such as substituting external I/O or varying a deterministic test parameter, distinct from mock-everything boilerplate).

Distinguish reading a value from coupling to an owner's internal representation: returning a plain value or immutable copy ties the caller only to what the value means, whereas exposing a mutable field or representation-specific handle (even through an accessor) shifts invariant maintenance onto callers.

Keep signatures and operations clear at the call site. When adjacent parameters share a primitive type (such as `(int, int)` or `(str, str)`) or a bare `None`/`bool` literal hides its meaning at the call site, prefer distinct types, named/keyword parameters, or a small focused options record (never a command-dispatching multiplexer). Rely on stable library defaults for routine behavior, but pass safety- or correctness-critical options explicitly—such as `strict=True`, timeouts, or encodings—and make arithmetic rounding intent (floor, ceil, or exact division) explicit where rounding matters, without silently changing existing external contracts during refactors.

For one varying decision, compare a function parameter with an interface containing several operations. For a closed set of alternatives, compare explicit variants and policy selection with dynamic dispatch. Use a generic parameter when it preserves a needed relationship between input and output types; keep a concrete type when that is the current contract. Evaluate inheritance by its current subtype, extension, or implementation-sharing contract. Include inherited state and override call order in that contract, and compare shared functions or delegation when they provide the required behavior.

Verify compatibility at the connection point. A typed callback cannot establish that the receiving API checks its signature. Include failures propagated by callees in the caller's contract, and distinguish them from failures handled internally. Check substitution against the permitted effects, failures, and required call order as well as parameter and result shapes.

## Fit data shape to actual processing units

Choose representations based on actual input size and distribution, read order and frequency, the units processed together, and required lifetimes. Do not judge whether a design is data-oriented by its class count or use of maps.

- Materialize derived data (such as adjacency lists, lookup indexes, capacity tables, or maintained aggregates) only when input scale, lookup frequency, or hot-path invariants justify its construction and update cost over computing live from the source of truth—and keep updates consistent inside one owner when the source changes (distinguishing live derived values from point-in-time snapshots recorded for history).
- For rules that must validate several items together, such as capacity constraints on simultaneous moves, preserve the batch-wide unit of success, failure, and application. Do not let per-item object boundaries hide that relationship.
- A representation that removes entity IDs unnecessary for search from state keys and restores them in the result can change the algorithm's workload. Do not treat identical states as different merely to preserve object identity.
- When passing completed results or histories between consumers, define the required read access and mutation permissions. Compare this with the cost of copying data at every use or exposing the entire mutable owner.
- Input records, transformation working data, completed results, and display caches can require different lifetimes and update frequencies. Consider both the cost of precomputing or storing everything and the cost of converting it when needed.

An event log organized by entity and a report organized by time can need different access patterns. When consumers differ in their lookup direction or frequency, compare conversion and storage costs at the current scale to choose a representation for queries. When proposing a full transpose, an array representation, integer IDs, SoA, or ECS, identify the current work and cost it would improve. Check the actual representation and memory layout in the target runtime rather than inferring them from collection names or syntax.

## Weigh future changes and performance boundaries

Change costs include implementation, review, and verification; the likelihood and impact of omissions; and the maintenance cost of added structure. Assess improvements that express current meaning precisely and detect violations by their likely misuse and cost. If modding is provided now, design its extension contract. If a feature is still speculative, keep the current contract clear and build extension mechanisms when a requirement to use that feature arises.

Choose simple values and transformations by their meaning and contracts. At design time, avoid obvious order-of-magnitude blunders across slow boundaries (network → disk → memory → CPU) when input scale is already known—such as per-item remote or disk round trips where simple batching fits (without breaking required per-item failure isolation, streaming, or transaction semantics), or accidental quadratic scans on large collections where an index or map is just as simple. Reserve invasive low-level optimizations (custom memory layouts, SoA/ECS, or startup-only static allocation) for measured bottlenecks or explicit zero-jitter, real-time, or no-runtime-allocation requirements. When adding complexity for performance, establish the current throughput, response-time, and memory requirements and the relevant costs; compare paths doing the same work with matching startup, I/O, and validation scope, and state measurement scope, inputs, versions, and variability. Choose the simpler representation when the benefit is small relative to the added complexity.

## Sources

- [Illustration: Python exhaustiveness checking](https://typing.python.org/en/latest/guides/unreachable.html)
- [Martin Fowler: Yagni](https://martinfowler.com/bliki/Yagni.html): the distinction between the cost of implementing unused features or abstractions in advance and ease of change.
- [Richard Fabian: Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/node2.html): choosing representations based on actual data, transformations, and working conditions.
- [John Ousterhout: Modular Design](https://web.stanford.edu/~ouster/cgi-bin/cs190-spring16/lecture.php?topic=modularDesign): the knowledge required by an interface, information hiding, and dependencies.
- [Mark Seemann: Referential transparency fits in your head](https://blog.ploeh.dk/2021/07/28/referential-transparency-fits-in-your-head/): a book excerpt on completed results and the tracking cost of effects.
- [Mark Seemann: Unit testing private helper methods](https://blog.ploeh.dk/2021/09/13/unit-testing-private-helper-methods/): extracting an internal operation while retaining tests through its public consumer.
- [TigerStyle](https://tigerstyle.dev/): safety-driven clarity, return dimensionality, check-to-use locality, explicit bounds, and slow-boundary resource sketches.
- [Alex Kladov (matklad): Push Ifs Up and Fors Down](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html): centralizing control flow above pure and batched leaf operations.
