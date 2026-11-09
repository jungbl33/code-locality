---
name: code-locality
description: Structure new code and refactor existing code to reduce reading and state-tracking effort. Use when choosing comments, regions, variables, functions, objects, or file boundaries.
license: BlueOak-1.0.0
---

# Code Locality

Choose the structure that reduces reading, state-tracking, and change effort while preserving required contracts. Use a classless procedure in one source file, organized around one main function, as the default starting arrangement. Introduce functions, objects, or separate files from the initial design, and retain existing boundaries, when their information hiding, state ownership, or contracts provide a net benefit. Keep calculations, state changes, and execution order that must be understood together close together.

Apply these criteria in the target language and its required calling and ownership conventions. Examples illustrate structural choices; use the language's own constructs for the same roles.

## Decide what to change

Read the target code and its consumers. Find meaning the reader must repeatedly infer, conditions and state relationships they must remember, and definitions they must visit. Compare the current arrangement with keeping related steps together or introducing a boundary. Choose the arrangement that reduces reading, tracking, and change effort. Preserve code whose meaning and flow are already clear.

Review size, branching, and state relationships to find what must be tracked together. Treat diagnostic counts as prompts for that judgment. Hiding state in a container or adding forwarding functions can lower a score while preserving the burden. Include the shared workspace created by keeping code together as well as the navigation and contracts introduced by splitting it. Decide from current code and consumers; a useful boundary needs no prior incident history or multiple consumers.

Read the relevant reference under these conditions:

- When the choice between comments, variables, inlining, and extraction is unclear, read the [decision examples](references/examples.md) and compare their inputs and consumers with the current code.
- When considering types, interfaces, object boundaries, policies for each kind, data representation, or a change motivated by performance, read [contracts and data costs](references/contracts-and-data.md) and inspect the affected contracts and processing paths.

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

Create and consume a region's temporary values near their first use within it. Let values needed outside continue as the task's results. Distinguish names that would otherwise represent different units, directions, or points in time. Assess updates across branches, previous and current values, aliases, partial initialization, and conditions that must hold together, rather than counting accessible variables.

Preserve evaluation timing, count, order, and short-circuiting when inlining, extracting, or rearranging code. Inspect name scope, last use, and object or resource lifetime separately. A region creates no variable scope, and returned values, aliases, or callbacks can retain objects after a function returns. Use the language's or library's resource management facilities to handle acquisition, partial initialization, body failures, and cleanup failures.

## Make functions hide useful complexity

Extract when a caller can use a complete operation without reconstructing its implementation decisions or coordinating intermediate steps, and that reduction outweighs navigation and interface costs. Identify the knowledge the caller can stop tracking. Include inputs, results, failures, state changes, aliases, captures, and required call order in the contract. Useful benefits include:

- **Information hiding.** A calculation or operation produces a completed result. A single-use pure function can provide this benefit without a separate direct test. Keep external effects and mutable dependencies explicit.
- **Direct verification.** Concrete error or boundary cases need to be supplied directly to this unit, and verification through the outer procedure makes setup or failure diagnosis costly. Distinguish a current verification need from an existing test's direct call.
- **Checkable contracts.** The boundary catches incompatible connections, invalid states, or omitted changes beyond the procedure's existing annotations and checks. Adopt it even for one use when the guarantee costs little to write, read, and maintain.
- **Rules that must change together.** The amount, distribution, and change frequency of repeated rules create a substantial risk or burden of missed updates. Compare centralized maintenance with checking nearby repetitions directly.
- **State isolation.** Surrounding code still tracks intermediate state and invariants after local placement, names, and regions. Contain those relationships behind clear inputs, completed results, and intended state changes. Count state transfer and definition lookup among the costs.

Extract only the scope that provides the benefit. Use regions for sections that gain only a name and grouping. If a helper receives every intermediate value or a generic state dictionary, count the state its caller still tracks. To share one decision rule, extract the decision and keep surrounding processing order at each use site.

Assess external information hiding and internal state coupling separately. A small signature can conceal shared state and required call ordering. Read [contracts and data costs](references/contracts-and-data.md) when those relationships determine the boundary. Build future features and extension mechanisms when there is a requirement to use them.

Give each extracted function either an understandable complete contract or an obvious supporting role in its owning operation. Group related supporting definitions in regions named for the work they support, near the principal operation. A group region should expose a relationship across definitions rather than repeat one function's name and range. Include helpers in the file-boundary assessment below.

Implement APIs that require callables, such as event callbacks and sort keys, with functions that meet their calling contracts. Choose nesting separately from the need for a callable. Compare captures, mutation, lifetime, and deferred loading with explicit inputs or a state owner. Keep definitions and registrations close enough to read their contracts together. Arrange classes, functions, and methods so their existence and roles are easy to scan.

## Give objects and files a role

Choose objects to protect valid construction, invariants, permitted state transitions, resource ownership, or an actual object protocol. Compare them with values and procedures; adopt a boundary that strengthens a contract at small cost even with one implementation or consumer. Distinguish collecting fields from restricting changes, and inspect the guarantees across construction paths, nested data, aliases, and lifetime.

Split files when a cohesive body of knowledge can be read and changed through a limited contract, and that focused workspace is worth the navigation, initialization, and dependency costs. Independent distribution, loading, builds, or an external module contract can also establish a file's role.

For each candidate split, identify the knowledge it owns, its completed inputs and results, and the permitted dependency direction. Keep intermediate state and decisions that must be maintained together with their owner. Sharing a public data contract or running sequentially does not require sharing a file. If a split exposes unfinished state or creates circular dependencies, revise the boundary and compare the remaining benefits of co-location.

Place supporting functions with the operation whose knowledge they use. Give them a separate file when they form an independently useful unit behind a limited contract; otherwise keep their useful region groups with that owner. Keep shared types and policies at the boundary that defines and maintains them, and avoid collecting unrelated helpers merely because they are reusable or small.

## Invert conditions

Apply an early exit when it exposes the important path and reduces the conditions a reader must remember through a long block. Compare the original flow with the cost of understanding the inverted condition, comparing equivalent branches, and tracking exit points. Preserve common follow-up work, state updates, resource cleanup, and the effects of `break` and `continue`. Retain the original branching structure when inversion would duplicate or skip follow-up work.

## Finish the change

Preserve behavior and contracts beyond the requested changes, including evaluation timing, count, order, short-circuiting, and resource cleanup. Adapt affected internal calls and tests within the requested scope while retaining regression inputs, expected results, and failure invariants. Preserve interfaces required by external consumers and frameworks. Where equivalence is uncertain, check inputs or execution paths that expose the difference.

Choose checks from the change's effects. Compare comments with their targets, and check affected behavior when changing executable documentation, tool directives, or code. Use the project's relevant existing checks. Check internal operations through public calls when those calls exercise the required behavior; use a direct boundary when it materially improves verification.

Reread the changed section to assess whether meaning, state, and definitions require less tracking. Check added contracts with relevant misuse or omissions. Finish when the change works at its use sites and affected checks pass. Report consequential choices and the actual verification scope, including checks that could not run.
