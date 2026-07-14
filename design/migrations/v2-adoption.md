# Vault Structure v2 Adoption

> 最終更新: 2026-07-14 / Status: Draft

consumerを現在の構造からPlatform管理のVault Structure v2へ移行する共通手順。

## Phase

1. `.knowledge-base/consumer.yaml`を追加し、schema検証する。
2. consumer側の旧手書き設計を生成pointerへ置き換える。この段階ではノートを移動しない。
3. 現在のtop-level path、frontmatter、linkをinventory化する。
4. dry-runで旧pathからv2 semantic destinationへの台帳を生成する。
5. 人間がPrivate、project、source、環境間候補を確認する。
6. `migration_status: in_progress`へ変更し、batch単位で移動してlink / embedを書き換える。
7. 各batch後にstructure lintを実行する。
8. 全検査green後に`migration_status: complete`へ変更する。

`migration_status: pending`のconsumerに対し、Platformはv2 pathへの移動・自動書き込みを開始しない。`in_progress`では承認済みmigration batchだけを書き込み、通常jobは停止したままとする。
