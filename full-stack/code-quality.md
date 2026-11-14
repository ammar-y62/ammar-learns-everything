# Code quality: refactoring safely, naming, abstractions

Quality is whether the important behavior stays true, who owns that guarantee, and what a future change will cost. A clean diff can still lose an order, publish the wrong tenant’s report, or round emissions wrong.

Ask: what must remain true, where can this fail, which layer owns the guarantee, what evidence exists, and why is the extra mechanism worth it? A smell is a prompt to look. Tests, types, linters, and an AI review are evidence, not proof. The simplest design that meets the real requirement beats speculative infrastructure.

| Word | Means |
| --- | --- |
| Correctness | The specified behavior and invariants hold |
| Maintainability | Behavior can be changed without a treasure hunt |
| Essential complexity | The domain itself (two emissions methods, dependency rules) |
| Accidental complexity | Wrappers and machinery the domain did not require |
| Smell | A structural warning, such as a 1,088-line helper. Not a bug by itself |
| Technical debt | A shortcut with a future cost. Name the trigger that would pay it down |
| Architectural limitation | The design cannot do something (pod-local job state cannot be polled on any replica) |
| Bug | A requirement or invariant is actually broken |

## Readable is not the same as correct

```ts
async function getUser(id: string) {
  return db.user.findUnique({ where: { id } });
}
```

This is a fine service if the contract is “return `null` and let the caller decide.” A NestJS exception filter does not turn that `null` into a 404. Putting validation and `NotFoundException` inside `getUser` is right when **this** function owns those outcomes. One function does not have to own every concern. Someone does.

```ts
async function createOrder(dto: CreateOrderDto) {
  const user = await userService.findById(dto.userId);
  const total = calculateTotal(dto.items);
  const order = await orderRepository.save({ userId: user.id, total, items: dto.items });
  await emailService.sendConfirmation(user.email);
  return order;
}
```

Short, and the email provider can fail the request after the order exists. A retry can duplicate the order unless the write is idempotent. Persist the order, enqueue the confirmation. A crash between `save` and `queue.add` can still drop the email: two writes, two systems. A transactional outbox stores the order and a pending event in one database transaction; a worker publishes later. For an internal dashboard, accepting a rare missing email is reasonable. Say that out loud, and say what would make the outbox worth it.

Review in that order: business invariants, auth and tenant scope, transactions and boundaries, errors and concurrency, contracts and tests, then names and structure. A bad name can be a security bug in context. Style comments that hide a corrupted write are the failure mode.

## Refactoring

A refactor improves structure and keeps observable behavior: side effects, errors, order, rounding, consistency, and performance contracts that callers rely on.

```ts
const eligible = user.isPremium && user.years > 3;
return eligible ? 0.2 : 0;
```

Same rule as the nested `if`, if `years > 3` is really the boundary. Check 3 vs more than 3, nulls, and the cases the contract allows.

1. Learn the contract and who calls it.
2. If coverage is thin, characterize current outputs first. Those tests can record a bug. Preserving it is a choice.
3. Change a seam: a pure function, an adapter, a service boundary.
4. One small purpose. Keep the feature out of the cleanup PR.
5. Types, focused tests, and read the diff.
6. Re-check auth, errors, precision, write order, transactions, cache invalidation, and the call sites that do not look like the function you renamed.
7. Compare to the requirement, not only to the old code.

Skip the refactor when it is taste, when you cannot verify it, when the code is stable and risky, or when the feature cannot pay for the proof.

An agent can split a 400-line emissions function into 12 helpers and leave every existing test green while rounding and special cases move. Existing tests often restate the current formula. Check representative inputs, units, nulls, historical methodology, and side effects against an expected result you did not copy from the implementation.

A tested feature that follows local patterns inside a 600-line service can merge. File a separate refactor. Ask for a targeted split first only when **this** change adds an unacceptable risk or deepens a boundary that is already failing.

## Names

Name the business fact: `emissionReport`, `calculateAnnualEmissions`, `findReportById`. `data` and `processData` do not. A query-shaped name should not hide a write. `Manager` / `Handler` / `Helper` are fine only when the responsibility is still obvious.

Use the same term in React, Nest, shared models, and the database. Booleans read as `isApproved`, `hasPermission`, `canEdit`, `shouldRetry`. A very long name often means the function has two jobs. Block a review on material ambiguity, not on every synonym.

## Abstractions and DRY

An abstraction is a contract that hides mechanism and still tells the caller about consequences that matter.

```ts
const emissions = calculateFacilityEmissions(facility);
```

`dataProcessor.getManager().executeHandler(facility)` is layers without a promise. Extra types, hidden control flow, and a shared contract are the cost.

```ts
function calculateMethaneEmissions(volume: number) {
  return volume * METHANE_FACTOR;
}
function calculateCO2Emissions(volume: number) {
  return volume * CO2_FACTOR;
}
```

They look the same today. Regulations can move them apart. A generic `calculateEmissions(volume, factor)` becomes a lie if it welds two rules together.

- Repeated **code shape** can be healthy when the concepts change for different reasons.
- Repeated **knowledge** (the same rule written twice) goes stale.
- Rule of three is a hint, not a quota.
- Share stable mechanics (unit conversion). Leave domain workflows that have their own reasons to change.

Abstract what changes together. Inheritance fits a real shared contract. A base class that forces unrelated children to move together does not. Composition (`MethaneCalculator` uses `ConversionService`) keeps the dependency visible and easier to replace. Adapters wrap providers. Repositories hide persistence. Services hold cohesive rules. A helper with many boolean flags is usually several decisions pretending to be one.

