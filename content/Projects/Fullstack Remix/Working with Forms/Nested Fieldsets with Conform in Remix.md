---
type: project
tags:
  - project
  - remix
  - forms
  - conform
  - zod
  - refactoring
status: active
created: 2026-12-18
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms
  - https://conform.guide/api/react/useFieldset
repo: private Repo
---

## Summary

Commit `272cf4b` refactors the note edit form so the image fields live in their own **nested object** instead of sitting flat next to `title` and `content`. It changes one route file, `app/routes/users+/$username_+/notes.$noteId_.edit.tsx` (exercise `05.complex-structures/01.problem.nested`), with 37 insertions and 27 deletions.

The refactor has three parts:

1. **Schema.** Move `imageId`, `file` and `altText` into an `ImageFieldsetSchema`, and nest it under `image`.
2. **Action.** Read one `image` object from the submission and pass it to `updateNote` unchanged.
3. **Component.** `ImageChooser` takes a Conform `FieldConfig` instead of raw data, and uses `useFieldset` to get its own fields.

Each change below shows the code **before** and **after**, then explains why it changed.

```mermaid
graph LR
  S[NoteEditorSchema] --> T[title]
  S --> C[content]
  S --> I[image: ImageFieldsetSchema]
  I --> ID[imageId]
  I --> F[file]
  I --> A[altText]
  I -.->|fields.image| IC[ImageChooser<br/>useFieldset]
```

## Background: why nest the fields?

Before this commit the form had five flat fields: `title`, `content`, `imageId`, `file`, `altText`. The last three describe a single thing, an image, but nothing in the code said so. That caused three problems:

- The action took the three values apart and then built an object again (`{ file, id: imageId, altText }`).
- `ImageChooser` hard-coded its own `id` and `name` attributes (`image-input`, `alt-text`, `file`), so Conform knew nothing about them: no generated ids, no `aria-*` wiring, no error links.
- The component could only ever be used once per form, because its ids were fixed strings.

Conform supports nested objects. When the schema has `image: z.object({...})`, Conform names the inputs `image.imageId`, `image.file` and `image.altText`, and `parse` rebuilds the nested object on the server. This is also the first step toward a **list** of images (the next exercise), which needs the same structure repeated.

---

## 1. Extract `ImageFieldsetSchema`

**Before**

```ts
const NoteEditorSchema = z.object({
	title: z.string().max(titleMaxLength),
	content: z.string().max(contentMaxLength),
	imageId: z.string().optional(),
	file: z
		.instanceof(File)
		.refine(file => {
			return file.size <= MAX_UPLOAD_SIZE
		}, 'File size must be less than 3MB')
		.optional(),
	altText: z.string().optional(),
})
```

**After**

```ts
const ImageFieldsetSchema = z.object({
	imageId: z.string().optional(),
	file: z
		.instanceof(File)
		.refine(file => {
			return file.size <= MAX_UPLOAD_SIZE
		}, 'File size must be less than 3MB')
		.optional(),
	altText: z.string().optional(),
})

const NoteEditorSchema = z.object({
	title: z.string().max(titleMaxLength),
	content: z.string().max(contentMaxLength),
	image: ImageFieldsetSchema,
})
```

**Why:** The image rules now have a name. `ImageFieldsetSchema` can be reused, and it gives the component a type to describe its props: `z.infer<typeof ImageFieldsetSchema>`.

## 2. Simplify the action

**Before**

```ts
const { title, content, file, imageId, altText } = submission.value

await updateNote({
	id: params.noteId,
	title,
	content,
	images: [{ file, id: imageId, altText }],
})
```

**After**

```ts
const { title, content, image } = submission.value

await updateNote({
	id: params.noteId,
	title,
	content,
	images: [image],
})
```

**Why:** `parse` already returns `image` as an object, so the action no longer rebuilds it by hand. The server code is shorter, and adding a field to the image later only touches the schema and the component.

