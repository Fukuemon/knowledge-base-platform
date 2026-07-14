# Feature設計: Vault Structure v2

> 最終更新: 2026-07-14 / Status: Draft

全consumerが採用する共通の論理構造とpath schemaを定義する。consumerはprofileとfeature flagを選択できるが、独自のtop-level pathは追加しない。

## Standard Structure

```text
000_Inbox/
100_Projects/
101_Meetings/
102_Knowledge/
103_Sources/
200_Daily/
201_Weekly/
300_Agent/
├── sessions/
├── digests/
├── candidates/
└── log/
900_Private/
999_Tags/
999_Templates/
999_Attachments/
999_Settings/
```

## Layer Ownership

| Path                      | 所有者                    | 契約                                          |
| ------------------------- | ------------------------- | --------------------------------------------- |
| `000_Inbox`               | 人間                      | 未整理入力。自動削除しない                    |
| `100_Projects`            | 人間 / review済みAI       | project固有の索引・worklog                    |
| `101_Meetings`            | 人間 / draft生成AI        | meeting記録                                   |
| `102_Knowledge`           | 人間                      | 承認済み知識だけ                              |
| `103_Sources`             | 人間 / ingest             | literature・clip・外部資料。profileで無効化可 |
| `200_Daily`, `201_Weekly` | 人間 / draft生成AI        | 活動記録と振り返り                            |
| `300_Agent`               | AI                        | 生成・再生成可能な成果物                      |
| `900_Private`             | 人間                      | Git管理外、agent read禁止                     |
| `999_*`                   | 人間 / deterministic tool | taxonomy、template、asset、設定               |

## Project Modes

Platformが次のvariantだけを提供する。

```text
repository:
100_Projects/<project>/
├── INDEX.md
├── STATE.md
├── decisions/
└── worklog/

ticket:
100_Projects/<project>/
├── INDEX.md
├── STATE.md
└── Tickets/<ticket>/

mixed:
repository + Tickets
```

consumerは`project_mode`を選択するだけで、variant自体を再定義しない。

## Required Frontmatter

```yaml
schema_version: 2
type: note | project | ticket | meeting | knowledge | source | daily | weekly | candidate
status: inbox | staged | active | rejected | deprecated | published
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
environment: personal | work
project: null
topics: []
source: null
```

- AI生成候補は`status: staged`を必須とする。
- `active`には人間承認記録を要求する。
- `900_Private`はfrontmatter lintの対象外にできるが、Git追跡を禁止する。

## Feature Flags

- `sources: false`の場合、`103_Sources`を生成せず、source候補をprofileの出口規則へ送る。
- `meetings: false`の場合、`101_Meetings`を生成しない。
- disabled pathへの出力はstructure lintで拒否する。

## Structure Lint

- 未定義top-level directory
- required frontmatter欠落
- AIによるKnowledge層への直接書き込み
- Private領域のGit追跡
- disabled feature pathへの出力
- broken wikilink / markdown link
- Inbox / stagingの期限超過

を検査する。
