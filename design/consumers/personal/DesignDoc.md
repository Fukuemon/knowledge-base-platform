# Personal Knowledge Consumer Standard Design

> 最終更新: 2026-07-14 / Status: Draft

personal profileを選択したconsumerの標準情報設計を定義する。consumer repositoryは本設計を複製せず、`consumer.yaml`で有効機能と保持値だけを宣言する。

## Goal

- 個人活動、個人プロジェクト、学習sourceを一つのconsumerで索引する。
- プロジェクト固有知識は対象プロジェクトを正本とし、consumerには現在地と参照だけを置く。
- 横断知識をstagingから人間の咀嚼へ接続する。
- 他environmentのrawログを受け取らない。

## Standard Features

| Feature                  | 既定値                          |
| ------------------------ | ------------------------------- |
| projects                 | enabled / repository mode       |
| meetings                 | enabled                         |
| sources                  | enabled                         |
| daily / weekly           | enabled                         |
| memory / harvest         | enabled                         |
| Screenpipe               | opt-in                          |
| audio                    | disabled                        |
| cross-environment import | manual sanitized candidate only |

## Information Boundary

| 情報                          | 正本                                             |
| ----------------------------- | ------------------------------------------------ |
| project固有の仕様・設計・判断 | 対象project repository                           |
| 個人活動と振り返り            | personal consumer                                |
| 横断知識                      | personal consumerの人間所有層                    |
| raw / normalized event        | Platform personal instance                       |
| 他environment由来の学び       | 移送元でsanitize後、personal stagingへ手動import |

## Routing Overrides

- `project-specific`は`100_Projects/<project>/`の参照・worklogへ送る。
- `cross-project`は`102_Knowledge/`向けstagingへ送る。
- 書籍・Web clip・外部資料は`103_Sources/`へ送る。
- 個人profileとAI協業規則はmemory profile候補へ送る。
- 低確信・所属不明は自動配置しない。

## Human Gate

- AI生成物は`staged`で作成する。
- `active`化には本文、source、project境界の人間確認が必要である。
- 他environment由来候補はsanitize記録も確認する。
