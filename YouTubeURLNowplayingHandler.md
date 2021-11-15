## 対象とする投稿

- `#nowplaying YouTubeの動画URL\n` パターンを含んだ投稿。
- [[ShortenedURLHandler]]が有効ならば、`youtu.be`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能

- YouTubeでの動画タイトル、チャンネル名を追記。
- [[TaggingHandler]]が有効なら、チャンネル名のハッシュタグを追加。

## アンダースコア名

`you_tube_url_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/google/api/key|YouTubeの設定項目|googleapikey]]
