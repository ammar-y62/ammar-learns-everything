# Threading

Concurrency is about whether overlapping work can break an invariant. Parallelism is about two things running at the same instant. On one CPU, concurrent tasks take turns. On several cores they can run together. More threads do not mean more throughput. Context switches and extra workers compete for CPU and memory. A task that never gets a turn is starvation. A task that keeps retrying and never finishes is livelock.

| Word | Means |
| --- | --- |
| Process | Its own memory. Two Node processes or two pods do not share a `Set`, a `Map`, or a mutex |
| Thread | An execution sequence inside a process. Shared mutable memory needs synchronization |
| Worker | Something that does jobs. An SQS consumer is a worker. A `worker_threads` Worker is a thread. Those are different |
| Stack | The active calls |
| Heap | Objects the variables point at |

Node `worker_threads` get their own JS heaps unless you explicitly share memory (`SharedArrayBuffer` or a transfer). Do not assume every object is visible to every worker.

Three Nest pods each have `const processingIds = new Set<string>()`. Pod A adding `job-123` is invisible to Pod B. A mutex inside the process has the same limit. Two threads that truly share `{ balance: 100 }` and both do read-modify-write (`+= 10` and `-= 20`) can lose an update. `counter++` is several steps unless the platform makes that step atomic.

## The event loop

Application JS usually runs on one main thread. That thread can still have many requests in flight. `await database.query(...)` suspends **that** async function while the database and the OS do I/O. Other requests continue. A synchronous CPU loop does not yield, even inside an `async` function. `performHeavyCalculation(data)` after an `await` is what blocks other JS. The query wait does not.

```ts
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
// A, D, C, B
```

The call stack runs synchronous JS. Promise continuations (microtasks) run before the timer in this example. `setTimeout(fn, 0)` schedules a callback. It does not run `fn` now. libuv runs the loop and a small thread pool (default four) for some filesystem, crypto, and DNS work. Network sockets are usually nonblocking I/O, not one thread per connection. Use a worker thread or another process for heavy CPU. Do not add one for an ordinary HTTP or SQL call. Child processes isolate memory and talk over IPC. Worker threads are separate JS execution with message passing.

The phases of the loop, and preemptive versus cooperative scheduling, were not worked in detail.

## Races

A race is a wrong outcome that depends on interleaving. One JS thread still races, because `await` lets another request touch the same database, Redis key, or queue.

```ts
async function withdraw(amount: number) {
  const balance = await getBalance();
  if (balance >= amount) await updateBalance(balance - amount);
}
```

Balance is $100. Two requests each withdraw $80. Both read $100, both pass, both write $20. Both look successful. The fix is one conditional update in the database, which is the shared coordinator:

```sql
UPDATE accounts
SET balance = balance - 80
WHERE id = 1 AND balance >= 80;
```

Zero rows means the second withdrawal lost. A mutex in the Nest process does not see the other two pods.

## What actually protects the invariant

| Tool | Protects | Limit |
| --- | --- | --- |
| Local mutex | One critical section in this process | Other pods have their own |
| Semaphore | At most N at once (export slots, a pool) | Same scope problem if N is per process |
| `SET NX` / conditional `UPDATE` | One winner at the system that runs the command | The key or row has to be the real resource |
| Optimistic version | Write only if `version` is still the one you read | A conflict means reload or retry. Two first inserts need a unique constraint. A failed insert can abort the whole Postgres transaction unless you use a savepoint |
| `SELECT … FOR UPDATE` | The row stays locked for the **transaction** that took it | An autocommit lock ends before the next statement |
| Advisory lock | A business key that is not one row (a name that must be unique across several tables) | Every writer has to take the same lock |
| Idempotency key | The same logical operation, including a retry | Uniqueness has to live in a shared store |

A distributed lock needs an atomic acquire, an owner token, an expiry, and a delete that checks the token. That compare-and-delete stops a late owner from removing someone else’s lock. It is not the same as a fencing token, which stops the stale owner from writing after the lease moved on. If the process dies, the lock sits until TTL. Refresh the lease only while the work is still yours.

Deadlock: A holds lock 1 and waits for 2, B holds 2 and waits for 1. Take locks in one global order. Retry a transaction that the database aborted. Do not blindly retry a payment that already left the process.

`await Promise.all(users.map(processUser))` starts every call. Ten thousand queries exhaust the pool. `p-limit` (or a batch) caps how many run. Mapping thousands of tasks still allocates the promise list. A queue or an iterator is cheaper for a huge stream. Limit **locally** when the scarce thing is this process (a connection this pod holds). Limit in a **shared** store when the scarce thing is global (one job, one name, one balance). A local cap is not a bug just because another pod has its own cap.

On one event-loop thread, this cannot be interleaved by another callback, because nothing awaits between the check and the increment:

```ts
if (active >= limit) throw new TooManyRequests();
active++;
```

That atomic stretch is local to this JS context. It does not cover other pods or shared memory in a worker thread.

## Queues

