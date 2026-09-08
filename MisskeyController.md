## 概要

- Misskey 12.x以降のフォーク（Sharkey, Firefish, CherryPick等）にも対応。
- めいすきー（Misskey 10.xフォーク）に対しては、4.xの[[MeisskeyController]]を使用すること。（5.0で未対応）

## 対応API

- POST /api/notes/create
- POST /api/notes/drafts/create
- POST /api/notes/drafts/update
- POST /api/notes/favorites/create
- POST /api/notes/reactions/create
- POST /api/drive/files/create
- GET /api/mulukhiya/diag（モロヘイヤ固有の診断）

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[SpotifyImageHandler]]
- [[EmojiSpacingHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`

## nginxの設定例

- [インスタンスと同一ホストに設置する設定例](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/misskey/mulukhiya.nginx)

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/misskey/local.yaml
- [[Misskeyの設定項目]]
