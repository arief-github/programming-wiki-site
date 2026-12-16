---
type: project
tags:
  - project
  - remix
  - forms
  - file-upload
status: active
created: 2026-12-16
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms/file-upload/file-upload-functionality
  - https://remix.run/docs/en/main/utils/parse-multipart-form-data
  - https://remix.run/docs/en/main/utils/unstable-create-memory-upload-handler
repo: private Repo
---

## Summary

Commit `80a6435` adds image upload to the note edit form. It changes one route file, `app/routes/users+/$username_+/notes.$noteId_.edit.tsx`, in two exercise steps:

1. **01 multi-part.** Get the file from the browser to the server.
2. **02 file validation.** Validate the file with Zod and remove the TypeScript escape hatches.

Each change below shows the code **before** and **after**, then explains why it changed.

```mermaid
graph LR
  B[Browser form<br/>encType=multipart] -->|file + imageId + altText| P[parseMultipartFormData<br/>maxPartSize 3 MB]
  P --> Z[Zod schema<br/>instanceof File + size refine]
  Z -->|typed values| U[updateNote]
  Z -->|errors| C[Conform shows field errors]
```

## Background: why a file needs multipart/form-data

By default, a form sends `application/x-www-form-urlencoded`: one string like `title=Hello&content=World`. That format cannot carry binary data, so a file input only sends the file's name.

With `multipart/form-data`, the body is split into parts, one per field. A file part carries its filename, content type and raw bytes.

| Encoding                                      | Body looks like                         | Carries files         |
| --------------------------------------------- | --------------------------------------- | --------------------- |
| `application/x-www-form-urlencoded` (default) | `title=Hello&content=World`             | No, only the filename |
| `multipart/form-data`                         | Parts split by a boundary, with headers | Yes                   |

---

## Step 1: multi-part (`01.problem.multi-part`)

### 1. Import the multipart helpers

**Before**

```tsx
import {
	json,
	redirect,
	type ActionFunctionArgs,
	// ...
} from '@remix-run/node'
```

**After**

```tsx
import {
	unstable_createMemoryUploadHandler as createMemoryUploadHandler,
	unstable_parseMultipartFormData as parseMultipartFormData,
	json,
	redirect,
	type ActionFunctionArgs,
	// ...
} from '@remix-run/node'
```

**Why:** Remix v2 ships its multipart parser and upload handlers under `unstable_` names. Aliasing them on import keeps the rest of the code readable.

### 2. Add an upload size limit

**Before**

```tsx
const titleMaxLength = 100
const contentMaxLength = 10000
```

**After**

```tsx
const titleMaxLength = 100
const contentMaxLength = 10000

const MAX_UPLOAD_SIZE = 1024 * 1024 * 3 // 3 MB
```

**Why:** One named constant is used by the parser now and by the Zod rule in step 2. `1024 * 1024 * 3` is 3 MiB in bytes.

### 3. Parse the request as multipart

**Before**

```tsx
export async function action({ request, params }: ActionFunctionArgs) {
	const formData = await request.formData()
	// ...
}
```

**After**

```tsx
export async function action({ request, params }: ActionFunctionArgs) {
	const formData = await parseMultipartFormData(
		request,
		createMemoryUploadHandler({ maxPartSize: MAX_UPLOAD_SIZE }),
	)
	// ...
}
```

**Why:**

- `request.formData()` reads the whole body with no size limit, so a huge upload could fill the server's memory.
- `parseMultipartFormData` streams the body and passes each file part to an **upload handler**.
- `createMemoryUploadHandler` keeps each file in memory as a standard `File` object. `maxPartSize` makes it throw once a part passes 3 MB.
- The result is still a normal `FormData`, so `parse(formData, { schema })` from Conform works unchanged.

### 4. Pass the image to `updateNote`

**Before**

```tsx
await updateNote({
	id: params.noteId,
	title,
	content,
	// 🐨 add an images array and pass an object that has the
	// id, file, and altText that was submitted.
})
```

**After**

```tsx
await updateNote({
	id: params.noteId,
	title,
	content,
	images: [
		{
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			id: formData.get('imageId'),
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			file: formData.get('file'),
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			altText: formData.get('altText'),
		},
	],
})
```

**Why:** This is the smallest change that saves the image. `formData.get()` returns `FormDataEntryValue | null` (a `string`, a `File` or `null`), which does not match the types `updateNote` expects. The `@ts-expect-error` comments silence that on purpose until step 2 fixes it.

### 5. Set the form's encoding

**Before**

```tsx
<Form
	method="post"
	className="..."
	{...form.props}
>
```

**After**

```tsx
<Form
	method="post"
	className="..."
	{...form.props}
	encType="multipart/form-data"
>
```

**Why:** Without this, the browser sends only the file's name, and `parseMultipartFormData` has no file to read.

