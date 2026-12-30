---
type: project
tags:
  - project
  - prisma
  - sqlite
  - database
  - seeding
status: active
created: 2026-12-27
publish: true
source:
  - https://www.epicweb.dev/workshops/data-modeling-deep-dive
  - https://www.prisma.io/docs/orm/prisma-migrate/workflows/seeding
repo: private Repo
---

## Summary

A seed script fills a database with known starting data. This post makes one that can run again and again with the same result, then puts all its inserts into a single nested write.

It uses the schema from [[Database Schema and Relationships with Prisma]] and follows two commits from exercise `04.seed` of the Epic Web _Data Modeling Deep Dive_ workshop:

| Commit    | Exercise            | What it does                                             |
| --------- | ------------------- | -------------------------------------------------------- |
| `6bca1eb` | `01.problem.init`   | Configures the seed command and makes the script repeatable |
| `963d5db` | `02.problem.nested` | Creates the user, note and images in one nested write    |

---

## 1. Tell Prisma how to seed (`6bca1eb`)

Add the command to `package.json`:

```json
"prisma": {
  "seed": "npx tsx prisma/seed.ts"
}
```

| Command                    | What it does                                             |
| -------------------------- | -------------------------------------------------------- |
| `npx prisma db seed`       | Runs the seed script                                     |
| `npx prisma migrate reset` | Deletes all data, reapplies the migrations, then seeds   |
| `npx prisma db push`       | Creates the tables, but doesn't seed them                |

This is the Prisma 6 setup. Prisma 7 reads the seed command from `prisma.config.ts` instead.

## 2. Make it repeatable

The old script added images to the first note it found, so it needed a note to exist already. The new one starts by clearing the data and creates everything itself:

```ts
await prisma.user.deleteMany()

const kody = await prisma.user.create({
	data: { email: 'kody@kcd.dev', username: 'kody', name: 'Kody' },
})

await prisma.note.create({
	data: {
		id: 'd27a197e',
		title: 'Basic Koala Facts',
		content: '...',
		ownerId: kody.id,
		images: {
			create: [
				/* two images, read from disk */
			],
		},
	},
})
```

- **Deleting the users is enough.** Every relation uses `onDelete: Cascade`, so their notes and images go too.
- **Without the delete, the second run fails.** `email` and `username` are unique, so Prisma stops with `P2002`, a unique constraint error.

I ran it twice in a row. Both times it left one user, one note and two images.

> [!warning] Never point this at production
> `deleteMany()` without a filter deletes every user, and here everything they own.

### The error I got stuck on

```
Error: You need to have a note in the database first
```

I suspected `DATABASE_URL`, but the connection was fine. The message came from a check left over from the old script:

```ts
const firstNote = await prisma.note.findFirst()

if (!firstNote) {
	throw new Error('You need to have a note in the database first')
}
```

It now ran right after `deleteMany()`, so there was never a note to find. Deleting the check fixed it. The clue was in the database: `kody` was there, so the script had connected and stopped partway.

## 3. Nest the writes (`963d5db`)

The images were already nested inside the note. This step nests the note inside the user as well:

```ts
await prisma.user.deleteMany()

await prisma.user.create({
	data: {
		email: 'kody@kcd.dev',
		username: 'kody',
		name: 'Kody',
		notes: {
			create: [
				{
					id: 'd27a197e',
					title: 'Basic Koala Facts',
					content: '...',
					images: {
						create: [
							/* the same two images */
						],
					},
				},
			],
		},
	},
})
```

Prisma fills in `ownerId` and `noteId`, so the `kody` variable is no longer needed. The resulting data is the same.

### What changes in the SQL

I turned on Prisma's query log for both versions (shortened):

```sql
-- Separate writes
DELETE FROM User
INSERT INTO User
BEGIN
INSERT INTO Note
INSERT INTO NoteImage   -- both images
COMMIT

-- Nested write
DELETE FROM User
BEGIN
INSERT INTO User
INSERT INTO Note
INSERT INTO NoteImage   -- both images
COMMIT
```

The inserts are the same. What moved is `BEGIN`: the user is now in the same transaction as the note and images.

### What changes when something fails

I broke each version in two ways, on copies of the database:

| Failure                                | Separate writes       | Nested write     |
| -------------------------------------- | --------------------- | ---------------- |
| An image file is missing               | User saved, no note   | Nothing saved    |
| The database rejects the image insert  | User saved, no note   | Nothing saved    |

The two failures are prevented differently. A database error rolls back the transaction. A missing file never reaches the database, because JavaScript reads the files before it calls `user.create`.

`deleteMany()` is a separate query in both versions, so the old data is gone either way.

---

## `create`, `connect` or `connectOrCreate`?

Nested writes can also link to records that already exist:

| Option            | If the record exists           | If it doesn't                |
| ----------------- | ------------------------------ | ---------------------------- |
| `create`          | Still tries to add a new one   | Creates it                   |
| `connect`         | Links to it                    | Fails, and nothing is saved  |
| `connectOrCreate` | Links to it, without updating it | Creates it, then links to it |

- **`create`** fits this seed: the database was just cleared, and each image belongs to one note.
- **`connect`** fits a new note for a user who already exists: `owner: { connect: { username: 'kody' } }`.
- **`connectOrCreate`** fits shared records, such as tags, where the tag may or may not be there yet.

`connect` and `connectOrCreate` find the record by a unique field, such as `id` or `username`.

## When to keep writes separate

Nest when the parent and children are created together. Keep them separate when the parent already exists, or when there is logic between the steps. If separate writes must still succeed or fail together, wrap them in `prisma.$transaction`.

## Gotchas

- **File paths are relative to where you run the command.** `./tests/fixtures/...` works from the exercise folder, not from `prisma/`.
- **Give a record a fixed `id` if you link to it.** The note is always `d27a197e`, so its URL survives a reseed. The user's ID changes every time.

## Related notes

- [[Database Schema and Relationships with Prisma]]
- [[Database Migrations with Prisma Migrate]]
- [[Generating Seed Data with Faker and Prisma]]
- [Prisma: seeding](https://www.prisma.io/docs/orm/prisma-migrate/workflows/seeding)
- [Prisma: nested writes](https://www.prisma.io/docs/orm/v7/prisma-client/queries/relation-queries#nested-writes)
