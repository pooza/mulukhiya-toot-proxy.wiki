## 概要

[めいすきー](https://github.com/mei23/misskey)等、Misskey 10.xからのフォーク（MongoDBを使用したもの）に対するコントローラー。
本家Misskey用は[[MisskeyController]]を参照。

## 対応API

- [POST /api/notes/create](https://dev.mis.b-shock.org/api-doc#operation/notes/create)
- [POST /api/notes/favorites/create](https://dev.mis.b-shock.org/api-doc#operation/notes/favorites/create)
- [POST /api/drive/files/create](https://dev.mis.b-shock.org/api-doc#operation/drive/files/create)
- [POST /api/messaging/messages/create](https://dev.mis.b-shock.org/api-doc#operation/messaging/messages/create)

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[FilterCommandHandler]]
- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[AmazonImageHandler]]
- [[SpotifyImageHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`
- `post_fav`
- `post_search`

## nginxの設定例

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/nginx/meisskey.nginx
- [Misskey公式の設定例](https://github.com/syuilo/misskey/blob/develop/docs/examples/misskey.nginx)を使用し、
同一ホストにモロヘイヤを置く想定で。

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/local/local-meisskey.yaml
- [[めいすきーの設定項目]]
