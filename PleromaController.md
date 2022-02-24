## 対応API

- POST /api/v1/statuses
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v1/pleroma/chats/:chat_id/messages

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
- `post_search`
- `announce`
- `follow`

## その他の制約

- [[お知らせ]]には非対応。

## nginxの設定例

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/nginx/pleroma.nginx
[標準の設定ファイル](https://git.pleroma.social/pleroma/pleroma/-/blob/develop/installation/pleroma.nginx)を使用し、
同一ホストにモロヘイヤを置く想定で。

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/local/local-pleroma.yaml
- [[Pleromaの設定項目]]
