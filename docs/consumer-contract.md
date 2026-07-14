# Consumer Contract

> 最終更新: 2026-07-14 / Status: Draft

Knowledge Base Platform と knowledge consumer の公開境界を定義する。consumer の repository、host、具体path、source provider は本契約の対象外である。論理Vault構造と標準featureはPlatformが所有する。

## Consumerが提供するもの

- `consumer_id`: ローカルで一意な識別子
- `environment`: `personal` または `work`
- 適用する`profile`と`project_mode`
- 有効化するfeature
- raw / OCR / audio の保持期間と容量上限
- Screenpipe policy名と音声利用可否
- consumer job のスケジュール
- Structure v2のdesired versionとmigration status

具体path、source selector、認証、Screenpipe除外app / window / URLはGit管理外のlocal overrideが提供する。

## Platformが保証するもの

- versioned event schema
- adapterごとの増分収集、カーソル、重複排除、部分失敗の隔離
- 保存前の除外・秘密値マスク・機密区分
- rawログの期限超過削除
- environmentをまたぐ出力先の拒否
- runnerの排他、timeout、実行結果、通知hook
- `staged`から`active`への自動遷移禁止
- Vault Structure、frontmatter、Router、Digest、Memory、Gardener、Harvestの標準実装
- personal / work profileとproject modeによる差分解決
- `migration_status`に基づくv2書き込みの停止

## Consumer repositoryが所有するもの

- `.knowledge-base/consumer.yaml`のversioned設定値
- Git管理外local overrideの具体path、provider、認証、除外対象
- 人間が記述・咀嚼・承認したVault content
- プロジェクト固有知識の実体またはその正本への参照
- sanitizeと手動移送の実行記録

## 禁止する依存

- Platformからconsumer repositoryを名前・path・hostで参照しない。
- consumerからPlatformのraw store内部形式を直接読まない。
- personal / work instance間で設定、認証、カーソル、rawログ、event store、出力先を共有しない。
- consumer repositoryへ独自のVault構造、Router、Digest、Memory、Gardener、Harvest設計を複製しない。

## 状態遷移

```text
raw event -> normalized event -> derived candidate -> staged
                                                     |-> active      (人間のみ)
                                                     \-> rejected    (人間のみ)
                                          active -> deprecated      (人間または期限規則)
```

## Consumer Designの変更

consumer固有の新しい構造や動作が必要になった場合も、consumer repositoryにDesign Docを追加しない。Platformのprofile、project mode、feature flag、または共通feature設計を更新し、再利用可能な差分として表現する。

consumer repositoryに残す`PRD.md`や`design/DesignDoc.md`は、既存toolとの互換性のための生成参照文書であり正本ではない。
