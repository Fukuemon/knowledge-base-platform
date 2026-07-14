# Codebase Architecture

> 最終更新: 2026-07-13

全体像は [Design Doc](../design/DesignDoc.md) を正本とし、本書は実装時に守る境界を定義する。

## Package Boundary

- `adapters` は外部ソースを source event へ変換し、consumer 固有形式を知らない。
- `collector` は adapter interface、カーソル、重複排除に依存し、vault へ依存しない。
- `policy` は正規化前の保存可否、マスク、機密区分を決める。
- `event-store` は共通 schema だけを扱う。
- `export` は consumer への公開境界であり、consumer の配置判断を platform 内へ逆流させない。
- 共有 package への昇格は、個人・仕事の両 consumer で同じ契約が必要になった場合だけ行う。

## Runtime Boundary

- 実行単位は環境別 Platform Instance とする。
- 設定、認証、カーソル、raw ログ、event store を別 instance と共有しない。
- `kb-collector` は決定的処理とし、LLM 呼び出しを持たない。
- consumer の LLM ジョブは Export Boundary の後段に置く。

## State Boundary

- raw state: 発生環境内で期限付き保持する。
- cursor state: adapter と source ごとに分離する。
- normalized event state: schema version を持ち、raw への参照を保持する。
- derived state: digest、memory、staging は consumer が所有する。
