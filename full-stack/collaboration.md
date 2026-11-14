# Collaboration: PR reviews, commit hygiene, splitting work

A review checks the behavior and the risk, then the formatting. Collaboration also shows up in module boundaries: a shared 1,000-line helper is a scheduling problem, not only a style problem.

## What to review

1. Purpose, user-visible change, acceptance criteria.
2. Contracts, modules, and the data flow.
3. Authorization, tenant scope, transactions, concurrency, errors, retries, providers, precision.
4. Edges and existing data.
5. Tests that would fail if the rule broke.
6. Operability, performance, and whether the change matches local patterns.
7. Comments sized to the risk.

**Blocking:** a real defect or an invariant you cannot show is enforced. **Suggestion:** worth doing, not required to merge. **Nit:** taste. A useful comment names the failure, the consequence, and a concrete next step.

> If two requests pass this existence check before either insert, you can get duplicates. A unique constraint, and handling that violation, would close it.

```ts
@Post('reports/:id/publish')
async publishReport(@Param('id') id: string, @Req() req: RequestWithUser) {
  const report = await this.reportService.findById(id);
  if (!report) throw new NotFoundException();
  await this.reportService.publish(id);
  return { success: true };
}
```

Reports belong to organizations. This handler loads by id and publishes without an obvious company check. That is worth tracing. It is not yet a proven hole: a guard, the service, or the repository may already scope by company. The snippet does not pass the user into `publish`, so ask whether that path checks the caller’s company. A cross-org publish is an object-level authorization bug if nothing else stops it.

The API’s client payload is a boundary too. `toApiErrorResponse` sends status, code, type, user message, optional details, and a request id. Unknown errors become `INTERNAL_ERROR`. Stacks, SQL, and provider text stay inside. Auth takes company and collection ids from the verified JWT, not from a body field. Legacy `clientData` forwarded as `details` can still leak whatever used to be put there. New `BusinessError` / `SystemError` types can sit beside the old ones. EIPS-5037 split the model, serializer, classifier, and tests into reviewable commits instead of rewriting every throw. Tests should keep Zod dumps and `logData` off the wire.

## Size and how to split

A smaller coherent PR is easier to test, revert, and actually read. A huge diff hides the behavior change.

- **Vertical slice:** one workflow from UI through API to data. Two full-stack developers can each own a reporting workflow once the shared contract exists.
- **Horizontal slice:** frontend, backend, or schema, when the dependency or the skill split is the real constraint.
- Agree the contract first. `EmissionsReportResponse { id, totalEmissionsKg, status: 'draft' | 'published' }` stops one side shipping tonnes.
- Intermediate states should build. Feature flags, compatible migrations, and staged activation make that possible.
- Do not slice so thin that every PR is unusable without the next three.
- Cleanup that the feature does not need is a separate change. A small refactor that the feature cannot land without stays in the PR.
- Heavy shared infrastructure may need one coordinated PR before the slices diverge.

`libs/models` chart schemas are that shared surface. A null-handling change ripples across charts. Move the contract with both consumers, or give the odd chart its own mapper.

Tight coupling and a god service force everyone through the same file. Stable module edges let people ship without a meeting. A shared util helps until every team’s change lands there. Frontend/backend splits use specialists. Vertical slices produce a shippable outcome. Pick from the dependency, not from a slogan.

## Commits

A coherent commit helps `blame`, `bisect`, and revert. `Add emissions validation` beats `final2`. The body should say why, and which tradeoff was accepted.

Squash fixups when the PR merges as one change. Keep separate commits when a later reader needs the steps. Rebase rewrites history; do not casually rewrite commits other people have based work on. In a small squash-merged PR, a clear description and a clear resulting commit matter more than a perfect private history.

## Who does what when an agent is in the loop

Repo instructions (`AGENTS.md`, `CLAUDE.md`, Cursor rules, skills, `docs/standards/code-review-policy.md`) already split the work: the author prepares a focused PR and self-reviews, an agent does a first pass on repeatable issues, a human owns business rules, side effects, architecture, and contracts. The PR template asks for the reasoning, the decision, the tests that ran, and the scope. Overlapping global rules drift. A site-matching rule belongs next to site matching: use `AnthropicJsonService`, validate with Zod, do not log uploaded rows, do not retry schema failures, keep the document-delimiter handling. A global “transaction around every save” would be wrong for workflows that do not share one transaction.

## Review questions

- Can I state the user-visible change and the invariant it must not break?
- Did I trace tenant scope through the guard, the service, and the query, or only the controller?
- Is this feedback blocking, a suggestion, or a nit? What happens if we ship as-is?
- Does this split still build, and did we agree the contract before the slices diverged?
- Is this cleanup required for the feature, or a second change?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| Review is formatting and line count | Start from the behavior, the tenant boundary, and the writes |
| A missing check in the controller is a confirmed vulnerability | Trace the guard, service, and repository before calling it proven |
| Smaller PRs are always better | The slice still has to be coherent and buildable. Agree shared contracts first |
| Always split frontend and backend | Vertical slices fit two full-stack owners. Horizontal fits a real dependency or skill split |
| Block the feature until the 600-line file is rewritten | Approve the focused change. Separate the unrelated rewrite |
| Commit subjects are optional | They are how blame, bisect, and revert stay usable. Say why in the body |
| History must be perfect before review | A squash-merged PR needs a clear description and a clear resulting commit |
| The agent review replaces the human | The agent flags repeatable issues. A person owns rules, side effects, and risk |
