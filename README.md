# Code Locality

An agent skill for keeping related calculations, state changes, and execution order close together, and choosing boundaries that reduce what a reader must track.

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. A classless procedure in one source file, organized around one main function, is the default starting arrangement. Choose useful functions, objects, and file boundaries from the initial design, and retain existing boundaries, when their benefits outweigh their costs. The skill compares information hiding, contracts, state ownership, verification, and focused changes with navigation and coordination costs.

## Use

Copy [skills/code-locality](skills/code-locality/SKILL.md) into a skill directory supported by your agent. Keep its references and license together. Where explicit skill invocation is supported, use `$code-locality` and identify the code or feature to work on.

Example requests:

> Use $code-locality to reduce the reading and state-tracking effort in this module. Preserve its behavior and public contracts.

> Use $code-locality while implementing this feature. Keep the main flow clear and choose boundaries for the knowledge or state they contain.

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

Keep intent, reasons, and constraints in ordinary comments before the relevant code. Leave code whose meaning is already clear as it is. Region folding depends on the editor and language tooling; check the notation and nesting in the tool you use.

A function should let its caller work through a complete contract or make its supporting role clear. Assess its effective inputs and effects, including captures, aliases, and required call order. Choose objects for valid construction, permitted state transitions, resource ownership, or an actual object protocol. Split files when a body of knowledge provides a useful workspace through a limited contract and dependency direction.

## Included guidance

| Resource | Use it for |
| --- | --- |
| [Skill entrypoint](skills/code-locality/SKILL.md) | Comments, variables, control flow, and function, object, and file boundaries. |
| [Decision examples](skills/code-locality/references/examples.md) | Cases where keeping code together or introducing a boundary can each be the better choice. |
| [Contracts and data costs](skills/code-locality/references/contracts-and-data.md) | Checkable guarantees, policy omissions, data processing units, extension requirements, and performance costs. |
| [Execution boundaries](skills/code-locality/references/execution-boundaries.md) | Deferred results, captured state, resource ownership, completion, and effects left after failure. |

Restructuring preserves behavior and contracts beyond the requested changes, including evaluation order, short-circuiting, and resource cleanup. Choose data representations for actual consumers and processing units. Add performance complexity when current requirements and relevant costs justify it.

## License

[Blue Oak Model License 1.0.0](LICENSE.md), SPDX identifier `BlueOak-1.0.0`.
