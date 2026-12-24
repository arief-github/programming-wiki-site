---
type: project
tags:
  - project
  - remix
  - express
  - forms
  - security
  - rate-limiting
status: active
created: 2026-12-25
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms
  - https://github.com/express-rate-limit/express-rate-limit
repo: private Repo
---

## Summary

Rate limiting caps how many requests one client can make in a period of time. Here it runs as Express middleware in front of Remix, using `express-rate-limit`. Requests over the limit get a `429 Too Many Requests` and never reach a loader or action.

This post follows two commits from exercise `08.rate-limiting` of the Epic Web _Professional Web Forms_ workshop:

| Commit    | Exercise           | What it does                                              |
| --------- | ------------------ | --------------------------------------------------------- |
| `8374aa1` | `01.problem.basic` | One limit for every request that reaches the middleware   |
| `341110f` | `02.problem.tuned` | Three limits, chosen by request method and path           |

```mermaid
graph LR
  R[Request] --> M{GET or HEAD?}
  M -->|yes| G[general<br/>1000 / min]
  M -->|no| S{path includes<br/>/signup?}
  S -->|yes| X[strongest<br/>10 / min]
  S -->|no| W[strong<br/>100 / min]
  G --> L{over the limit?}
  X --> L
  W --> L
  L -->|yes| E[429]
  L -->|no| A[Remix handler]
```

---

## 1. One limit for everything (`8374aa1`)

`server/index.ts`:

```ts
import rateLimit from 'express-rate-limit'

const limitMultiple = process.env.TESTING ? 10_000 : 1

app.use(
	rateLimit({
		windowMs: 60 * 1000,
		limit: 1000 * limitMultiple,
		standardHeaders: true,
		legacyHeaders: false,
	}),
)
```

| Option            | Meaning                                                   |
| ----------------- | --------------------------------------------------------- |
| `windowMs`        | Length of the counting window, here one minute            |
| `limit`           | Requests allowed per client in that window                |
| `standardHeaders` | Send the `RateLimit-*` response headers                   |
| `legacyHeaders`   | `false` turns off the older `X-RateLimit-*` headers       |

By default, a client is identified by its IP address (`req.ip`).

**Why `limitMultiple`:** Playwright submits forms much faster than a person. With `TESTING` set, the middleware still runs but its limits are 10,000 times higher, so tests don't fail with a 429.

**Why it goes here:** the middleware sits after `express.static` and before the Remix handler. Static files that are found are served first and don't use up the limit.

## 2. Three limits (`341110f`)

A thousand requests a minute is fine for reading pages, but far too many for a sign-up form. Writes also tend to cost more: validation, password hashing, database writes, emails.

| Tier      | Applies to                | Limit per minute |
| --------- | ------------------------- | ---------------- |
| General   | `GET` and `HEAD`          | 1000             |
| Strong    | Other writes              | 100              |
| Strongest | Writes to `/signup`       | 10               |

The shared options move into one object, and each tier overrides only `limit`:

```ts
const rateLimitDefault = {
	windowMs: 60 * 1000,
	limit: 1000 * limitMultiple,
	standardHeaders: true,
	legacyHeaders: false,
}

const strongestRateLimit = rateLimit({
	...rateLimitDefault,
	limit: 10 * limitMultiple,
})
const strongRateLimit = rateLimit({
	...rateLimitDefault,
	limit: 100 * limitMultiple,
})
const generalRateLimit = rateLimit(rateLimitDefault)
```

> [!note] The commit uses a lower number
> In `341110f`, the strongest tier is `limit: 2`, which makes the 429 easy to trigger by hand. The exercise asks for `10 * limitMultiple`, as shown above. A fixed `2` also ignores `TESTING`, so it would block fast sign-up tests.

A small middleware then picks the tier:

```ts
app.use((req, res, next) => {
	const strongPaths = ['/signup']

	if (req.method !== 'GET' && req.method !== 'HEAD') {
		if (strongPaths.some(p => req.path.includes(p))) {
			return strongestRateLimit(req, res, next)
		}
		return strongRateLimit(req, res, next)
	}

	return generalRateLimit(req, res, next)
})
```

Each `rateLimit()` call returns ordinary Express middleware, so it can be called with `(req, res, next)`. Create the limiters **once**, outside the handler. A limiter created per request would start with an empty counter every time.

Each limiter also keeps its own count. Using up the sign-up limit doesn't stop the same user from reading pages.

---

## See it work

I ran the same tier logic in a small Express app with the strongest limit set to 2:

| Request               | Status  | `RateLimit-Limit` | `RateLimit-Remaining` |
| --------------------- | ------- | ----------------- | --------------------- |
| `POST /signup`        | 200     | 2                 | 1                     |
| `POST /signup?_data=x` | 200    | 2                 | 0                     |
| `POST /signup`        | **429** | 2                 | 0                     |
| `GET /signup`         | 200     | 1000              | 999                   |
| `POST /notes`         | 200     | 100               | 99                    |

The query string makes no difference, because `req.path` doesn't include it. The 429 response also has a `Retry-After: 60` header and this plain-text body:

```text
Too many requests, please try again later.
```

## Gotchas

- **`includes` matches more than `/signup`.** In the same test, `POST /users/signup-fan` was also counted by the strongest tier. Use `req.path === p` if you need an exact match.
- **Behind a proxy, `req.ip` may be the proxy's address.** All users would then share one limit. This server doesn't set Express's `trust proxy`, so configure it to match your hosting before deploying. Don't use `trust proxy: true` blindly, because clients could then fake their IP with `X-Forwarded-For`.
- **Counts live in memory by default.** They reset when the server restarts, and each server instance counts separately. Use an external store such as Redis to share them.

## Limits

- **An IP address isn't a person.** People in one office can share an IP, and an attacker can use many.
- **It slows abuse but doesn't identify it.** A slow bot stays under the limit, so keep the honeypot and CSRF checks too.

## Related notes

- [[CSRF Protection with Signed Cookies in Remix]]
- [[Honeypot Fields Against Spam Bots in Remix]]
- [[Web Forms with Remix v2]]
- [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit)
- [Express: behind proxies](https://expressjs.com/en/guide/behind-proxies.html)
