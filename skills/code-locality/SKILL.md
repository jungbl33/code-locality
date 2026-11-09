---
name: code-locality
description: Structure new code and refactor existing code to reduce reading and state-tracking effort. Use when choosing comments, regions, variables, functions, objects, or file boundaries.
license: BlueOak-1.0.0
---

# Code Locality

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. Use a classless procedure in one source file, organized around one main function, as the default starting arrangement. Introduce functions, objects, or separate files from the initial design, and retain existing boundaries, when their information hiding, state ownership, or contracts provide a net benefit. Keep calculations, state changes, and execution order that must be understood together close together.

Apply these criteria in the target language and its required calling and ownership conventions. Examples illustrate structural choices; use the language's own constructs for the same roles.

## Decide what to change

Read the target code and its consumers. Identify the meaning, state relationships, or implementation knowledge the reader must track. Compare the current arrangement with the smallest change that relieves that burden, including the navigation, state transfer, and coordination it adds. Preserve code whose meaning and flow are already clear.

Review concentrated state and branching, including shared fields and captures. Use diagnostic counts to locate relationships worth inspecting; moving state into a container or adding forwarding calls can change a score without reducing those relationships. Decide from present requirements and consumers. A useful boundary can earn its place before an incident or a second consumer exists.

Read the relevant reference under these conditions:

- When a naming, grouping, or extraction choice is unclear, consult the matching [decision example](references/examples.md) and compare its inputs and consumers with the current code.
- When considering types, interfaces, object boundaries, policies for each kind, data representation, or a change motivated by performance, read [contracts and data costs](references/contracts-and-data.md) and inspect the affected contracts and processing paths.
- When work is deferred or concurrent, or when changing callback state, resource ownership, or failure/retry boundaries, read [execution boundaries](references/execution-boundaries.md). Trace when work finishes, who retains it, and what effects remain after failure.

Respect the user's scope and required interfaces. Ask when missing domain meaning or scope would change the result.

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

Name an expression when the reader would otherwise repeatedly infer its meaning. Let clear names and structure speak for themselves. Explanation, contract, and work comments can share a standalone-line format, so assess their content and target together.

Place a region where dependencies and execution order form one task and the boundary or folding helps understanding. Nest regions by the same criteria when expanding a parent reveals useful subtasks. Remove markers that repeat a function, control statement, or clear assignment over the same range. Retain subdivisions that expose distinct work.

Check that both markers belong to the intended task and scope. When folding matters to the task, confirm marker syntax and nested fold ranges in the target editor.

## Follow values and state

Choose an expression in place with an end-of-line naming comment when seeing the expression and its use together is clearer and a separate value has no tracking role. Introduce a variable for reuse, inspection, preserving a result from a particular time, or clearer reading of later flow through its name. Both comments and variables provide names; compare the value's role and the cost of tracking its declaration and uses.

Create and consume temporary values near their first use in the owning task. Pass on values needed by later work as results. Distinguish different units, directions, and points in time. A reference to mutable data preserves its identity; use a snapshot when the consumer needs its earlier contents.

Preserve evaluation timing, count, order, and short-circuiting when rearranging code. Use a local block where the language supports one if only name visibility needs restricting. Compare function extraction when it also hides implementation or intermediate state. Inspect name scope, aliases, and actual lifetime separately; regions only mark tasks, and returned values or callbacks can retain objects beyond a call.

## Make functions hide useful complexity

Extract when a caller can use an operation through its contract and skip implementation decisions or intermediate state. Count inputs, results, failures, state changes, aliases, captures, and required call order in that contract. Useful benefits include:

- **Information hiding.** A completed result lets the caller forget the calculation. A single-use pure function can provide this benefit without a separate direct test.
- **Direct verification.** Concrete error or boundary cases need to be supplied directly to this unit, and verification through the outer procedure makes setup or failure diagnosis costly. Distinguish a current verification need from an existing test's direct call.
- **Checkable contracts.** The boundary catches incompatible connections, invalid states, or omitted changes beyond existing annotations and checks. A low-cost guarantee can justify one use.
- **Rules that must change together.** The amount, distribution, and change frequency of repeated rules create a substantial risk or burden of missed updates. Compare centralized maintenance with checking nearby repetitions directly.
- **State isolation.** A boundary contains intermediate state and invariants that local placement, names, and regions leave exposed. Its consumers receive the results and permitted changes they need.

Extract only the scope that provides the benefit. Use regions when a section gains a name and grouping. If a helper receives every intermediate value or a generic state container, count the state its caller still coordinates. To share a decision rule, extract that decision and keep surrounding processing order at each use site.

Give each extracted function an understandable contract or an obvious supporting role. Keep supporting definitions near their principal operation and group them in regions named for that work. Include these helpers in the file-boundary assessment.

Provide a callable when an API requires one. Choose its definition's visibility, captured environment, and execution contract separately. Prefer an existing callable that already fits. Keep definitions and registrations close enough to read their contracts together, and arrange functions and types so their existence and roles are easy to scan.

## Give objects and files a role

Choose objects to protect valid construction, invariants, permitted transitions, resource ownership, or an actual object protocol. Inspect their construction and mutation paths for the guarantee the current consumer needs.

Split files when a cohesive body of knowledge can be read and changed through a limited contract, and that focused workspace is worth the navigation, initialization, and dependency costs. Independent distribution, loading, builds, or an external module contract can also establish a file's role.

For each split, identify its knowledge, inputs and results, and permitted dependency direction. Keep intermediate state and decisions maintained together with their owner. Sequential work or a shared public data contract can span files. Revise boundaries that expose unfinished state or create circular dependencies.

Place supporting functions with their knowledge owner. Give a group its own file when it supplies an independently useful contract; otherwise keep it with that owner. Place shared types and policies with the boundary that defines and maintains them.

## Invert conditions

Apply an early exit when it exposes the important path and reduces the conditions a reader must remember through a long block. Compare the original flow with the cost of understanding the inverted condition, comparing equivalent branches, and tracking exit points. Preserve common follow-up work, state updates, resource cleanup, and the effects of `break` and `continue`. Retain the original branching structure when inversion would duplicate or skip follow-up work.

## Finish the change

Preserve behavior and contracts beyond the requested changes. Adapt affected internal calls and tests within scope while retaining regression inputs, expected results, and failure invariants. Preserve interfaces required by external consumers and frameworks. Where equivalence is uncertain, check inputs or paths that expose the difference.

Choose checks from the change's effects. Compare comments with their targets; check affected behavior for executable documentation, tool directives, or code. Use relevant existing project checks. Exercise internal operations through public calls when they cover the required behavior, or choose a direct boundary when it materially improves verification.

Reread the changed section for meaning, state tracking, and definition lookup. Check added contracts with relevant misuse or omissions. Finish when the change works at its use sites and affected checks pass. Report consequential choices and the actual verification scope, including checks that could not run.
