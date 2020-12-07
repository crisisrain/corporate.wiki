# Welcome to the corporate wiki!

## 目次

- 使用技術
- 開発の流れ
- 開発のパターン
- ci/cd
- 開発実績

## 使用技術

### web

#### frontend

- nuxt.js

#### backend

- Rails

### モバイルアプリ

- react native

### インフラ

- GCP
- - GKE
- docker
- terraform
- firebase

### コミュニケーション

- slack
- discord

### バージョン管理

- GitHub

### ci/cd

- cloud deploy
- GitHub actions

### テスト管理

- カンガルー

### その他

- wordpress
- google app script

## 開発の流れ

## 開発のパターン

## ci/cd

| push trigger | master | pullreq | develop | pullreq | feature |
| --- | --- | --- | --- | --- | --- |
| テスト | | e2e | | 結合 | 単体 |
| デプロイ | 本番更新 | | ステージング更新 | | |

## 開発実績