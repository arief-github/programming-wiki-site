---
type: project
tags:
  - project
  - remix
  - forms
  - security
  - honeypot
status: active
created: 2026-12-22
publish: true
source:
  - https://www.epicweb.dev/workshops/professional-web-forms
  - https://github.com/sergiodxa/remix-utils#form-honeypot
repo: private Repo
---

## Summary

A honeypot is an input that people never see but simple bots fill in. If it arrives filled, the server rejects the form. It costs nothing for real users: no puzzle and no extra click.

This post follows three commits from exercise `06.honeypot` of the Epic Web _Professional Web Forms_ workshop, all on the sign-up form:

| Commit    | Exercise             | What it does                                                                 |
| --------- | -------------------- | ---------------------------------------------------------------------------- |
| `dd985e7` | `01.problem.basic`   | Hand-written hidden `name` field, a 400 response when it's filled, and tests |
| `d7885c7` | `03.problem.provider` | `remix-utils` honeypot props sent from the root loader through `HoneypotProvider` |
| `ec775e9` | `04.problem.seed`    | A fixed `HONEYPOT_SECRET` as the encryption seed                             |

```mermaid
graph LR
  L[root loader<br/>honeypot.getInputProps] --> P[HoneypotProvider]
  P --> H[HoneypotInputs<br/>in signup form]
  H -->|POST| A[signup action<br/>honeypot.check]
  A -->|SpamError| R[400 Form not submitted properly]
  A -->|ok| OK[continue signup]
```

## Why a honeypot?

Any public form (sign-up, contact, comments) gets found by bots. They create fake accounts and post spam. The usual fix is a CAPTCHA, but it makes real people do extra work, it's hard for users with disabilities, and some people give up and leave.

A honeypot relies on one difference between people and simple bots:

|                          | Person in a browser       | Simple spam bot                         |
| ------------------------ | ------------------------- | --------------------------------------- |
| How it reads the form    | What the page shows       | The raw HTML                            |
| A `display: none` input  | Doesn't see it, leaves it empty | Sees one more `<input>` and **fills it** |
| Result on the server     | Field empty, accepted     | Field filled, **rejected**              |

In short: **if the invisible field comes back filled, treat the request as a bot.**

---

## 1. The hand-written version (`dd985e7`)

The first exercise builds the honeypot by hand, so the idea is clear before any library is involved.

**Form:** a hidden wrapper with a `name` input. The label is extra credit: it tells the rare person who does see the field (for example with CSS turned off) to leave it blank.

```tsx
<div style={{ display: 'none' }} aria-hidden>
	<label htmlFor="name-input">Please leave this field blank</label>
	<input id="name-input" name="name" type="text" />
</div>
```

**Action:** reject the request when the field has a value.

```ts
export async function action({ request }: ActionFunctionArgs) {
	const formData = await request.formData()
	invariantResponse(!formData.get('name'), 'Form not submitted properly')
	return redirect('/')
}
```

`invariantResponse` throws a `Response` with status 400 when the condition is false, so the sign-up code after it never runs.

**Tests:** two Playwright request tests cover both cases.

```ts
test('pengguna biasa bisa signup', async ({ request }) => {
	const res = await request.post('/signup', {
		form: { email: 'a@example.com', name: '' },
		maxRedirects: 0,
	})
	expect(res.status()).toBe(302)
})

test('bot yang mengisi honeypot ditolak', async ({ request }) => {
	const res = await request.post('/signup', {
		form: { email: 'a@example.com', name: 'bot' },
		maxRedirects: 0,
	})
	expect(res.status()).toBe(400)
})
```

`maxRedirects: 0` keeps the 302 visible, so the test checks the redirect itself instead of the page it leads to.

## 2. `remix-utils` and `HoneypotProvider` (`d7885c7`)

The workshop then moves to `remix-utils/honeypot`. It renders the hidden inputs, checks them on the server, and adds a second check based on time.

### The server instance

`app/utils/honeypot.server.ts`:

**Before**

```ts
export const honeypot = new Honeypot({
	validFromFieldName: null,
})
```

