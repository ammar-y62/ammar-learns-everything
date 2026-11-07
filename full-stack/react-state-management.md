# React: state ownership, location, and lifetimes

Before picking `useState`, a ref, Context, Zustand, RHF, the URL, or a server cache, name the fact and its owner.

1. What is it: saved server record, draft, display text, selected id, UI toggle, cache, or a calculation?
2. Who is authoritative: backend, DOM, a component, RHF, URL, store, or storage?
3. Must it survive a re-render, a remount, a navigation, a reload, or a new session? Those are different.
4. Should a change render? If the UI does not read it, a ref is enough. If it can be calculated, derive it.
5. Who reads it and who writes it? Own it as close to those components as you can.
6. Which transitions are legal? Can the shape make illegal combinations unrepresentable?
7. If two representations are real, what event syncs them, and what happens on refetch, error, reset, discard, and navigation?

Store the smallest set of independent facts. Derive the rest. Keep a second copy only when it has a different job (draft vs saved row, `"1."` vs `1`).

## What a component remembers

State is information a component instance keeps across **its** renders. The setter asks React to render again with the next snapshot. State does not automatically survive unmount or a reload.

| Construct | Survives re-renders of this instance? | Schedules a render when it changes? | Typical job |
| --- | --- | --- | --- |
| `useState` | yes | yes, when the next value is meaningful | UI that must update |
| `useRef` | yes; `.current` is mutable | no | timers, DOM nodes, counters you only log |
| props | parent sends the next ones | parent render can render the child | parent-owned inputs |
| `let` / `const` in the function | no; recreated each render | no | scratch calculation |
| derived variable | recomputed each render | no setter of its own | counts, filters, totals |

```tsx
setCount(5);          // asks for a later render
countRef.current = 5; // immediate; no render
```

A ref is not a second React state system. If the UI reads `.current` and nothing else changes, the screen can stay stale. Mutating a ref during render is a bad default. Refs fit imperative handles, previous non-visual values, timeouts, and in-flight ids.

Stopwatch: elapsed seconds on screen → state. Interval id and start timestamp → refs. A request counter that is only logged → `useRef`, not `useState`. `let requestCount = 0` inside the component resets every render.

## Snapshots and functional updates

Each render closes over its own state. `setCount` does not rewrite `count` in the handler that is running now. React batches updates from the same event, then renders. Render describes UI; commit touches the DOM. An equal `Object.is` update can be skipped.

```tsx
// count is 0 in this render
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
// next render: 1. Every line read the same 0.

setCount(prev => prev + 1);
setCount(prev => prev + 1);
setCount(prev => prev + 1);
// next render: 3. Each updater sees the pending value.
```

Mixing them from 0: `setCount(count + 1)`, then `prev => prev + 1`, then `setCount(count + 1)` ends at **1**. The last direct update replaces the queue with `0 + 1`. Use the functional form when the next value depends on the previous one (`setItems(prev => [...prev, item])`). `setIsOpen(true)` does not need it.

```tsx
const [count, setCount] = useState(5);
const countRef = useRef(10);
function handleClick() {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  countRef.current += 5;
  console.log(count, countRef.current); // 5, 15
}
// after render: state 7, ref still 15
```

```tsx
setCount(count + 1);
setTimeout(() => console.log(count), 1000);
```

Two clicks, a second apart, log `0` then `1` while the screen goes 1 then 2. Each timeout kept the render that created it. Same idea as a stale effect: functional updates, honest dependencies, a ref to the latest value, or a different owner. No single trick covers every case.

## Where it lives

Keep state in the lowest component that must coordinate its readers. Password visibility used only inside `ChangePasswordModal` stays there.

Siblings that share search: lift `search` to the parent. The parent is the source of truth; children get props and callbacks. Lifting higher than that widens renders and coupling.

Passing `userId` through one intermediate component is fine. Prop drilling becomes a problem when many layers forward many unrelated values.

