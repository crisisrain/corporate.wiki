# 開発の流れ

## ci/cd

| branch | master | pullreq | develop | pullreq | feature |
| --- | --- | --- | --- | --- | --- |
| テスト | | e2e | | 結合 | 単体 |
| デプロイ | 本番更新 | | ステージング更新 | | |