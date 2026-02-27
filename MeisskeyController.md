> **Note:** めいすきー対応は5.0で未対応となりました。v4ブランチでは引き続き利用できます。

以下は4.xでの情報です。

## 概要

[めいすきー](https://github.com/mei23/misskey)等、Misskey 10.xからのフォーク（MongoDBを使用したもの）に対するコントローラー。
本家Misskey用は[[MisskeyController]]を参照。

## 対応API

- POST /api/notes/create
- POST /api/notes/favorites/create
- POST /api/drive/files/create
- POST /api/messaging/messages/create

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[SpotifyImageHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`
- `post_fav`
- `post_search`

## 設定ファイルのサンプル

- [[めいすきーの設定項目]]
