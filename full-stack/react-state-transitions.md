# React: component identity, transitions, and async races

Correctness here is three habits: update state immutably, tie reset to component identity on purpose, and make transitions and in-flight work unable to apply the wrong result.

## Immutable updates

```tsx
setUsers(prev => [...prev, newUser]);
setUser(prev => ({ ...prev, age: prev.age + 1 }));
```

`users.push(newUser); setUsers(users)` and `user.age += 1; setUser(user)` pass the **same reference**. `Object.is` can treat that as no change, so React may skip the render. The mutation has also rewritten the previous snapshot. The same rule applies to objects and arrays.

## Identity and reset

React keeps state for the same component type at the same position and `key`. Props can change and the draft stays. A new key remounts and `useState` initializes again.

```tsx
<InvestigationShell key={parsedId.data} detail={detail} />
<SchemaForm key={`loaded:${dirtyResetToken}`} defaultValues={simulationSettings} />
```

Same measurement id after refetch: keep the unsaved form. A different id: throw away the old form. Discard bumps `dirtyResetToken` so SchemaForm remounts onto the last defaults. An unmounted form loses its hook state unless some outer owner kept a copy (the LDAR slice stores tab dirtiness for that reason).

Reset is a product choice. Close/reopen, switch entity, Discard, successful Save, and refetch can each do something different.

Two dialogs in the app:

- `ProjectFormModal` **stays mounted** while closed. `useState(defaultValues)` will not reset on the next open. It compares `open` to `wasOpen` during render and, on open, copies defaults back in.
- `EditSimulationDetailsForm` sits in dialog content that **unmounts** on close, so the next open initializes from defaults again.

`form.reset(values)` replaces values **and** the clean/dirty baseline. After a successful save, reset so the saved payload is clean. If submit throws, skip reset and leave the form dirty. `key` is simpler when the whole instance should start over. An effect that copies defaults after paint can flash the old draft.

## Async races

Search A starts, search B starts, B finishes, then A finishes. `setUsers` on every response shows A’s stale list.

```tsx
useEffect(() => {
  const controller = new AbortController();
  async function load() {
    try {
      const result = await fetch(`/api/users?search=${encodeURIComponent(search)}`, {
        signal: controller.signal,
      });
      if (!result.ok) throw new Error("Request failed");
      const users: User[] = await result.json();
      if (!controller.signal.aborted) setUsers(users);
    } catch (error) {
      if (!controller.signal.aborted) console.error(error);
    }
  }
  void load();
  return () => controller.abort();
}, [search]);
```

Debounce cleanup cancels the **timer**, not a request that already left. Abort when you can. Also ignore late results: a generation ref works when the work cannot be aborted.

```tsx
const generation = ++generationRef.current;
const results = await fetchRecords();
if (generation !== generationRef.current) return;
setRecords(results);
```

Increment when the current result becomes **invalid**, including branches that start no request. Guard success and error. Think about unmount, filter changes, and which scope the id covers.

`useLatestRequest` is that pattern as a shared guard. Site selection and BUI selection share one counter, so a newer request in either section invalidates the other. Check `isLatest` after `await` on both paths. The fetch callback lives in a ref so a new function identity does not restart the work. The ref is bookkeeping; status state is what renders.

**Records pagination (flagged race):** `useSafeQuery` only returns while the request is still the latest, and it also bumps on unmount. `loadFirstPage` clears the table, then returns early when no categories are selected **without** bumping that generation. `loadNextPage` will still append if an older next-page response arrives, onto the list Clear All just emptied. The investigation queue avoids the hole by calling its safe request on every filter change. Fix shape: bump a shared generation on every filter change **before** the early return, and refuse to commit when it has moved. Page windows have a cousin bug: page 2’s `totalCount` can disagree with page 1; the queue marks that stale instead of appending a shifted page.

**Overlapping work without a fetch:** `isOperationInProgress = false` in every `finally` is wrong when two operations overlap. The first to finish clears the flag while the second is running. `WizardProvider` increments a ref count, sets the flag true, and clears it only when the count hits 0.

Uncertainty sources keep generations in the Zustand slice, not in React. Switching framework drops old sources immediately and ignores old responses. Each source has its own refresh id because two panels can re-read it. A failed re-read after a successful write is a refresh error. The write already landed; do not roll the draft back. Returning `[]` for both “empty” and “request failed” is unsafe; `sourcesError` is what tells those apart.

## Transitions

`useReducer` fits when several fields move together under rules. Many independent fields do not need one. The reducer returns the next state. Invalid shipping on `NEXT_STEP` stays on step 1 and sets an error. It does not throw. Actions name what happened; the reducer is the place to test the rules.

```tsx
const [isLoading, setIsLoading] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
const [isError, setIsError] = useState(false);
// a missed branch can make all three true

const [status, setStatus] = useState<"idle" | "loading" | "success" | "error">("idle");
```

A single status blocks simultaneous modes. It does not block `idle` → `success`. A state machine names the allowed edges (idle → loading → success or error, plus retry and reset). Empty data can be `success` with `[]`.

```tsx
type RequestState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: User[] }
  | { status: "error"; error: string };
```

TypeScript then rejects `{ status: "success", error: "Oops" }`. It still does not order the transitions. The reducer or machine does.

The app often uses `idle | loading | success | error` this way. Inventory counts carry the count on success and the message on error, and one response updates site and asset counts together.

## `null` and `undefined` are a contract

On BUI collection change, the selected year must clear even if the next collection has the same year number. One writer does `setValue(yearField, null)` with `shouldDirty: false`. A ref stores the previous collection so Strict Mode’s extra effect run does not clear a saved year. The payload uses `getValues()` so it sees the clear, not a render from before the effect.

A sibling clear writes `buiCollectionYear` as `undefined`. In this RHF setup, `undefined` can fall back to `defaultValues` and **restore** the old year. That mismatch was flagged in code, not confirmed as a production incident. Prefer `number | null`, clear with `null`, and drop the casts. A second risk on that screen: copying `allBuiCollections` into state and re-syncing on every new array identity can wipe collections loaded by a later fetch. Prop copy, live fetch, and a sync effect are three owners.

## Review questions

- Did I pass a new object/array, or the same reference I just mutated?
- Same key or new key: should this draft survive?
- Does this dialog stay mounted? If it does, what actually resets it?
- Can an older request finish last? Does Clear All / an early return bump the generation too?
- Can two operations be in flight? Will the first `finally` clear the flag?
- Do `null` and `undefined` mean the same thing to RHF here?
- Does the status union also encode which data/error fields exist, and who is allowed to change status?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| Mutating then passing the same object updates the UI | Same reference can be skipped, and older snapshots are corrupted |
| `useState(defaultValues)` resets whenever defaults change | Once per mount. Remount, `key`, or an explicit reset |
| Same `key={user.id}` after refetch clears the form | The draft stays. A new id remounts |
| `reset` only changes fields | It also moves the dirty baseline |
| The latest response is the latest request | A can finish after B. Abort, or ignore stale generations |
| Bump the generation only when you start a fetch | Bump whenever current results are invalid, including an early return |
| A boolean in-progress flag is enough | Overlapping work needs a count. Clear at zero |
| A reducer throws on an illegal event | It returns the state the rule allows (stay on the step, set errors) |
| One status union is a state machine | It prevents impossible combinations, not illegal jumps |
| `null` and `undefined` both mean empty | In RHF, `undefined` may reapply `defaultValues`. Pick one sentinel |
| A failed refresh after a successful write should undo the form | The write stuck. Surface a refresh error |
