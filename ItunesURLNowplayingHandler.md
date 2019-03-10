## 対象トゥート
- `#nowplaying Apple Musicの楽曲URL\n` パターンを含んだトゥート。

## 機能
- iTunes Store / Apple Musicでの曲名、アーティスト名を追記。
- Spotifyの再生URLがもしあれば追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`itunes_url_nowplaying`

## 関連する設定項目
- [[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]
- [[/spotify/client_id|設定ファイル#spotifyclient_id]]
- [[/spotify/client_secret|設定ファイル#spotifyclient_secret]]
- [[/spotify/language|設定ファイル#spotifylanguage]]
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]