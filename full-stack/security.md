# Security: auth vs authorization, input validation, secrets

Authentication answers who is calling. Authorization answers whether **this** caller may do **this** action to **this** resource. A valid Clerk session, a signed JWT, or a bearer token does not grant every row. OAuth delegates a login. It is not the project-level check. A bearer token proves possession of a credential and may carry scopes. The business rule is still yours.

Show an id at the door. The id does not open every room. A well-formatted pass is not a key to that room.

**RBAC** is viewer / editor / admin, and those roles are per tenant. Admin of org A is not admin of org B. **Horizontal** escalation is one peer reading another peer’s data. **Vertical** is a non-admin doing an admin action. **IDOR** is `GET /projects/123` changed to `/projects/124` when ownership was never checked.

```ts
const project = await repo.findOne({
  where: { id: projectId, organizationId: trustedUser.organizationId },
});
if (!project) throw new NotFoundException('Project not found');
```

Do not trust `organizationId` from the body. Someone can send a valid id for a company they are not in. Check membership. Deny by default.

Put the checks where they mean something, without copying a useless one onto every line:

| Boundary | Job |
| --- | --- |
| Auth guard | who is this credential |
| Permission guard | may this role do this kind of operation |
| Service or policy | may they touch this resource |
| SQL `WHERE` | the row is in their company even if a check was skipped |

The inspected portfolio path does that. Clerk org id → internal company → authorized collection. A client `collectionId` that conflicts is rejected, and the trusted collection id is what later code sees. `PortfolioGuard` checks the portfolio against the company. `getPortfolio` filters resource **and** company in SQL. `PermissionGuard` maps GET to read and writes to write, unless an admin override applies. That role check is not the ownership check. The guard is not global. The report sampled controllers. It is not an audit of every route, and it is not a confirmed breach. Some denials use 401 where 403 would be clearer. `portfolioId` is typed as a number. Runtime parsing was not shown to be a bypass.

## Validation is not permission

Anything that crosses a boundary is untrusted: the React app, a partner, a queue, a webhook, an admin tool. Frontend checks are UX. TypeScript types do not run on the HTTP body. Parse with Zod or the same kind of schema: body, params, query, headers, files, webhook payloads, queue messages. Types, UUIDs, enums, sizes, ranges, unknown fields.

```ts
const input = createProjectSchema.parse(req.body);
await authorization.requireOrgWrite(authenticatedUser, input.organizationId);
```

Allow the fields you expect. Blocking a list of bad strings is a weak substitute. **Validation** accepts or rejects a value. **Sanitization** rewrites it. **Encoding** makes it safe in the place you output it. Validation does not stop XSS. Encode for that context.

Parameterized queries (`eq`, `and`) are the SQL-injection control. The inspected Drizzle calls looked parameterized. That is not a proof of every query in the repo. Avoid shell strings. Keep uploads to a checked type and size and a constrained path. Resolve paths and keep them under an allowed root.

External ingestion `safeParse`s and returns 400 with field paths. The processor can return 207, 409, or 400, and duplicate detection matches `/duplicate/i` and `/exists/i` in error text. That classification breaks when the message changes. Internal routes opt into `ZodValidationPipe`. There is no global validation pipe at bootstrap. Do not conclude that every route is unvalidated. A Zod failure thrown as `BadRequestException` can still leave the process as a generic 500 because of the exception filter. Validating and telling the client the truth are separate. Empty `{}` is turned into `undefined` so optional-body schemas work. Field-level 400s on the external API are intentional disclosure. Decide that on purpose.

An internal queue message can be stale, replayed, malformed, or stamped with the wrong tenant. Validate it at the consumer. Least privilege applies to workers, admin tools, service credentials, and CI.

## Webhooks

A URL is not a secret. Anyone who can reach it can POST. The provider signs the bytes with a shared secret. You compute the same HMAC and compare. That proves the signed bytes were not edited and that someone with the secret produced them. It does not prove the event is new.

HMAC-SHA256, compare lengths, then `timingSafeEqual`. A normal string compare can leak how much of the signature matched. The signature covers the raw body. `JSON.stringify` of a parsed object can change whitespace and key order, so the bytes differ and a valid event fails, or you verify the wrong input. Capture the raw body before the JSON parser consumes the stream.

A replay sends the same signed body hours later. The signature still matches. A signed timestamp inside an allowed window rejects the old copy. An event id or nonce rejects a duplicate that is still inside the window. A timestamp alone is not exactly-once.

