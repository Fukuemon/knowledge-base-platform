# Feature設計: Platform Runner

> 最終更新: 2026-07-14 / Status: Draft

環境別Platform Instanceとconsumer jobを非対話実行する共通契約を定義する。具体的なOS scheduler、時刻、job名、model、書き込み先はconsumer profileが指定する。

## スコープ

### やること

- job起動、排他、timeout、再試行、状態記録、通知hook
- collector daemonとscheduled consumer jobの共通wrapper
- 実行前後の検証hook
- consumer profileからのschedule・command・policy読込

### やらないこと

- consumer固有の時刻・job一覧・prompt本文
- vault固有のbranch / review規則
- 特定OS schedulerへの固定

## 実行契約

1. instance / job単位のlockを取得し、多重起動なら成功扱いでskipする。
2. consumerが宣言したpreconditionを検証する。
3. stdinを閉じ、宣言されたtimeoutでcommandを実行する。
4. 終了後にschema / policy / consumer validation hookを順に実行する。
5. validation失敗時は成果物をpublishせず、失敗状態と通知hookを記録する。
6. job resultへ開始・終了・入力件数・出力件数・model・error classを記録する。

## 公開境界

| 入力                       | 出力                           |
| -------------------------- | ------------------------------ |
| consumer profile           | resolved job definition        |
| command / prompt reference | process result                 |
| validation hooks           | publish可否                    |
| notification hook          | success / skip / failure event |

## 異常系

- dirty workspace、出力先不在、認証不足はconsumer定義のprecondition failureとする。
- timeout、rate limit、process failureを区別する。
- retryは副作用のない収集処理だけを既定対象とし、vault書き込みjobはconsumerの冪等性宣言がある場合だけ再試行する。
- schedulerが失った実行の追い付き方はenvironment profileが定義する。

## テスト観点

- 二重起動、timeout、validation failure、通知失敗をfixtureで検証する。
- personal / work instanceのstate directoryが交差しないことを検証する。
- 同じjob resultを二重publishしないことを検証する。
