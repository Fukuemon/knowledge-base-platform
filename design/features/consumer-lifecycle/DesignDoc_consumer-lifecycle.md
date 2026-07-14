# Feature設計: Consumer Lifecycle

> 最終更新: 2026-07-14 / Status: Draft

normalized eventからconsumerのdigest、memory、stagingへ派生させ、人間承認へ接続する共通ライフサイクルを定義する。配置先と分類語彙はPlatformのVault Structureとprofile標準が所有する。

## 共通処理段階

1. Export Boundaryからnormalized eventを受け取る。
2. consumer routerがproject、topic、sensitivity、confidenceを判定する。
3. 事実の時系列はdigest、現在地はproject-state、再利用候補はstagingへ派生する。
4. 低確信、機密疑い、所属不明は自動昇格しない。
5. deterministic lintを通った候補だけを人間へ提示する。
6. 人間が編集・承認した場合だけactive knowledgeへ昇格する。

## 共通メタデータ

```yaml
summary: string
type: knowledge | profile | project-state | decision | reference
topics: []
status: staged | active | rejected | deprecated
environment: personal | work
project: string | cross-project | unclassified
source: string
updated_at: YYYY-MM-DD
approved_by: null
approved_at: null
```

## Profileで解決する差分

- project modeと有効feature
- profile別のrouting override
- digest schedule
- retentionとScreenpipe policy
- environment間移送mode

差分の設計はPlatformのpersonal / work標準へ追加する。consumer repositoryは値だけを指定する。

## 共通検査

- source、environment、status、updated_atがない候補を拒否する。
- `staged -> active`に人間承認情報がない場合は拒否する。
- environmentをまたぐ候補にsanitize記録がない場合は拒否する。
- 同一source・type・projectの重複候補を警告する。
