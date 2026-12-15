---
type: cheatsheet
tags: [docker]
status: draft
created: 2026-12-15
publish: true
---

## Container

| Perintah | Fungsi |
|---|---|
| `docker ps -a` | Daftar semua container, termasuk yang berhenti |
| `docker logs -f <nama>` | Ikuti log |
| `docker exec -it <nama> sh` | Masuk ke shell container |
| `docker rm -f <nama>` | Hentikan paksa lalu hapus |

## Image & Compose

| Perintah | Fungsi |
|---|---|
| `docker build -t <nama> .` | Build image dari folder ini |
| `docker compose up -d --build` | Build lalu jalankan di background |
| `docker compose down` | Hentikan dan hapus container |
| `docker system df` | Lihat pemakaian disk |

> [!warning] Volume ikut terhapus
> `docker compose down -v` juga menghapus named volume, termasuk data database.
