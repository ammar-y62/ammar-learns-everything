# Debugging: root cause analysis, logs, stack traces

Debugging is shrinking uncertainty about a gap between expected and observed behavior. A symptom says what looks wrong. It rarely says why.

A project endpoint takes 15 seconds instead of 1. That might be a query, a missing index, a starved pool, Redis, an external API, a hot pod, the network, a stale cache, or a bad deploy. Do not tune the first query you see.

| Layer | Example |
| --- | --- |
| Symptom | the endpoint takes 15 seconds |
| Immediate cause | a Redis call sits for 10 seconds |
| Contributing factor | no short timeout, no alert |
| Root cause | Redis connectivity is broken, and the timeout makes that failure expensive |

An incident can have more than one real contributor. Shortening the Redis timeout from 10 seconds to 500 ms makes the page feel better while Redis is still down. That is **mitigation**. Repair the connectivity, and keep the short timeout so the next outage fails fast.

Mopping the floor is not fixing the pipe. A rollback can be the right mitigation and still leave the cause unknown.

## A cause you can stand behind

Five whys is a way to keep asking. Five is not a quota, and each answer is a hypothesis until something supports it.

API 500 → read of a property on `undefined` → the query returned no row → the service assumed the row existed → missing-record behavior was never specified or tested. The code fix is to handle absence and return 404 when “not found” is a normal outcome. A claim about the team’s testing process still needs evidence.

A credible cause explains what you saw, has evidence, predicts when it happens again, and survives a check aimed at that prediction. The change should fix the original failure, not only make a new test green. Add a regression test and whatever log or alert would have made this obvious.

## How to investigate

1. Write the symptom: actual, expected, error text, time, endpoint.
2. Scope it: who, which org, region, service, how bad.
3. Reproduce a small case when you can.
4. Collect logs, traces, stacks, metrics, dependency health, recent changes.
5. Write competing hypotheses you could prove false.
6. Find the last known-good stage and the first known-bad one.
7. Test one idea at a time when it is safe. Write down what you saw.
8. Name the mechanism, or say what is still unknown.
9. Mitigate if users are hurting.
10. Fix the cause, and look at failures the fix can introduce.
11. Check the original conditions and the production signals.
12. Tests, alerts, better logs, a note for next time.

“If Redis is the 5-second requests, slow traces should show a Redis span near 5 seconds, and healthy ones should not.” That is testable. “Maybe Redis is broken, restart everything” is not. Changing the pool, Redis, and the deploy in one move can restore service and erase the cause. In a live incident that trade can be right. Record the order.

A failure after a deploy makes the deploy a suspect. Traffic, a flag, or a third party can land at the same minute. Diff, flag history, and a known-good vs known-bad revision (`git bisect` thinking) separate those.

Local success does not clear a production bug. Data shape, org, region, permissions, flags, concurrency, pod count, cache, database contents, env, and the network all differ. Start from a real request id. Compare a good request and a bad one. Add logs at boundaries, not at random.

React sent the right body, the controller got it, the service wrote the row, the row is in Postgres, the background job failed. The search is the job boundary.

## Intermittent usually means conditional

Single-threaded JavaScript still races. `await` lets other work run. Other processes and pods run at the same time.

```ts
await dataSource.transaction(async manager => {
  const report = await manager.save(Report, data);
  await reportQueue.add('generate-pdf', { reportId: report.id });
});
```

The worker can run before commit and miss the row. It often works on a laptop because the order differs. Enqueue after commit. If the process dies between commit and enqueue, the job is gone. When that loss is unacceptable, commit the report and a pending event in one transaction and let a publisher send it. At-least-once delivery can duplicate, so the consumer must be safe to run twice.

**Check then act** is the same hole:

```ts
const seat = await db.seat.findUnique({ where: { id: seatId } });
if (seat.status === 'available') {
  await db.seat.update({ where: { id: seatId }, data: { status: 'reserved' } });
}
```

Two callers can both read `available`. Update only where `id` and `status = 'available'`, and treat a zero-row result as a conflict. Invoice numbers have the same shape: `max(number) + 1` collides under concurrency. Use a sequence or atomic counter plus a unique constraint. Sequences can gap. A legal rule that numbers must be gapless is a different design. A spinner does not fix it.

Double-clicks, retries, and a lost response send the same order twice. Disabling Submit helps the UI. The backend needs an idempotency key for that attempt, stored atomically with the result. A new order gets a new key. “Look, then insert” still races.

