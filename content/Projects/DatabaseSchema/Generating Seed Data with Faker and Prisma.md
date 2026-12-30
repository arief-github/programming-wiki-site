---
type: project
tags:
  - project
  - prisma
  - sqlite
  - database
  - seeding
  - faker
status: active
created: 2026-12-31
publish: true
source:
  - https://www.epicweb.dev/workshops/data-modeling-deep-dive
  - https://fakerjs.dev/api/
repo: private Repo
---

## Summary

One hard-coded user is easy to rely on, but it doesn't show how an app behaves with more data. This post uses [Faker](https://fakerjs.dev/) to generate users, notes and images, then makes sure the generated usernames are valid and unique.

It continues from [[Seeding a Database with Prisma]] and follows three commits from exercise `05.generated` of the Epic Web _Data Modeling Deep Dive_ workshop:

| Commit    | Exercise               | What it does                                      |
| --------- | ---------------------- | ------------------------------------------------- |
| `755f4da` | `01.problem.generated` | Adds one fake user with two notes                 |
| `060df8a` | `02.problem.dynamic`   | Creates five users with random notes and images   |
| `147e7ae` | `03.problem.unique`    | Makes usernames unique, short and lowercase       |

---

## 1. Generate one user (`755f4da`)

Faker has a function for most kinds of fields, so the nested write stays the same and only the values change:

```ts
import { faker } from '@faker-js/faker'

await prisma.user.create({
	data: {
		email: faker.internet.email(),
		username: faker.internet.userName(),
		name: faker.person.fullName(),
		notes: {
			create: [
				{
					title: faker.lorem.sentence(),
					content: faker.lorem.paragraphs(),
				},
				{
					title: faker.lorem.sentence(),
					content: faker.lorem.paragraphs(),
				},
			],
		},
	},
})
```

`kody` is still created by hand. The app needs at least one user whose username and note ID never change.

## 2. Generate many (`060df8a`)

A loop creates the users. Inside it, `Array.from` builds a list with a random length, and `map` fills it in:

```ts
for (let index = 0; index < totalUsers; index++) {
	await prisma.user.create({
		data: {
			...createUser(),
			image: { create: userImages[index % 10] },
			notes: {
				create: Array.from({
					length: faker.number.int({ min: 1, max: 3 }),
				}).map(() => ({
					title: faker.lorem.sentence(),
					content: faker.lorem.paragraphs(),
					images: {
						create: Array.from({
							length: faker.number.int({ min: 0, max: 9 }),
						}).map(() => noteImages[faker.number.int({ min: 0, max: 9 })]),
					},
				})),
			},
		},
	})
}
```

- **`createUser()` builds related fields together.** The username and email come from the same first and last name, so each user looks believable.
- **The image files are read once, before the loop.** `userImages` and `noteImages` each hold ten images that the records reuse.
- **`index % 10` cycles through those ten images.** User 10 gets image 0 again.

### The bug that didn't fail

My first version had a typo in the profile image line:

```ts
image: { create: userImages[index % 0] }
```

In JavaScript, `index % 0` is `NaN`, so `userImages[NaN]` is `undefined`. Prisma treats an `undefined` field as "not provided", so it skipped the image and the seed reported success.

The row counts gave it away:

| Version      | Users | Profile images |
| ------------ | ----- | -------------- |
| `index % 0`  | 6     | 1 (only Kody)  |
| `index % 10` | 6     | 6              |

`undefined` inside an array behaves differently. There, Prisma stops with an error:

```
Can not use `undefined` value within array. Use `null` or filter out `undefined` values.
```

> [!tip] Count the rows after seeding
> A seed that finishes without an error can still have missing data.

## 3. Keep usernames unique (`147e7ae`)

`username` and `email` are `@unique`, but Faker can return the same value twice. The [`enforce-unique`](https://www.npmjs.com/package/enforce-unique) package remembers earlier values and calls the function again when it sees a repeat:

```ts
import { UniqueEnforcer } from 'enforce-unique'

const uniqueUsernameEnforcer = new UniqueEnforcer()

const username = uniqueUsernameEnforcer
	.enforce(
		() =>
			faker.string.alphanumeric({ length: 2 }) +
			'_' +
			faker.internet.userName({
				firstName: firstName.toLowerCase(),
				lastName: lastName.toLowerCase(),
			}),
	)
	.slice(0, 20)
	.toLowerCase()
	.replace(/[^a-z0-9_]/g, '_')
```

- **The two random characters** make a repeat less likely in the first place.
- **The last three lines** apply the app's username rules: at most 20 characters, lowercase, and only letters, numbers and underscores.

The result looks like `ra_raphael_torphy11`. The email is built from the username, so it is as unique as the username is.

### Check the final value, not the raw one

The enforcer runs before the cleanup, so it compares raw values. Two different raw values can still become the same username: `aB_...` and `ab_...` match once lowercased, and long names can match once cut to 20 characters.

Moving the cleanup inside the callback closes that gap:

```ts
const username = uniqueUsernameEnforcer.enforce(() =>
	(
		faker.string.alphanumeric({ length: 2 }) +
		'_' +
		faker.internet.userName({
			firstName: firstName.toLowerCase(),
			lastName: lastName.toLowerCase(),
		})
	)
		.slice(0, 20)
		.toLowerCase()
		.replace(/[^a-z0-9_]/g, '_'),
)
```

I counted the duplicate usernames from each version, without writing to the database:

| Version                        | 10,000 users (average of 5 runs) | 100,000 users (1 run) |
| ------------------------------ | -------------------------------- | --------------------- |
| No enforcer                    | 3.4                              | 381                   |
| Cleanup after `enforce`        | 0                                | 2                     |
| Cleanup inside `enforce`       | 0                                | 0                     |

For five users, any version is fine. The commit uses the second one.

---

## Gotchas

- **The data changes on every run.** Call `faker.seed(1)` first if you need the same values each time.
- **The enforcer only knows its own values.** It doesn't look in the database, so clear the old data first or a new value may match an existing row.
- **It gives up eventually.** By default it throws after about 50 retries or 50 ms, which happens when the callback has too few possible values.
- **Images make the database grow quickly.** They are stored as blobs, so `data.db` went from 0.8 MB to 28 MB in step 2.

## Related notes

- [[Seeding a Database with Prisma]]
- [[Database Schema and Relationships with Prisma]]
- [[Database Migrations with Prisma Migrate]]
- [Faker: API reference](https://fakerjs.dev/api/)
- [enforce-unique](https://www.npmjs.com/package/enforce-unique)
