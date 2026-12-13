# Consequential boundaries

Read **only** for concerns involving money, persisted or shared user data, secrets/auth, concurrent writers, deferred or streaming lifetimes, untrusted scale, or irreversible external effects. Never apply multi-writer locking, stale-write protocols, or strict schema machinery to sequential, single-user, cheaply rerunnable code—first ask whether the mechanism creating the hazard should exist.

Anchor reviews on **unresolved guarantees**: what was validated, what has finished, what committed, what stays unknown, who owns cleanup, and whether retry is safe.

## 1. Trust boundaries, construction, and exhaustiveness

- **Parse once at the trust boundary.** Convert untrusted input (network, CLI, files, env, untrusted storage) into valid domain values at entry rather than shotgun-checking downstream. Skip 1:1 CRUD DTOs when wire and domain shapes agree; separate wire schemas once nullability or external quirks pollute domain invariants.
- **Verify the guarantee a type claims:**
  - *Distinct IDs / units:* bare aliases or casts erase safety; use distinct types where swaps corrupt state.
  - *Validating constructors / value types:* confirm every constructor, deserializer, and mutation preserves the invariant.
  - *Read-only views vs. snapshots:* a view can still mutate through another alias; snapshot when point-in-time stability matters.
  - *Stateful owners:* expose permitted transitions, not per-field setters.
- **Exhaustive finite kinds.** Use finite types with exhaustiveness checks (`assert_never`, total `match`) so new kinds surface omitted policies; avoid catch-all defaults unless intended. For open plugin sets, validate required policies at registration.
- **Explicit startup wiring (Pure DI).** Parse startup config once—fail fast on missing secrets, targets, or bounds rather than installing unsafe defaults. Wire dependencies at the composition root; confine framework DI/UI context to boundary adapters, and keep pure observational diagnostics out of pure calculations.
- **Enforce where invariants break.** Use types/constructors for immutable invariants; enforce external or concurrent conditions (balance, availability, permissions, file state) atomically with the action. On corruption-sensitive internal paths (storage, ledgers, consensus), use always-on integrity checks—never debug-stripped `assert`—paired across serialization boundaries.

## 2. Finished work, deferred lifetimes, and callbacks

| Returned form | Unresolved obligation |
| --- | --- |
| Completed value | Work and validation are done; check ownership of borrowed/nested data. |
| Lazy producer / iterator | Work, errors, and resource use occur during consumption; define early abandonment and repeat reads. |
| Work handle / registration | Execution outlives the call; name who observes failure and cancels or unregisters. |

- **Never return a lazy stream from a closing scope.** Materialize small results before closing, or tie acquisition, consumption, and cleanup to the producer's lifetime.
- **Inspect callback timing and captures.** Establish invariants before calling out (callbacks may fire synchronously or reenter). Decide whether deferred callbacks need live state or a snapshot, what keeps it alive, and who unregisters it.

## 3. Structured concurrency, locks, and suspension points

- **Stay sequential until concurrency earns its cost.** Bind child lifetimes to a lexical scope (`asyncio.TaskGroup`, Trio nursery, Go `errgroup`, Rust scoped threads, Swift `TaskGroup`) so joining, error propagation, and cancellation finish before exit.
- **Beware bare `Promise.all` in JS/TS.** It rejects on the first failure while siblings keep running against closing resources; pair a shared `AbortController` with settling all siblings (`Promise.allSettled` / `finally` await) before cleanup. Submit genuinely long-lived work to an explicit application-lifetime owner with backpressure, failure observation, and clean drain—never fire-and-forget orphans.
- **Keep locks local and I/O-free.** Prefer snapshots, message passing, or single-owner serialization. Encapsulate lock + state with a fixed lock order, releasing before external I/O, `await`, or callbacks (unless serializing one physical I/O resource is the invariant).
- **Assume state tears across `await` / yield.** Adjacent lines are not atomic across suspension points. Record an explicit reservation atomically before suspending with cleanup on cancel/failure, or commit atomically after the suspended call succeeds.

## 4. Atomicity, retries, bounds, and failure ownership

- **Timeout ≠ absence of effect.** A timeout, disconnect, or cancel never proves a remote write did not commit. For non-idempotent external calls (charges, allocations), persist an idempotency key and `Pending` state *before* calling out, pass the key, record `Unknown` on timeout, and reconcile—never blindly retry.
- **Make multi-step writes atomic and stale-write safe.** For single-owner state, use atomic whole-state replacement (temp + `fsync` + rename, or one DB transaction) with stale-write protection (conditional update / `If-Match` / monotonic revision / serialization). For independent concurrent writers, use CAS or deduplicated deltas and handle non-commutative ordering.
- **Bound externally driven loops, queues, retries, and recursion.** Define an explicit upper bound and limit-exceeded policy (error, backpressure, rejection)—never silently drop data unless contracted.
- **Keep ordered/fallible workflows direct.** Call downstream steps directly so order, transactions, and errors stay visible; reserve in-process event buses for isolated observation/plugin fan-out, and durable queues/outboxes for true async decoupling.
- **Scope catches tightly and log once.** Catch only expected operating errors for the minimal operation so programmer bugs fail fast. Attach domain context while preserving cause (never secrets), and log once at the handling, translation, or top-level isolation boundary.
- **Respect slow boundaries.** Avoid per-item network/disk round trips where batching preserves failure/transaction semantics; leave invasive layout optimizations (SoA, custom allocators) to measured bottlenecks.

## Sources

Ousterhout (*A Philosophy of Software Design*), Alexis King ([*Parse, don't validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)), Gary Bernhardt ([*Boundaries*](https://www.destroyallsoftware.com/talks/boundaries)), Nathaniel J. Smith ([*Notes on structured concurrency*](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/)), [*TigerStyle*](https://tigerstyle.dev/), RFC 9110 §9.2.2/§9.3.4/§13.1.1, Mark Seemann ([*Pure DI*](https://blog.ploeh.dk/2014/06/10/pure-di/)), tef ([*Write code that is easy to delete*](https://programmingisterrible.com/post/139222674273/write-code-that-is-easy-to-delete-not-easy-to-extend)).
