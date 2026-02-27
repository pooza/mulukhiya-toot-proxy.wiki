## 概要

- Misskey 12.x以降のフォーク（Sharkey, Firefish, CherryPick等）にも対応。
- めいすきー（Misskey 10.xフォーク）に対しては、4.xの[[MeisskeyController]]を使用すること。（5.0で未対応）

## 対応API

- POST /api/notes/create
- POST /api/notes/favorites/create
- POST /api/drive/files/create
- POST /api/drive/files/find-by-hash

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[SpotifyImageHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`

## nginxの設定例

- [インスタンスと同一ホストに設置する設定例](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/nginx/misskey.nginx)

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/local/local-misskey.yaml
- [[Misskeyの設定項目]]
