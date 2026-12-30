---
type: project
tags:
  - project
  - prisma
  - sqlite
  - database
  - data-modeling
status: active
created: 2026-12-25
publish: true
source:
  - https://www.epicweb.dev/workshops/data-modeling-deep-dive
  - https://www.prisma.io/docs/orm/prisma-schema/data-model/relations
repo: private Repo
---

## Summary

A relational schema stores each fact once and connects the pieces by ID. This post builds a small notes database with Prisma and SQLite: a user, their notes, and images for both.

It follows three commits from exercises `01.schema` and `02.relationships` of the Epic Web _Data Modeling Deep Dive_ workshop:

| Commit    | Exercise                 | What it does                                                 |
| --------- | ------------------------ | ------------------------------------------------------------ |
| `d12846a` | `01.problem.init`        | Sets up Prisma with SQLite and adds `User`                   |
| `07ffa1d` | `01.problem.one-to-many` | Adds `Note`, owned by a user                                 |
| `5d3e040` | `02.problem.one-to-one`  | Adds `UserImage` and `NoteImage`, plus a script to seed images |

```mermaid
erDiagram
  User ||--o{ Note : owns
  User ||--o| UserImage : has
  Note ||--o{ NoteImage : has
```

## Why separate tables?

Imagine keeping everything in one table:

| username | note1  | note2  |
| -------- | ------ | ------ |
| kody     | Koalas | Trees  |
| hannah   | Snacks | _null_ |

- A third note needs a new column.
- Searching notes means checking every note column.
- Using one row per note instead repeats the user's details, and the copies can drift apart.

With a separate `Note` table, a user can have any number of notes and their details live in one row.

---

## 1. The `User` model (`d12846a`)

`npx prisma init --url file:./data.db` creates `prisma/schema.prisma` and adds `DATABASE_URL` to `.env`. Then comes the first model:

```prisma
model User {
  id       String  @id @default(cuid())
  email    String  @unique
  username String  @unique
  name     String?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

| Syntax             | Meaning                                                |
| ------------------ | ------------------------------------------------------ |
| `@id`              | Primary key                                            |
| `@default(cuid())` | Prisma generates a unique string ID                    |
| `@unique`          | The database rejects duplicates                        |
| `String?`          | Optional, so the column can be `NULL`                  |
| `@updatedAt`       | Prisma Client sets the time whenever it updates the record |

`npx prisma db push` applies the schema to the database.

## 2. One-to-many: `User` and `Note` (`07ffa1d`)

A user has many notes, and a note has one owner.

```prisma
model User {
  // ...
  notes Note[]
}

model Note {
  id      String @id @default(cuid())
  title   String
  content String

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  owner   User   @relation(fields: [ownerId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  ownerId String
}
```

Only `ownerId` is a real column. `owner` and `notes` exist in Prisma so that queries can follow the relation.

**Why the foreign key is on `Note`:** a column holds one value. Each note has exactly one owner, so one `ownerId` is enough. A user would need a list of note IDs.

**What it buys you:** the database refuses a note whose owner doesn't exist, even if the app has a bug.

## 3. One-to-one: `User` and `UserImage` (`5d3e040`)

```prisma
model User {
  // ...
  image UserImage?
}

model UserImage {
  id          String  @id @default(cuid())
  altText     String?
  contentType String
  blob        Bytes

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  userId String @unique
}
```

The difference from one-to-many is `@unique` on the foreign key: each user ID can appear only once. The image is optional on `User`, but an image must have a user.

**Why not put these columns on `User`?** Reading a user would then load the image bytes too, unless every query leaves them out. In a separate table, the bytes load only when asked for.

`NoteImage` has the same fields, but its `noteId` has **no** `@unique`. A note can have many images, so this is one-to-many again.

### Why two image models?

`UserImage` and `NoteImage` are nearly identical, so one shared `Image` model looks tempting. It would need an optional foreign key for each possible parent, and the schema couldn't say that exactly one must be set.

With separate models, each foreign key is required. Adding a `NotePDF` later doesn't touch the existing tables.

---

## What happens on delete?

`onDelete` decides what happens to the child rows when the parent is deleted.

Every relation in this schema uses `Cascade`:

| Relation         | Deleting the parent also deletes |
| ---------------- | -------------------------------- |
| `Note.owner`     | The user's notes                 |
| `UserImage.user` | The user's image                 |
| `NoteImage.note` | The note's images                |

`onUpdate: Cascade` does the same for ID changes: if a user's `id` changes, `ownerId` follows. Changing other fields, such as `name`, has no effect on the notes.

> [!warning] Leaving out `onDelete` is also a choice
> For a required relation, Prisma defaults to `onDelete: Restrict` and `onUpdate: Cascade`. My first version of `Note.owner` had no `onDelete`, so deleting a user who had a note failed with `FOREIGN KEY constraint failed`.

`Cascade` suits data that has no meaning without its parent. For records you must keep, such as invoices, `Restrict` is safer.

## See it work

I ran these statements with `sqlite3` on copies of the exercise databases, with `PRAGMA foreign_keys = ON`:

| Database | Action                              | Result                            |
| -------- | ----------------------------------- | --------------------------------- |
| Step 2   | Insert a note with an unknown owner | `FOREIGN KEY constraint failed`   |
| Step 2   | Delete a user who has a note        | The note is deleted too           |
| Step 3   | Add a second image for one user     | `UNIQUE constraint failed: UserImage.userId` |
| Step 3   | Delete a user                       | Their note and all images are deleted |

The last delete cascades through two levels: from the user to the note, then from the note to its images.

## Many-to-many

The exercises don't need this one yet, but the workshop introduces it with posts and tags. One foreign key isn't enough when both sides can have many, so a third table stores the pairs. Prisma creates it when both models have a list:

```prisma
model Post {
  id   String @id @default(cuid())
  tags Tag[]
}

model Tag {
  id    String @id @default(cuid())
  posts Post[]
}
```

Write the join model yourself if the pair needs its own data, such as when a tag was added.

## Which one do I need?

Ask the question from both sides:

| Can A have many B? | Can B have many A? | Relation     | How                           |
| ------------------ | ------------------ | ------------ | ----------------------------- |
| No                 | No                 | One-to-one   | Foreign key with `@unique`    |
| Yes                | No                 | One-to-many  | Foreign key on B              |
| Yes                | Yes                | Many-to-many | Join table                    |

## Gotchas

- **Foreign keys aren't indexed automatically here.** In the step 3 database, finding notes by `ownerId` scans the whole table. `UserImage.userId` does have an index, but only because of `@unique`. For larger tables, add `@@index([ownerId])`.
- **SQLite checks foreign keys per connection.** In the `sqlite3` shell they are usually off, so run `PRAGMA foreign_keys = ON` before testing deletes by hand.
- **`data.db` holds real rows.** Check what is in it before committing it.

## Related notes

- [[Database Migrations with Prisma Migrate]]
- [[Seeding a Database with Prisma]]
- [[Generating Seed Data with Faker and Prisma]]
- [[File Upload with Multipart Forms in Remix]]
- [Prisma: relations](https://www.prisma.io/docs/orm/prisma-schema/data-model/relations)
- [Prisma: referential actions](https://www.prisma.io/docs/orm/prisma-schema/data-model/relations/referential-actions)
- [SQLite: foreign key support](https://www.sqlite.org/foreignkeys.html)
