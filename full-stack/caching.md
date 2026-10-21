# System design: caching, TTLs, cache invalidation

Caching stores expensive/repeated work (queries, APIs, calcs, aggregations, permissions, assets). It is **not** “make it faster.”

**Trade:** latency and less load **for** staleness, invalidation, keys, concurrency, extra failure modes.

Don’t start with “can we cache this?” Start with: what problem, how much reuse, how stale is safe, is the complexity worth it?

## Cache vs source of truth

SoT is authoritative (Postgres users, Flagsmith flags). Cache is a **disposable derived copy**. If you `DEL` the key, can the app rebuild it? Yes → cache. No → Redis is **state** (sessions, locks, queues, rate limits, site-matching scratch).

## Where

Browser (`Cache-Control`), frontend (`staleTime`), **process** `Map` (one pod), **Redis** (shared pods), DB/OS page cache (Redis in front of every query may do nothing), CDN.

A **pod** = one backend instance with its own memory. Users are load-balanced; Pod A’s `Map` is not Pod B’s.

## Cache-aside

Miss → SoT → populate. Lazy: only what was asked. SoT stays authority; cache can vanish.

**Hit rate** = hits / lookups. 99% hits serving **wrong** data is still wrong. Also watch cache latency, DB fallback latency, evictions, memory, errors, key count, TTL mix.

## Writes

| Pattern | Idea | Watch |
| --- | --- | --- |
| Aside + write-around | Write DB, **delete** cache; next read fills | Simple default |
| Write-through | Write DB **and** cache | Split brain if one fails / tx rolls back |
| Write-behind | Cache first, DB later | Don’t for money/permissions |
| Write-around | Don’t pre-warm unused keys | |

After a DB **commit**, invalidate. Never treat Redis as in the same tx as Postgres. If `DEL` fails after commit → stale until TTL; outbox only if invalidation must survive crashes.

Read-your-writes: `update` then `get` from cache can return **old**. Return the written row, or invalidate then read, or skip cache.

## TTL

TTL = **how long you will serve a possibly stale answer**, not “how long Redis keeps bytes.” Expiry → miss → refill. Does not auto-refresh.

Short TTL = fresher, more SoT traffic. Long = hits + staleness. **Staleness budget:** countries hours; dashboard minutes; auth ~0.

**TTL + explicit invalidation.** Forgot `DEL` → TTL still heals.

**Jitter** (`300 + random(60)`) so many keys don’t expire together. Does **not** fix 1000 requests missing **one** hot key (stampede → single-flight).

## Invalidation and keys

Invalidation is a **dependency graph**: `user:42` may dirty team, company list, dashboard, permissions.

Keys: namespace + **every input that changes the result** (`projects:17:status:active:page:2`). User/tenant in the key or you leak/wrong-scope. Version prefix (`v21:user:42`) = stop reading `v20`; old keys TTL away. High cardinality (`search:<every filter>`) → memory, no reuse.

Fine-grained (`user:42`) = easy invalidate, more ops. Coarse (`company:17:users`) = one read, one write nukes the list. Derived (`dashboard:company17`) = huge win, hard invalidate.

**Good cache:** expensive, repeated, few writes, clear SoT, acceptable stale, simple key. **Skip:** cheap, hot writes, strict freshness, one-off, huge blobs, tangled deps. Index / fix N+1 / paginate / precompute first.

## Concurrency and failure

Stampede: hot key dies → everyone hits DB. Single-flight: one rebuilds, others wait. Local `Map` of in-flight promises is **per pod**.

Race: A reads old DB, B writes+invalidates, A writes **old** into cache. Concurrent writers: DB ends at B, cache at A. Prefer **delete** over write-through. Versions, CAS, locks, short TTL, or don’t cache correctness-critical values.

Redis down: performance cache should **fail open** to SoT (slower, correct) — unless SoT can’t take 20× load. Short Redis timeouts. Auth that can’t decide → **fail closed**.

Tests: hit, miss+fill, invalidate, Redis down, stale cases, **isolated** keys. Debug: DB vs Redis vs key vs remaining TTL vs **which pod** vs tenant dim.

## Local vs Redis vs L1/L2

In-memory: fastest, not shared. Redis: shared invalidate, network + ops. L1 memory → L2 Redis → DB: another invalidation surface each layer.

## Codebase patterns

- **Feature flags:** cache-aside on Flagsmith. Key `feature-flags:v{n}:{org}:{user|anon}`, blob TTL ~1h; **version counter has no TTL**. Webhook → bump version (not eager rebuild of every org/user). Next request misses `v21` → Flagsmith. Stampede on bump. Stale-on-Flagsmith-down is availability; a **kill switch** may need fail-closed. Wrapper **requires TTL** on normal `set` (no immortal keys); version uses a different API + Lua.
- **Debug logging:** hot-path local `Map<org, bool>` + Redis version check ~once/60s while used. Local = speed; Redis = “your Map is old.” ~1 min stale OK (ops logs, not auth).
- **Webhook + SSE:** Flagsmith hits **one** pod. Redis version is shared (all pods eventually correct). In-process RxJS/SSE only notifies **that** pod’s browsers. Scale SSE → pub/sub.
- **Site matching:** Redis **is** the DB (session/rows/progress). No Postgres fallback. TTL ~24h = **session lifetime**, not cache staleness. Keys include org+session. Risks: RMW, partial multi-key, sibling TTLs. Local job `Map` ≠ distributed lock (`SET NX EX`). Cancel on Pod B vs work on Pod A = split-brain. OK if the lab assumption is single-instance/ephemeral — not if you scale.
- **LDAR ZIP:** don’t cache **mutable drafts** (invalidation cost). Cache/S3 **frozen** completed artifacts. In-pod single-flight; cross-pod double-build accepted (idempotent).
- **Primary import `expiresAt`:** not Redis TTL. Cron deletes later; reads may still return “expired” rows unless `WHERE expires_at > NOW()`. Logical expiry ≠ garbage collection.
- **React `cache()`:** request-scoped memo. `{ pageSize: 50 }` twice is **two refs** → may not hit. One caller → no reuse → no win.
- **S3 client pool:** resource reuse, not data cache. Key must include every identity input (region/endpoint/creds); same access-key ID after secret rotation can reuse a stale client.
- **OGMP:** skip `revalidatePath` if the user is navigating away (refresh races the **old** route). `no-store` fetches already uncached. “Always invalidate after write” is not always right.
- **Clerk email:** uncached on purpose. JWT or webhook sync may beat Redis (`clerk-email:{userId}`, not org).

## Junior traps

Redis ≠ always faster. Cache without measuring. Treat cache as SoT. Forget stale/invalidate/tenant in key. Infinite TTL. Local `Map` as if shared. Ignore stampede and Redis death. Cache cheap/one-off. Assume any `expiresAt` is Redis TTL.

**If this cache vanished, went stale, or took 1,000 simultaneous misses, do I know what happens?**
