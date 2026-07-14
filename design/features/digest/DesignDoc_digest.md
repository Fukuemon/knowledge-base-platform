# Feature設計: Digest

> 最終更新: 2026-07-14 / Status: Draft

収集状態と活動事実から日次・週次の下書きを生成する共通契約を定義する。

## Daily

- やったこと
- 未完了・持ち越し
- meeting / decision / ticket候補
- 気づき候補
- 欠落sourceとjob failure

## Weekly

- 日次の集約
- lint指標
- staging滞留
- 観察した事実に基づく改善提案
- 環境間移送候補の一覧

consumerはtemplate文言とscheduleを設定できるが、sourceと欠落状態の表示を省略できない。
