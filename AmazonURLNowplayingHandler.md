## 対象トゥート
- `#nowplaying amazonのデジタルミュージック商品のURL\n` パターンを含むトゥート。
- [[ShortenedURLHandler]]が有効ならば、`spoti.fi`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能
- Spotifyでの曲名、アーティスト名を追記。
- Apple Music / iTunes Storeにトラックの登録がもしあれば、URLを追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`spotify_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|設定ファイル#spotifyclient_id]]
- [[/spotify/client_secret|設定ファイル#spotifyclient_secret]]
- [[/spotify/language|設定ファイル#spotifylanguage]]
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]