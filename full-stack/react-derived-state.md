# React: derived state and synchronization

A derived value is computed from props and state **during render**. It is not a hook and not a second store.

```tsx
const fullName = `${firstName} ${lastName}`;
const itemCount = items.reduce((sum, item) => sum + item.quantity, 0);
const totalPrice = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
const filteredUsers = users.filter(user =>
  user.name.toLowerCase().includes(search.toLowerCase())
);
const selectedUser = users.find(u => u.id === selectedUserId) ?? null;
```

`filteredUsers` depends on **both** `search` and `users`. A new `users` prop with the same search term updates the list on the next render. A copied `filteredUsers` state can miss that. The selected id is the selection; `users` is the entity data; the object is a lookup. Selecting an id does not mean refetching when the collection is already in memory.

Copying those into state, then syncing with an effect, adds a render and a way to forget a writer.

```tsx
// extra state, extra render, easy to leave stale
useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// country changes, city clears one render late
useEffect(() => {
  setCity("");
}, [country]);
```

Clear city in the country handler. Sync a third-party map, or a fetch, in an effect: that work lives outside React. “Never `setState` in an effect” is too broad. The question is whether the effect copies a value you could have calculated, or coordinates a real external / cross-owner boundary.

Data-fetch libraries can own cache, staleness, and ordering so every screen does not hand-roll that effect.

## `useMemo` and references

```tsx
const filtered = useMemo(
  () => users.filter(user => expensiveMatchingFunction(user, search)),
  [users, search]
);
```

`useMemo` skips an expensive calculation when deps are unchanged, and can stabilize a reference for a memoized child. It is optional for `price * quantity`. Wrong deps make it stale. Derive the correct value first; memoize after something is actually expensive.

React compares state with `Object.is`. Two objects with the same fields are still different references, so they count as changes for state, effects, `useMemo`, and `React.memo`. A parent render can re-render children whose output looks the same. Render is not the same as a DOM write.

## Normalize when copies hurt

```tsx
const [usersById, setUsersById] = useState<Record<string, User>>({});
const [selectedUserId, setSelectedUserId] = useState<string | null>(null);
const selectedUser = selectedUserId ? usersById[selectedUserId] : null;
```

One entity per id helps when the collection is large, nested, or edited often. A short list can stay an array plus `.find`. A domain object and an unsaved draft are not duplicates waiting to be merged.

## Copies that earn their keep

Same-looking values are fine when the jobs differ.

**Wizard navigation** (`wizard-context.tsx`): store `isManuallyBlocked`, `isOperationInProgress`, `isDirty`. Derive `isBlocked` / `isLeaveBlocked` during render. `hasDraftChanges` is left out on purpose so suggested mappings do not block Back.

**URL filters:** the badge count is `searchParams` keys that are real filters (sort and page size excluded). The search box keeps a local string so typing is instant; after ~400ms it writes the URL, which is the applied filter. `lastEmittedRef` ignores the echo of our own `router.replace` so a slow navigation does not wipe newer keystrokes. Clear All is a genuine external URL change and should update the box. The timer is there because two systems are being synchronized.

Cursor noted a hypothetical: `useUpdateSearchParams` closing over the current params can drop one of two URL writes that happen before the next render. That was not established as a bug in the search field.

**Investigation draft vs server version:** the form owns fields and dirty. `useSaveDraft` keeps the latest saved detail because optimistic concurrency needs the server version, which is not a form field. Success: `form.reset(saved form)` (new clean baseline) and `setDetail(saved)`. Failure: keep the edits and the dirty flag. `isSaved` is derived from saved status, `!isDirty`, and no error.

**LDAR tab dirty flag:** inactive tabs unmount, so RHF’s dirty flag would disappear while the wizard still needs it. The Zustand slice mirrors `isDirty`. That copy exists so the fact survives the form’s lifetime. `visibleWhen` is derived with `useWatch`.

**Site-matching suggestions:** Zustand owns analysis results; RHF owns the user’s mappings. When analysis for one file kind settles, an effect seeds that slice of the form with `keepDirtyValues` (and keeps errors/touched). `getState()` avoids depending on the whole suggestions object. After the seed, edits stay in the form. This is a one-way sync with a dirty policy, not a derived full name. `keepDirtyValues` protects fields RHF already considers dirty. A `savedMappings` dep can re-fire the seed. Two effects writing one form will fight.

## Review questions

- Can this be calculated from what this render already has?
- If I stored it separately, which update path can forget to refresh it?
- Is the second value a different fact (draft, raw text, URL buffer, server version, dirty flag that must outlive the form)?
- What event is allowed to overwrite it, and what must not (refetch, echo of our own navigation, a failed save)?
- Is `useMemo` hiding a correctness bug, or skipping work I measured?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| Counts, filters, and full name belong in state | Compute them during render |
| `useEffect` + `setState` is how you keep derived UI updated | That copies state. Derive, or sync a real external system |
| Selecting an id means refetching the entity | If `users` is already here, `find` uses the latest prop |
| Every second copy is a bug | Draft vs saved, raw text vs parsed value, local buffer vs URL, version vs fields |
| `useMemo` makes the value correct | Honest derivation does. `useMemo` caches an expensive or unstable one |
| A parent render means the DOM changed | Children may re-render; commit still patches what changed |
| Every list should be a map by id | Normalize when copies and updates are getting costly |
| Seed effects are always removable | A one-way seed into a dirty form is a real boundary, with an explicit keep policy |
