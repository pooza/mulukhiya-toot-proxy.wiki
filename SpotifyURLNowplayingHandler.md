## 対象とする投稿
- `#nowplaying Spotifyのトラック（またはアルバム）URL\n` パターンを含む投稿。
- [[ShortenedURLHandler]]が有効ならば、`spoti.fi`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能
- Spotifyのトラック（またはアルバム）名、アーティスト名を追記。
- そのトラックやアルバムが存在しない場合等は、`502`を返す。

## アンダースコア名
`spotify_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|Spotifyの設定項目#spotifyclient_id]]
- [[/spotify/client_secret|Spotifyの設定項目#spotifyclient_secret]]
- [[/spotify/language|Spotifyの設定項目#spotifylanguage]]
