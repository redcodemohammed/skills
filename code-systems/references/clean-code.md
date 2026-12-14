# Clean code: short examples

Each rule from `SKILL.md`, shown as a before and after. Examples alternate between TypeScript and Python; the ideas apply to any language.

## Names explain themselves

```py
# Before
def calc(d, n):
    return d * n * 0.9

# After
BULK_DISCOUNT = 0.9

def bulk_price(unit_price: float, quantity: int) -> float:
    return unit_price * quantity * BULK_DISCOUNT
```

Booleans read as questions (`is_active`, `has_access`). Functions read as actions (`load_plan`, `send_invite`). Avoid abbreviations unless everyone in the field uses them (`id`, `url`).

## One job per function

```ts
// Before: parses, validates and saves
function handleSignup(raw: string) { /* 60 lines */ }

// After: each step is its own function, and the caller reads like the sentence
function handleSignup(raw: string): Result<User, SignupError> {
  const form = parseSignupForm(raw);
  if (!form.ok) return form;
  const valid = validateSignup(form.value);
  if (!valid.ok) return valid;
  return users.create(valid.value);
}
```

## No over-engineering

```ts
// Before: a factory, a strategy interface and a registry for one formatter
interface FormatterStrategy { format(n: number): string; }
class FormatterFactory { /* ... */ }

// After: what is actually needed today
function formatPrice(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

Add the abstraction when a second real use appears, not before.

## Errors are values; bad input never crashes

```py
# Before: crashes on bad input
def parse_age(text: str) -> int:
    return int(text)            # raises on "abc"

# After: the caller gets an answer it must handle
@dataclass(frozen=True)
class ParseError:
    message: str

def parse_age(text: str) -> int | ParseError:
    if not text.strip().isdigit():
        return ParseError(f"age must be a whole number, got {text!r}")
    age = int(text)
    if age > 150:
        return ParseError(f"age {age} is out of range")
    return age
```

```ts
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
```

Use the language's own idiom: result types where the language has them, error returns in Go, typed exceptions that callers are expected to catch elsewhere. The point is that the failure is part of the API, has a clear message, and never takes the program down. Reserve crashes and assertions for bugs in your own code.

## Comments explain why

```ts
// Before: repeats the code
// add one to retries
retries += 1;

// After: says what the code cannot
// The payment API returns 409 while a previous charge is still settling,
// so a conflict is retried rather than reported.
if (status === 409) retries += 1;
```

Every public function, type and event gets a doc comment: what it does, what each parameter means, what it returns or emits, and what errors it can give.

## Every system has tests

```py
def test_parse_age_accepts_whole_numbers():
    assert parse_age("42") == 42

def test_parse_age_rejects_text():
    assert isinstance(parse_age("abc"), ParseError)

def test_parse_age_rejects_out_of_range():
    assert isinstance(parse_age("200"), ParseError)
```

Cover the normal case, the edges and bad input. Test through the public API, with fakes for the interfaces the system depends on, never by reaching into its private state.