**After**

```ts
export const honeypot = new Honeypot({
	validFromFieldName: process.env.TESTING ? null : undefined,
})
```

**Why:** `null` turns the time check off, and `undefined` means "use the default field name, `from__confirm`". The check is now off only when `TESTING` is set, instead of always.

### Props from the root loader

`<HoneypotInputs />` doesn't know the field names or the encrypted timestamp by itself. It reads them from React context, so the root route has to provide them.

**Before**

```tsx
export async function loader() {
	return json({ username: os.userInfo().username, ENV: getEnv() })
}

export default function AppWithProviders() {
	return <App />
}
```

**After**

```tsx
import { HoneypotProvider } from 'remix-utils/honeypot/react'
import { honeypot } from './utils/honeypot.server.ts'

export async function loader() {
	const honeyProps = honeypot.getInputProps()

	return json({ username: os.userInfo().username, ENV: getEnv(), honeyProps })
}

export default function AppWithProviders() {
	const data = useLoaderData<typeof loader>()
	return (
		<HoneypotProvider {...data.honeyProps}>
			<App />
		</HoneypotProvider>
	)
}
```

**Why:** `getInputProps()` returns `{ nameFieldName, validFromFieldName, encryptedValidFrom }`. Putting the provider in the root means every form in the app can use `<HoneypotInputs />` without its own loader.

### What the sign-up page renders

The sign-up form just renders `<HoneypotInputs />`, and the action calls `honeypot.check(formData)`, turning `SpamError` into a 400:

```ts
try {
	honeypot.check(formData)
} catch (error) {
	if (error instanceof SpamError) {
		throw new Response('Form not submitted properly', { status: 400 })
	}
	throw error
}
```

The HTML depends on `TESTING`.

**With `TESTING` set** (time check off):

```html
<div id="name__confirm_wrap" style="display:none" aria-hidden="true">
  <label for="name__confirm">Please leave this field blank</label>
  <input id="name__confirm" name="name__confirm" type="text" value=""
         autocomplete="nope" tabindex="-1">
</div>
```

**Without `TESTING`** (time check on), one more label and input appear in the same wrapper:

```html
  <label for="from__confirm">Please leave this field blank</label>
  <input id="from__confirm" name="from__confirm" type="text"
         value="U2FsdGVkX1...(AES-encrypted timestamp)"
         readonly autocomplete="off" tabindex="-1">
```

Both stay invisible. You only see the difference in DevTools or View Source.

### Which part is the honeypot?

| Element              | Role                                                                    |
| -------------------- | ----------------------------------------------------------------------- |
| `name__confirm_wrap` | Hidden wrapper only                                                     |
| `name__confirm`      | **The honeypot.** Must arrive empty                                     |
| `from__confirm`      | Encrypted timestamp. Must arrive unchanged, proving the page came from this server |

The attributes on these inputs make sure a person never fills them by accident:

- `display: none` hides them.
- `aria-hidden="true"` keeps screen readers from announcing them.
- `tabIndex={-1}` keeps them out of keyboard focus.
- `autoComplete="nope"` / `"off"` stops browser autofill.
- `name__confirm` sounds like a real field, so bots want to fill it.

### What `honeypot.check` rejects

| Who sends the form                                  | `name__confirm` | `from__confirm`        | Result     |
| --------------------------------------------------- | --------------- | ---------------------- | ---------- |
| A person in the browser                             | empty           | valid token            | ✅ accepted |
| Bot that fills every field                          | **filled**      | anything               | ❌ 400      |
| Bot that changes the token                          | empty           | **can't be decrypted** | ❌ 400      |
| Bot that uses a real browser and skips hidden fields | empty           | valid token            | ⚠️ accepted |

### Where `TESTING` comes from

The app's `index.js` sets the flag before the server starts:

```js
if (
	process.env.NODE_ENV !== 'production' ||
	process.env.PLAYWRIGHT_TEST_BASE_URL
) {
	process.env.TESTING = 'true'
}
```

