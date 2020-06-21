## 対象トゥート
- `#nowplaying YouTubeの動画URL\n` パターンを含んだトゥート。
- [[ShortenedURLHandler]]が有効ならば、`youtu.be`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能
- YouTubeでの動画タイトル、チャンネル名を追記。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`you_tube_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/google/api/key|YouTubeに関する設定項目|googleapikey]]