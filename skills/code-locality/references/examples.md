# Examples for judging locality, flow, and boundaries

Compare the premises, choices, and behavior to preserve in cases where the decision can go either way. The examples use Python notation to make the choices concrete. Apply the target language's evaluation, scope, and resource-lifetime semantics, and compare the examples' inputs and uses with the current code.

Index: (1) already-clear flow, (2) inline expression naming, (3) variable retention & short-circuiting, (4) regions & nested folding, (5) duplication vs. synchronized rules & targeted extraction, (6) inlining shallow helpers, (7) early exits, positive bounds & compound branches, (8) local placement vs. state isolation, (9) function, file & directory layout, (10) callables & adapters, (11) mutual-knowledge tangles & field leaks, (12) deep boundaries vs. temporal splits, multiplexers, error swallowing & scattered branching, (13) traceable control flow, decorators, bounded retries, ambient state & Pure DI, (14) boundary parsing, valid construction & explicit states, (15) test locality (DAMP) & behavioral assertions.

## 1. Leave an already visible flow as it is

In this example, `load`, `normalize`, and `save` are library APIs already in use.

```python
records = load()
normalized = normalize(records)
save(normalized)
```

Leave this as it is because each call already reveals its operation. `normalized` connects the result of one operation to the next and shows their order. Adding a region with the same meaning around each call, or compressing the code into one expression, does not make this flow easier to read.

If a constructor's entire body is wrapped in a region that repeats its documented purpose, remove the redundant marker. Also leave clear assignments such as `previous_layout, next_layout = ...` as they are. Mark useful subtasks by their own meaning and boundaries, as in example 4.

## 2. Keep the expression in place and add only its meaning

In this example, the only conditions for free shipping are meeting the amount threshold and domestic delivery. The contract specifies that `total` and `threshold` are built-in `int` values and `domestic` is a built-in `bool`.

```python
eligible = total >= threshold and domestic
if eligible:
    waive_shipping_fee()
```

If the variable does not preserve a value, has no other uses, and the condition is used only on the next line, prefer:

```python
if total >= threshold and domestic:  # Eligible for free shipping
    waive_shipping_fee()
```

The reader can see the concept and the actual condition in one place. There is no need to return to the declaration of `eligible` or track whether it changes. The meaning conveyed by the variable name remains in the comment.

By contrast, the name in the following expression is already sufficient.

```python
if order.cancelled:
    return
```

Keep this expression because `cancelled` already conveys whether the order is cancelled.

## 3. Preserve a variable's role in retaining a value

In this example, `stock.available` is an immutable quantity.

```python
available_before = stock.available
reserve(stock)
record_change(available_before, stock.available)
```

`available_before` preserves the state before reservation. Writing `stock.available` twice on the last line loses the earlier value. A comment cannot preserve a past value.

```python
token = issue_token()
send_to_client(token)
record_issued_token(token)
```

This variable passes along the same result of a single token issuance. Do not inline it into separate calls to `issue_token()` at the two uses.

Preserve short-circuit evaluation as well.

```python
if user is not None and user.active:  # Active user
    notify(user)
```

Extracting `user.active` into a variable that is always evaluated first changes the behavior when `user is None`. Do not add evaluation where a naming comment is sufficient.

## 4. Group an operation with its surrounding context

The following calculation produces the final amount, and the intermediate amounts are also needed by the receipt created immediately afterward. A `region` is useful here because it reveals the operation's boundaries. In this example, `calculate_discount` and `create_receipt` are existing external APIs.

```python
# region Calculate order amounts
subtotal = sum(item.price * item.quantity for item in items)
discount = calculate_discount(items)
total = subtotal + shipping_fee - discount
# endregion

receipt = create_receipt(subtotal, discount, shipping_fee, total)
```

Keep the calculation in place because the intermediate values are used nearby and the relationship between the calculation and receipt can be read in one place. Expose the name “Calculate order amounts” through the region. Creating a function would require readers to follow its definition and three return values to understand the same relationship, without any additional contract, verification, or isolation benefit at this use.

Also check the values read outside the region and the execution order. The following marker misdescribes the actual operation by grouping price calculation with order confirmation.

```python
# region Calculate price
order.total = calculate_total(order)
order.status = "confirmed"
# endregion
```