Producer, queue, consumer, ack. At-least-once delivery means a crash after the side effect and before the ack runs the job again. A charge then a crash can charge twice. The same idempotency key has to make the second run return the first result. A handler that returns normally can ack and delete the message even though it logged an error. Whether that message reaches a DLQ depends on the library and the redrive policy, which was not inspected outside the repo. See [throwing](./throwing.md) for the import consumer that logs “fail-fast to DLQ” and then returns.

## In this codebase

These are from a static inspection, not a two-pod replay.

**Inventory names.** Uniqueness spans L4, OGMP, Top-Down, and other tables in one collection, so a unique index on one table cannot do it. `buildAcquireInventoryNameLockSql` takes a transaction-scoped advisory lock on `(collectionId, inventoryName)`, then re-checks and inserts in that same transaction. A hash collision might serialize two unrelated names. It does not allow a duplicate. Tests check that the lock and the write share a transaction. A real two-session race test was not found.

**Investigation writes.** `version = expectedVersion` plus an increment stops a lost update. `version = 0` means “no row yet.” A unique constraint rejects two first inserts. A savepoint absorbs that conflict inside a batch. The ownership `SELECT FOR UPDATE` runs in its own autocommit `execute`, so the lock is gone before the write transaction. Do not call a collection-move hole confirmed. Whether collection membership can change in that gap was not verified. Deletion is covered by a foreign key.

**Framework rollup.** Lock the framework parent before changing a source and recomputing the total. Otherwise two source updates each total from stale siblings, and the last write wins. Locking framework before source is also the deadlock order. Nested transactions and re-entrant locks still need care.

**Bulk investigation.** `SET key randomToken EX ttl NX`, delete only if the token matches, refresh the lease while chunking. `activeRuns` exists only on the pod that took the job. Progress in Redis is visible to other pods. Shutdown waits about 8 seconds and **keeps** the lease so a second worker does not overlap. If the wait outlives the TTL, that protection ends.

**CSV exports.** The limiter is the synchronous check-then-increment above, default 3, `finally` decrements. It protects this process’s pool while a stream holds a connection. Cluster load is replicas times that cap.

**Site-matching scores.** Worker threads run CPU scoring off the request thread, in chunks of about 2,000. The pool grants a slot synchronously. `activeJobs` and cancel handles are on that process. Another pod does not see them. A TODO treats that as acceptable for a lab feature. Cancellation is ordered so a late result does not write after cancel, on the owner process.

**LDAR simulation JSON.** Replacing the whole JSON row can lose an update. A row lock and `computeNext` stay in one transaction. S3 copies run at most five at a time **outside** the lock, then one locked metadata update, so the database lock is not held for the copies. A crash between the copy and the metadata update can orphan an object. Recovery via stale markers was discussed and not fully verified.

**Unit of work.** `AsyncLocalStorage` carries the transaction for the async flow. Nested work joins it. A savepoint is optional. After the context is completed, further use is rejected. You stop passing `tx` through every function, and the owner of the transaction becomes easy to miss. `iterate()` holds one connection. Do not interleave other queries on it. `Promise.all` of savepoints on the same transaction is unsafe. Network calls stay outside the transaction.

**Audit outbox.** The business change and the audit intent commit together. The publisher sends later. A crash before send can retry. A send that succeeds before the row is marked published can deliver twice. `operationId + chunkIndex` is the intended consumer key. The consumer upsert was not verified. Oversized row images are truncated to fit SQS, which is a known loss of audit detail.

**React DQI save.** One save in flight. A newer edit is coalesced instead of started in parallel. Confirmed server state is separate from the props that rendered the screen. On failure, revert to the confirmed snapshot, not to a stale prop. `SourceRefreshError` can mean the write landed and the refresh failed. Treat the snapshot you sent as confirmed.

## Review questions

- What is the resource, and which pods or threads can touch it?
- What invariant breaks if two of them interleave?
- Is the lock, the version check, or the unique key held for the whole critical section, in a store they both use?
- If this process dies after the side effect and before the ack, what runs twice?
- Is this cap protecting a local pool, or claiming a job the whole cluster must run once?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| One Node thread means one request at a time | `await` yields. Other requests run. A tight CPU loop does not yield |
| `async` makes a `while (true)` safe | The loop still owns the main thread until it finishes |
| A `Set` or mutex in the service stops duplicate jobs on three pods | Each pod has its own memory. Claim the job in Postgres or Redis |
| Check the balance, then write it | Both requests can read the old balance. Put the condition in one `UPDATE` |
| `FOR UPDATE` anywhere in the function is enough | The lock lasts for that transaction. Autocommit releases it immediately |
| Compare-and-delete is a fencing token | It stops a late unlock from deleting the new owner’s lock. It does not stop the late owner from writing |
| `Promise.all` means “5 at a time” | It starts all of them. Cap it when the pool or the API cannot take the burst |
| A per-process export limit is a distributed-lock bug | It matches a per-process connection pool. A per-process job claim does not match a cluster-wide job |
| The queue will not run the charge twice | At-least-once delivery will, unless the charge key is idempotent |
| Returning after logging an error dead-letters the message | A resolved handler can ack and delete it. Check the library and the redrive policy |
