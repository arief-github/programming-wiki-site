---
type: project
tags:
  - project
  - publishing
status: active
created: 2026-12-15
publish: true
source:
repo: private Repo
---

## Ringkasan

Belajar handle form validation, form input pada Remix v2

## Stack

TypeScript, Remix v2

### Uploading files with multipart forms in Remix

Adding an image to a note takes four small client changes and one server change: the form switches to `multipart/form-data`, a named file input is added, and the action parses the upload with Remix's memory upload handler. A Zod schema then validates the file's size before anything is saved.

This post walks through commit `80a6435` from the Epic Web _Professional Web Forms_ workshop (exercise 04, file upload). It touches one route, `app/routes/users+/$username_+/notes.$noteId_.edit.tsx`, in two steps: **multi-part** (get the file to the server) and **file validation** (make it type-safe and size-limited).

## Why files need multipart/form-data

A plain HTML form sends its fields as `application/x-www-form-urlencoded`: one string like `title=Hello&content=World`. That format has no room for binary data, so a file input in such a form sends only the file's name.

Setting `encType="multipart/form-data"` makes the browser split the body into parts, one per field. Each part has its own headers, and a file part carries its filename, content type and raw bytes.

| Encoding                                      | Body looks like                                  | Can carry files       |
| --------------------------------------------- | ------------------------------------------------ | --------------------- |
| `application/x-www-form-urlencoded` (default) | `title=Hello&content=World`                      | No, only the filename |
| `multipart/form-data`                         | Parts separated by a boundary, each with headers | Yes                   |

The catch is on the server: `request.formData()` would buffer the whole body with no size limit. Remix offers `unstable_parseMultipartFormData`, which hands each file part to an _upload handler_ you choose.

## Client side: four changes to the form

The form needs four edits so the browser actually sends the image.

1. **Switch the encoding.** One attribute on the `<Form>` turns on multipart bodies.

```tsx
<Form
  method="post"
  {...form.props}
  encType="multipart/form-data"
>
```

2. **Render the image picker.** The `ImageChooser` component gets the note's first image, so an existing image shows as a preview.

```tsx
<Label>Image</Label>
<ImageChooser image={data.note.images[0]} />
```

3. **Name the file input and limit it to images.** A field without a `name` is never submitted, so `name="file"` is what puts the bytes in the request. `accept="image/*"` makes the browser's file picker show only images.

```tsx
<input
  id="image-input"
  type="file"
  name="file"
  accept="image/*"
/>
```

4. **Keep the existing image's id.** When the note already has an image, a hidden input sends its id. The server then knows to update that image, for example when the user only changes its alt text.

```tsx
{existingImage ? (
  <input name="imageId" type="hidden" value={image?.id} />
) : null}
```

Note that `accept` is a convenience, not a security check: a user can still pick any file. Real enforcement belongs on the server.

## Server side: parse, then validate

The action swaps `request.formData()` for Remix's multipart parser with a 3 MB cap per part. The second step then moves the image fields into the Zod schema so they are typed and checked.

### Step 1: parse the multipart body

```tsx
import {
  unstable_createMemoryUploadHandler as createMemoryUploadHandler,
  unstable_parseMultipartFormData as parseMultipartFormData,
} from '@remix-run/node'

const MAX_UPLOAD_SIZE = 1024 * 1024 * 3 // 3 MB

const formData = await parseMultipartFormData(
  request,
  createMemoryUploadHandler({ maxPartSize: MAX_UPLOAD_SIZE }),
)
```

The memory upload handler keeps each file in memory as a standard `File` object. `maxPartSize` makes the parser throw as soon as a part goes past 3 MB, so an oversized upload never fills the server's memory. The result is an ordinary `FormData`, so the rest of the action reads it the same way as before.

In this first step the image fields are read straight from `formData` and passed to `updateNote`. `formData.get()` returns `FormDataEntryValue | null`, which does not match the expected types, hence the `@ts-expect-error` lines:

```tsx
images: [
  {
    // @ts-expect-error we'll fix this in the next exercise
    id: formData.get('imageId'),
    // @ts-expect-error
    file: formData.get('file'),
    // @ts-expect-error
    altText: formData.get('altText'),
  },
],
```

### Step 2: validate with Zod

The file-validation step removes those escapes by adding the three fields to `NoteEditorSchema`:

```tsx
const NoteEditorSchema = z.object({
  title: z.string().max(titleMaxLength),
  content: z.string().max(contentMaxLength),
  imageId: z.string().optional(),
  file: z.instanceof(File).refine(
    file => file.size <= MAX_UPLOAD_SIZE,
    'File size must be less than 3MB',
  ),
  altText: z.string().optional(),
})
```

`z.instanceof(File)` checks that the field is a real file, not a string. The `.refine()` adds a size rule with a readable message, which Conform shows next to the field instead of a crash. The action then takes typed values from the parsed submission:

```tsx
const { title, content, imageId, altText, file } = submission.value

await updateNote({
  id: params.noteId,
  title,
  content,
  images: [{ file, id: imageId, altText }],
})
```

The two size checks do different jobs. `maxPartSize` protects the server from huge bodies; the Zod rule turns a too-large file into a friendly form error.

One open point: the exercise comment asked for all three image fields to be optional, but `file` has no `.optional()`. Worth testing that saving a note without choosing a new image (for example, changing only the alt text) still passes validation.

## Summary

A working image upload in Remix comes down to five lines of intent:

| Where        | Change                                                        | Why                                            |
| ------------ | ------------------------------------------------------------- | ---------------------------------------------- |
| `<Form>`     | `encType="multipart/form-data"`                               | Lets the browser send file bytes               |
| File input   | `name="file"`, `accept="image/*"`                             | Submits the file; filters the picker to images |
| Hidden input | `name="imageId"`                                              | Keeps the existing image when editing          |
| Action       | `parseMultipartFormData` + memory handler, 3 MB `maxPartSize` | Parses parts and caps their size               |
| Zod schema   | `imageId`, `file`, `altText` with a size `refine`             | Typed values and friendly errors               |

The memory handler is fine for a workshop, but it holds every upload in RAM. A production app would usually stream files to disk or object storage instead, for example with `unstable_createFileUploadHandler`.

## Sources

- [MDN: input type=file](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file)
- [MDN: File](https://developer.mozilla.org/en-US/docs/Web/API/File)
- [Remix: unstable_parseMultipartFormData](https://remix.run/docs/en/main/utils/parse-multipart-form-data)
- [Remix: unstable_createMemoryUploadHandler](https://remix.run/docs/en/main/utils/unstable-create-memory-upload-handler)
