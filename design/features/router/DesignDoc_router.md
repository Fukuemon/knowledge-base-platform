# Feature設計: Consumer Router

> 最終更新: 2026-07-14 / Status: Draft

normalized eventと人間入力をVault Structure v2の意味的な行き先へ分類する。consumer profileは有効feature、project mode、環境間出口だけを指定する。

## Routing Output

| 判定             | semantic destination     |
| ---------------- | ------------------------ |
| project固有      | project worklog / ticket |
| meeting          | meeting draft            |
| 横断知識         | knowledge candidate      |
| source資料       | source note              |
| 活動事実         | daily / weekly digest    |
| profile / AI規則 | memory candidate         |
| 機密疑い         | hold + human warning     |
| 低確信・所属不明 | unclassified candidate   |

## Confidence Contract

- high: profileで許可された生成層またはreview branchへ出力可能。
- medium: stagingへ候補化し、自動移動しない。
- low / sensitive: 内容を移動せず、人間へ理由を提示する。

project固有知識の正本判定はprofileのproject modeに従う。
