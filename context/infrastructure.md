# Infrastructure & Operations

> 最終更新: 2026-07-14

## Infrastructure / Deployment

- v1 は個人 PC と仕事 PC の macOS ローカル実行を対象とする。
- 各 PC に独立した Platform Instance を配置する。
- cloud datastore と環境間同期を前提にしない。
- 配布方式は未決であり、2 台目への導入前に ADR で確定する。

## Infrastructure Contract

- platform は versioned config、event schema、Export Boundary を consumer へ提供する。
- consumer は environment、入力対象、出力先、保持ポリシーを設定として渡す。
- secret の実値は repository に保存しない。

## Environment Strategy

| Environment               | Purpose        | Role                                   |
| ------------------------- | -------------- | -------------------------------------- |
| personal                  | 個人活動の収集 | Notes consumer へ出力                  |
| work                      | 業務活動の収集 | work knowledge consumer へ出力         |
| test-personal / test-work | 分離契約の検証 | 一時 directory と匿名 fixture のみ利用 |

## Operations / Observability

- adapter ごとの取得数、失敗数、最終カーソルを記録する。
- raw 保存量、期限超過削除量、quarantine 数を記録する。
- 出力先不在は収集失敗と区別し、export 保留として観測する。
- runner 二重起動を検出し、後発を終了する。

## Security / Privacy

- raw ログは発生した PC の外へ自動転送しない。
- Screenpipe のアプリ、window、URL 除外を保存前に適用する。
- token、password、Cookie、認証画面は保存しない。
- mask 不能な本文は drop し、内容を含まない監査記録だけを残す。
- personal / work の設定、認証、カーソル、store、出力先を共有しない。
- raw 画像、OCR、音声は環境別の保持期限と容量上限を持つ。
