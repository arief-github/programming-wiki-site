---
type: concept
tags: [python, gotcha]
status: done
created: 2026-12-15
publish: true
source:
  - https://docs.python.org/3/faq/programming.html#why-are-default-values-shared-between-objects
---

## Ringkasan

Nilai default parameter dibuat **sekali** saat fungsi didefinisikan, bukan setiap kali fungsi dipanggil.

## Penjelasan

> [!warning] Mutable default argument
> `def f(x=[])`: list yang sama dibagikan antar pemanggilan.

Nilai yang tidak bisa diubah (`int`, `str`, `None`, `tuple`) aman dipakai sebagai default.

## Contoh

```python
def salah(item, items=[]):
    items.append(item)
    return items

def benar(item, items=None):
    items = [] if items is None else items
    items.append(item)
    return items

print(salah(1), salah(2))
print(benar(1), benar(2))
```

```text
[1, 2] [1, 2]
[1] [2]
```

## Terkait

- [[Python - Slugify]]
