---
type: project
tags:
  - project
  - remix
  - forms
  - conform
  - zod
  - accessibility
status: active
created: 2026-12-20
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms
  - https://conform.guide/api/react#list
  - https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#implicit-submission
repo: private Repo
---

## Summary

This change lets the user **add and remove images** in the note edit form. It covers exercise `05.complex-structures/03.problem.add-remove` and touches one route file, `app/routes/users+/$username_+/notes.$noteId_.edit.tsx`.

It has four parts:

1. **Import `list`** from `@conform-to/react`.
2. **Action.** Return early with `status: 'idle'` when the submission is not a real submit.
3. **Hidden submit button** as the first button in the form, so pressing Enter still saves the note.
4. **Remove and add buttons** built with `list.remove` and `list.insert`, with screen reader labels.

Each change below shows the code **before** and **after**, then explains why it changed.

```mermaid
graph TD
  B[Button clicked or Enter pressed] --> I{__intent__ in form data?}
  I -->|no| S[intent = 'submit']
  I -->|"list/{operation:'remove'|'insert'}"| L[list intent]
  S --> V[validate + updateNote + redirect]
  L --> J{JavaScript on?}
  J -->|yes| C[Conform updates the list in the browser<br/>no request sent]
  J -->|no| A[POST to action<br/>returns status: 'idle' + submission]
  A --> R[Form re-renders with the new list]
```

## Background: where the list came from

The previous exercise (`02.problem.lists`) turned the single `image` field into an array:

```ts
const NoteEditorSchema = z.object({
	title: z.string().max(titleMaxLength),
	content: z.string().max(contentMaxLength),
	images: z.array(ImageFieldsetSchema),
})
```

and rendered it with `useFieldList`:

```tsx
const imageList = useFieldList(form.ref, fields.images)
// ...
{imageList.map(image => (
	<li key={image.key}>
		<ImageChooser config={image} />
	</li>
))}
```

The list could show several images, but its length was fixed by the default value (`data.note.images` or `[{}]`). There was no way to add a slot or take one away. This exercise adds that.

## How Conform list intents work

`list.insert(name, payload)` and `list.remove(name, payload)` do not return click handlers. They return **props for a submit button**. In Conform 0.9.1 (`node_modules/@conform-to/dom/intent.js`):

```js
{
	name: '__intent__',
	value: 'list/' + JSON.stringify({ name, operation, ...payload }),
	formNoValidate: true,
}
```

So the remove button for the first image sends this field with the form:

```
__intent__=list/{"name":"images","operation":"remove","index":0}
```

On the server, `parse` reads `__intent__`. If it is missing, the intent is `'submit'`. If it is a list intent, `parse` applies the operation to the submitted value and returns a submission with the new list.

On the client, `useForm` catches the submit event first. For a list intent it calls `event.preventDefault()` and updates the list in the browser, so **no request is sent when JavaScript is running**. The server path only runs when JavaScript is off or has not loaded yet. Both paths give the same result, which is why the feature is progressively enhanced.

---

## 1. Import `list`

**Before**

```ts
import {
	conform,
	useFieldList,
	useFieldset,
	useForm,
	type FieldConfig,
} from '@conform-to/react'
```

**After**

```ts
import {
	list,
	conform,
	useFieldList,
	useFieldset,
	useForm,
	type FieldConfig,
} from '@conform-to/react'
```

**Why:** `list` is the helper that builds the intent button props for `insert`, `remove`, `replace`, `reorder`, `prepend` and `append`.

## 2. Return early for non-submit intents

**Before**

```ts
const submission = parse(formData, {
	schema: NoteEditorSchema,
})

if (!submission.value) {
	return json({ status: 'error', submission } as const, {
		status: 400,
	})
}
```

**After**

```ts
const submission = parse(formData, {
	schema: NoteEditorSchema,
})

if (submission.intent !== 'submit') {
	return json({ status: 'idle', submission })
}

if (!submission.value) {
	return json({ status: 'error', submission } as const, {
		status: 400,
	})
}
```

**Why:** Without JavaScript, clicking ❌ or ➕ posts the whole form to the action. That request means "change the list", not "save the note". Without this check the action would go on to call `updateNote` and redirect, so removing an image would save the note too.

Returning `submission` matters. The component passes it to `useForm` as `lastSubmission`, and Conform re-renders the form from it, with one more or one fewer image. `status: 'idle'` tells the UI this was not an error.

> [!tip] Add `as const`
> The workshop solution writes `json({ status: 'idle', submission } as const)`. Without `as const`, TypeScript types `status` as `string` in this branch, so `actionData.status` loses its literal union (`'idle' | 'error'`). The other `json(...)` call in the action already uses `as const`.

## 3. Add a hidden submit button first

**Before**

```tsx
<Form method="post" {...form.props} encType="multipart/form-data">
	<div className="flex flex-col gap-1">
		{/* title, content, images ... */}
```

**After**

```tsx
<Form method="post" {...form.props} encType="multipart/form-data">
	<button type="submit" className="hidden" />
	<div className="flex flex-col gap-1">
		{/* title, content, images ... */}
```

