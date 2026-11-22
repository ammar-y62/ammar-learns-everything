# Throwing: different types of throwing

`throw` stops the current path. Later lines in that path do not run. A `catch`, or a Nest exception filter, is what continues. Inside `async`, a throw rejects the promise. `await` surfaces it. Nobody catching it is an unhandled rejection, and in a request it usually becomes the filter’s problem.

```ts
function validateAge(age: number) {
  if (age < 18) throw new Error('Must be at least 18');
  return true;
}
// registerUser(16) never reaches "User registered"
```

The useful question is what the failure **means**, who should see it, and whether repeating the operation is safe.

## Three different failures

**Expected business outcomes:** missing resource, bad input, forbidden, duplicate, illegal transition, rate limit, conflict. Stable `code`, safe message. A `findOne` that returns `null` is an ordinary result.

**Programming defects:** property on `undefined`, a broken invariant. These are bugs.

**Dependency failures:** Postgres down, Redis timeout, a garbage upstream body. You can expect them operationally. They are not “project not found.”

```ts
try { return await userRepo.findOneBy({ id }); }
catch { return null; } // an outage now looks like a missing user
```

Catch when you can recover, retry a failure you understand, translate it for this layer, add context, or release a resource in `finally`. Do not catch everything and return `null` or `false`. Do not log and rethrow at every layer. Do not turn a domain error into “database error” because it happened to be thrown inside a query callback.

```ts
throw error; // same object, same stack
throw new Error('Fetch failed'); // new stack, cause gone
throw new Error('Fetch failed', { cause: error }); // context plus the original
```

Unique violation → repository names that constraint → service throws `DuplicateProjectError` → filter returns `409` and `PROJECT_ALREADY_EXISTS`. A connection failure stays a dependency failure. Do not map every database exception to 409. Services can throw a domain error. The HTTP type belongs at the edge. A custom class earns its keep when callers branch on it. A new class per sentence does not.

The contract shape (stable `code`, safe `message`, `requestId`, no SQL) is in [API design](./api-design.md). Status, in short: 400 invalid, 401 unauthenticated, 403 authenticated but forbidden, 404 absent or hidden, 409 conflict, 422 parsed but unacceptable, 429 rate limit, 500 unexpected, 502 bad upstream, 503 unavailable, 504 upstream timeout. Mapping a validation error or a 429 to 500 makes clients and dashboards lie. `Invalid credentials` is safer than `email exists, password does not`. A 403 vs a concealing 404 is a product choice.

## What the API actually returns

The global filter in `exception-handler.filter.ts` is the live path. Some real Nest 4xx exceptions (Zod `BadRequestException`, a throttled 429, some Svix verification errors) are logged at their real status and then answered with `500` and `Something went wrong.` `InvalidStateError` becomes 500 even when the workflow is locked and the error already has a user-facing message. Logs and the browser disagree. The generic body has no request id.

`toApiErrorResponse` builds the safer shape, including `requestId`, and redacts stacks and provider data. It is tested. The inspection found no production call. Clients accept both shapes. A finished-looking migration can be unused. Legacy errors still return intentional `clientData`. The generic 500 hides SQL mostly by dropping the useful fields too.

`drizzle.service` `execute` and `transaction` do this:

```ts
catch (error) { throw new DatabaseException('Database error', { cause: error }); }
```

A domain error thrown inside that callback becomes `DatabaseException` before a later filter can classify it. `iterate` wraps known Postgres errors instead of everything. The original sits on `cause`, which does not fix the wrong category. Legacy `BaseError` can replace its own stack with the original, so the wrap site disappears. `BusinessError` / `SystemError` keep both, and the inspection found no production throw sites. Whether nested driver errors put query text into logs was not verified.

## Retries

Retry when the failure is likely temporary **and** doing the operation again is safe. Network blip, a full transaction deadlock, 429 with `Retry-After`, upstream 503. Do not retry an unchanged 400, 403, uniqueness conflict, business rule, or bug. An invalid session is not an upstream outage.

Cap attempts and the total time. Exponential backoff (1s, 2s, 4s, then stop) plus jitter. Log the attempt and the final result, not the secret. Unbounded retries storm the dependency.

