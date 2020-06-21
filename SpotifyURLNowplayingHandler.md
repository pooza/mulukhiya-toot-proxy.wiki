## 対象トゥート
- `#nowplaying Spotifyの楽曲URL\n` パターンを含むトゥート。
- [[ShortenedURLHandler]]が有効ならば、`spoti.fi`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能
- Spotifyでの曲名、アーティスト名を追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`spotify_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|Spotifyの設定項目#spotifyclient_id]]
- [[/spotify/client_secret|Spotifyの設定項目#spotifyclient_secret]]
- [[/spotify/language|Spotifyの設定項目#spotifylanguage]]
