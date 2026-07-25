# Toolchain

> 最終更新: 2026-07-13

プロジェクト固有コマンドは [project.yml](project.yml) を正本とする。

## 標準スタック

| 区分                      | ツール   | 備考                                         |
| ------------------------- | -------- | -------------------------------------------- |
| Process config            | rulesync | `sdd-template` から symlink                  |
| Git hooks                 | lefthook | consumer repo の実ファイル                   |
| Task runner               | Make     | process asset の生成に利用                   |
| Collector language        | Go       | 既存 `kb-collector` ADR の採用案。配置は未決 |
| Event store               | 未決     | ADR で確定する                               |
| Linter / Formatter / Test | 未決     | 実装言語と repository 構成の確定後に追加する |

## 採用方針

- collector の配置と event store を ADR で確定してから実装 toolchain を固定する。
- platform の文書・schema と collector のリリース単位を混同しない。
- 新しいツールは個人・仕事の両環境で再現できる場合だけ標準にする。

## Scaffold Policy

- feature は `templates/features/template.md` から設計を先に作る。
- 実装 module は対応 ADR と spec の承認後に scaffold する。
- 環境固有値はコードへ埋め込まず、versioned schema に従う設定から渡す。
