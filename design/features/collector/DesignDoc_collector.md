# Feature設計: Collector Core

> 最終更新: 2026-07-14 / Status: Draft

複数sourceの一次記録を増分収集し、Policy Engineへ渡す決定的処理を定義する。実装repositoryと配布単位はADRで決定する。

## スコープ

### やること

- adapter interfaceとsource registry
- one-shot / watch収集
- source別cursor、重複排除、破損record隔離
- 部分失敗、rate limit、再開
- Policy Engineへのsource event受け渡し

### やらないこと

- LLMによる要約・分類
- vault pathへの直接書き込み
- consumer固有project routing
- provider認証の実値管理

## Adapter Interface

各adapterは次を提供する。

| 項目                   | 契約                                                  |
| ---------------------- | ----------------------------------------------------- |
| source type / provider | eventの由来を識別できる値                             |
| capabilities           | one-shot、watch、pagination、local-file               |
| cursor                 | provider内で再開可能なopaque state                    |
| records                | occurred_at、source_ref、content / content_refを持つ  |
| errors                 | auth、rate-limit、corrupt、transient、permanentの分類 |

## 収集フロー

```mermaid
flowchart LR
    registry["Adapter Registry"] --> adapter["Selected Adapter"]
    cursor[("Cursor Store")] --> adapter
    adapter --> records["Source Records"]
    records --> dedupe["Dedupe / Quarantine"]
    dedupe --> policy["Policy Engine"]
    policy --> events["Normalized Event Store"]
    adapter --> result["Collection Result"]
```

cursorはPolicy EngineとEvent Storeのpublishが成功したrecordまで進める。破損recordはquarantineへ記録し、後続recordの収集を継続できるようにする。

## 初期Source Type

- agent-session
- git-activity
- source-control activity
- issue-tracker activity
- meeting-transcript
- Screenpipe（詳細はscreenpipe feature）

## 異常系

- auth failureは対象adapterだけを停止する。
- rate limitはcursorを維持し、retry-afterをjob resultへ記録する。
- corrupt recordはsource_refとerrorだけをquarantineへ保存する。
- 同一event identityは二重publishしない。
- consumer不在でもEvent Storeまで収集を継続する。

## テスト観点

- cursor再開、rotation、pagination、重複recordをfixtureで検証する。
- 一つのadapter失敗が他adapterへ波及しない。
- consumer固有名・pathがcollectorに入らない。
