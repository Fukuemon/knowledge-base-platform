# Knowledge Base Platform Design Doc

> 最終更新: 2026-07-14

**Document Status:** Draft
**Development Status:** TBD

本 Design Doc は、個人 PC・仕事 PC で利用するナレッジ基盤とconsumer標準の **全体像 (system landscape)** を扱う。要求は [PRD.md](../PRD.md)、personal / work標準は [design/consumers/](consumers/)、feature詳細は [design/features/](features/)、横断規約は [context/](../context/)、個別判断は [adr/](../adr/) へ委譲する。consumer repositoryは設定値だけを所有する。

## 概要 (Summary)

Knowledge Base Platform は、複数環境の日常ログを環境内で収集・正規化し、vault 固有の整理処理へ渡すローカルファースト基盤である。

共通コード、adapter interface、event schema、runner 契約、承認状態を一元管理する。一方、設定、認証、raw ログ、カーソル、Screenpipe ポリシー、出力先は実行環境ごとに分離する。

`kb-collector` は決定的な収集処理を担い、LLM による digest、memory 候補、知識化は下流の vault インスタンスが担う。

## Related PRD

- [Knowledge Base Platform PRD](../PRD.md)

## Goal

- 個人・仕事で収集実装を共有する。
- 実行インスタンスとデータを環境ごとに分離する。
- ログソース固有形式を共通 event schema へ正規化する。
- raw ログ、AI 向け memory、人間向け知識の境界を提供する。
- AI 生成候補に人間承認を要求する共通状態契約を提供する。

## Lower-Priority Goals

- セマンティック検索、MCP / 検索 API、クラウド runner、複数端末同期、承認 UI

## Non Goals

- consumer repositoryごとに独自のvault構造やfeature設計を持たせること
- 個人・仕事データを横断検索すること
- 仕事から個人へ自動転送すること
- 各プロジェクトの仕様・設計を保存すること
- AI 生成知識を自動確定すること

## Background

### 設計上の前提

- 個人 PC と仕事 PC は独立し、同じ基盤バージョンを異なる設定で実行する。
- Screenpipe は両環境で利用できるが、除外、保持、音声利用は環境別に設定する。
- raw ログは発生した PC を出ない。
- 下流 vault が存在しない場合も収集処理は動作できる。
- LLM を使う処理と決定的な収集処理を分離する。

## アーキテクチャ概観 (Overview)

### System Context (C4 L1) — 誰が・何のために使うか

```mermaid
flowchart TD
    owner["所有者<br/>環境別ポリシーを管理"]
    platform["Knowledge Base Platform<br/>共通コードと契約"]
    personal["Personal Knowledge Consumer<br/>個人環境の整理・知識化"]
    work["Work Knowledge Consumer<br/>仕事環境の整理・知識化"]
    personalSources["個人 PC ログ<br/>Git / Source Control / Agent Sessions / Screenpipe"]
    workSources["仕事 PC ログ<br/>Source Control / Issue Tracker /<br/>Transcript / Agent Sessions / Screenpipe"]

    owner -->|"設定・導入"| platform
    personalSources -->|"個人インスタンス"| platform
    workSources -->|"仕事インスタンス"| platform
    platform -->|"個人向けイベント"| personal
    platform -->|"仕事向けイベント"| work
```

同じ platform を利用するが、二つの実行インスタンス間にデータ経路は存在しない。

### Container (C4 L2) — 主要な実行単位とデータの流れ

```mermaid
flowchart TD
    subgraph instance["環境別 Platform Instance"]
        adapters["Source Adapters"]
        collector["kb-collector<br/>収集・カーソル・重複排除"]
        policy["Filter / Redaction / Classification"]
        raw[("Local Raw Store")]
        events[("Normalized Event Store")]
        runner["Runner / Job State"]
        export["Event Export Boundary"]
        lint["Schema / Policy Lint"]
    end

    sources["Git / Source Control / Issue Tracker /<br/>Agent Sessions / Screenpipe / Transcript"] --> adapters
    adapters --> collector
    collector --> policy
    policy --> raw
    policy --> events
    runner --> collector
    events --> lint
    events --> export
    export --> consumer["Vault-specific Router / Digest / Memory"]
```

共通基盤は正規化イベントに加え、consumer profileから標準Router、Vault Structure、Digest、Memory、Gardener、Harvestを構成する。consumer repositoryはprofile値とlocal overrideだけを提供する。

