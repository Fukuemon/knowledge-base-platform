# Testing Conventions

> 最終更新: 2026-07-14

## テスト責務の分担

| 種別                | 配置                 | 主担当範囲                                        |
| ------------------- | -------------------- | ------------------------------------------------- |
| Unit                | 各 module            | parser、cursor、重複排除、mask、retention、schema |
| Contract            | platform root        | 全 adapter の共通 event schema 適合               |
| Integration         | 環境別 fixture       | collector から Export Boundary まで               |
| Consumer acceptance | platform fixture     | personal / work profile、設定、出力先の分離       |
| E2E                 | ローカル専用 fixture | Screenpipe を含むソースから consumer 受け渡しまで |

## テスト runtime contract

- 実 API token や実 raw ログを test fixture に含めない。
- personal / work の一時 directory を分け、相互参照が起きた場合は失敗させる。
- Screenpipe は匿名化した OCR / metadata fixture を使う。
- live API test は明示的な opt-in とし、通常の quality gate へ含めない。

## 横断テスト方針

- マスク不能な本文を保存しない。
- 一つの adapter の失敗で他 adapter のカーソルを壊さない。
- 再実行で同じ event を重複保存しない。
- 保持期限超過データを削除し、監査件数を残す。
- staged から active への自動遷移を許可しない。
