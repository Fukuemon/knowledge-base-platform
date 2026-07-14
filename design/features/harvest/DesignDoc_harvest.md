# Feature設計: Harvest

> 最終更新: 2026-07-14 / Status: Draft

活動、meeting、project worklog、既存Knowledgeから、横断知識、再利用手順、改善観点、環境間移送候補をstagingへ提案する。

- 候補はsource、target semantic type、environment、projectを持つ。
- environmentをまたぐ候補はsanitize記録を必須とする。
- 自動copy / push / publishを行わない。
- 同じsourceから重複候補を生成しない。
- 承認、却下、deprecatedはConsumer Lifecycleに従う。
