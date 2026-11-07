# React: controlled vs uncontrolled components

Controlled vs uncontrolled is about **who owns the input’s current displayed value**. The user can type either way. The difference is data flow: rendering, validation, reset, and what other UI can react to.

## The split

**Controlled:** React’s `value` or `checked` is what the input should show. The change handler writes state; the next render supplies the next value.

```tsx
const [name, setName] = useState("Ammar");
<input value={name} onChange={e => setName(e.target.value)} />;
// setName("Ali") → next render shows Ali
```

**Uncontrolled:** the DOM owns the current value. React may set the initial value with `defaultValue` / `defaultChecked` and then leaves it alone.

```tsx
<input name="name" defaultValue="Ammar" />
```

Read it later with a ref (`inputRef.current?.value`) or, on submit, `new FormData(event.currentTarget).get("name")` (needs a `name`). A ref can also focus a **controlled** input. A ref does not decide the mode.

| Prop | Inputs | Meaning |
| --- | --- | --- |
| `value` | text, select, number | current value, React-owned |
| `defaultValue` | text, select, number | initial value only |
| `checked` | checkbox, radio | current checked state, React-owned |
| `defaultChecked` | checkbox, radio | initial checked state only |

`onChange` **observes** changes. It does not make an input controlled.

```tsx
<input defaultValue="Calgary" onChange={e => console.log(e.target.value)} />
// still uncontrolled; typing Toronto logs Toronto
```

## What actually updates

| Setup | User types Mohamed, then parent sets state to Ali / false |
| --- | --- |
| `value={name}` | input shows Ali |
| `defaultValue={name}` | input stays Mohamed. A new `defaultValue` does not overwrite the DOM |
| `defaultChecked={enabled}` | checkbox stays checked. Reset with a ref, form reset, or remount |

Keep the mode stable for the life of the mounted input. `useState<string | undefined>(undefined)` plus `value={name}` starts uncontrolled (`value={undefined}`), then becomes controlled once `name` is a string. React warns. Use `useState("")` or `value={name ?? ""}`.

## Initializing from props

`useState(user?.name)` runs **once per mount**. If `user` is missing on the first render and arrives later, state stays at that first value. Being controlled does not make state follow later props.

```tsx
function EditUserPage() {
  const { data: user, isLoading } = useUser();
  if (isLoading) return <p>Loading...</p>;
  if (!user) return <p>Not found</p>;
  return <EditUserForm key={user.id} user={user} />;
}
```

Mount the form when the data exists. A new `user.id` remounts and reinitializes. The same id after a refetch **keeps** the local draft. That is usually what you want.

An effect that does `setName(user.name)` on `[user]` can fill the form after load, and can also wipe `"Ahmed Yasser"` when a background refetch returns the older `"Ahmed"`. The saved record and the unsaved draft are different facts. Decide the reset policy; do not hide it in a partial dependency list.

## When to pick which

Controlled is the straightforward choice when other React UI must react: live search, validation, a section that appears when a checkbox is on, dependent fields.

```tsx
const [country, setCountry] = useState<"Canada" | "Egypt">("Canada");
const [city, setCity] = useState("");
const availableCities = citiesByCountry[country];

function handleCountryChange(next: "Canada" | "Egypt") {
  setCountry(next);
  setCity("");
}
```

Clear city in the same handler. An effect on `country` first paints the new country with the old city, then clears it.

Uncontrolled fits submit-only native fields, and libraries that keep keystrokes out of React. A 25-field controlled form is not automatically slow. Every keystroke re-renders the owner and, without other structure, its children. Lift fast-changing values only as high as a consumer needs them. Profile before `memo`.

A form can mix both.

## React Hook Form is not a third kind of input

Controlled/uncontrolled = who paints the DOM value. RHF = who stores form values, validation, errors, and submit. Those are separate jobs.

| Pattern | Who paints the input | Who manages the form |
| --- | --- | --- |
| `useState` + `value` | React | your component |
| `defaultValue` + ref / FormData | browser | your code |
| RHF `register` | usually the browser | RHF |
| RHF `Controller` + `value={field.value}` | React | RHF |

`register("name")` passes a ref and handlers. No per-field `useState`. `handleSubmit` validates and hands you the current values. It does not save them. A handler that only `console.log`s, then a refresh, comes back to `defaultValues` (unless the browser restores the form). Persist with an explicit request.

`watch("country")` / `useWatch` lets some UI render from the value. It does not add `value` to the input, so a registered field **stays uncontrolled**. Remove `watch` and submit still has the latest value; the paragraph that displayed it stops updating. `watch()` with no name re-renders more widely. `useWatch` in a child keeps that subscription local. Subscribing still renders the subscriber.

`Controller` is the controlled path: `value={field.value}` owns the display, `field.onChange` writes RHF. Use it for custom selects, date pickers, and component libraries. `onChange` alone is not what makes it controlled.

`defaultValues` are the clean baseline. Current values, dirty, touched, and errors sit on top. `reset` moves **both** the values and that baseline.

## Display text can differ from the domain value

`useSyncedText` (`schema-form/inputs.tsx`, number and array inputs) is a controlled field with two legitimate values: RHF owns the parsed number or array; local `raw` owns the string while editing. Parsing `"1."` too early would drop the decimal the user is still typing.

While focused, external updates do not clobber `raw`. When blurred, a domain change copies back into the text. The sync happens during render (`prevValue`), not in an effect. This is a real exception to “don’t copy props into state”: the string and the parsed value are different information.

## Review questions

- Does `value` / `checked` decide the current display, or only `defaultValue` / `defaultChecked`?
- If this prop changes later, should the input follow it, or is that an unsaved draft?
- Does other React UI need the value during typing, or only on submit?
- If RHF is involved: browser + `register`, or React + `Controller`? Does Save actually persist?
- Are a raw editing string and a parsed domain value the same fact?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| `onChange` makes an input controlled | `value` / `checked` do. The handler can only observe |
| A ref means uncontrolled | Controlled inputs can have refs for focus |
| Uncontrolled fields are not interactive | Typing still changes the DOM. Choose controlled when other React UI must react |
| `defaultValue` updates when state changes | It is the initial value. Later state does not overwrite the DOM |
| Controlled means state follows props | `useState(props)` initializes once per mount |
| An effect on `user` should always copy the server into the form | A refetch can wipe a draft. Saved value and draft have different owners |
| `value={undefined}` then a string is fine | The input switches mode. Keep a stable string or boolean |
| RHF is a third input type | `register` is usually uncontrolled DOM; `Controller` is controlled; RHF tracks the form either way |
| `watch` controls the field | It subscribes. Remove it and submit still works |
| `handleSubmit` saves to the backend | It collects values. Persistence is whatever the callback does |
| Two copies in an input are always a bug | `"1."` and parsed `1` are different jobs (`useSyncedText`) |
