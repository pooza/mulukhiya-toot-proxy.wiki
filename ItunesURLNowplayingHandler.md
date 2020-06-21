## 対象トゥート
- `#nowplaying Apple Musicの楽曲URL\n` パターンを含んだトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- iTunes Store / Apple Musicでの曲名、アーティスト名を追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`itunes_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/itunes/country|iTunesの設定項目#itunescountry]]
- [[/itunes/lang|iTunesの設定項目#ituneslang]]