`chargeCustomer(100)` can succeed and the response can time out. The same idempotency key returns the existing charge. A new key charges again. “I only called it once” is not a guarantee. More of the timeout and backoff mechanics are in [reliability](./reliability.md).

Clerk auth retries **every** thrown error, up to 3 times, at `500 * attempt` ms, with a log that omits the error. The last failure becomes `RequestFailedError` and a 502. The original is kept on `originalError`. Whether a bad session throws, or just returns signed-out and becomes 401, was not verified. Do not claim every bad session is a 502. Fixed delay is not backoff with jitter. Outage, bad credential, and a bug need different policies.

The browser retries a 401 once, after refreshing the Clerk token. If the refresh fails, the original 401 is returned and the mint failure is not logged. Workflow error boundaries sometimes render `error.message`. That is safe only when the message was written for a user.

## Queues and the audit outbox

The outbox is a “packages to mail” list in Postgres, committed with the change that must be audited. A publisher claims up to 100 rows every 5 seconds, with a 60-second lease, and skips a drain that is already running. The lease means one worker owns the row. It does not mean SQS has the message. After SQS accepts, the row is deleted. SQS is the carrier, not the audit archive and not the source of truth. The permanent record is whatever the consumer writes later. That destination was not inspected.

```text
update Project A
→ same DB transaction writes the outbox row
→ publisher leases the row
→ SQS accepts
→ delete the outbox row
→ consumer handles the message
```

Send failed: keep the row, retry with `min(30 * 2^(attempts+1), 24h)`, park after 20 attempts. SQS accepted and the delete failed: the message can be sent again, so the consumer must be idempotent. `sendWithTimeout` races a 15-second timer and does not cancel the SQS call. If setup throws, the publisher can stay disabled while rows pile up. A crash between “commit the business row” and “send” is why the outbox exists. Delete after accept, not after the worker finishes, or a slow consumer blocks the mailbox.

SQS consumers treat `ValidationError`, `BusinessLogicError`, and `ZodError` as non-retryable: they log and `return`. Everything else is rethrown. The log says both “acknowledged and removed” and “fail-fast to DLQ.” Those are not the same. For `@ssut/nestjs-sqs`, a resolved handler likely deletes the message, so a poison body may never reach a DLQ. That library behavior was not verified in this repo’s config. Truncated bodies can be rewritten to `{}` and then fail Zod. Say what you did with the message. Retry the transient ones. Park or dead-letter the permanent ones on purpose.

Export slots are per process (`MAX_CONCURRENT_EXPORTS`, default 3) because a CSV holds a pooled connection. Two pods can each run 3. A bad config fails startup instead of allowing unlimited exports. The Redis lock is `SET NX` plus a random token, and unlock deletes only when the value is still that token, so a late owner does not remove someone else’s lock after TTL. Redis errors retry briefly, then propagate.

## Review questions

- Is this a normal business result, a down dependency, or a bug?
- Does this `catch` recover, translate, or enrich, or does it hide the outage?
- Do the status, the machine code, the log severity, and the user text agree?
- If I retry, can the side effect happen twice?
- Does `return` from a queue handler delete the message or dead-letter it?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| `catch { return null }` is safe | A database outage becomes “user does not exist” |
| Wrapping with `{ cause }` keeps the meaning | The cause is kept. The new type can still be the wrong category |
| Every database error is a 409 | A unique violation can be. A connection failure cannot |
| 4xx logged as 4xx means the client saw 4xx | The live filter logs the real status and can still respond 500 |
| The new error builder is what production sends | It is tested. Inspection found no live call |
| Retry anything that throws | Retry transient failures of an operation that is safe to repeat |
| A timed-out charge failed | The outcome is unknown. Reuse the same idempotency key |
| Clerk should retry every auth error the same way | Outage, bad session, and a bug are different decisions |
| SQS is the audit history | The outbox is the pending-send list. SQS is the queue. The archive is downstream |
| Delete the outbox row after the worker finishes | Delete after SQS accepts. The consumer must tolerate a duplicate |
| `return` after a validation error sends the message to the DLQ | The log says that. A resolved handler may instead delete it. Check the library |
