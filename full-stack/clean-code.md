# Clean code: boundaries, side effects, and change

Clean code is code the next person can change without breaking an invariant they could not see. Short functions, more interfaces, and more patterns are not the definition. A name, a side effect, and a failure should be obvious. The judgment version of this, including when not to abstract, is in [code quality](./code-quality.md). Layering is in [backend architecture styles](./backend-architecture-styles.md). Those are related. They are not the same task.

## Functions

Keep one readable sequence when the steps are the workflow, and put the details in named functions:

```ts
async function processReport(report) {
  validateReport(report);
  const emissions = calculateEmissions(report);
  await saveReport(report, emissions);
  await generateAndSendReport(report);
}
```

Extract a function because it is a concept, not because the line count crossed a number. Guards beat a pyramid when the early exits are real refusals:

```ts
if (!user) return;
if (!user.active) return;
if (!user.canEdit) return;
update();
```

Many exits get hard to follow when each of them must release a lock or finish a write. `generateReport(report, true, false, true)` hides the decision. A small options object (`includeCharts`, `sendEmail`, `saveToS3`) names it. A single bag that contains the user, the transaction, the logger, and the file client hides the dependencies instead.

## Side effects and names

A pure function returns the same output for the same input and does not change anything else. Writes, HTTP, logs, mutating an argument, and updating a module global are side effects. Put the arithmetic where a test can call it without a database. Keep the I/O at the edge.

```ts
function calculateEmissions(measurement) {
  const result = measurement.rate * measurement.hours;
  measurement.result = result; // the caller’s object changed
  return result;
}
```

The bug is the hidden write, not the multiplication.

`retentionDays` and `activeUsers` beat `d` and `u.a`. A comment should say why: a lock order, a retry cap, an invariant, a tradeoff that looks wasteful. A comment that repeats the next line goes stale. Name the threshold that carries a rule (`MAX_RETRIES = 3`). Leave an obvious literal alone.

DRY applies to one business rule written twice. `hours * rate` for cost and `hours * factor` for emissions can look identical and still be allowed to change apart. Two Nest validators that look alike and enforce different rules stay separate until they share a meaning. A generic processor that exists so the duplication goes away often costs more to read than the two copies.

`catch { return null }` around `findReport` turns a database outage into “not found.” Absence is an empty result you handle on purpose. A connection failure stays a failure. `finally` is for a resource you must release, not a decoration on every function. How those errors should be typed is in [throwing](./throwing.md).

Passing the repository, the calculator, and the clock into the constructor makes the dependencies testable. A helper that reaches for a global client, `process.env`, or the current user hides them. Nest’s constructor is the usual place they show up. An ambient transaction (`AsyncLocalStorage`) is a chosen exception: less parameter noise, and you can use the transaction after it has finished if the lifecycle is unclear. Document that, and do not start network calls inside it.

## Tests, speed, and leaving code alone

Make the behavior correct and visible, then optimize a cost you measured. A blocked event loop, 10,000 simultaneous queries, and an exhausted pool are reliability failures, not polish. See [threading](./threading.md).

Test the invariant a caller can observe. A test that asserts private call order breaks when you rename a helper and still pass when the balance goes negative. Race tests have to force the overlap and then read the durable row. One happy-path unit test does not show that two pods are safe.

A 400-line service that rarely changes and has strong tests is not an automatic rewrite. Weigh how often it changes, what a mistake would cost, and whether you can prove the new shape. A smell is a prompt. It is not a ticket by itself.

The DQI save hook is the clean-code version of a race: one in-flight request, the latest draft kept, confirmed state stored separately from props, failure restored from that confirmed snapshot. The next reader can see which value is allowed to win.

`BaseCalculationService` is the opposite kind of shortcut. The default post-check casts `unknown` to the output type. The pipeline looks uniform, and the check does not happen unless a subclass replaces it. A uniform template that skips the guarantee is not cleaner.

## Review questions

- Can I name the side effects without reading the callees?
- Is this duplication one rule, or two rules with the same shape?
- Does this `catch` preserve the difference between “missing” and “down”?
- Would a behavior test fail if the invariant broke, or only if a private method was renamed?
- Is a rewrite cheaper than the next change, or only more fashionable?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| Fewer lines means cleaner | A readable workflow that calls named steps is cleaner than a pile of tiny functions with no names you can trust |
| Boolean flags are fine if the function is short | `true, false, true` forces the reader to open the definition |
| Mutating the input is okay if you also return it | The caller’s object changed. That is a second result |
| Similar lines should be one helper | Merge them when the business rule is the same and will change together |
| Comments are clutter | A comment that records a lock order or a rejected alternative saves the next debugger |
| Returning `null` from `catch` is simple | It makes an outage look like a missing row |
| Clean architecture means more folders | Clean code is local clarity. Architecture is dependency direction. Extra layers without a boundary to protect are weight |
| A slow function is only a performance ticket | Blocking the event loop or opening every query at once breaks other requests |
| A long, stable, tested service must be split | Split it when the next change is risky or frequent enough to pay for the proof |
| One request in a unit test shows the race is handled | Overlap two writers, then read what was stored |
