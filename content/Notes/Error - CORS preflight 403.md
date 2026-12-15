---
type: troubleshoot
tags: [javascript, cors, http]
status: solved
created: 2026-12-15
publish: true
source:
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS
---

## Gejala

> [!bug] Pesan error
> ```text
> Access to fetch at 'https://api.example.com/items' from origin 'http://localhost:3000'
> has been blocked by CORS policy: Response to preflight request doesn't pass access
> control check: It does not have HTTP ok status.
> ```

Di tab Network, request `OPTIONS` dibalas `403`. Request aslinya tidak pernah terkirim.

## Penyebab

Request dengan header `Authorization` atau `Content-Type: application/json` didahului request `OPTIONS` dari browser. Request `OPTIONS` ini tidak membawa token, sehingga middleware autentikasi di server menolaknya.

## Solusi

Tangani CORS **sebelum** autentikasi. Contoh di Express:

```js
import cors from "cors"

app.use(cors({ origin: "http://localhost:3000", credentials: true }))
app.use(requireAuth)
```

> [!tip] Cek tanpa browser
> ```bash
> curl -i -X OPTIONS https://api.example.com/items \
>   -H "Origin: http://localhost:3000" \
>   -H "Access-Control-Request-Method: POST"
> ```
> Balasannya harus berstatus 2xx dan memuat `Access-Control-Allow-Origin`.

## Referensi

- [CORS di MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
