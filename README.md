# Knowledge Base Platform

個人 PC・仕事 PC で共通利用する、ローカルファーストのログ収集・正規化・Vault整理・知識化の設計と契約を管理する private repository。

- プロダクト要求: [PRD.md](PRD.md)
- 全体設計: [design/DesignDoc.md](design/DesignDoc.md)
- consumer標準: [design/consumers/](design/consumers/)
- Vault / feature設計: [design/features/](design/features/)
- consumer設定: [docs/configuration.md](docs/configuration.md)
- 横断規約: [context/](context/)
- 開発プロセス: `sdd-template` を `make link` で接続

各consumer repositoryは`.knowledge-base/consumer.yaml`だけをversioned設定として持つ。具体path、認証、rawログ、event store、カーソル、除外対象は環境別local overrideとし共有しない。consumer側に独自のDesign DocやVault構造を複製しない。
