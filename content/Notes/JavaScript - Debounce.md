---
type: snippet
tags: [javascript, performance]
status: done
created: 2026-12-15
publish: true
---

## Kegunaan

Menunda pemanggilan fungsi sampai input berhenti selama `wait` milidetik. Cocok untuk kotak pencarian dan event `resize`.

## Kode

```ts
export function debounce<A extends unknown[]>(fn: (...args: A) => void, wait = 300) {
	let timer: ReturnType<typeof setTimeout> | undefined
	return (...args: A) => {
		clearTimeout(timer)
		timer = setTimeout(() => fn(...args), wait)
	}
}
```

> [!example] Pemakaian
> ```ts
> const onSearch = debounce((q: string) => console.log(q), 300)
> ```

## Catatan

> [!warning] Di React
> Jangan panggil `debounce()` langsung di badan komponen. Setiap render membuat timer baru, sehingga penundaannya tidak bekerja. Simpan hasilnya dengan `useMemo` atau `useRef`.

Alasan callback tidak pernah jalan seketika dijelaskan di [[JavaScript - Event loop#Penjelasan]].
