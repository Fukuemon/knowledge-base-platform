# Feature Designs

Knowledge Base Platform の feature 単位の設計を置く。

収集・実行系は`collector`、`adapters`、`screenpipe`、`runner`、`event-store`、`export`、`lint`を扱う。Vault整理・知識化系は`vault-structure`、`router`、`digest`、`memory`、`gardener`、`harvest`、`consumer-lifecycle`を扱う。

consumer repositoryにはfeature Design Docを複製しない。personal / workの差分は`design/consumers/`、有効化と非秘密値は`.knowledge-base/consumer.yaml`で解決する。
