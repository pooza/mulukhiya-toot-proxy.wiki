- `#nowplaying Apple Musicの楽曲URL\n` パターンを含んだトゥートに対して、Apple Musicの楽曲情報等を追記。
- Apple Musicでの曲名、アーティスト名を追記。
- amazonの商品URLがもしあれば追記。
- Spotifyの再生URLがもしあれば追記。
- そのトラックが存在しない場合等は、502を返す。
- 設定ファイルにて[[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]が `true` に設定されている場合は、
  アーティスト名をハッシュタグにする。この場合、Mastodon本体から返されるtags配列も
  破棄するので、リスクも含め利用を検討すること。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
itunes_url_nowplaying

## 他のハンドラとの関係
- [[AmazonAsinHandler]] より前の実行を推奨。

## 関連する設定項目
- [[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]
- [[/spotify/client_id|設定ファイル#spotifyclient_id]]
- [[/spotify/client_secret|設定ファイル#spotifyclient_secret]]
- [[/spotify/language|設定ファイル#spotifylanguage]]
- [[/amazon/associate_tag|設定ファイル#amazonassociate_tag]]
- [[/amazon/access_key|設定ファイル#amazonaccess_key]]
- [[/amazon/secret_key|設定ファイル#amazonsecret_key]]
- [[/amazon/country|設定ファイル#amazoncountry]]
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]