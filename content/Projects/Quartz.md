---
type: project
tags: [project, publishing]
status: active
created: 2026-12-15
publish: true
source:
  - https://quartz.jzhao.xyz
repo: https://github.com/jackyzha0/quartz
---

## Ringkasan

Generator situs statis yang dipakai untuk menerbitkan wiki ini ke GitHub Pages.

## Stack

TypeScript, Preact, unified (remark/rehype), esbuild. Butuh Node.js 22 atau lebih baru.

## Arsitektur

```mermaid
graph LR
  V[Vault privat] -->|export publish: true| S[Repo situs publik]
  S -->|build Quartz| P[GitHub Pages]
```

Di dalam Quartz, setiap file markdown melewati tiga jenis plugin: transformer, filter, lalu emitter.

## Keputusan teknis

Memakai filter `ExplicitPublish`, bukan `RemoveDrafts`. Catatan tanpa `publish: true` otomatis tidak terbit, jadi lupa mengisi property tidak membocorkan catatan.

```ts
export const ExplicitPublish: QuartzFilterPlugin = () => ({
  name: "ExplicitPublish",
  shouldPublish(_ctx, [_tree, vfile]) {
    return vfile.data?.frontmatter?.publish === true || vfile.data?.frontmatter?.publish === "true"
  },
})
```

Sumber: [explicit.ts L3-L8](https://github.com/jackyzha0/quartz/blob/d25a6eabf96751ffca56f8a8139272def7a65041/quartz/plugins/filters/explicit.ts#L3-L8)

> [!info] Versi
> Permalink dan build situs sama-sama dikunci ke commit `d25a6ea` (Quartz 4.5.2).

## Catatan terkait

- [[Git - Undo commit terakhir]]