## モジュール責務

| モジュール       | 責務                                                      | 公開境界                      | 依存先                             |
| ---------------- | --------------------------------------------------------- | ----------------------------- | ---------------------------------- |
| Source Adapter   | 入力元固有形式の読み取り                                  | source event                  | 外部ログソース                     |
| `kb-collector`   | 増分収集、カーソル、重複排除、再試行                      | collected event               | Source Adapter                     |
| Policy Engine    | 除外、マスク、機密区分、保存可否                          | sanitized event / drop result | 環境別設定                         |
| Raw Store        | 期限付き一次ログのローカル保存                            | source reference              | ローカルストレージ                 |
| Event Store      | 共通 schema のイベント保存                                | normalized event              | Policy Engine                      |
| Runner           | 環境別ジョブの起動と状態管理                              | job result                    | collector、Policy Engine           |
| Export Boundary  | vault 固有処理へのイベント受け渡し                        | event stream / file           | Event Store                        |
| Platform Lint    | schema、保持、設定、禁止経路の検査                        | validation report             | 設定、Event Store                  |
| Profile Resolver | consumer設定からpersonal / work標準とfeature flagを解決   | effective profile             | consumer schema、標準設計          |
| Vault Modules    | Router、Digest、Memory、Gardener、Harvestを標準構造へ適用 | staged output / report        | effective profile、Export Boundary |

```mermaid
flowchart LR
    adapter["Source Adapter"] --> collector["kb-collector"]
    collector --> policy["Policy Engine"]
    policy --> store["Local Stores"]
    store --> export["Export Boundary"]
    export --> consumer["Vault Consumer"]
```

## 共通 event schema

| フィールド         | 用途                                 |
| ------------------ | ------------------------------------ |
| `schema_version`   | 互換性管理                           |
| `event_id`         | 重複排除                             |
| `environment`      | personal / work                      |
| `source`           | provider と source type を識別する値 |
| `captured_at`      | 収集時刻                             |
| `occurred_at`      | 発生時刻                             |
| `repository`       | 関連リポジトリ                       |
| `project`          | 関連プロジェクトまたは unclassified  |
| `source_ref`       | 元データ参照                         |
| `sensitivity`      | 機密区分                             |
| `content_ref`      | ローカル本文・OCR・画像への参照      |
| `retention_until`  | raw ログの削除期限                   |
| `redaction_status` | 除外・マスク結果                     |

本文の保存形式と schema 詳細は feature 設計で決定する。

## Screenpipe Adapter 契約

- Screenpipe は個人 PC・仕事 PC の双方で利用可能とする。
- adapter 実装は共通化し、アプリ、ウィンドウ、URL の除外は環境別設定とする。
- OCR を優先し、raw 画像を LLM へ常時投入しない。
- raw 画像、OCR、音声へ個別の保持期限を設定できる。
- 音声取得は環境ごとに明示的に有効化する。
- 取得禁止対象は保存前に drop する。
- Screenpipe データを別環境へ同期しない。
- 仕事 PC の利用可否と取得範囲は仕事側ポリシーが決定する。

## 実行インスタンスの分離

共有するものは、バイナリ、adapter 実装、schema、設定 schema、wrapper、lint、ジョブテンプレートである。

共有しないものは、設定値、認証情報、raw ログ、event store、カーソル、Screenpipe 除外リスト、保持期間、出力先、digest、memory、staging である。

## AI 生成物の状態契約

```text
raw event -> derived candidate -> staged -> active
                                  \-> rejected
                         active -> deprecated
```

- Platform は `staged` 候補までを共通契約として定義できる。
- `active` への昇格操作は利用側 vault の人間が実行する。
- 環境をまたぐ候補は、移送元で sanitize し、人間が手動で移す。
- raw ログと候補の出典関係を追跡できるようにする。

## 異常系

| 状態                 | 処理                                      |
| -------------------- | ----------------------------------------- |
| adapter 失敗         | 他 adapter を継続し、カーソルを維持する   |
| rate limit           | 次回へ持ち越す                            |
| schema 不正          | quarantine へ隔離する                     |
| マスク不能           | 本文を保存しない                          |
| 保持期限超過         | 削除し、件数を監査ログへ記録する          |
| 出力先 vault 不在    | event store まで保存し、export を保留する |
| runner 二重起動      | 排他制御で後発を終了する                  |
| 設定に別環境の出力先 | lint エラーとして起動を拒否する           |