### 6. Render the image picker

**Before**

```tsx
<div>
	<Label>Image</Label>
</div>
```

**After**

```tsx
<div>
	<Label>Image</Label>
	<ImageChooser image={data.note.images[0]} />
</div>
```

**Why:** The loader already returns `note.images` as `{ id, altText }`. Passing the first image lets `ImageChooser` show a preview of the current image when editing.

### 7. Keep the existing image's id

**Before**

```tsx
{/* nothing rendered */}
<input
	id="image-input"
	// ...
/>
```

**After**

```tsx
{existingImage ? (
	<input name="imageId" type="hidden" value={image?.id} />
) : null}

<input
	id="image-input"
	// ...
/>
```

**Why:** When the note already has an image, the hidden `imageId` field tells the server which image to update. Without it, changing only the alt text would look like a brand-new image.

### 8. Name the file input and accept only images

**Before**

```tsx
<input
	id="image-input"
	aria-label="Image"
	className="absolute left-0 top-0 z-0 h-32 w-32 cursor-pointer opacity-0"
	onChange={/* preview logic */}
	type="file"
/>
```

**After**

```tsx
<input
	id="image-input"
	aria-label="Image"
	className="absolute left-0 top-0 z-0 h-32 w-32 cursor-pointer opacity-0"
	onChange={/* preview logic */}
	type="file"
	name="file"
	accept="image/*"
/>
```

**Why:**

- A field without a `name` is never submitted. `name="file"` is what puts the bytes in the request, under the key the action reads.
- `accept="image/*"` makes the file picker show only images.

> [!warning] `accept` is not validation
> A user can still pick any file or send a request by hand. The real checks belong on the server, which is what step 2 adds.

---

## Step 2: file validation (`02.problem.file-validation`)

### 9. Add the image fields to the Zod schema

**Before**

```tsx
const NoteEditorSchema = z.object({
	title: z.string().max(titleMaxLength),
	content: z.string().max(contentMaxLength),
})
```

**After**

```tsx
const NoteEditorSchema = z.object({
	title: z.string().max(titleMaxLength),
	content: z.string().max(contentMaxLength),
	imageId: z.string().optional(),
	file: z.instanceof(File).refine(file => {
		return file.size <= MAX_UPLOAD_SIZE
	}, 'File size must be less than 3MB'),
	altText: z.string().optional(),
})
```

**Why:**

- `imageId` and `altText` are optional strings: a new note has no image id, and alt text is not required.
- `z.instanceof(File)` checks that `file` is a real `File`, not a string someone typed into the request.
- `.refine()` adds a size rule with a readable message. Conform shows that message next to the field instead of the action crashing.

### 10. Read typed values from the submission

**Before**

```tsx
const { title, content } = submission.value

await updateNote({
	id: params.noteId,
	title,
	content,
	images: [
		{
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			id: formData.get('imageId'),
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			file: formData.get('file'),
			// @ts-expect-error 🦺 we'll fix this in the next exercise
			altText: formData.get('altText'),
		},
	],
})
```

**After**

```tsx
const { title, content, imageId, altText, file } = submission.value

await updateNote({
	id: params.noteId,
	title,
	content,
	images: [
		{
			file,
			id: imageId,
			altText,
		},
	],
})
```

**Why:** `submission.value` is now typed from the schema: `imageId: string | undefined`, `file: File`, `altText: string | undefined`. The three `@ts-expect-error` lines are gone because the types match, and nothing reaches `updateNote` without passing validation.

---

## Two size checks, two jobs

| Check                             | Where           | What happens when the file is too big               |
| --------------------------------- | --------------- | --------------------------------------------------- |
| `maxPartSize` in the upload handler | While parsing   | Parser throws; protects server memory               |
| `.refine(file.size <= ...)` in Zod | After parsing   | Returns a field error the user sees in the form     |

## Technical decisions

- **Memory upload handler.** Simple and fine for a workshop, but every upload sits in RAM. A production app would stream to disk or object storage, for example with `unstable_createFileUploadHandler`.
- **Typing in two steps.** Step 1 makes the feature work with `@ts-expect-error`; step 2 moves the fields into the schema. Each step stays small and easy to check.

> [!warning] Open point: `file` is not optional
> The exercise comment says all three image fields should be optional, but `file` has no `.optional()`. Test that saving a note without choosing a new image (for example, changing only the alt text) still passes validation.

## Related notes

- [[Web Forms with Remix v2]]
- [MDN: input type=file](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file)
- [MDN: File](https://developer.mozilla.org/en-US/docs/Web/API/File)
- [Remix: unstable_parseMultipartFormData](https://remix.run/docs/en/main/utils/parse-multipart-form-data)
- [Remix: unstable_createMemoryUploadHandler](https://remix.run/docs/en/main/utils/unstable-create-memory-upload-handler)
