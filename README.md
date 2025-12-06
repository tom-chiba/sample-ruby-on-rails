# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...

## Getting Started (DevContainer)

このプロジェクトは VSCode の DevContainer (Docker) 環境で開発することを前提としています。

### 1. 初回セットアップ
VSCode でコンテナを開いた後、ターミナルで以下のコマンドを順に実行してください。

ライブラリのインストール先をプロジェクト内に固定設定
`bundle config set --local path 'vendor/bundle'`

ライブラリのインストール
`bundle install`

データベースの作成
`bin/rails db:create`

サーバーの起動確認
`bin/rails s -b 0.0.0.0`
