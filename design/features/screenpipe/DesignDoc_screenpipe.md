# Feature設計: Screenpipe Adapter

> 最終更新: 2026-07-14 / Status: Draft

Screenpipeのscreen、OCR、audio、application metadataを環境内で収集し、共通eventへ接続するadapter契約を定義する。取得対象と保持値はconsumer profileが指定する。

## 中核原則

- local first。Screenpipeデータを別environmentへ同期しない。
- app / window / URL除外を保存前に適用する。
- OCRとmetadataを優先し、raw画像をLLMへ常時投入しない。
- screen、OCR、audioへ別々のretentionを設定する。
- audioは明示opt-inとする。

## 入力 / 出力

| 入力                             | 出力                               |
| -------------------------------- | ---------------------------------- |
| Screenpipe local API / datastore | source record                      |
| consumer exclusion profile       | drop / sanitized record            |
| retention profile                | `retention_until`                  |
| project hint                     | project候補。確定はconsumer router |

## 取得前除外

- excluded app、window title pattern、URL patternに一致したrecordは本文・画像を保存しない。
- password、token、payment、identity document等の検出時はdropまたはmask不能として扱う。
- dropした内容は保持せず、件数とrule identifierだけを監査記録へ残す。

## LLM入力境界

- normalized eventはraw image自体でなく`content_ref`を持つ。
- downstreamはtime range、application、project、OCR queryで候補を絞る。
- raw imageを使う場合はconsumer jobが明示し、入力件数と理由をjob resultへ残す。

## Retention

- screen、OCR、audioの各retentionとtotal max bytesをprofileで必須化する。
- 期限超過削除は件数・bytes・失敗を監査記録へ残す。
- retention未設定または無制限値は、明示的なpolicy承認がない限りadapter起動を拒否する。

## テスト観点

- app / window / URL除外fixtureがraw storeへ入らない。
- personal / work profileの除外ruleが混ざらない。
- retention削除後も派生eventがsource不在を識別できる。
- audio無効時にaudio sourceへアクセスしない。
