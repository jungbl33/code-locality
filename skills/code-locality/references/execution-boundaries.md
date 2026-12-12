# Execution boundaries

Read this when handling lazy or deferred work, callbacks, resource cleanup scopes and explicit lifecycle owners, structured concurrency, locks, cancellation safety across `await`/yield, externally driven loops/queues/retries/recursion, indirect event dispatch, or partial-effect, timeout, error, atomicity, and logging boundaries.

## Establish what has finished

Identify what the caller receives before treating extraction as a completed operation:

| Returned form | Contract the caller still needs |
| --- | --- |
| Completed value | Promised production and validation are finished. Check ownership of borrowed or nested data separately. |
| Lazy producer | Evaluation, errors, and resource use can occur during consumption. Define early abandonment and repeated consumption. |
| Work handle or registration | Work continues beyond this call. Identify who observes failure and ends the work or registration. |

When the caller needs finished data, complete the promised work before returning it. When it needs deferred work, expose that work and its owner explicitly through the contract.

For example, opening a file inside a cleanup scope and returning a lazy row iterator closes the file before consumption. For small complete results, consume the rows inside the scope and return the finished collection; for streaming, tie acquisition, consumption, and cleanup to the producer's lifetime and define early abandonment. Moving the same iterator into a helper leaves the lifetime bug intact.

## Keep execution within its owner

Separate definition visibility, captured state, and execution lifetime. A nested function narrows where its name is visible, yet its captures and registrations can still retain state after the outer call returns.

Inspect when the accepting API invokes a callback—including immediate invocation and reentry into the owner—and establish required state before handing over control. For deferred callbacks, decide whether they need live state or a snapshot, what keeps that state alive, and who removes the registration. For example, a save callback capturing a mutable document does not freeze the document selected at registration; pass or capture an immutable snapshot when the earlier version is required.

Use the language or library cleanup scope for resources bounded by one operation, tying cleanup to acquisition across partial setup and cleanup failures. For work that outlives the call, establish an explicit owner (producer, task scope, or lifecycle handle) that covers its true lifetime—even for one consumer when it contains obligations callers would otherwise coordinate.

## Keep concurrency structured and locks local

Stay sequential whenever sequential execution meets the requirement. When concurrency is needed, bind child task lifetimes to the lexical scope that spawned them (such as Python `asyncio.TaskGroup`, Trio nursery, Go `errgroup`, Swift `TaskGroup`, or Rust scoped threads) so joining, error propagation, and cancellation finish before the scope exits. In JS/TS, do not mistake bare `Promise.all` for a structured scope—it rejects on the first failure while leaving sibling promises running unjoined and uncancelled; pair a shared `AbortController` with settling all sibling promises (e.g., `Promise.allSettled` or awaiting siblings in `finally`) before closing scope-owned resources. Never spawn fire-and-forget orphan tasks (`create_task`, detached goroutines, unawaited promises) that outlive their caller, drop exceptions, or touch closed resources; submit genuinely long-lived background work to an explicit application-lifetime owner (bounded worker pool or supervisor) that enforces backpressure, observes failures, and drains cleanly on shutdown.

Prefer immutable snapshots, message passing, or single-owner serialization over shared mutable state with caller-managed locks. When a lock is necessary, encapsulate the lock and protected state inside one owner with a fixed lock order so callers never memorize locking rules. Keep critical sections short and memory-only: copy snapshots or update in-memory state under the lock, and run external I/O, slow blocking calls, `await` points, or external callbacks after releasing it to avoid stalls and reentrant deadlocks (except when serialized access to one I/O resource such as a WAL or serial device is itself the invariant—using an async lock in async runtimes, a mutex in synchronous code, or a dedicated serial queue/actor with a timeout).

Inspect shared state across `await` or yield suspension points, microtask hops, and reentry; adjacent lines are not atomic across a suspension point. Never leave a half-mutated invariant open across a suspension where interleaving or task cancellation can skip recovery: either record a reservation/state transition atomically before suspending with explicit cleanup or compensation on failure/cancel, or commit atomically after the suspended call succeeds.

## Bound externally driven loops, queues, and recursion

Put an explicit upper bound on every loop, queue, retry policy, or recursion whose termination or growth is controlled by external events, remote responses/pagination, retries, convergence, or untrusted input (switching to a bounded iterative stack when untrusted input controls nesting). Define the limit-exceeded policy explicitly—typically returning an operating error, applying backpressure, or rejecting work, never silently breaking or dropping data unless lossy behavior is part of the contract. Leave iteration unbounded only for intentionally non-terminating event loops, and make that intent explicit.

## Distinguish failure from absence of effects

Identify whether a failed operation leaves state unchanged, leaves known partial effects, or leaves an unknown outcome, and design its result, retry, and recovery boundaries around that distinction. A timeout or cancellation never proves an external write did not commit; repeating a remote append after a lost acknowledgment can duplicate records unless the contract provides confirmation or deduplication.

When several changes must form one valid state, keep that unit explicit via validation followed by a protected commit or transaction—sequential calls alone are never atomic. When one owner holds the target state, prefer replacing the whole state atomically (such as temp-file + `fsync` + rename or a single transaction) paired with stale-write protection (monotonic revision/ETag or in-flight serialization) so retries cannot leave partial writes or overwrite a newer state; when multiple concurrent writers contribute independently, use conditional updates (compare-and-swap / `If-Match`) or deduplicated deltas/events (still handling ordering when updates are not commutative). For effects outside that unit, identify the remaining state and reconciliation owner before promising rollback or safe retry.

**Keep indirect dispatch out of ordered or fallible workflows.** Inside one process and failure/ordering unit, call downstream steps directly so execution order, transaction scope, and error propagation stay visible. Reserve in-process event buses or pub-sub for open plugin/UI hooks or observation-only fan-out whose failures are genuinely isolated from the main flow (no reentrant domain mutation, order-independent), and use explicit durable queues, outboxes, or brokers when asynchronous decoupling is genuinely required (specifying delivery and deduplication contracts).

**Scope catches tightly, preserve failure context, and log once.** Narrow `try`/`catch` blocks to the minimal failing operation and the concrete operating errors the handler can address so programmer bugs never get misclassified as operating errors; reserve catch-all handlers for top-level isolation boundaries or cleanup/rollback-then-rethrow blocks. When an error crosses an abstraction boundary (I/O → domain, parsing → config), attach identifying domain context (resource, ID, stage) while preserving the underlying cause chain—never leaking secrets or sensitive payloads, avoiding redundant re-wrapping inside the same layer, and exposing only safe contract error codes across untrusted external responses. Follow *handle or propagate, not both*: log once at the boundary that handles, absorbs/recovers, or translates the failure (plus top-level background workers or FFI/protocol boundaries where cause details would otherwise be lost), never at every intermediate layer.

## Sources

- [Nathaniel J. Smith: Notes on structured concurrency](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/): binding concurrent lifetimes, errors, and cancellation to lexical scopes.
- [Carson Gross: Locality of Behaviour (LoB)](https://htmx.org/essays/locality-of-behaviour/): keeping invocation visible at the use site while hiding deep implementation.
- [Alex Kladov (matklad): Push Ifs Up and Fors Down](https://matklad.github.io/2023/11/15/push-ifs-up-and-fors-down.html): centralizing control flow above pure and batched leaf operations.
- [RFC 9110 §9.2.2, §9.3.4, §13.1.1: Idempotent Methods, PUT, and If-Match](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2): retry idempotence, whole-state replacement, and conditional-update lost-update protection.
