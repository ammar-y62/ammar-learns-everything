# AI coding: verifying generated code, avoiding blind trust

Generated code is a proposal. You still own the architecture, the business rule, the security decision, and what production does.

## Where it helps, where it drifts

Useful: boilerplate, repetitive edits, finding call sites, a first test, a migration plan, a constrained refactor, a bounded feature, a diff summary, “how does this repo usually do this?”

Risky: vague requirements, rules that live in people’s heads, security and tenant scope, transactions, races, distributed consistency, numeric precision, error semantics, local conventions, generic abstractions, and deleting something that is only referenced dynamically. SDK calls go stale. Hidden production assumptions do not appear in the prompt.

## A small function with five holes

```ts
async transferBalance(fromId: string, toId: string, amount: number) {
  const sender = await this.userRepo.findOneBy({ id: fromId });
  if (!sender || sender.balance < amount) throw new BadRequestException();
  await this.userRepo.decrement({ id: fromId }, 'balance', amount);
  await this.userRepo.increment({ id: toId }, 'balance', amount);
}
```

Decrement can commit and increment can throw. Two transfers can both read a sufficient balance and overspend. Amount can be zero or negative, the recipient can be missing, and the caller may not own `fromId`. A transaction fixes the crash window. It does not by itself stop the race. That needs a conditional update, a lock, or a constraint.

## How to check a diff

1. Write the intended behavior and invariants in your own words.
2. Read the important hunks and trace the data.
3. List the assumptions about rules and existing code.
4. Check library calls against the version this repo actually uses.
5. Auth, tenant isolation.
6. Transactions, write order, concurrency, retries, timeouts, cache invalidation, state transitions, errors.
7. Types, lint, focused tests, and the integration that matters.
8. Add an edge case the generator did not invent from its own code. Exercise the user path.
9. Performance, metrics, rollout, rollback, when those are in play.
10. Ask what could still be wrong, and what evidence would show it. Do not ask only for confirmation.

An emissions refactor across 18 files can pass 240 tests, `tsc`, and ESLint while SQL, error mapping, and rounding move. Inspect those hunks and add regression tests aimed at them. Another agent’s “LGTM” is not that inspection.

## Tests that agree with the bug

```ts
function calculateDiscount(price: number) { return price * 0.15; }
it('calculates discount', () => {
  expect(calculateDiscount(100)).toBe(15);
});
```

If the rule is 10%, the test and the function share one wrong answer. Expected values come from the spec or another oracle. A suite that only asserts `repository.save` was called does not prove the constraint, the failure path, or the response. 95% line coverage with 20 mocked endpoint tests is that situation. Add behavioral and targeted integration tests. Chasing 100% coverage, deleting every mock, or generating 20 more tests of the same shape does not.

Mutation check: if `>=` becomes `>`, does a boundary test fail? If the permission check disappears, does an authorization test fail? An agent can suggest adversarial cases. You still pick the expected result.

## Prompts and review comments

Ask for existing patterns, the risks, a small plan, and the assumptions it could not verify. Then allow the edit.

> Inspect the current transfer path and repository patterns. Call out transaction, concurrency, validation, and authorization risks. Propose the smallest plan before editing. Keep the public API, reuse what exists, add a simultaneous-transfer test and a failed-write test, and list anything you did not verify.

`Fix this.` produces a wide diff. Constrain the refactor: characterization tests first, no quiet changes to error types, queries, transactions, or dynamic references.

Treat an agent’s review finding as a hypothesis. It misses guards and middleware. Demand a file reference. Do not let it add dependencies, a second framework, secret logging, unbounded retries, or a queue nobody asked for.

Places that pattern shows up in this repo:

- **Workflow base and invalidation.** Simplifying `BaseWorkflowStateService` or the L4/TDI sibling branches can wipe data the branches exist to protect. A concrete state change is a smaller risk than a base-class edit.
- **Emission-factor writes.** Adding a write without checking whether a transaction already covers the factor update and the snapshot archive.
- **Filters.** Merging `null` and `undefined`, or duplicating `createEqFilter`.
- **Spatial extrapolation.** Rewriting the Arquero pipeline because a step looks redundant. The pure error-term helper is the safer edit. Tests that recompute the same formula will stay green.
- **Lab scoring.** Replacing the in-memory `Map` with Redis without a product decision, treating an intentional worker stop as a crash, or ignoring a second `startJob` whose inputs differ.

## The site-matching model call

`SiteMatchingAiService` asks Claude to map upload columns. Sample cells sit in `<user_document>` and are described as data. The code strips user text that contains the delimiter so a cell cannot trivially break out of the tag. That is a mitigation, not a guarantee. One suggestion per input column. Zod checks length and the canonical target-column enum. The SDK structured output plus `safeParse` fail closed on refusal, non-JSON, and schema mismatch. Input cap is about 50,000 characters, output about 16,000 tokens, temperature 0. Shared models are Zod 3; the SDK path rebuilds enums for Zod 4.

`siteMatchingInputSchema` exists and the AI method does not use it. Validation is the caller’s problem unless you `parse` at this boundary. A schema-valid mapping can still map the wrong columns. A person confirms before anything is committed. Also test `stop_reason === 'max_tokens'`, and a column name that tries to inject instructions without using the delimiter tags. Do not log sample rows, widen the output enum, or delete the delimiter strip.

`AnthropicClient.createMessage` returns `usage` and `stopReason`. `AnthropicJsonService` keeps the text and the refusal path and drops the token counts. Truncation often fails JSON parse, so you see “invalid schema” and not “hit `max_tokens`”. A character cap is not a token cap. Log model, latency, stop reason, token counts, and a request id. Leave prompts and uploaded rows out. Retry a transport blip if you need to. Do not retry an arbitrary schema failure. No cache, fallback model, or cost metric was in that path. Skipping retry can be a cost choice.

There is no RAG pipeline in the repo. `amazon-quicksight-embedding-sdk` embeds a dashboard in the UI. It is not a vector index. Accepted column mappings are a deterministic history lookup before anyone adds retrieval or another model call.

## Review questions

- What invariant did I write down before reading the generated code?
- Which hunks touch SQL, money or emissions math, auth, or error mapping?
- Do the tests encode an independent answer, or the same formula the agent wrote?
- What did the agent assume, and which of those assumptions did I check in the repo?
- If the output is schema-valid, can it still be wrong? Who confirms it?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| It compiles and the tests pass, so the refactor is safe | Passing tests miss rules they do not assert. Read the high-risk hunks |
| Another agent approved it | Approval is not evidence. Trace the writes and the tenant check |
| A transaction makes the transfer safe | It makes both balance updates succeed or fail together. Overspend needs a conditional write or a constraint |
| The generated test proves the discount rule | It proves the function matches the number in the test. Both can be wrong |
| 95% coverage means the endpoint is tested | Mocked call assertions skip constraints, failures, and the response body |
| `Fix this` is a sufficient prompt | Scope, local patterns, forbidden changes, and “what is unverified?” |
| Structured output means the mapping is correct | Zod enforces shape and allowed columns. A person still confirms meaning |
| Token usage is handled because the client reads it | The JSON service drops `usage` and collapses truncation into a parse error |
| The agent should add a queue, a cache, and retries | Those are product and cost decisions. Unbounded retries and logged uploads are how the diff gets worse |