## 詳細の所在 (委譲先)

### Feature 設計 (How: feature)

| Feature               | 正本                                                                                               | 状態   |
| --------------------- | -------------------------------------------------------------------------------------------------- | ------ |
| collector core        | [design/features/collector/](features/collector/DesignDoc_collector.md)                            | Draft  |
| adapter interface     | `design/features/adapters/`                                                                        | 未作成 |
| Screenpipe adapter    | [design/features/screenpipe/](features/screenpipe/DesignDoc_screenpipe.md)                         | Draft  |
| runner                | [design/features/runner/](features/runner/DesignDoc_runner.md)                                     | Draft  |
| consumer lifecycle    | [design/features/consumer-lifecycle/](features/consumer-lifecycle/DesignDoc_consumer-lifecycle.md) | Draft  |
| Vault Structure v2    | [design/features/vault-structure/](features/vault-structure/DesignDoc_vault-structure.md)          | Draft  |
| router                | [design/features/router/](features/router/DesignDoc_router.md)                                     | Draft  |
| digest                | [design/features/digest/](features/digest/DesignDoc_digest.md)                                     | Draft  |
| memory                | [design/features/memory/](features/memory/DesignDoc_memory.md)                                     | Draft  |
| gardener              | [design/features/gardener/](features/gardener/DesignDoc_gardener.md)                               | Draft  |
| harvest               | [design/features/harvest/](features/harvest/DesignDoc_harvest.md)                                  | Draft  |
| consumer contract     | [docs/consumer-contract.md](../docs/consumer-contract.md)                                          | Draft  |
| personal consumer標準 | [design/consumers/personal/](consumers/personal/DesignDoc.md)                                      | Draft  |
| work consumer標準     | [design/consumers/work/](consumers/work/DesignDoc.md)                                              | Draft  |
| Structure v2移行      | [design/migrations/v2-adoption.md](migrations/v2-adoption.md)                                      | Draft  |

### Engineering Context (How: 横断規約)

| トピック                           | 文書                                                      |
| ---------------------------------- | --------------------------------------------------------- |
| リポジトリ、コマンド、対象ドメイン | [context/project.yml](../context/project.yml)             |
| package / runtime / state boundary | [context/architecture.md](../context/architecture.md)     |
| toolchain・scaffold                | [context/toolchain.md](../context/toolchain.md)           |
| quality gate                       | [context/engineering.md](../context/engineering.md)       |
| test 方針                          | [context/testing.md](../context/testing.md)               |
| environment・security・retention   | [context/infrastructure.md](../context/infrastructure.md) |

### Related ADRs / 代替案 (Why: 判断)

| ADR 候補         | 決定対象                                   |
| ---------------- | ------------------------------------------ |
| collector の配置 | `kb-collector` を別 repo に維持するか      |
| event store      | 保存形式と Screenpipe DB 参照境界          |
| 配布             | release artifact、package、ローカル link   |
| runner           | launchd 限定か、他 platform を抽象化するか |

## Open Questions / Future Work

| #   | 論点                                  | 担当   | 期限             | 影響               |
| --- | ------------------------------------- | ------ | ---------------- | ------------------ |
| 1   | `kb-collector` を別 repo に維持するか | 所有者 | 実装開始前       | リリースと責務境界 |
| 2   | event store 形式                      | 所有者 | collector 設計前 | 再処理、容量、検索 |
| 3   | platform 配布方式                     | 所有者 | 仕事 PC 導入前   | 導入と更新運用     |
| 4   | Screenpipe データの参照方式           | 所有者 | adapter 設計前   | 容量とデータ寿命   |
| 5   | launchd 以外の runner 対応            | 所有者 | runner 設計前    | 対応 OS            |

## 変更履歴

| 日付       | 変更者         | 変更内容                                                                                              |
| ---------- | -------------- | ----------------------------------------------------------------------------------------------------- |
| 2026-07-13 | Codex / 所有者 | 初稿。個人・仕事で共有する収集、実行、状態契約を定義                                                  |
| 2026-07-14 | Codex / 所有者 | consumer repository と provider 固有名を抽象化し、依存方向を consumer から platform への一方向に限定  |
| 2026-07-14 | Codex / 所有者 | personal / work標準、Vault Structure、整理・永続化featureをPlatformへ集約し、consumerを設定専用に変更 |
