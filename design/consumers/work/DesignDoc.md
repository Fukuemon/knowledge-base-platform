# Work Knowledge Consumer Standard Design

> 最終更新: 2026-07-14 / Status: Draft

work profileを選択したconsumerの標準情報設計を定義する。具体的な勤務先、repository、provider、endpointはPlatformへ記録せず、consumerのGit管理外overrideで指定する。

## Goal

- 仕事のproject、ticket、meeting、daily activityを環境内で整理する。
- Private情報とrawログを仕事environmentの外へ出さない。
- 業務固有知識を人間承認で永続化する。
- 一般化・共有候補はsanitize済みstagingまでを自動化する。

## Standard Features

| Feature                              | 既定値                          |
| ------------------------------------ | ------------------------------- |
| projects                             | enabled / ticket mode           |
| meetings                             | enabled                         |
| sources                              | disabled                        |
| daily / weekly                       | enabled                         |
| minutes / retro / gardener / harvest | enabled                         |
| Screenpipe                           | restricted opt-in               |
| audio                                | disabled                        |
| cross-environment export             | manual sanitized candidate only |

## Information Boundary

| 情報                     | 正本                              |
| ------------------------ | --------------------------------- |
| ticket / project作業記録 | work consumer                     |
| team公開成果物           | consumerが指定する外部destination |
| 業務固有の個人知識       | work consumerの人間所有層         |
| raw / normalized event   | Platform work instance            |
| 1on1・認証・評価         | `900_Private/`、agent read禁止    |
| 一般化可能な学び         | sanitize済みcandidate、反映は人間 |

## Routing Overrides

- ticket文脈は`100_Projects/<project>/Tickets/<ticket>/`へ送る。
- meeting / transcriptは`101_Meetings/`へ送る。
- 業務固有の再利用知識は`102_Knowledge/`向けstagingへ送る。
- 一般学習sourceをwork consumerへ定着させない。
- 機密疑いは自動移動せず、人間へ警告する。

## Write / Review Gate

- 追記専用jobは生成層と明示されたdraft領域だけを変更できる。
- 再編系jobはreview branchを使い、protected branchへ直接pushしない。
- environment外へのcopy、push、issue / MR作成を自動実行しない。
