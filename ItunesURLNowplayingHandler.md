## 対象とする投稿

- `#nowplaying Apple Musicのトラック（またはアルバム）URL\n` パターンを含んだ投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- iTunes Store / Apple Musicでのトラック名（またはアルバム名）、アーティスト名を追記。
- [[TaggingHandler]]が有効なら、アーティスト名のハッシュタグを追加。
- そのトラックが存在しない場合等は、`502`を返す。

## アンダースコア名

`itunes_url_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/service/itunes/country|iTunesの設定項目#serviceitunescountry]]
- [[/service/itunes/lang|iTunesの設定項目#serviceituneslang]]
