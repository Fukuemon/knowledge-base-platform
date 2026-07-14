# Consumer Configuration

> 最終更新: 2026-07-14

consumer repositoryが手書きで管理するKnowledge Base設計値は`.knowledge-base/consumer.yaml`だけとする。schemaは [consumer.schema.json](../schemas/consumer.schema.json) を正本とする。

## Versioned Configuration

- environment / profile
- desired structure versionとmigration status
- project mode
- feature flags
- retentionの非秘密値
- schedule class
- environment間移送mode

## Local Override

具体path、provider、endpoint、token、Screenpipe除外app / window / URLはGit管理外の`.knowledge-base/consumer.local.yaml`へ置く。Platform repositoryとconsumerのversioned configへ勤務先・repository・秘密値を記録しない。

local overrideはmachine固有であり、versioned schemaの対象外とする。consumer repositoryはこのファイルを`.gitignore`へ追加する。

## Generated Consumer Documents

Platformはconsumer.yamlからeffective configurationと参照pointerを生成できる。生成物は直接編集せず、正本はPlatform Designとconsumer.yamlである。

`migration_status`が`complete`になるまで、v2 pathへの自動書き込みjobを有効化しない。
