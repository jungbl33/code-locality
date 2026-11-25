# Execution boundaries

Read this when choosing boundaries for lazy results, callbacks, work that continues after a call, externally driven loops/queues/retries/recursion, or changes to resource ownership and failure handling.

## Establish what has finished

Identify what the caller receives before treating extraction as a completed operation:

| Returned form | Contract the caller still needs |
| --- | --- |
| Completed value | Promised production and validation are finished. Check ownership of borrowed or nested data separately. |
| Lazy producer | Evaluation, errors, and resource use can occur during consumption. Define early abandonment and repeated consumption. |
| Work handle or registration | Work continues beyond this call. Identify who observes failure and ends the work or registration. |

When the caller needs finished data, finish the work promised by that result before returning it. When it needs deferred work, expose that work and its owner through the contract.

For example, an exporter opens a file in a cleanup scope and returns a lazy row iterator over it. The scope closes the file before consumption. If the caller needs the whole small result, consume the rows inside that scope and return the completed collection. If streaming is required, put acquisition, consumption, and cleanup within the producer's lifetime and define what happens when the consumer stops early. Moving the same iterator into another helper leaves the lifetime problem intact.

## Keep execution within its owner

Choose definition visibility, captured state, and execution lifetime separately. A local function narrows where its name can be used. Its captures and registrations can still retain state after the surrounding call ends.

Inspect when the accepting API invokes a callback, including immediate invocation and reentry into the owner. Establish the state needed by that invocation before giving the API control. For deferred callbacks, identify whether they need current state or a snapshot, what keeps that state alive, and who removes the registration.

For example, a save callback captures a mutable document. Saving the version selected at registration needs stable contents for that version; saving the latest document needs access to current contents. A captured reference does not freeze the selected version. Choose the required contents and capture only the data or owner needed to obtain them.

Use the existing language or library cleanup scope for resources used entirely within one operation. Tie cleanup to acquisition, including partial acquisition and failures in the body or cleanup. For work that outlives the call, choose a producer, task scope, or explicit owner that covers its actual lifetime. An owner can be useful with one consumer when it contains obligations the caller would otherwise coordinate.

Keep a sequential procedure when it meets the execution requirement. Starting concurrent work adds obligations to join it, observe its failures, and handle cancellation. End those obligations in the owning scope or make their transfer explicit in the operation's contract. Inspect shared state at suspension and reentry points; nearby source code alone does not make updates indivisible.

## Bound externally driven loops, queues, and recursion

Put an explicit upper bound on every loop, queue, retry policy, or recursion whose termination or growth is controlled by external events, remote responses or pagination, retries, convergence, or untrusted input (switching to a bounded iterative stack when untrusted input controls nesting). Define what happens when the limit is hit—typically returning an operating error or applying backpressure or rejection, never silently breaking or dropping data unless the contract explicitly permits lossy behavior. Leave unbounded iteration only for intentionally non-terminating event loops, and make that intent explicit.

## Distinguish failure from absence of effects

Determine whether a failed operation leaves state unchanged, leaves known partial effects, or has an unknown outcome. Use that distinction when choosing its result, retry, and recovery boundaries.

A timeout or cancellation request does not establish that an external write was undone. If a remote append commits before its acknowledgment is lost, repeating the append can duplicate the record. Choose repetition from the operation's effect contract and available confirmation or deduplication mechanism.

When several changes must form one valid state, keep that unit explicit through validation followed by a protected commit or the existing transaction facility. Sequential calls alone do not provide atomicity. For effects outside that unit, identify the remaining outcome and who must reconcile it before promising rollback or safe retry.
