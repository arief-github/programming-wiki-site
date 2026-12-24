---
type: project
tags:
  - project
  - remix
  - forms
  - security
  - csrf
status: active
created: 2026-12-24
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms
  - https://github.com/sergiodxa/remix-utils#csrf
repo: private Repo
---

## Summary

In a CSRF (Cross-Site Request Forgery) attack, another website makes a logged-in user's browser submit a form to your app. The defense used here is a random token kept in two places, a signed cookie and a hidden form field. The server accepts the form only when both match.

This post follows two commits from exercise `07.csrf` of the Epic Web _Professional Web Forms_ workshop:

| Commit    | Exercise                  | What it does                                                            |
| --------- | ------------------------- | ----------------------------------------------------------------------- |
| `329c7dd` | `01.problem.setup`        | Creates the token, sends it as loader data and in a signed cookie       |
| `6be5bfc` | `02.problem.verification` | Puts the token in the delete-note form and checks it in the action      |

```mermaid
graph LR
  L[root loader<br/>csrf.commitToken] -->|set-cookie| C[signed csrf cookie]
  L -->|loader data| P[AuthenticityTokenProvider]
  P --> I[AuthenticityTokenInput<br/>hidden field]
  C -->|POST| A[note action<br/>csrf.validate]
  I -->|POST| A
  A -->|CSRFError| R[403 Invalid CSRF Token]
  A -->|match| OK[delete note]
```

## Why two copies?

The attacker's page can make the browser send a request, but it can't read your app's cookies or HTML. So it can't know which value to put in the hidden field.

|              | Your own page | Attacker's page                      |
| ------------ | ------------- | ------------------------------------ |
| Cookie       | Sent          | Possibly sent, depending on `SameSite` |
| Hidden field | Correct token | **Unknown to the attacker**          |
| Result       | Accepted      | **403**                              |

---

## 1. Issue the token (`329c7dd`)

`app/utils/csrf.server.ts`:

```ts
import { createCookie } from '@remix-run/node'
import { CSRF } from 'remix-utils/csrf/server'

const cookie = createCookie('csrf', {
	path: '/',
	httpOnly: true,
	secure: process.env.NODE_ENV === 'production',
	sameSite: 'lax',
	secrets: process.env.SESSION_SECRET.split(','),
})

export const csrf = new CSRF({ cookie })
```

| Option     | Why                                                              |
| ---------- | ---------------------------------------------------------------- |
| `httpOnly` | JavaScript in the page can't read the cookie                     |
| `secure`   | HTTPS only in production, so local HTTP still works              |
| `sameSite` | `lax` keeps the cookie off cross-site POST requests              |
| `secrets`  | Signs the cookie, so a changed value is rejected                 |

The root loader then sends both copies:

```tsx
export async function loader({ request }: LoaderFunctionArgs) {
	const honeyProps = honeypot.getInputProps()
	const [csrfToken, csrfCookieHeader] = await csrf.commitToken(request)
	return json(
		{ username: os.userInfo().username, ENV: getEnv(), honeyProps, csrfToken },
		{ headers: csrfCookieHeader ? { 'set-cookie': csrfCookieHeader } : {} },
	)
}
```

**Why the conditional header:** when the request already has a valid token, `commitToken` reuses it and returns `null` for the cookie, so there is nothing to set.

## 2. Verify the token (`6be5bfc`)

**Root:** put the token in React context so any form can use it.

```tsx
<AuthenticityTokenProvider token={data.csrfToken}>
	<HoneypotProvider {...data.honeyProps}>
		<App />
	</HoneypotProvider>
</AuthenticityTokenProvider>
```

**Form:** `<AuthenticityTokenInput />` renders `<input type="hidden" name="csrf" value="...">`.

```tsx
<Form method="post">
	<AuthenticityTokenInput />
	{/* delete button */}
</Form>
```

**Action:** validate before doing anything else with the form.

```ts
const formData = await request.formData()

try {
	await csrf.validate(formData, request.headers)
} catch (error) {
	if (error instanceof CSRFError) {
		throw new Response('Invalid CSRF Token', { status: 403 })
	}
	throw error
}
```

Only `CSRFError` becomes a 403. Any other error is a real bug and is thrown again.

### What `csrf.validate` rejects

| Request                             | `error.code`              |
| ----------------------------------- | ------------------------- |
| No cookie, or its signature is invalid | `missing_token_in_cookie` |
| No `csrf` field in the form         | `missing_token_in_body`   |
| Field and cookie differ             | `mismatched_token`        |

To try it by hand, open a note, clear the cookies in DevTools, and press Delete. The response should be a 403.

---

## Why `SESSION_SECRET.split(',')`?

`createCookie` takes an array of secrets, but an environment variable is one string. Splitting on commas allows several secrets at once, which makes **secret rotation** possible:

- New cookies are signed with the **first** secret.
- Incoming cookies are checked against **every** secret.

| Step          | `SESSION_SECRET` | Cookies signed with `old` |
| ------------- | ---------------- | ------------------------- |
| Before        | `old`            | accepted                  |
| Transition    | `new,old`        | accepted                  |
| After         | `new`            | rejected                  |

The code only _supports_ rotation. Changing the variable and restarting the app is still manual.

- Put the new secret **first**.
- Don't add a space after the comma. `split` doesn't trim, so `' old'` is a different secret.
- If a secret leaked, drop it at once instead of keeping it for a transition.
- Rotation changes the **signing secret**, not the CSRF token inside the cookie.

> [!note] Existing cookies are not re-signed
> During the transition, `commitToken` sees a valid old cookie and sends no new one, so that cookie keeps its old signature. This cookie has no `maxAge`, so it normally lasts until the browser session ends. Users who still have it when `old` is removed get a new token on the next page load, but a form they already had open fails with a 403.

## Gotcha: `?.` hides a missing secret

`SESSION_SECRET` is required at startup in `env.server.ts`:

```ts
const schema = z.object({
	NODE_ENV: z.enum(['production', 'development', 'test'] as const),
	HONEYPOT_SECRET: z.string(),
	SESSION_SECRET: z.string(),
})
```

This also types the variable as `string`, so `.split(',')` works without `?.`. If TypeScript complains that it may be `undefined`, add the schema entry instead of writing `?.split(',')`. With `?.`, a missing variable gives `secrets: undefined`, and Remix creates an **unsigned** cookie without any error.

## Limits

- **XSS defeats it.** A script running in your page can read the hidden field.
- **Every form that changes data needs it.** These commits only protect deleting a note. The workshop's next step moves the `try/catch` into a shared `validateCSRF` helper for all forms.

## Related notes

- [[Rate Limiting Form Submissions in Remix with Express]]
- [[Honeypot Fields Against Spam Bots in Remix]]
- [[Web Forms with Remix v2]]
- [remix-utils: CSRF](https://github.com/sergiodxa/remix-utils#csrf)
- [Remix: createCookie](https://remix.run/docs/en/main/utils/cookies#createcookie)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
