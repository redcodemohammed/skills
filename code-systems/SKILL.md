---
name: code-systems
description: Language-agnostic rules for designing and building reusable code systems (modules, classes, services, components, libraries) and writing them cleanly. Use whenever creating, planning, refactoring or reviewing code that should be reusable, in any language, even if the request only says "add a feature". For Godot, use godot-systems; for Rust, use rust-systems. Each applies these rules to its language.
---

# Building code systems

This skill covers code only, not documentation or product design. It is the general version: language-specific skills (such as `godot-systems` and `rust-systems`) apply the same rules with their own tools and take precedence for their language.

## The golden rule

**Build systems, not features.** A feature works in one particular app. A system works the same wherever you put it. Every rule below exists to serve this one. Before writing anything, ask: "If I copied this module into a different project, would it still work without edits?" If the answer is no, it is a feature. Rework it until the answer is yes.

Signs you are building a feature, not a system:

- It reaches into code it does not own: imports the app's entry point, reads a global, or calls back into whoever is using it.
- It hard-codes numbers, names, URLs or paths that belong to one app.
- It only makes sense next to one specific other module.
- Its name describes an app ("CheckoutPageDiscountLogic") rather than a job ("PriceCalculator", "RateLimiter").

## The workflow

Follow these steps in order for every new system.

### 1. Describe it in one sentence

Before any code, write one sentence that says what the system does. Put it at the top of the module as its doc comment.

```ts
/** Limits how often an action can run within a time window. */
export class RateLimiter { ... }
```

If the sentence keeps growing ("...and also logs the request, and retries it, and..."), the system is too big. Split it: each "and" that adds a new job is usually a separate system. Write one sentence for each part and build them separately.

Good: "Counts down a duration and reports when it finishes."
Too big: "Handles user signup, sends the welcome email, records analytics and creates the billing account." That is four systems: `SignupService`, `Mailer`, `AnalyticsTracker`, `BillingAccounts`.

### 2. Start from empty

Start every system in a new, empty module or file, with no imports. Add an import only when the code in front of you needs it, and never import the app that will use the system.

- The system must run with nothing else around it. Anything it needs is passed in (a constructor parameter, a function argument), not looked up.
- Test it on its own, with a small test file that creates it and pokes it, before it goes anywhere near the app.
- Give it its own folder or file named after the job, e.g. `rate_limiter/` or `rate-limiter.ts`.

### 3. Commands down, events up

Dependencies point one way. Whoever uses a system owns it.

- **Down (commands):** a module calls the methods of the systems it owns directly. A user may know the systems it uses.
- **Up (events):** a system tells its users what happened through events, callbacks or returned values. It never imports or calls its users, and it never knows who they are.
- **Sideways:** two systems never talk to each other directly. The code that owns both listens to one and calls the other.
- **No global singletons.** No module-level mutable state, no "get the one instance" lookups. If two parts of the app need the same instance, the owner creates it and passes it to both.

```ts
// The owner: knows its systems, calls down, listens up.
const cart = new Cart();
const prices = new PriceCalculator(taxRules);

cart.onChanged((items) => {        // listen to one system...
  summary.show(prices.total(items)); // ...and call down into another
});
cart.add(item);                    // call down
```

```py
# The system: knows nothing about its users, reports up.
class Cart:
    def __init__(self) -> None:
        self._items: list[Item] = []
        self._listeners: list[Callable[[list[Item]], None]] = []

    def on_changed(self, listener: Callable[[list[Item]], None]) -> None:
        self._listeners.append(listener)

    def add(self, item: Item) -> None:
        self._items.append(item)
        for listener in self._listeners:   # report up; never call the UI
            listener(list(self._items))
```

Name events in the past tense, for what happened (`changed`, `item_added`, `expired`), not as commands (`update_ui`).

### 4. Typed settings, clear names, interfaces

- Every tunable value is a typed config field or constructor parameter with a sensible default, so the system works out of the box and is configured by its user, not by editing its code.
- Everything that crosses the system's edge has a type: parameters, return values, config, events.
- Export the system under one clear name for its job, so others can ask for it by name and type.
- Depend on interfaces (or protocols, traits, function types), not concrete classes. A system that needs storage asks for "something that can save and load", not for `PostgresStore`. That keeps it testable and swappable.

```ts
/** Something that can tell the current time. */
export interface Clock { now(): number; }

export interface RateLimiterConfig {
  maxCalls?: number;   // default 10
  windowMs?: number;   // default 1000
}

/** Limits how often an action can run within a time window. */
export class RateLimiter {
  constructor(private clock: Clock, { maxCalls = 10, windowMs = 1000 }: RateLimiterConfig = {}) { ... }
}
```

### 5. Data in plain structures, behaviour in modules

- **Data** (numbers, names, tables, configs, content) lives in plain typed structures: records, structs, dataclasses, or files such as JSON, YAML or TOML loaded into them. Data has no behaviour and no knowledge of who uses it.
- **Behaviour** (anything that runs, reacts or changes over time) lives in modules and classes.
- A system takes its data as input. Swapping the data changes what the system does, without touching its code.
- The same data can feed many systems: a `Product` record is read by the cart, the price calculator and the search index alike.
- Treat shared data as read-only. If a system needs to change it, it works on its own copy.

```py
@dataclass(frozen=True)
class Plan:
    """The limits that define one subscription plan."""
    name: str
    max_projects: int = 3
    max_seats: int = 1
```

```json
{ "name": "team", "max_projects": 50, "max_seats": 10 }
```

## Clean code

Systems should also be pleasant to read and safe to call.

- **Names explain themselves.** A reader should know what a variable, function or type is for without reading its body. Prefer `remaining_seats` to `n`, `is_expired()` to `check()`.
- **One job per function.** If a function needs "and" to describe it, split it, just like a system. Short functions with clear names beat long ones with comments.
- **No over-engineering.** Write the simplest code that works for what is needed now. No abstractions, options or layers "in case we need them later". The interfaces in rule 4 are for real dependencies, not for every class.
- **Errors are values; bad input never crashes.** Validate input at the system's edge and return an error (a result type, an error value, a typed exception the caller is expected to handle) that says what went wrong. Don't crash, and don't fail silently. Crash only on true bugs, never on input a user or another system could send.
- **Comments explain why, not what.** The code says what it does. Comments say why it does it that way, when that is not obvious. Every public type, function and event has a doc comment.
- **Every system has tests.** At least: the normal case, the edges (empty, zero, maximum), and bad input. Tests use the system the way its users do, through its public API.

For short before-and-after examples of each, read `references/clean-code.md`.

## Checklist before calling a system done

- [ ] One sentence describes it, at the top of the module, and it has no "and also".
- [ ] It started from an empty file and imports nothing from the app that uses it.
- [ ] It only calls down into what it owns and reports up through events or return values; no global singletons.
- [ ] Its settings are typed, with sensible defaults; it is exported under a clear name; it depends on interfaces.
- [ ] Its data lives in plain typed structures or files, and its behaviour lives in code.
- [ ] Names are clear, functions do one job, and nothing is there "just in case".
- [ ] Bad input returns an error instead of crashing; public API is documented.
- [ ] It has its own tests, and they pass.
- [ ] It would work unchanged if copied into a different project.

For a complete worked example (breaking a big idea into systems and building one end to end), read `references/example-rate-limiter.md`.