**Workflow state** (`BaseWorkflowStateService.save`): assert the state, refuse archived workflows, invalidate downstream data when an earlier step is re-edited, save, check constraints, `afterSave`. L4, TDI, measurement, OGMP, and reconciliation register state services; the factory fails closed if one is missing. Seven type parameters are expensive to read. The shared lifecycle is still the right place for invariants every workflow must keep. A change to the base hits all of them. A change inside one state service does not. Do not copy the lifecycle per workflow just to avoid the base, and do not let an agent “clean up” the base.

**Downstream invalidation:** a child edit can clear OGMP parent / reconciliation results and step the parent backward. L4 and TDI are siblings. Editing L4 must not wipe TDI, and it may invalidate reconciliation that depends on both. The branches are explicit because a stale-downstream bug already happened. `saveData` on the child does not show the parent write; follow the invalidation hook. A dependency map and tests beat a new inheritance tree. An agent that deletes the “special cases” can delete a sibling result.

**Partial write (not proven):** `saveCustomEfSelection` updates emission factors, then archives measurement snapshots. If those two writes are one business fact and nothing wraps them, a throw on the second leaves the first committed. Repositories may already share a transaction, or the workflow may recover. Check that before adding a transaction around all of `BaseWorkflowStateService.save`. A blanket transaction there couples parent and child repositories. Share a transaction across the two operations that must commit together.

**Charts:** `toPoint` / `toMeasureSeries` and the Zod model in `libs/models` are the contract. Non-finite numbers become `null` instead of `NaN`. The endpoint stays thin. One chart that needs different null behavior gets its own mapper, not a flag on the shared one. `libs/models` is a coordination surface: frontend and backend move together.

**Pagination** (`useTdiPaginatedTable`): `loadingInitial | loadingMore | ready | error | loadMoreError`. Initial failure has no table. A later page failure keeps the rows and retries that page. The tab stays mounted, so it may not refetch. The fetch key includes sort, so page 2 of the old sort is not appended. Offset paging fits a completed inventory snapshot. The same pattern on mutable rows is a different problem. EIPS-5203 sorted on the server because sorting the first 50 client rows misrepresents the set.

**Spatial extrapolation:** `calculate-extrapolated-error-term` is pure and easy to test. The Arquero pipeline (site groups, populations, samples, unmeasured sites, scale, uncertainty) rebuilds tables because some `derive` / `select` steps overwrite structure. Do not delete that as noise. Repeated joins can drift. A null-key sentinel can merge distinct unknown groups. A zero denominator would go non-finite if upstream allows it; that path is not established. Tests that recompute the same formula are not an independent oracle. Extract named steps when you can keep join order. The pure helper is a safer edit than the pipeline.

**Emission-factor helper** (~1,088 lines): method selection, technology, rollups, display formatting, and snapshot writes share one injectable. Discriminated selection types are the good part. Display formatting is why UI PRs collide with SQL. Extract pure `formatEfsForDisplay` (and the level formatters) before new services. Do not split on `public` vs `private` or on line count. Split when there are separate reasons to change.

**Filters** (`createEqFilter`): `undefined` means no predicate, `null` means `IS NULL`. SQL `= NULL` is not that. `ILIKE` escapes `%` and `_` so user text stays literal. That convention belongs in one place. The ~1,000-line module also holds unrelated domain families, so it is a wide conflict surface. Keep the core predicate rules shared. Move a domain family out when it has its own vocabulary and tests, not because the file is long. Protect: `null` → `IS NULL`, a literal `%` in search, `undefined` → no filter. An agent that “unifies” null and undefined changes the query.

**Lab scoring:** worker threads, chunks of ~2,000 rows, progress in a process `Map`. A duplicate `startJob` key returns without new work. Another replica can be polled and miss that map. A restart drops it. Documented, and acceptable while the feature stays in the lab. The trigger to add a queue or persisted jobs: it leaves the lab, or it needs multi-pod progress or crash recovery. Adding Redis before that decision is the overbuild.

## Review questions

- Who owns validation, the missing-entity response, and the tenant check?
- If the second write throws, what is already committed? Is that one business fact?
- Is this duplication the same rule, or two rules that only look alike?
- What is the trigger that would make this debt worth paying?
- Which tests encode an independent expected result, and which restate the code?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| The shortest function is the best one | The owner of each outcome has to be explicit. A filter does not turn `null` into 404 |
| Email failure should fail the order | Save the order, send mail aside. Outbox only when a lost mail is unacceptable |
| Green tests mean the refactor preserved behavior | They miss rules they never stated. Rounding and special cases need their own oracle |
| A 600-line file blocks the feature PR | Ship the focused change. Refactor separately unless this diff adds the risk |
| Similar formulas should be one function | Methane and CO2 can change for different reasons. Share stable mechanics |
| Always wait for a third copy | Rule of three is a hint. Share a rule that is actually the same knowledge |
| A base class is always too much | The workflow `save` lifecycle is a real shared invariant. Editing that base is the expensive part |
| Always wrap `save` in one transaction | Only the writes that are one invariant. A blanket transaction couples unrelated repositories |
| A long file should be split by line count | Split by reasons to change. Keep null vs `undefined` filter semantics in one place |
| In-memory job progress is a bug to fix now | It is a stated lab limit. Replace it when multi-pod or durability becomes a requirement |
