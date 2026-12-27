# Scheduling And Retry

Use this when writing retries, repeats, polling workers, backoff, jitter, rate-limit-aware policies, timeouts, or pass loops.

Use `Schedule` for retry, polling, pacing, and repeated background work in place of hand-rolled `while (true)` loops with sleeps.

## Core Rules

- `Effect.retry(...)` retries typed failures. A cause that contains a defect is not retried, and an interrupt-only cause passes through. A typed error that arrives alongside interrupts (a failing child interrupting its siblings) is retried.
- `Effect.repeat(...)` repeats successful effects. Failures stop repetition unless the pass handles them first.
- The source effect runs once before the schedule is stepped.
- `Schedule.recurs(3)` means three retries/repetitions after the initial run.
- `Schedule.spaced(...)` waits after work completes.
- `Schedule.fixed(...)` aligns executions to a cadence.
- Use `Schedule.exponential(...)` or `Schedule.fibonacci(...)` for backoff.
- Add `Schedule.jittered` to spread retries and prevent synchronized retry storms.
- Use `Schedule.upTo({ times, duration })` to bound a schedule, or pass `Effect.retry(effect, { schedule, times, while, until })` options for simple bounds. `duration` bounds total elapsed time, not the size of one delay.
- Use `Schedule.min([backoff, Schedule.spaced(cap)])` to cap each delay. It takes the shorter delay and continues while either schedule does. `Schedule.max([...])` takes the longer delay and stops when any schedule stops.
- Use `Schedule.while(({ input }) => input.retryable)` to stop on errors that retrying cannot fix, even with attempts left.
- Use `Schedule.tap((metadata) => ...)` to observe decisions. `metadata` carries `input` (the error on retries), `output`, `duration`, `attempt`, and `elapsed`.
- Use `Schedule.setInputType<E>()` to pin the input type for typed `while` / `tap` / `modifyDelay` callbacks. Place it before them. For a one-off policy, the builder form infers it: `Effect.retry(($) => $(Schedule.exponential("100 millis")).pipe(Schedule.while(({ input }) => input.retryable)))`.
- Use `Effect.retryOrElse(...)` when exhausted retries need a fallback/reporting effect.
- Retry only at the narrowest boundary with proven idempotency.
- Exhausted failures should remain visible unless the boundary has a truthful fallback.

## Polling Workers

Prefer typed pass failures over cause recovery.

```ts
const pass = runPass().pipe(
  Effect.tapError((error) =>
    Effect.logError("worker.pass_failed", error),
  ),
  Effect.ignore,
)

const run = pass.pipe(
  Effect.repeat(Schedule.spaced("1 second")),
)
```

This shape says expected operational pass failures are logged and the worker continues. Defects still defect and can reach supervision.

Use cause-level recovery only at supervision boundaries where the policy is truly "report non-interrupt failure and continue".

```ts
const logNonInterruptCauseAndContinue = (message: string) =>
  Effect.catchCauseIf(
    (cause) => !Cause.hasInterruptsOnly(cause),
    (cause) => Effect.logError(message, cause),
  )
```

Use `hasInterruptsOnly` in place of `hasInterrupts`, because a failing child usually interrupts its siblings, so a real failure arrives in a cause that also contains interrupts.

Use `Effect.catchIf(...)`, `Effect.catchFilter(...)`, `Effect.catchTag(...)`, or `Effect.retry(...)` on expected typed failures, because catching causes just to make failures disappear hides defects and interrupts.

## Per-Item Failure Isolation

For batch workers, catch expected item-level typed failures around each item so one bad item stays isolated from the batch.

```ts
yield* Effect.forEach(
  items,
  (item) =>
    processItem(item).pipe(
      Effect.tapError((error) =>
        Effect.logError("worker.item_failed", error).pipe(
          Effect.annotateLogs({ itemId: item.id }),
        ),
      ),
      Effect.ignore,
    ),
  { discard: true, concurrency: 5 },
)
```

Only do this when retrying the item later is truthful or skipping the item is the product policy.

## Reusable Retry Policy

Capped exponential backoff with jitter, at most five retries, and a fast exit for errors that are not retryable:

```ts
const projectionRetrySchedule = Schedule.min([
  Schedule.exponential("100 millis"),
  Schedule.spaced("10 seconds"),
]).pipe(
  Schedule.jittered,
  Schedule.upTo({ times: 5 }),
  Schedule.setInputType<ProjectionError>(),
  Schedule.while(({ input }) => input.retryable),
)

const reconcileWithRetry = (target: Target) =>
  reconcile(target).pipe(
    Effect.retryOrElse(
      projectionRetrySchedule.pipe(
        Schedule.tap(({ input }) =>
          Effect.logWarning("projection.reconcile_retrying").pipe(
            Effect.annotateLogs({ operation: input.operation }),
          ),
        ),
      ),
      (error) =>
        Effect.logError("projection.reconcile_stopped", error).pipe(
          Effect.annotateLogs({ targetId: target.id }),
        ),
    ),
  )
```

Use this when the operation is idempotent and retry state is useful for logs or metrics.

## Rate-Limit-Aware Typed Retry

For provider errors that carry `retryAfterMs`, add `Schedule.modifyDelay` to the same kind of policy so each delay is the larger of the backoff and the provider's.

```ts
type RateLimited = {
  readonly retryAfterMs?: number | undefined
}

const providerRetrySchedule = Schedule.exponential("200 millis").pipe(
  Schedule.jittered,
  Schedule.upTo({ times: 5 }),
  Schedule.setInputType<RateLimited>(),
  Schedule.modifyDelay(({ duration, input }) =>
    Effect.succeed(
      input.retryAfterMs === undefined
        ? duration
        : Duration.max(duration, Duration.millis(input.retryAfterMs)),
    ),
  ),
)
```

Use this for operation-level retries over typed provider errors. For Effect HttpClient-level 429 handling and proactive pacing, read `HTTP_CLIENTS.md`.

## Timeouts And Delays

- Use `Effect.timeout(...)` when the operation has a real deadline.
- Use `Effect.delay(...)` when one operation should start later.
- Use `Effect.sleep(...)` inside production workflows only when sleeping itself is the domain behavior.
- Use `Effect.repeat(...)` with `Schedule` for recurring work in place of manual sleep loops, because schedules own timing and interruption.
- Use `TestClock` for time in tests, because real sleeps make tests slow and flaky. Read `TESTING.md`.
