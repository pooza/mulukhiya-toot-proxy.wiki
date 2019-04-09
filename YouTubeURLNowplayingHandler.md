## 対象トゥート
- `#nowplaying YouTubeの動画URL\n` パターンを含んだトゥート。
- [[ShortenedURLHandler]]が有効ならば、`youtu.be`の短縮URLでも可。

## 機能
- YouTubeでの動画タイトル、チャンネル名を追記。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`you_tube_url_nowplaying`

## 他のハンドラとの関係
- [[ShortenedURLHandler]]以後の実行を推奨。

## 関連する設定項目
- [[/google/api/key|設定ファイル#googleapikey]]