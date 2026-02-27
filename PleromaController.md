> **Note:** Pleroma対応は5.0で未対応となりました。v4ブランチでは引き続き利用できます。

以下は4.xでの情報です。

## 対応API

- POST /api/v1/statuses
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v1/pleroma/chats/:chat_id/messages

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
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

## 設定ファイルのサンプル

- [[Pleromaの設定項目]]