**Stale cache:** Postgres has `"New Name"`, Redis and the UI have `"Old Name"`. The database is not the liar. Look at invalidation, TTL, version, and read-after-write. A deploy is a lead. Flushing Redis hides the bug. On the client, Site A then Site B can finish out of order. `useLatestRequest` bumps an id and applies only the newest result. The old request still completes. It does not cancel the network call.

| Response | What it is |
| --- | --- |
| Mitigation | shorten the timeout, flip the flag, roll back |
| Workaround | reprocess the failed jobs by hand |
| Fix | repair connectivity, or the invalidation bug |
| Prevention | test, constraint, alert, runbook |

## What each signal is for

A useful log has a message plus `requestId`, `traceId`, `jobId`, `attempt`, `orgId`, `resourceId`, `operation`, `durationMs`, and a redacted error. `logger.error('Report failed')` cannot be searched.

`debug` is for a deep look. `info` is a normal event worth keeping. `warn` is recoverable or expected contention. `error` is a failed operation someone should diagnose. Logging and rethrowing at every layer turns one failure into three alerts. Add context at the boundary that owns the failure.

A **request id** is one HTTP call. A **correlation id** can follow a business flow. A **trace id** ties spans if you propagate it. A **job id** is the async work. User and org ids help filtering and can be sensitive.

HTTP → controller → service → database → SQS → worker → provider. A new span in the consumer does not connect to the producer unless the message carries the context. This repo’s inspection did not confirm SQS trace propagation.

| Signal | Answers |
| --- | --- |
| Stack trace | who called whom when this error was thrown |
| Distributed trace | which span ate the time, across services |
| Logs | what happened, with ids |
| Metrics | rates, p95/p99, saturation, retry count |
| Error groups | the same exception, counted |
| Alerts | a condition you defined fired |

`async/await` can keep a useful stack. A queue boundary ends that call history. `throw error` keeps the original stack. `throw new Error('failed')` starts a new one and drops the cause. `{ cause: error }` keeps both.

A trace of controller 30 ms + service 70 + DB 100 + Redis 5000 points at Redis as the time sink. The next question is why Redis is slow. Datadog is the place those signals meet. Having the agent installed does not mean every boundary is traced. High-cardinality tags (a series per user) get expensive. Redact secrets on every logger, not only the HTTP one.

In the inspected API, `dd-trace` injects into logs, Pino records method, URL, status, duration, and request id, and `AuthInterceptor` adds identity to spans. Metrics emit only when `METRICS_ENABLED=true`, and a metrics failure warns instead of failing the request. User id is not a metric tag. No browser RUM showed up in the TypeScript that was inspected. Whether `dd.trace_id` is actually on production logs, and whether `req.user` exists when Pino reads it, was not verified.

The live exception filter answers some real 4xx cases with `Something went wrong` and no request id. Debugging that starts from the user’s message, then time and route, then Pino `req.id`, then the error log. The newer `toApiErrorResponse` would have included a request id. Inspection found no live call site.

Audit delivery has its own search terms: `Audit outbox row <id>`, `Audit log delivery is disabled`, `Stopping audit outbox drain early`, parked rows, `operationId`. “Published but failed to clear” means SQS accepted and the outbox delete failed, so the event can be sent again. Those failure logs keep `error.message` and drop the stack.

## Review questions

- What is the symptom, and what would a false hypothesis have predicted?
- Last good stage, first bad stage?
- Is this mitigation, or the mechanism that produces the failure?
- Could ordering, a race, or a cache be the thing that looks like a logic bug?
- Can I join the user report to one log line without a secret in that line?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| The slow query on the flame chart is the root cause | It may be the immediate cost. Redis can be slow because the network is broken |
| A shorter timeout fixed Redis | It bounded the pain. Connectivity can still be down |
| Five whys ends at a process slogan | Each step needs evidence. Stop at a mechanism you can check |
| Change pool, cache, and deploy together | You may recover and lose the cause. Record the sequence if you must |
| It failed after deploy, so the deploy did it | Timing is a lead. Compare flags, traffic, and a known-good revision |
| It works locally, so production is fine | Org, data, flags, concurrency, and cache differ |
| JavaScript cannot race | `await` interleaves, and other pods run in parallel |
| The worker should see the row I just saved inside the transaction | It can run before commit. Enqueue after commit, or use an outbox |
| `max + 1` is fine if the UI feels single-user | Concurrent creates pick the same number. Constrain it in the database |
| Disable Submit and duplicates are impossible | Retries and other clients still send the request |
| Postgres is wrong because the UI shows the old name | Redis can be stale. Find the invalidation bug |
| One `logger.error('failed')` is observability | You need ids, stage, duration, and a redacted cause |
| Datadog means the queue is traced | Spans connect only where context is propagated |
