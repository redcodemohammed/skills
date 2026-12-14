# Worked example: from an idea to systems

Shown in TypeScript. The steps are the same in any language.

## The idea

"Our API should limit each user to 100 requests a minute, return a 429 with a retry time when they go over, log every rejected request, and let paid plans have higher limits."

## Step 1: one sentence, then break it down

Trying to write one sentence for this keeps growing, so it is several systems. Each gets its own sentence:

| System | Sentence |
| --- | --- |
| `RateLimiter` | Limits how often a key can act within a time window. |
| `PlanLimits` (data) | The request limits for each subscription plan. |
| `RequestLogger` | Writes a record of requests it is told about. |

The HTTP middleware that turns a rejection into a 429 is not a system. It is the owner that wires these together: it reads the plan data, calls down into the limiter, and listens to its events.

## Step 2: build `RateLimiter` from an empty file

New file `rate-limiter/rate-limiter.ts`, no imports.

### Data: plan limits

```ts
/** How many requests a plan allows in each window. */
export interface PlanLimit {
  maxCalls: number;
  windowMs: number;
}
```

```json
{
  "free": { "maxCalls": 100,  "windowMs": 60000 },
  "pro":  { "maxCalls": 1000, "windowMs": 60000 }
}
```

### Behaviour: `RateLimiter`

```ts
/** Something that can tell the current time, in milliseconds. */
export interface Clock {
  now(): number;
}

/** The answer to "may this key act now?" */
export type Decision =
  | { allowed: true; remaining: number }
  | { allowed: false; retryAfterMs: number };

/** Limits how often a key can act within a time window. */
export class RateLimiter {
  private hits = new Map<string, number[]>();
  private rejectedListeners: Array<(key: string, retryAfterMs: number) => void> = [];

  constructor(
    private clock: Clock,
    private limit: PlanLimit = { maxCalls: 10, windowMs: 1000 },
  ) {}

  /** Called whenever a key is turned away. */
  onRejected(listener: (key: string, retryAfterMs: number) => void): void {
    this.rejectedListeners.push(listener);
  }

  /** Records an attempt by `key` and says whether it is allowed. */
  attempt(key: string): Decision {
    const now = this.clock.now();
    const recent = this.recentHits(key, now);

    if (recent.length >= this.limit.maxCalls) {
      const retryAfterMs = recent[0] + this.limit.windowMs - now;
      this.rejectedListeners.forEach((listener) => listener(key, retryAfterMs));
      return { allowed: false, retryAfterMs };
    }

    recent.push(now);
    this.hits.set(key, recent);
    return { allowed: true, remaining: this.limit.maxCalls - recent.length };
  }

  private recentHits(key: string, now: number): number[] {
    const windowStart = now - this.limit.windowMs;
    return (this.hits.get(key) ?? []).filter((time) => time > windowStart);
  }
}
```

Note what is missing: no HTTP, no users, no plans, no logger, no global instance. It works for API requests, login attempts, email sends or button clicks.

### Test it in isolation

```ts
class FakeClock implements Clock {
  time = 0;
  now() { return this.time; }
}

test("allows calls up to the limit, then rejects", () => {
  const clock = new FakeClock();
  const limiter = new RateLimiter(clock, { maxCalls: 2, windowMs: 1000 });

  expect(limiter.attempt("a").allowed).toBe(true);
  expect(limiter.attempt("a").allowed).toBe(true);
  expect(limiter.attempt("a")).toEqual({ allowed: false, retryAfterMs: 1000 });
});

test("allows again once the window has passed", () => {
  const clock = new FakeClock();
  const limiter = new RateLimiter(clock, { maxCalls: 1, windowMs: 1000 });

  limiter.attempt("a");
  clock.time = 1001;
  expect(limiter.attempt("a").allowed).toBe(true);
});

test("keys are limited separately", () => {
  const limiter = new RateLimiter(new FakeClock(), { maxCalls: 1, windowMs: 1000 });
  limiter.attempt("a");
  expect(limiter.attempt("b").allowed).toBe(true);
});
```

The fake clock is only possible because the limiter asks for a `Clock` interface instead of calling `Date.now()` itself.

## Step 3: wire it up in the owner (commands down, events up)

```ts
// The app's middleware owns the systems and connects them.
const limiters = new Map<string, RateLimiter>();
for (const [plan, limit] of Object.entries(planLimits)) {
  const limiter = new RateLimiter(systemClock, limit);
  limiter.onRejected((key, retryAfterMs) => logger.record({ key, retryAfterMs })); // listen up
  limiters.set(plan, limiter);
}

function rateLimit(req: Request, res: Response, next: () => void) {
  const decision = limiters.get(req.user.plan)!.attempt(req.user.id); // call down
  if (!decision.allowed) {
    res.status(429).set("Retry-After", String(Math.ceil(decision.retryAfterMs / 1000))).end();
    return;
  }
  next();
}
```

`RateLimiter` and `RequestLogger` never know about each other. The middleware hears the limiter say what happened and tells the logger what to record. Adding a new plan means adding a line of JSON, not changing code.