> [!warning] Key name mismatch
> `updateNote` expects each image as `{ id?, file?, altText? }`, but the schema names the key `imageId`. `images: [image]` passes `{ imageId, file, altText }`, so `image.id` is always `undefined` inside `updateNote`. See [Gotcha: `imageId` vs `id`](#gotcha-imageid-vs-id).

## 3. Give the form a default image

**Before**

```ts
defaultValue: {
	title: data.note.title,
	content: data.note.content,
},
```

**After**

```ts
defaultValue: {
	title: data.note.title,
	content: data.note.content,
	image: data.note.images[0],
},
```

**Why:** Before, `ImageChooser` read the existing image straight from loader data. Now Conform owns the default, so every nested field gets its `defaultValue` from one place.

## 4. Pass a field config instead of data

**Before**

```tsx
<ImageChooser image={data.note.images[0]} />
```

```tsx
function ImageChooser({
	image,
}: {
	image?: { id: string; altText?: string | null }
}) {
```

**After**

```tsx
<ImageChooser config={fields.image} />
```

```tsx
function ImageChooser({
	config,
}: {
	config: FieldConfig<z.infer<typeof ImageFieldsetSchema>>
}) {
```

**Why:** `fields.image` carries the field name (`image`), the form id, its default value and its errors. The component no longer depends on the shape of the loader data; it only depends on the schema.

## 5. Read the nested fields with `useFieldset`

**After** (new code)

```tsx
const ref = useRef<HTMLFieldSetElement>(null)
const fields = useFieldset(ref, config)

const existingImage = Boolean(fields.imageId.defaultValue)
const [previewImage, setPreviewImage] = useState<string | null>(
	existingImage ? `/resources/images/${fields?.imageId.defaultValue}` : null,
)
const [altText, setAltText] = useState(fields.altText.defaultValue ?? '')
```

```tsx
<fieldset ref={ref} {...conform.fieldset(config)}>
```

**Why:** `useFieldset` does for an object what `useForm` does for the whole form: it returns a config for each child field (`fields.imageId`, `fields.file`, `fields.altText`). The `ref` lets Conform find the `<fieldset>` element, and `conform.fieldset(config)` adds its `name`, `form` and `aria-*` attributes. The preview and alt text state now start from Conform default values instead of the `image` prop.

## 6. Let Conform generate the input attributes

**Before**

```tsx
<label htmlFor="image-input" ...>

<input name="imageId" type="hidden" value={image?.id} />

<input
	id="image-input"
	aria-label="Image"
	...
	name="file"
	type="file"
	accept="image/*"
/>

<Label htmlFor="alt-text">Alt Text</Label>
<Textarea
	id="alt-text"
	name="altText"
	defaultValue={altText}
	onChange={e => setAltText(e.currentTarget.value)}
/>
```

**After**

```tsx
<label htmlFor={fields.file.id} ...>

<input {...conform.input(fields.imageId, { type: 'hidden' })} />

<input
	aria-label="Image"
	...
	accept="image/*"
	{...conform.input(fields.file, { type: 'file' })}
/>

<Label htmlFor={fields.altText.id}>Alt Text</Label>
<Textarea
	onChange={e => setAltText(e.currentTarget.value)}
	{...conform.textarea(fields.altText)}
/>
```

**Why:** Hard-coded `id` and `name` values are gone. `conform.input` and `conform.textarea` produce the nested names (`image.file`, `image.altText`), unique ids, `defaultValue`, and `aria-invalid` / `aria-describedby` when there is an error. The `{ type: 'file' }` and `{ type: 'hidden' }` options matter: without them Conform treats the input as text and sets a `defaultValue`, which a file input does not accept.

---

## Gotcha: `imageId` vs `id`

The loader returns images as `{ id, altText }`, and `updateNote` also reads `image.id`. The new schema calls the field `imageId`, so the names do not line up:

| Place                         | Key it uses |
| ----------------------------- | ----------- |
| Loader `data.note.images[0]`  | `id`        |
| `ImageFieldsetSchema`         | `imageId`   |
| `updateNote({ images })`      | `id`        |

What happens:

- `fields.imageId.defaultValue` is always `undefined`, because the default value only has `id`. The existing image preview does not show, and the hidden input is not rendered.
- On submit, `updateNote` sees no `image.id`, so it takes the "new image" path instead of updating the existing one.

The workshop solution (`01.solution.nested`) names the field `id`:

```ts
const ImageFieldsetSchema = z.object({
	id: z.string().optional(),
	// ...
})
```

and uses `fields.id` in the component. Renaming `imageId` to `id` in the schema, the `existingImage` check, the preview URL and the hidden input fixes all three rows of the table.

## Technical decisions

- **Field config as the prop.** Passing `fields.image` instead of plain data keeps `ImageChooser` tied to the schema, not the loader. The same component can later render inside a list of images, each with its own config.
- **`useFieldset` with a ref.** In this Conform version, `useFieldset` needs a ref to the `<fieldset>` element so it can read its inputs and validation state.
- **Local state kept for the preview.** `previewImage` and `altText` stay in `useState` because they drive the live preview UI. Conform only provides their starting values.

## Related notes

- [[Web Forms with Remix v2]]
- [[File Upload with Multipart Forms in Remix]]
- [Conform: useFieldset](https://conform.guide/api/react/useFieldset)
- [Conform: nested object and array](https://conform.guide/complex-structures)
- [MDN: fieldset](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset)