Move the state change outside the region, or revise the name and boundaries to match the actual operation.

### Reveal subtasks through nesting

Updating the display for a completed turn includes information for each drone and resource occupancy indicators. Resource occupancy includes updates for zones and links. Use nested regions so that these subdivisions are visible when the parent operation is expanded. The input is a snapshot of the completed turn, and the display objects belong to the existing display API.

```python
# region Update display for the completed turn
# region Show movement for each drone
for identity, position in positions.items():
    previous = previous_positions[identity]
    text = f"{previous} -> {position}" if previous != position else "Wait"
    movement_labels[identity].setText(text)
    movement_labels[identity].setToolTip(f"D{identity}: {text}")
# endregion

# region Show resource occupancy
# region Show zones
for name, label in zone_labels.items():
    count = occupancy.get(name, 0)
    capacity = zone_capacities[name]
    label.setText(f"{count}/{capacity}")
    label.setToolTip(f"{name}: {count}/{capacity}")
# endregion

# region Show links
for key, label in link_labels.items():
    used = departures.get(key, 0)
    capacity = link_capacities[key]
    label.setText(f"{used}/{capacity}")
    label.setToolTip(f"{key}: {used}/{capacity} departures")
# endregion
# endregion

turn_label.setText(f"{turn}/{total_turns}")
# endregion
```

Here, parent and child markers show operations at different levels. Choose nesting according to each marker's meaning and scope. When child regions are collapsed, the parent level should still read as a short outline rather than an unbroken wall of code; if one depth accumulates too many lines or sibling steps to scan at a glance, check whether distinct subtasks deserve their own level or whether hidden intermediate state warrants a function boundary. Do not wrap uniform flat tables or arbitrary line chunks just to satisfy a count.

## 5. Extract only the scope that actually needs a separate function boundary

### Distinguish repetition from synchronized rules

Suppose a condition repeats in two nearby paths in the same module, but it has not changed for a long time and both uses are easy to check together. The synchronization cost is small, so leave it at each use. Add end-of-line naming comments to conditions that need interpretation. Conditions that look the same but change for different reasons remain separate policies.

In another system, a refund policy is scattered across twelve paths in six modules and changes in all of them every week. All paths must apply the same policy, so a shared predicate reduces the burden of avoiding missed updates. The scale and frequency are the evidence for this example; compare them with the actual distribution and change burden of the current uses.

The administrator approval path uses it as follows:

```python
if not is_refundable(order, now):
    reject_refund()
```

The batch processing path uses the same decision rule.

```python
if is_refundable(order, now):
    enqueue_refund(order.id)
```

Extract only the shared predicate. Leave approval, rejection, and queueing procedures at their respective locations.

Nearby repetitions can also merit sharing. Suppose fixed viewport bounds and live drone placement calculate the same slot positions. Their counts intentionally differ, but offsets, orientation, and clearance must agree. Share that calculation with the count as an input, leaving bounds accumulation and sprite updates at their use sites. This gives one owner to the geometry rule and lets focused coordinate checks cover it. Different inputs do not make two implementations different policies.

Conversely, when a previously shared helper starts collecting caller-specific flags because its callers evolve for different reasons, do not pile on another flag or option bag. Re-inline and duplicate the diverging formatting or flow into separate policies, keeping only genuinely synchronized rules shared:

```python
# Wrong abstraction: a "DRY" helper accumulating divergent caller flags
def format_order_summary(
    order: Order,
    *,
    for_invoice: bool = False,
    include_internal_notes: bool = False,
) -> str:
    ...


# Better: separate diverging policies while sharing only the lockstep tax rule
def format_invoice_summary(order: Order) -> str:
    tax = calculate_vat(order)
    return f"Invoice #{order.id}: subtotal={order.subtotal}, vat={tax}"


def format_admin_summary(order: Order) -> str:
    tax = calculate_vat(order)
    return f"Order #{order.id} ({order.status}): vat={tax}, notes={order.internal_notes}"
```

### Extract a single-use unit when direct testing removes setup cost

Regressions have repeatedly occurred in parsing a file reception procedure's length header. Corrupt inputs and size boundary cases already collected must be verified directly. The current test of the full reception procedure requires connection, authentication, and storage setup, and it is costly to determine whether a failure comes from header parsing or the surrounding environment. Extract only the following scope to meet this actual verification need.

