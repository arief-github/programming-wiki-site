---
type: concept
tags: [javascript, async]
status: draft
created: 2026-12-15
publish: true
source:
  - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model
---

## Ringkasan

JavaScript menjalankan satu potong kode pada satu waktu. Event loop menentukan callback mana yang jalan berikutnya setelah call stack kosong.

## Penjelasan

1. Kode sinkron jalan sampai selesai.
2. Semua **microtask** dihabiskan: callback `Promise.then`, lanjutan `await`, `queueMicrotask`.
3. Satu **task** diambil: callback `setTimeout`, event klik, dan sejenisnya. Lalu kembali ke langkah 2.

> [!warning] Microtask bisa memblokir halaman
> Microtask yang terus menambah microtask baru membuat task dan render tidak pernah kebagian giliran.

## Contoh

```js
console.log("1 sinkron")
setTimeout(() => console.log("4 task"), 0)
Promise.resolve().then(() => console.log("3 microtask"))
console.log("2 sinkron")
```

```text
1 sinkron
2 sinkron
3 microtask
4 task
```

## Terkait

- [[JavaScript - Debounce]] memakai `setTimeout`, jadi callback-nya selalu berupa task.
