---
type: howto
tags: [git]
status: done
created: 2026-12-15
publish: true
source:
  - https://git-scm.com/docs/git-reset
---

## Tujuan

Membatalkan commit terakhir, baik yang belum maupun yang sudah di-push.

## Langkah

Belum di-push, perubahan tetap staged:

```bash
git reset --soft HEAD~1
```

Sudah di-push, buat commit pembalik agar riwayat rekan kerja tidak rusak:

```bash
git revert HEAD
git push
```

> [!warning] `--hard` menghapus pekerjaan
> `git reset --hard HEAD~1` juga membuang perubahan yang belum di-commit, dan perubahan itu tidak bisa dipulihkan dari Git.

## Verifikasi

```bash
git log --oneline -3
git status
```

> [!tip] Salah reset?
> `git reflog` menampilkan commit yang baru ditinggalkan. Kembalikan dengan `git reset --soft <sha>`.