```python
def parse_payload_length(header: bytes) -> int:
    if len(header) != 4 or not header.isdigit():
        raise ValueError("A four-digit decimal length header is required")
    length = int(header)
    if not 1 <= length <= 4096:
        raise ValueError("Length outside the allowed range")
    return length
```

The input contract in this example is built-in `bytes`, allowing a length from 1 through 4096 expressed as four decimal digits. Verify the collected regression inputs and boundary values such as 0, 1, 4096, and 4097 by passing them directly to this function. Leave connection, authentication, and storage in the existing reception procedure.

This example creates a function in the same file for the scope that needs direct verification with regression inputs. Leave class and file boundaries unchanged because they have no additional role in meeting the current requirement.

### Hide internal mechanics behind one completed result

An import procedure validates records, resolves references between them, and verifies the consistency of the complete batch. Its caller needs the ready-to-import records, not lookup indexes, partially resolved links, or validation accumulators. An operation returning the completed batch can hide those decisions even when it has one caller and existing behavior tests remain at that outer operation. Preserve the independent consistency checks inside this boundary.

Prefer pure calculations with explicit inputs and completed results where they let the caller forget the calculation. Local working dictionaries may still be appropriate; assess visible effects and aliases rather than equating purity with the absence of local assignments. Do not merely move the intermediate values into a result record that the caller must continue coordinating.

## 6. Consider inlining functions that only make readers follow calls to reconstruct the sequence

The helper in this example is an internal function used only by this caller. The assignments expose the important relationship between setting the total and confirming the order. The helper hides no substantial implementation decisions or intermediate state, adds no contract guarantee, and does not centralize a rule with a meaningful synchronization burden.

```python
def _confirm_order(order, total):
    order.total = total
    order.status = "confirmed"


def finalize_order(order, total):
    _confirm_order(order, total)
    save(order)
    publish_confirmation(order.id)
```

Inline it as follows so readers can see which state changes before saving and publishing, together with the surrounding flow. Preserve evaluation order and state changes, and check existing uses as well.

```python
def finalize_order(order, total):
    order.total = total
    order.status = "confirmed"
    save(order)
    publish_confirmation(order.id)
```

The two lines make the state update clear, so leave them directly readable. Choose by comparing what the current boundary does with the inlined flow.

Adapt tests that called the internal helper directly to the new call structure. Preserve their existing expectations about the state before and after confirmation and the order of saving and publishing. If actual external consumers use the interface, preserve that contract first.

If testing an inlined operation needs intrusive access to its implementation, count that setup and maintenance cost when choosing its boundary. Prefer checks through actual calls, inputs and outputs, or event boundaries.

## 7. Balance early exits, positive bounds, and explicit branches

This example does nothing for cancelled orders.

```python
def dispatch_order(order):
    if not order.cancelled:
        reserve(order)
        pack(order)
        ship(order)
```

```python
def dispatch_order(order):
    if order.cancelled:
        return
    reserve(order)
    pack(order)
    ship(order)
```

This reduces the need to remember the outer negative condition while reading the shipping operations. There is no shared postprocessing here. The following case is different.

```python
def dispatch_order(order):
    if not order.cancelled:
        reserve(order)
        pack(order)
        ship(order)
    record_attempt(order)
```

Adding the same early return would omit the attempt record for cancelled orders. Keep the current branch in this case to preserve whether and when recording runs, and to keep shared postprocessing in one place.

Also keep `if`/`elif` branches that represent alternative actions at the same level when they are easy to compare in one place. For example, keeping `if index < count:` uninverted keeps the bounds invariant directly above `slots[index]` alongside its short peer branch:

```python
if index < count:
    process_slot(slots[index])
else:
    handle_end_of_batch()
```

Similarly, when the negative cases of a compound condition require distinct handling (rather than one shared skip), expose each combination explicitly instead of hiding them under `if authenticated and quota_ok:`:

```python
match (authenticated, quota_ok):
    case (True, True):
        serve_request()
    case (False, _):
        reject_unauthenticated()
    case (True, False):
        reject_over_quota()
```

## 8. Keep temporaries local until state isolation earns a boundary

If temporary values in several regions are created and consumed promptly within each region, with only results passed between regions, keep them placed locally. Put declarations close to their first use. Gathering them at the top of a function or the start of a region moves them away from their actual uses.

