# Project Profile

> 最終更新: 2026-07-14

このプロダクト固有の値を集約する唯一の正本。

## Repository Map

- リポジトリ管理: `$(ghq root)/<host>/<org>/<repo>`
- app repo: `$(ghq root)/github.com/Fukuemon/knowledge-base-platform`
- infra repo: なし。ローカル runner と配布契約は本リポジトリで管理する。

consumer repository は本リポジトリから特定しない。consumer 側が本 platform を参照し、platform 側は consumer の名前、host、path を保持しない。

関連リポジトリ:

| リポジトリ              | 関係                                                 |
| ----------------------- | ---------------------------------------------------- |
| `Fukuemon/kb-collector` | 決定的な収集 CLI。別 repo 維持か monorepo 化かは未決 |
| `Fukuemon/sdd-template` | 開発プロセス層と templates の配布元                  |

```text
knowledge-base-platform/
├── PRD.md
├── design/        # landscape、consumer標準、feature設計、migration
├── docs/          # consumer契約と設定ガイド
├── schemas/       # consumer設定などのversioned schema
├── context/       # 横断的な技術・運用契約
├── adr/           # 個別判断
├── specs/         # issue 単位の作業文書
├── templates/     # sdd-template からコピーした文書テンプレート
└── hooks/ .rulesync/ scripts/  # sdd-template の共有プロセス層
```

## Naming Conventions

- module: `collector`, `adapters`, `policy`, `event-store`, `runner`, `export`, `lint`
- ファイル: 言語選定までは各 template の既定に従う
- ブランチ: `feature/<issue-number>-<slug>`
- 環境識別子: `personal`, `work`

## Quick Commands

| やりたいこと       | コマンド                           |
| ------------------ | ---------------------------------- |
| AI 設定の生成      | `make -f sdd-template.mk generate` |
| git hook の導入    | `npx lefthook install`             |
| 文書・設定差分確認 | `git diff --check`                 |
| 開発起動           | 実装 toolchain の ADR 確定後に追加 |
| ビルド             | 実装 toolchain の ADR 確定後に追加 |
| Lint / typecheck   | 実装 toolchain の ADR 確定後に追加 |
| Unit test          | 実装 toolchain の ADR 確定後に追加 |
| E2E                | 実装 toolchain の ADR 確定後に追加 |

## 対象ドメイン

`collector`, `adapters`, `policy`, `event-store`, `runner`, `export`, `vault-structure`, `router`, `digest`, `memory`, `gardener`, `harvest`, `consumer-profile`, `lint`, `core`

## Label Policy

- `type:*` を必須 1 件とする。
- `domain:*` は対象ドメインに対応させ、横断課題は `domain:core` とする。
- 設計 issue は `phase:design`、実装 issue は `phase:implementation` とする。

## Issue Tracker

- Tracker: GitHub
- CLI: `gh`
- Repo: `Fukuemon/knowledge-base-platform`
- Branch pattern: `feature/<issue-number>-<slug>`

## Source of Truth

- PRD: `PRD.md`
- Design Doc: `design/DesignDoc.md`
- consumer standard: `design/consumers/<profile>/DesignDoc.md`
- feature doc: `design/features/<feature>/DesignDoc_<feature>.md`
- migration contract: `design/migrations/<migration>.md`
- consumer configuration schema: `schemas/consumer.schema.json`
- context: `context/<topic>.md`
- ADR: `adr/NNNN-<slug>.md`
- spec: `specs/<issue-number>-<slug>/index.md`

## Templates

- PRD: `templates/prd/template.md`
- Design Doc: `templates/design-doc/template.md`
- context: `templates/context/<topic>.md`
- spec: `templates/specs/template.md`
- feature: `templates/features/template.md`
- requirements: `templates/requirements/template.md`
- ADR: `templates/adr/template.md`
- consumer profile: `templates/consumers/consumer-profile.template.yaml`
- consumer Design Doc: `templates/consumers/DesignDoc.template.md`

## Decision Priority

1. 記録の安全性と所属境界
2. raw データのローカル保持と追跡可能性
3. consumer 非依存の共通契約
4. 決定的処理と LLM 処理の分離
5. 導入・更新の手間最小化