So in development and Playwright runs the time check is off, and tests don't have to deal with encrypted tokens. Commenting these lines out turns the check on in development and makes `from__confirm` appear on the page. `index.js` runs only once at startup, so restart the server to see the change.

## 3. A fixed encryption seed (`ec775e9`)

### Why the timestamp is encrypted

If `from__confirm` held a plain number like `1766390400000`, a bot could rewrite it. Because it's encrypted, a bot can't create or change a valid token without the key. The server only accepts tokens it can decrypt itself.

### Why the key can't be random

Without `encryptionSeed`, `remix-utils` creates a random key each time the server starts:

```js
generatedEncryptionSeed = this.randomValue();
```

That breaks real users in two cases:

- **Restart or deploy.** Someone opens the sign-up page, the server restarts, they submit, and the old token no longer decrypts. They get rejected as a bot.
- **More than one instance.** Instance A renders the form and instance B handles the POST with a different key. Same failure.

### The change

`app/utils/env.server.ts` checks at startup that the variable exists:

```ts
const schema = z.object({
	NODE_ENV: z.enum(['production', 'development', 'test'] as const),
	HONEYPOT_SECRET: z.string(),
})
```

`app/utils/honeypot.server.ts` uses it as the key:

```ts
export const honeypot = new Honeypot({
	validFromFieldName: process.env.TESTING ? null : undefined,
	encryptionSeed: process.env.HONEYPOT_SECRET,
})
```

The value itself goes in `.env`:

```bash
HONEYPOT_SECRET="<long random string>"
```

**Why it has to stay secret:** anyone who knows the key can make valid tokens, which makes the time check useless. Keep it out of the repository and set it in production with the host's secrets feature (for example `fly secrets set`).

> [!warning] `.env` is tracked in this workshop repo
> The workshop commits `.env` files as starter templates. The real `HONEYPOT_SECRET` value was left out of commit `ec775e9`, so the local `.env` still shows as modified. In a real project, add `.env` to `.gitignore`.

---

## Gotcha: a request with no honeypot fields skips the check

`honeypot.check` only runs its checks when the request contains at least one honeypot field:

```js
shouldCheckHoneypot(formData, nameFieldName) {
	return (
		formData.has(nameFieldName) ||
		Boolean(this.validFromFieldName && formData.has(this.validFromFieldName))
	)
}
```

A bot that sends a POST with only `email`, and neither `name__confirm` nor `from__confirm`, is not rejected. The hand-written version from step 1 has the same gap, because `formData.get('name')` is `null` there, which passes `!formData.get('name')`.

So a honeypot only stops bots that fill whatever form they find. Bots that write requests by hand need other defenses.

## Limits and what goes with it

A honeypot is a cheap first layer, not complete bot protection:

- Bots driving a real browser (Puppeteer, Playwright) can see that a field is hidden and skip it.
- A targeted attack can read the HTML and learn the field names.

Use it together with:

- **CSRF tokens**, the next part of the workshop.
- **Rate limiting** per IP or per account.
- **Email verification** for sign-ups.
- An invisible CAPTCHA, such as Cloudflare Turnstile, if spam gets through anyway.

## Technical decisions

- **Provider in the root.** One `getInputProps()` call in the root loader serves every form, instead of a loader per route.
- **Time check off under `TESTING`.** Tests stay simple. The `name__confirm` check still runs, so tests still cover the main trap.
- **Secret validated with Zod at startup.** A missing `HONEYPOT_SECRET` stops the server at boot instead of failing quietly on the first form submit.

## Related notes

- [[Rate Limiting Form Submissions in Remix with Express]]
- [[CSRF Protection with Signed Cookies in Remix]]
- [[Web Forms with Remix v2]]
- [[Nested Fieldsets with Conform in Remix]]
- [remix-utils: Form honeypot](https://github.com/sergiodxa/remix-utils#form-honeypot)
- [MDN: aria-hidden](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-hidden)
- [OWASP: Automated threats to web applications](https://owasp.org/www-project-automated-threats-to-web-applications/)
