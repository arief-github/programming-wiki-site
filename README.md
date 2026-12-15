# Programming Wiki (situs)

Situs dari catatan publik wiki programming, dibuat dengan [Quartz 4](https://quartz.jzhao.xyz).

- `content/` diisi otomatis dari vault privat. Jangan diedit di sini karena akan tertimpa.
- `quartz.config.ts` dan `quartz.layout.ts` mengatur tampilan situs.
- Setiap push ke `main` membangun dan menerbitkan situs ke GitHub Pages.

Untuk custom domain, isi repository variable `SITE_BASE_URL` (misalnya `wiki.example.com`) lalu atur domainnya di Settings → Pages.
