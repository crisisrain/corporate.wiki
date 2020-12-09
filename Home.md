# Welcome to the corporate wiki!

## 目次

- 使用技術
- 開発の流れ
- 開発のパターン
- ci/cd
- 開発実績

## 使用技術

### web

- nuxt.js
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
- GitHub Actions

### テスト管理

- カンガルー

### その他

- wordpress
- google app script

## 開発の流れ

### ストーリー

```
# Serviceという名前のプロジェクトを立ち上げる
```

### slack ルール

1. 本体のslackに prj-service を作成する
1. 監視用のslackに prj-service を作成する

### レポジトリ ルール

```
Service-backend # バックエンドのプロジェクトを置く
Service-frontend # フロントエンドのプロジェクトを置く
Service-infrastructure # gcp周りの設定ファイルなどを置く
```

## 開発のパターン

## ci/cd

| push trigger | master | pullreq | develop | pullreq | feature |
| --- | --- | --- | --- | --- | --- |
| テスト | | e2e | | 結合 | 単体 |
| デプロイ | 本番更新 | | ステージング更新 | | |

## 開発実績