In another procedure, group accumulators, partial validation results, and unfinished fields are updated across several branches while building a request. Reading the surrounding transmission and retry handling still requires keeping track of when this state is valid and which consistency conditions it must satisfy. If the actual reading and change burden is high, and the request-building section can hide its internal state and pass on a single validated request, a function such as `build_request` is justified. State isolation provides a real benefit even with one use and no direct testing requirement.

There is no isolation benefit if all intermediate values are moved into arguments and return values, or a general-purpose state container, that the caller must continue reading. Include captures and updates to enclosing state in the relationships that actually remain. For a function receiving a shared object, specify its input and permitted changes, and examine possible changes through aliases to that object as well.

If a large temporary buffer remains alive while later work runs, check its actual references and retention cost and shorten its lifetime. Return values, aliases, and callbacks can retain an object even after a function returns, so check the last reference and the resource cleanup paths.

## 9. Judge function, file, and directory boundaries separately

Start with input, computation, and output together while their intermediate state and order need to be understood together. A function can contain working tables, queues, and candidates behind inputs and completed results. Reassess the file arrangement as well: a function boundary establishes a callable operation, while a file boundary can establish a focused workspace and dependency direction.

For example, a substantial input parser, constraint solver, and interactive viewer can become separate files when grammar and input construction, solving rules, and interface event and resource lifetimes can each be understood through their contracts. A small entry point owns their execution and I/O policy. Keep input types with input construction, completed-result types with solving, and interface-specific types with the viewer. The solver depends on the input contract; the viewer consumes input and result read contracts. Neither core module depends on the viewer or the entry point. Decide whether the parser and solver also benefit from separate files by the knowledge and navigation involved, not by copying this file count.

This separation can be useful before a team has accumulated an independent change history. Editing the grammar need not require reading a queue implementation, and changing the display need not require understanding the parser. A schema change may still affect several consumers; compare that real contract change with accidental dependencies on internal state. Notice also why the thin entry point stays separate (it isolates core modules from CLI or UI framework imports), whereas forwarding-only middle layers—such as an `order_service.py` and `order_manager.py` that merely pass calls between an HTTP router and `order_repo.py` without owning invariants or external contracts—should be merged within task scope unless a boundary earner in [SKILL.md](../SKILL.md) (such as a proven external import contract, a real dependency-direction boundary, or a framework or build requirement) warrants keeping a separate file.

Keep coordinate calculations, display snapshots, and interface adapters with the viewer when that is their sole knowledge owner. Use regions such as `Placement` or `Interface adapters` to make supporting definitions easy to find. A generic `Helpers` file groups implementation status rather than a coherent body of knowledge. A separate geometry module earns a place when it owns an independent coordinate contract that reduces the knowledge needed by its actual consumers. Judge each candidate helper group, including the costs of keeping it with its current owner.

For example, if `parser.py` reaches 1,800 lines mostly because of a 1,200-line fixture table or test suite, moving those tests or static tables out restores navigation without tearing the parser's internal state across files; if it is long because grammar, HTTP transport, and rendering live together, split those knowledge owners instead. Likewise, keep an 18-file `cli/commands/` directory of independent subcommands flat rather than inventing `group_a/` and `group_b/`, while grouping mixed billing, auth, and reporting files into feature/domain subdirectories (`billing/`, `auth/`, `reporting/`) rather than technical-role folders (`models/`, `services/`, `controllers/`, `utils/`) so editing or deleting one feature touches one place instead of scattering edits across directories (unless framework paths require otherwise).

## 10. Scope callables and adapters to the API contract

Use an anonymous function when a sorting key is a simple expression. If branches and temporary calculations need to be read together, implement a function close to the call site. Create only the callable scope required by the API and leave the surrounding processing order in place.

For example, keep a player's callback signatures and registrations of `seek(value: int)` and `pause()` close together. Combining them into `event(action: str, value: object)` would require tracking commands, payloads, and registration sites together. The specific callbacks let each registration express the argument and state change it permits.

A small callback capturing its owner can be clearer than threading several arguments through registrations. When many callbacks read and change shared progress, layout targets, and caches, compare that implicit state owner with explicit playback ownership and permitted transitions. A zero-argument `render()` can have a large effective input and effect contract. Grouping it in a region does not isolate those state relationships. Keep the player's external creation/use/cleanup contract when improving its internal organization.

