# Welcome to the corporate wiki!

## 目次

- 使用技術
- 開発パターン
- ci/cd

## ci/cd

| push trigger | master | pullreq | develop | pullreq | feature |
| --- | --- | --- | --- | --- | --- |
| テスト | | e2e | | 結合 | 単体 |
| デプロイ | 本番更新 | | ステージング更新 | | |