Context **distributes** a provider value. It is not a new database. The data is still owned by state, a reducer, or a store. Consumers of that value re-render when it changes. One context object `{ user, theme, search }` means typing in search can re-render a component that only reads `theme`. Split by concern, or use a store with selectors, when that cost shows up.

Zustand fits distant readers and writers (cart in the navbar and the cart page, a reconciliation workflow). Selectors subscribe to a slice.

```tsx
const count = useCartStore(s => s.count);
```

A module-level store **outlives the page**. Reset it when the workflow or inventory changes. Five independent tables do not need a global page index. Local state is enough. If a coworker must open the same view, put it in the URL before reaching for a store.

## Lifetimes

| Value | Usually lives | Survives refresh? | Watch |
| --- | --- | --- | --- |
| Modal open | local state | no | keep it local |
| Interval id | ref | no | must not drive render |
| Unsaved draft | RHF or local state | usually no | refetch must not clobber it |
| Saved user | backend / cache | yes, on the server | freshness, version, errors |
| Shareable filters | URL | yes | back/forward, concurrent writes |
| Theme | storage or cookie + UI | yes | SSR / hydration |
| Workflow cache | Zustand or server cache | may outlive the route | explicit reset |

Server `"Ahmed"` and draft `"Ahmed Ali"` are supposed to differ until Save. A background refetch does not own the draft.

URL (`/users?page=3&search=ahmed`) fits filters, sort, pagination, and date ranges someone should bookmark. In the app, list filters and reconciliation selection (`assetKey`, `reconGroupKey`) are the canonical selection; `router.replace` writes them. A debounced local string can exist so the route does not change every keystroke. That buffer is a second representation with a job. See derived state for the echo guard.

`localStorage` survives reload. Client Components can still be server-rendered, where `localStorage` does not exist. Do not read it in an unguarded `useState` initializer and call that SSR-safe. Pick who initializes, who writes, and whether other tabs matter.

Server Components can `await` server-owned data and pass serializable props. They cannot use state or event handlers. Client Components can, and may still render on the server first, so `window` needs the same care as `localStorage`. Fetch on the server; keep search text and modal open on the client.

Reconciliation in the app follows that split: URL is the selection, Zustand is the inventory cache, `selectCurrentLevel` is derived from the selected keys. Leaving an inventory calls `reset`. The cache is not the source of truth for which asset is open.

## Decision ladder

- One component: local state.
- Siblings coordinating: closest common parent.
- Farther down the tree, simple and cohesive: Context.
- Many distant readers/writers, or you need slice subscriptions: a store, and a reset when the scope ends.
- Backend-owned data: the server cache / fetch boundary, not a UI store by default.
- Shareable filters: URL.
- A preference that must survive reload: persistent storage, with an explicit sync story.

## Review questions

- If this value disappeared, who could rebuild it, and would the UI be wrong until they did?
- Does a change need a render, or only a place to remember a timer / request id?
- Is this the lowest owner that actually has all the readers?
- Does this store outlive the screen that filled it? What resets it?
- Is the URL, the draft, and the saved row the same lifetime?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| State survives a remount and a refresh | It survives re-renders of that instance. Remount and reload are separate policies |
| `setCount(count + 1)` three times goes 0 → 3 | Each call reads the same snapshot. Functional updaters stack |
| The handler sees the new state immediately | It logs the snapshot. The ref updates immediately |
| A logged counter should be `useState` | If the UI never shows it, a ref is enough |
| A ref is how you avoid re-renders for visible UI | The screen will not update from `.current` alone |
| Context is independent global storage | It publishes whatever the provider owns |
| One context for user, theme, and search is harmless | Search updates re-render every consumer of that object |
| Independent table pagination belongs in Zustand | Local state. URL if it must be shared |
| A Zustand store clears on navigation | A module singleton stays until something resets it |
| `localStorage` in `useState(() => ...)` is fine in Next | Client Components can render on the server, where storage is missing |