Flagsmith in the inspected handler saves the raw body, checks HMAC-SHA256 with the secret, rejects a missing secret or a length mismatch, then validates with Zod. The verifier has **no** timestamp or replay window. A captured “feature X enabled” can be resent. That can bump a version and notify a **process-local** flag bus, which already does not span pods. A failed Zod parse logs the whole body. The controller then throws a new `RequestFailedError` without `cause`.

Clerk uses Svix headers `svix-id`, `svix-timestamp`, `svix-signature`. Svix checks the signature and the time window. The controller passes `JSON.stringify(req.body)` rather than the stored raw bytes. Whether that mismatches in real traffic was not verified. An unwrapped Svix error can become the generic 500. Webhook routes should not sit behind the user auth guard. The signature is the authentication. Neither signature replaces authorization of what the event is allowed to change.

A bearer token is different. It authenticates **possession of a credential** for later requests. A webhook signature authenticates **one message**.

## Tokens and secrets

`Authorization: Bearer <token>` over TLS. Do not log it. A JWT is header, payload, signature. The signature detects tampering. The payload is readable. Do not put a secret in a claim. Verify the signature, the algorithm, the claims, and then authorize. An unverified `userId` in client JSON is not a session.

**Expiry** ends the token on a schedule. **Revocation** ends it early. A long-lived token that you can revoke still works for an attacker until you revoke it.

External ingestion verifies the bearer signature, looks the token up for revocation, and requires identity and collection claims. Downstream uses the attached `{ collectionId, companyId }`, not a company id from the body. A comment on the method says these tokens **do not expire**. The catch folds bad signature, missing row, id mismatch, and a possible database error into `InvalidStateError` with `tokenForcefullyExpired: true`, then 401 `INVALID_TOKEN_ERROR`. The log calls all of those “forcefully expired.” Another layer wraps with `logData` instead of `cause`. Verification fails closed. The misleading label is the diagnostics bug. Pino redacts `authorization` on the Nest HTTP logger. Other loggers have their own redaction lists (`password`, token, cookies, apiKey). Check each pipeline.

Secrets: passwords, access and refresh tokens, API keys, database credentials, signing keys, OAuth client secrets, webhook secrets, encryption keys. A public API URL, a flag name, and a timeout are config. An OAuth client id is often not secret. The client secret is. Prefer a secret manager or an env var supplied outside git. A Kubernetes Secret still needs access control. It is not encryption by existing.

Separate keys per environment. Rotate after a leak. **Removing a secret from the latest commit leaves it in history. Rotate it.** Keep secrets out of screenshots, tickets, and exception reports. No rotation flow was found in the app code that was inspected, and CI secrets were not audited.

CORS, helmet, and CSRF were not established. The internal API uses `enableCors()` defaults. External CORS might reflect the request origin if an allowlist env is unset. Production env values were not in the report. Cookie-based CSRF is a different threat from bearer tokens. Do not treat “helmet was not in the files we opened” as “the API has no browser protections.”

## Review questions

- Who was authenticated, and which tenant and resource may they touch?
- Did the id in the body get trusted, or only the id from the session?
- Is this check format, permission, or both?
- For a webhook: raw bytes, HMAC, timestamp, and a duplicate id?
- If this token is stolen today, what ends it, expiry or a revocation row?
- Which loggers redact the header, and which only redact some field names?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| A valid JWT means they can delete the project | The token identifies them. The company and the resource still have to match |
| Admin in org A covers org B | Roles are scoped. Deny the other tenant |
| Zod passed, so the write is allowed | Shape and permission are separate checks |
| The React form already validated | Callers can skip the UI. Parse on the server |
| A secret webhook URL authenticates the sender | Verify a signature over the raw body |
| A matching HMAC means the event is new | A replay carries the same signature. Add a time window and an event id |
| `JSON.stringify` is the signed payload | The signature is over the original bytes |
| Clerk and Flagsmith webhooks are the same | Svix checks a timestamp. The inspected Flagsmith verifier does not |
| A signed JWT hides its claims | The signature detects edits. The payload is readable |
| Revocation and expiry are the same control | Expiry ends it on a schedule. Revocation ends it early. This ingestion token has the lookup and, per the code comment, no expiry |
| Every auth failure is “token forcefully expired” | Bad signature, missing row, id mismatch, and a database error are different. The response can still be a generic 401 |
| Deleting the secret from the last commit is enough | It remains in history. Rotate it |
| One redaction config covers every logger | Nest HTTP redacts `authorization`. Other loggers have a different list |