Connect an existing callable directly when it already has the required behavior and signature. A wrapper that only forwards the same arguments to that operation adds no useful boundary.

When a framework requires an adapter type, arrange related definitions by the work they support so they can be found together. Mark meaningful suboperations rather than wrapping each complete definition in a region that repeats its name.

For adapter cleanup lifetimes and partial construction failures, follow [execution boundaries](execution-boundaries.md).

## 11. Untangle mutual knowledge and replace field leaks with domain operations

Two components can require understanding each other in a circle even when there is no sibling module import cycle—for example, a parent module's `Tasks` and a child module's `Timers` that call into each other directly.

```python
# Before: Timers directly knows Tasks, while Tasks also knows Timers.
class Timers:
    def fire_due(self, now: int, tasks: Tasks) -> None:
        for task_id in self._pop_due(now):
            tasks.wake(task_id)


# After: Timers reports due IDs; the coordinating caller drives both.
class Timers:
    def pop_due(self, now: int) -> list[int]:
        ...


def tick(now: int, timers: Timers, tasks: Tasks) -> None:
    for task_id in timers.pop_due(now):
        tasks.wake(task_id)
```

If two small peers genuinely form one cohesive concept inside a single module, keeping them together under one owner is clearer than inventing indirection. When mutually dependent components span modules or grow hard to hold in mind, lift their coordination to a caller above both so dependencies become one-way. Note that when a lower component owns asynchronous event-loop timers or OS callbacks (which cannot be polled from a synchronous loop), passing a narrow host callback record with zero reverse imports is clean one-way inversion of control, not a mutual-knowledge tangle.

Similarly, when a type maintains invariants across several fields—such as a queue tracking its storage, head offset, and limit—external code that mutates or indexes those fields spreads invariant maintenance across every caller. Replacing direct access with per-field getters and setters (such as `queue.items().append(task)` or `queue.set_head(...)`) only hides the syntax while keeping the same coupling.

```python
class RunQueue:
    def push(self, task: Task) -> None:
        ...

    def pop(self) -> Task | None:
        ...

    def backlog(self) -> int:
        return len(self._items) - self._head
```

Notice that a small interface operation such as `backlog()` is legitimate because it serves the deeper `RunQueue` boundary without leaking `_items` or `_head`, whereas reading an immutable `limit` needs no wrapper.

## 12. Distinguish deep boundaries from temporal splits, multiplexers, error swallowing, and scattered branching

### Temporal split with information leakage vs. one syntax owner

Splitting sequential steps across modules creates information leakage when both halves depend on the same internal format rules:

```python
# Leaky temporal split across two modules sharing '\' escape rules:
#   line_reader.py strips '#' comments (respecting '\#') and joins trailing '\'
#   kv_parser.py splits on unescaped '=' and unescapes '\#', '\=', '\\'

# Cohesive boundary: one config loader owns the syntax end to end.
def load_config(raw_text: str) -> Config:
    ...
```

Changing escape syntax now edits one owner instead of two. By contrast, Example 9's parser, solver, and viewer can span files because the solver consumes a validated domain model and knows nothing about file syntax.

### Collapsed multiplexer vs. orthogonal operations

Do not mistake fewer exported names for a narrower interface. Collapsing distinct operations behind mode flags or action strings only moves interface complexity into parameters:

```python
# Shallow multiplexer: fewer names, same or higher caller knowledge.
def manage_cache(action: str, key: str | None = None, ttl: int | None = None) -> object:
    ...


# Deeper interface: small orthogonal operations with clear contracts.
class Cache:
    def get(self, key: str) -> bytes | None:
        ...

    def put(self, key: str, value: bytes, ttl: int) -> None:
        ...

    def purge_expired(self) -> int:
        ...
```

True narrowing removes intermediate steps and concepts callers previously had to coordinate (such as replacing separate open, scan, decode, and verify calls with one `load` operation).

### Silent error swallowing vs. clean edge-case absorption

Absorbing an edge case inside a boundary is deep only when there is one domain-valid total behavior callers want—not when it hides corrupt data or failed effects:

