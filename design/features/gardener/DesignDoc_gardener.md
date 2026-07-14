# Feature設計: Gardener

> 最終更新: 2026-07-14 / Status: Draft

Inbox / DailyのingestとVault Structure v2のlintを共通化する。

- ingestはRouterを使い、高確信だけを許可された出力へ反映する。
- tag / linkの決定的処理をLLM判断から分離する。
- lintはstructure、frontmatter、link、Private追跡、滞留を検査する。
- 機械修復はreview branch、人間判断が必要な問題はdigestへ出す。
- consumer固有の語彙とproject selectorは設定として受け取る。
