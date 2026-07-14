# Engineering Conventions

> 最終更新: 2026-07-13

## Shared Config Boundary

- `.rulesync/` は `sdd-template` の symlink、生成物と `hooks/` は本リポジトリへ commit する。
- event schema、adapter interface、設定 schema は本リポジトリを正本とする。
- consumer 固有のパス、取得対象、保持値は consumer または実行環境の設定を正本とする。

## Root Task Boundary

- root から schema lint、設定 lint、全 module test を束ねる。
- source 固有の live API test は通常の unit test と分離する。
- commit 前に `git diff --check` と、実装後に定義する quality gate を通す。

## Repository Quality Gate

- 個人・仕事間の禁止経路、schema version、秘密値fixture、保持期限を検査対象にする。
- adapter 失敗、マスク不能、別環境出力先を必須の異常系fixtureにする。
- 実装 toolchain 確定後、コマンドと正本 config を本節へ追記する。