```python
# Absorbable edge case on a deep owner: removing an absent key is a valid no-op
# while present keys cleanly drop both value and expiry tracking.
class Cache:
    def discard(self, key: str) -> None:
        self._values.pop(key, None)
        self._expiries.pop(key, None)


# Non-absorbable failure: clean EOF returns None, while corrupt wire data must
# raise so the caller logs and closes the connection instead of confusing both.
def read_frame(stream: ByteStream) -> Frame | None:
    header = stream.read_exact_or_eof(4)
    if header is None:
        return None
    if not header.startswith(MAGIC):
        raise FrameDecodeError("invalid magic header")
    ...
```

### Scattered mutating branches vs. centralized branching and pure batch work

Suppose `settle_batch` previously called three mutating helpers (`_apply_discounts`, `_apply_taxes`, `_record_entries`), each re-checking `if not dry_run:` and mutating `ledger` directly. Centralize the mode check and ledger write in `settle_batch`, and place the pure batch calculation below it so the leaf amortizes shared setup and batch-wide netting:

```python
def settle_batch(
    orders: list[Order],
    fee_table: FeeTable,
    ledger: Ledger,
    *,
    dry_run: bool,
) -> list[Settlement]:
    settlements = _compute_settlement_batch(orders, fee_table)
    if not dry_run:
        ledger.post_all(settlements)
    return settlements


def _compute_settlement_batch(
    orders: list[Order],
    fee_table: FeeTable,
) -> list[Settlement]:
    rates_by_tier = fee_table.snapshot_rates()
    net_by_account: dict[AccountId, int] = {}
    for order in orders:
        fee = rates_by_tier[order.tier] * order.amount // 10_000
        net_by_account[order.account_id] = (
            net_by_account.get(order.account_id, 0) + order.amount - fee
        )
    return [Settlement(account_id, amount) for account_id, amount in net_by_account.items()]
```

Here `_compute_settlement_batch` earns its boundary by hiding the shared rate snapshot and cross-order netting (not merely wrapping a one-line per-item loop), while `read_frame` above still keeps wire-format branches inside the leaf because callers should not know the binary header layout.

### Tangled internals behind a narrow facade vs. isolated internal state

Narrowing an outer entry point is only half the work: inspect internal state coupling inside the boundary separately (as with `render()` and shared playback state in Example 10).

## 13. Keep control flow traceable and dependencies explicit

### Hidden ambient state and event buses vs. explicit dependencies and direct calls

When downstream steps must run in order or share a failure unit, hiding them behind an in-process event bus—while reading ambient clock and environment state deep inside the function—hides both inputs and side effects from readers and tests:

```python
# Before: hidden ambient inputs and untraceable in-process event dispatch
def place_order(order: Order) -> None:
    if os.environ["PROMO_REGION"] == order.region and datetime.now() < order.promo_ends:
        order.discount = 500
    event_bus.emit("order_placed", order)


# After: explicit composition-root dependencies and visible direct workflow calls
def place_order(
    order: Order,
    *,
    now: datetime,
    promo_region: str,
    inventory: Inventory,
    ledger: Ledger,
    metrics: Metrics,
    logger: Logger,
) -> None:
    if order.region == promo_region and now < order.promo_ends:
        order.discount = 500
    inventory.reserve(order)
    ledger.post(order)
    try:
        metrics.record_order(order.id)
    except TelemetryError as exc:
        logger.warning("order metric dropped", extra={"order_id": order.id, "error": exc})
```

At startup (the composition root), parse and validate `promo_region` once alongside `inventory`, `ledger`, `metrics`, and `logger`, wiring them with plain calls (Pure DI). Notice that telemetry isolation is enforced in code (catching only `TelemetryError` and logging once at the absorbing boundary rather than asserting isolation in a comment) so a telemetry outage cannot fail an already-posted order. Use explicit durable queues or brokers when asynchronous decoupling is required.

### Stacked order-sensitive decorators vs. explicit transaction and retry scope

Stacking `@retry` and `@transactional` hides whether each retry opens a fresh transaction or runs inside a half-rolled-back scope. Make execution and failure boundaries visible inline:

