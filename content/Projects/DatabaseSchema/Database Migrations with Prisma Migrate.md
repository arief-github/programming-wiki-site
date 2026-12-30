---
type: project
tags:
  - project
  - prisma
  - sqlite
  - database
  - migrations
status: active
created: 2026-12-26
publish: true
source:
  - https://www.epicweb.dev/workshops/data-modeling-deep-dive
  - https://www.prisma.io/docs/orm/prisma-migrate
repo: private Repo
---

## Summary

A migration is a SQL file that takes a database from one schema version to the next. You commit it with the code, so every environment can apply the same changes in the same order.

This post generates the first migration for the notes database from [[Database Schema and Relationships with Prisma]], then tests what happens when a later change conflicts with existing data.

It follows one commit from exercise `03.migrations` of the Epic Web _Data Modeling Deep Dive_ workshop:

| Commit    | Exercise                | What it does                                          |
| --------- | ----------------------- | ----------------------------------------------------- |
| `0ec6353` | `01.problem.migrations` | Generates the `init` migration and applies it         |

## Why not keep using `db push`?

`npx prisma db push` makes the database match `schema.prisma`, but leaves no record of what changed. That is fine for experiments. With real data, you want to review the SQL first and sometimes add steps of your own.

| Command                     | Use it for                      | Writes a SQL file | May reset the database  |
| --------------------------- | ------------------------------- | ----------------- | ----------------------- |
| `prisma db push`            | Trying out a schema             | No                | Asks first              |
| `prisma migrate dev`        | Creating migrations, locally    | Yes               | Asks first              |
| `prisma migrate deploy`     | Applying them in production     | No                | Never                   |

---

## 1. Generate the migration (`0ec6353`)

```sh
npx prisma migrate dev
```

I named it `init`. The schema itself didn't change; the command added this:

```
prisma/migrations/
├── 20261226121921_init/
│   └── migration.sql
└── migration_lock.toml
```

- **The timestamp** sets the order in which migrations run.
- **`migration_lock.toml`** records the provider, `sqlite`. Migration SQL is written for one provider, so you can't switch to Postgres and reuse it.

> [!warning] This reset my database
> The tables had been created with `db push`, so there was no migration history to build on. The command asks to delete the data in that case. My user, note and six images were gone afterwards. Only accept this for data you can recreate.

## 2. Read the SQL

Here is the `Note` table, and one of the indexes:

```sql
-- CreateTable
CREATE TABLE "Note" (
    "id" TEXT NOT NULL PRIMARY KEY,
    "title" TEXT NOT NULL,
    "content" TEXT NOT NULL,
    "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" DATETIME NOT NULL,
    "ownerId" TEXT NOT NULL,
    CONSTRAINT "Note_ownerId_fkey" FOREIGN KEY ("ownerId") REFERENCES "User" ("id") ON DELETE CASCADE ON UPDATE CASCADE
);

-- CreateIndex
CREATE UNIQUE INDEX "UserImage_userId_key" ON "UserImage"("userId");
```

The SQL shows which parts of the schema the database handles:

| In `schema.prisma`     | In the SQL                                   |
| ---------------------- | -------------------------------------------- |
| `@default(now())`      | `DEFAULT CURRENT_TIMESTAMP`                  |
| `@unique`              | `CREATE UNIQUE INDEX`                        |
| `onDelete: Cascade`    | `ON DELETE CASCADE`                          |
| `@default(cuid())`     | Nothing: Prisma generates the ID             |
| `@updatedAt`           | Only `NOT NULL`: Prisma sets the time        |
| `owner`, `notes`       | No columns: only `ownerId` is stored         |

So if you insert rows with plain SQL, you must supply `id` and `updatedAt` yourself.

## 3. How Prisma knows what has run

Prisma adds a `_prisma_migrations` table to the database. Mine has one row, with the migration's name, a checksum of the file and the time it finished.

`migrate deploy` compares that table with the folder and runs only what is missing. I ran it twice on an empty database: the first run applied `init`, the second said `No pending migrations to apply.`

---

## When existing data gets in the way

`init` only creates tables. The harder case is a **breaking schema change**, where the rows you already have don't fit the new schema.

For example, make `name` required:

```prisma
model User {
  // ...
  name String // was String?
}
```

I tried this on a copy of the old exercise database, after adding a user without a name. SQLite can't add `NOT NULL` to an existing column, so Prisma's SQL builds a new table and copies the rows over (shortened):

```sql
CREATE TABLE "new_User" ( /* ... */ "name" TEXT NOT NULL /* ... */ );
INSERT INTO "new_User" (/* ... */) SELECT /* ... */ FROM "User";
DROP TABLE "User";
ALTER TABLE "new_User" RENAME TO "User";
```

Running it failed at the copy:

```
NOT NULL constraint failed: new_User.name
```

Prisma can't guess what the missing name should be. That is your decision, so add it at the top of the migration, before you apply it:

```sql
UPDATE "User" SET "name" = "username" WHERE "name" IS NULL;
```

With that line, the migration succeeded. The user's name became their username, and the existing note was still there.

To get the file without running it, so you can edit it first:

```sh
npx prisma migrate dev --create-only --name require_name
```

## Changing the schema without downtime

During a deploy, old and new code can run at the same time. If the column becomes required while old code still writes empty names, those writes fail. The workshop's answer is **widen, then narrow**:

1. **Widen:** keep `name` optional, and deploy code that always writes it.
2. **Backfill:** fill in the old rows.
3. **Narrow:** make `name` required once nothing writes an empty one.

## Adopting migrations on a database you can't reset

`migrate deploy` refuses a database that already has tables but no history:

```
Error: P3005
The database schema is not empty.
```

If the tables already match the migration, mark it as applied without running it:

```sh
npx prisma migrate resolve --applied 20261226121921_init
```

On my copy of the old database, this kept the data, and `migrate deploy` then had nothing left to do. Prisma calls this _baselining_.

## Gotchas

- **Don't edit a migration that has been applied.** I changed one afterwards, and `migrate deploy` still reported nothing to do: the edit never reached that database, but a new database would get it. Add a new migration instead.
- **A failed migration blocks the next ones.** Prisma stops with `P3018` until you resolve it, so test on a copy of real data first.
- **Commit the whole `prisma/migrations` folder**, including the lock file.

## Related notes

- [[Database Schema and Relationships with Prisma]]
- [[Seeding a Database with Prisma]]
- [[Generating Seed Data with Faker and Prisma]]
- [Prisma Migrate: mental model](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/mental-model)
- [Prisma: baselining a database](https://www.prisma.io/docs/orm/prisma-migrate/workflows/baselining)
- [Epic Stack: database migrations](https://github.com/epicweb-dev/epic-stack/blob/main/docs/database.md#migrations)