**Why:** When the user presses Enter inside a text input, the browser does an **implicit submission**: it submits the form as if the form's _default button_ had been clicked. The default button is the **first submit button in the form**, in DOM order. A `<button>` with no `type` is a submit button.

After step 4, the first button in the form is the ❌ of the first image. Without the hidden button, pressing Enter in the Title field would send `__intent__=list/{...remove...,"index":0}` and delete the first image instead of saving.

A `<button type="submit">` with no `name` adds nothing to the form data, so `parse` sees no `__intent__` and the intent is `'submit'`. `className="hidden"` hides it from sight and from screen readers, but the browser still treats it as the default button.

### How to prove it

1. Comment out the hidden button and run the app (`npm run dev`).
2. Open the edit page of a note that has an image.
3. In the DevTools console, log which button submitted the form:

   ```js
   document.querySelector('form').addEventListener(
   	'submit',
   	e => console.log(e.submitter, e.submitter?.name, e.submitter?.value),
   	{ capture: true },
   )
   ```

4. Click the Title field and press Enter.

| Hidden button | `e.submitter`                     | What happens                                           |
| ------------- | --------------------------------- | ------------------------------------------------------ |
| Removed       | ❌ button of image 1               | Image 1 disappears, note is not saved                  |
| Present       | `<button type="submit" hidden>`   | Note is saved and the page redirects to the note       |

To see the server path (the `status: 'idle'` branch), turn JavaScript off in DevTools and repeat. The Network tab then shows a POST whose payload includes `__intent__=list/...remove...`, and the page comes back with the image gone.

A quicker check, without pressing Enter, asks the DOM which button the browser will pick:

```js
document
	.querySelector('form')
	.querySelector('button:not([type]), button[type=submit], input[type=submit]')
```

## 4. Add remove and add buttons

**Before**

```tsx
<ul className="flex flex-col gap-4">
	{imageList.map(image => (
		<li key={image.key} className="relative border-b-2 border-muted-foreground">
			<ImageChooser config={image} />
		</li>
	))}
</ul>
```

**After**

```tsx
<ul className="flex flex-col gap-4">
	{imageList.map((image, index) => (
		<li key={image.key} className="relative border-b-2 border-muted-foreground">
			<button
				className="text-foreground-destructive absolute right-0 top-0"
				{...list.remove(fields.images.name, { index })}
			>
				<span aria-hidden>❌</span>{' '}
				<span className="sr-only">Remove image {index + 1}</span>
			</button>
			<ImageChooser config={image} />
		</li>
	))}
</ul>
<Button
	className="mt-3"
	{...list.insert(fields.images.name, { defaultValue: {} })}
>
	<span aria-hidden>➕ Image</span>{' '}
	<span className="sr-only">Add image</span>
</Button>
```

**Why:**

- **`index` from `map`.** `list.remove` needs to know which item to drop, so the map callback now takes the second argument.
- **`key={image.key}`, not `index`.** Conform gives every list item a stable key. After a removal the indexes shift, but the keys do not, so React keeps each `ImageChooser` (and its preview state) with the right image.
- **`fields.images.name`.** The intent names the list by its form field name (`images`), the same name Conform uses for the inputs (`images[0].altText`, ...).
- **`defaultValue: {}` on insert.** Without it the new item is `null`, which fails `z.array(ImageFieldsetSchema)` because an item must be an object. `{}` is valid, because every key in `ImageFieldsetSchema` is optional.
- **No `type` on the buttons.** They must stay submit buttons, because the intent travels as the submitter's `name`/`value`. `formNoValidate: true` from the helper lets them work even when the form is invalid.

### Screen reader text

The emoji alone reads badly: a screen reader announces "cross mark button" with no hint of which image it removes. The split fixes that:

| Part                                       | Sighted users | Screen reader users        |
| ------------------------------------------ | ------------- | -------------------------- |
| `<span aria-hidden>❌</span>`               | See ❌         | Skipped                    |
| `<span className="sr-only">Remove image 2</span>` | Hidden  | Hear "Remove image 2, button" |

`sr-only` is the Tailwind class that hides content visually but keeps it in the accessibility tree.

---

## Technical decisions

- **Buttons instead of `onClick` + `useState`.** Intent buttons are plain form submissions, so add and remove work before JavaScript loads. With JavaScript, Conform handles them in the browser and no request is sent.
- **One action for every intent.** The action does not need a separate route or a `switch` on button names. `parse` applies the list change, and the action only decides between "give the form back" (`idle`) and "save" (`submit`).
- **Hidden default button.** It is cheaper and more reliable than catching the Enter key in JavaScript, and it also works without JavaScript.

## Related notes

- [[Nested Fieldsets with Conform in Remix]]
- [[File Upload with Multipart Forms in Remix]]
- [[Web Forms with Remix v2]]
- [Conform: list intent](https://conform.guide/api/react#list)
- [Conform: useFieldList](https://conform.guide/api/react#usefieldlist)
- [HTML spec: implicit submission](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#implicit-submission)
- [MDN: SubmitEvent.submitter](https://developer.mozilla.org/en-US/docs/Web/API/SubmitEvent/submitter)
