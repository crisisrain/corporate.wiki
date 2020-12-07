# Welcome to the corporate wiki!

## 目次

- 使用技術
- 開発パターン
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

## 開発パターン

## ci/cd

| push trigger | master | pullreq | develop | pullreq | feature |
| --- | --- | --- | --- | --- | --- |
| テスト | | e2e | | 結合 | 単体 |
| デプロイ | 本番更新 | | ステージング更新 | | |

## 開発実績