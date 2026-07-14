# Feature設計: AI Memory

> 最終更新: 2026-07-14 / Status: Draft

AIが全rawログを読まずに現在地、判断、知識へ到達するための標準memory構造を定義する。

```text
memory/
├── MEMORY.md
├── profile/
├── projects/<project>/STATE.md
├── projects/<project>/decisions/
├── knowledge/
├── staging/
└── archive/
```

- `MEMORY.md`は短い索引に限定する。
- STATEは現在地、decisionsは判断理由を持つ。
- stagingは人間承認前、knowledge / profileのactive化は人間だけが行う。
- 全entryはsummary、status、source、updated_at、environmentを持つ。
