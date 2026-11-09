# The Cost of Contracts and Data

Read this when changing types, objects, interfaces, or data representations. Choose boundaries by comparing the guarantees gained along the affected construction, mutation, and consumption paths with the costs of reading, changing, and running the code.

## Meaning and Missed Updates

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

## Guarantees Provided by Boundaries

Comments and interface documentation explain meaning and responsibility. Checkable contracts constrain required values, allowed types, usage, and other properties. A data type or object used only once can still be useful if it catches real errors at little cost. Examine the following distinctions.

Information hiding is a separate benefit from static error detection. A caller can forget a pure calculation once it has the result, while hidden mutations and required call ordering remain part of the effective interface. Identify both the implementation knowledge removed from the caller and the effects it must still understand. A deep external interface can coexist with costly internal state coupling; review both levels before retaining or replacing an implementation.

For example, a small value object that checks its start and end bounds during construction and restricts later changes to those values can maintain a valid-range contract even with a single use site. Look beyond the object's name: check whether invalid construction and mutation are actually rejected, and consider the cost of writing and using it.

- Documentation that initialization is complete versus a construction or input contract that passes only completed results.
- State collected in object fields versus ownership that maintains relationships through permitted operations.
- Preventing changes to outer fields versus restricting mutation of nested data and aliases.
- Failures handled inside an operation versus failures that callers must handle, including those propagated by its callees.
- A method named `close()` versus actual lifetime handling that attempts the remaining cleanup even after partial acquisition, a failure in the body, or a cleanup failure.
- A typed callback versus whether the external API accepting it provides types that can check compatibility at the connection point.

If you add a name such as `ValidatedRequest` or a type assertion, verify that the construction path actually validates the value and whether other paths can bypass validation. Separately examine misuse caught by static analysis and the runtime validation needed for domain-policy correctness, external inputs, and execution order.

Produce completed results before publishing them to consumers. For example, a request builder can publish a complete message whose contents cannot later change through the builder's working buffers. Compare a one-time immutable result with ongoing alias restrictions and copying costs. Inspect nested values and shared inputs separately; making the result's outer fields immutable does not freeze everything they reference.

Choose boundaries around the unit that must be processed or validated together. Preserve contracts for data that requires batch reads or bulk changes. Keep concrete parameter and result types when they suffice. Introduce structural interfaces or abstract contracts when actual consumers require compatibility or substitution.

## Data Shape and Processing Units

Choose representations based on actual input size and distribution, read order and frequency, the units processed together, and required lifetimes. Do not judge whether a design is data-oriented by its class count or use of maps.

- Assess derived data built once and queried repeatedly, such as adjacency lists and capacity tables, by its construction and update responsibilities and its lookup benefits. Also check consistency when the source changes.
- For rules that must validate several items together, such as capacity constraints on simultaneous moves, preserve the batch-wide unit of success, failure, and application. Do not let per-item object boundaries hide that relationship.
- A representation that removes entity IDs unnecessary for search from state keys and restores them in the result can change the algorithm's workload. Do not treat identical states as different merely to preserve object identity.
- When passing completed results or histories between consumers, define the required read access and mutation permissions. Compare this with the cost of copying data at every use or exposing the entire mutable owner.
- Input records, transformation working data, completed results, and display caches can require different lifetimes and update frequencies. Consider both the cost of precomputing or storing everything and the cost of converting it when needed.

An event log organized by entity and a report organized by time can need different access patterns. When consumers differ in their lookup direction or frequency, compare conversion and storage costs at the current scale to choose a representation for queries. When proposing a full transpose, an array representation, integer IDs, SoA, or ECS, identify the current work and cost it would improve. Check the actual representation and memory layout in the target runtime rather than inferring them from collection names or syntax.

## Preparing for the Future and Premature Optimization

Change costs include implementation, review, and verification; the likelihood and impact of omissions; and the maintenance cost of added structure. Assess improvements that express current meaning precisely and detect violations by their likely misuse and cost. If modding is provided now, design its extension contract. If a feature is still speculative, keep the current contract clear and build extension mechanisms when a requirement to use that feature arises.

Choose simple values and transformations by their meaning and contracts. When adding complexity for performance, establish the current throughput, response-time, and memory requirements and the relevant costs. Compare paths that do the same work, with matching startup, I/O, and validation scope. State the measurement scope, inputs, versions, and variability, and limit conclusions to differences the measurements can distinguish. Choose the simpler representation when the benefit is small relative to the added complexity.

## Sources

- [Illustration: Python exhaustiveness checking](https://typing.python.org/en/latest/guides/unreachable.html)
- [Martin Fowler: Yagni](https://martinfowler.com/bliki/Yagni.html): the distinction between the cost of implementing unused features or abstractions in advance and ease of change.
- [Richard Fabian: Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/node2.html): choosing representations based on actual data, transformations, and working conditions.
- [John Ousterhout: Modular Design](https://web.stanford.edu/~ouster/cgi-bin/cs190-spring16/lecture.php?topic=modularDesign): the knowledge required by an interface, information hiding, and dependencies.
- [Mark Seemann: Referential transparency fits in your head](https://blog.ploeh.dk/2021/07/28/referential-transparency-fits-in-your-head/): a book excerpt on completed results and the tracking cost of effects.
- [Mark Seemann: Unit testing private helper methods](https://blog.ploeh.dk/2021/09/13/unit-testing-private-helper-methods/): extracting an internal operation while retaining tests through its public consumer.
