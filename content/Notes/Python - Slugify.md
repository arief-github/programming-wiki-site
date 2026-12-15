---
type: snippet
tags: [python, string]
status: done
created: 2026-12-15
publish: true
---

## Kegunaan

Mengubah judul menjadi potongan URL yang aman.

## Kode

```python
import re
import unicodedata

def slugify(s: str) -> str:
    s = unicodedata.normalize("NFKD", s).encode("ascii", "ignore").decode()
    return re.sub(r"[^a-z0-9]+", "-", s.lower()).strip("-")

print(slugify("  Café & Roti Bakar! "))
```

```text
cafe-roti-bakar
```

## Catatan

> [!warning] Aksara non-Latin hilang
> Teks Arab, Jepang, atau Mandarin menghasilkan string kosong karena dibuang saat konversi ke ASCII.