```python
# Before: order-sensitive decorator stack hides retry vs. transaction scope
@retry(max_attempts=3)
@transactional
def settle_invoice(invoice_id: InvoiceId) -> None:
    ...


# After: bounded retry and transaction scope read top-to-bottom
def settle_invoice(invoice_id: InvoiceId, db: Database) -> None:
    for attempt in range(MAX_SETTLE_ATTEMPTS):
        try:
            with db.transaction() as tx:
                _apply_settlement(tx, invoice_id)
            return
        except TransientDbError:
            if attempt + 1 == MAX_SETTLE_ATTEMPTS:
                raise
```

Notice how `settle_invoice` catches only `TransientDbError` inside a bounded loop—assuming `db.transaction()` rolls back cleanly on failure and `_apply_settlement` is safe to retry (no unrolled-back external side effects or ambiguous commit)—and re-raises on exhaustion without log-and-rethrow, so programmer bugs fail fast and the top-level isolation boundary logs once.

## 14. Parse at boundaries, construct valid objects, and eliminate boolean soup

### Shotgun checks and two-phase setup vs. boundary parsing and valid construction

Creating a half-initialized object forces every caller to remember setup order and every method to repeat guard checks. Parse untrusted input once at the boundary and return a ready-to-use handle from a factory:

```python
# Before: raw string flows inward and Client starts unusable
class Client:
    def __init__(self) -> None:
        self._endpoint: str | None = None
        self._conn: Connection | None = None

    def configure(self, raw_url: str) -> None:
        self._endpoint = raw_url

    def connect(self) -> None:
        if self._endpoint is None:
            raise RuntimeError("configure() must be called first")
        self._conn = open_connection(self._endpoint)


# After: parse once at the boundary and construct only valid connected handles
def parse_endpoint(raw_url: str) -> Endpoint:
    ...


class Client:
    def __init__(self, conn: Connection) -> None:
        self._conn = conn

    @classmethod
    def connect(cls, endpoint: Endpoint) -> "Client":
        return cls(open_connection(endpoint))
```

No comment apologizing for call order (`# Must call configure() first`) is needed once invalid construction is impossible; keeping `__init__(self, conn)` accepting an already-valid `Connection` also lets tests inject a fake connection cleanly while production callers use `Client.connect(endpoint)`. Do not create 1:1 DTO/Model duplicates when an external schema already matches a simple CRUD record without polluting domain invariants.

### Boolean soup vs. explicit state variants

Independent booleans and nullable fields admit impossible combinations (such as `is_loading=True` with `error="timeout"`). Model mutually exclusive lifecycle stages as explicit variants while leaving truly orthogonal attributes (such as `email_verified` and `mfa_enabled`) as separate fields:

```python
# Before: 4 fields admit invalid combinations every consumer must defend against
@dataclass
class FetchState:
    is_loading: bool
    is_error: bool
    payload: Payload | None
    error: str | None


# After: each lifecycle stage carries only the fields valid in that stage
@dataclass(frozen=True)
class Idle:
    pass


@dataclass(frozen=True)
class Loading:
    pass


@dataclass(frozen=True)
class Ready:
    payload: Payload


@dataclass(frozen=True)
class Failed:
    error: str


type FetchState = Idle | Loading | Ready | Failed
```

## 15. Keep tests locally readable and bound to behavior

Hiding test premises in shared fixtures and asserting calls to private helpers breaks tests during behavior-preserving refactors and forces readers across files to understand a failure:

```python
# Before: hidden fixture premises and mock coupled to an internal helper
def test_discount(default_world, mocker):
    rate_spy = mocker.patch("billing._compute_tier_rate", return_value=10)
    total = quote_total_cents(default_world.order)
    rate_spy.assert_called_once_with(default_world.order.tier)
    assert total == default_world.expected_total


# After: thin boilerplate factory exposes relevant inputs and asserts public behavior
def test_paid_order_at_threshold_receives_ten_percent_discount():
    order = make_order(status="paid", subtotal_cents=10_000)
    assert quote_total_cents(order) == 9_000
```

Here `make_order(...)` fills only unrelated required fields with safe defaults while keeping the fields that drive the outcome visible right in the test body, and the assertion checks the concrete public result rather than private call choreography. Avoid turning parameterized tables into conditional multiplexers (`if case.expect_error: ... elif case.use_cache: ...`); split distinct behavioral contracts into focused tests, and reserve mocks or fakes for genuine external boundaries (network, clock, filesystem) or cases where invocation count itself is part of the external contract (such as idempotency or resource cleanup).
