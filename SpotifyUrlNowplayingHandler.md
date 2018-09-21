- `#nowplaying Spotifyの楽曲URL\n` パターンを含んだトゥートに対して、Spotifyの楽曲情報等を挿入。
- アンダースコア名 spotify_url_nowplaying
- Spotifyでの曲名、アーティスト名を追記。
- amazonの商品URLがもしあれば追記。
- そのトラックが存在しない場合等は、503を返す。
- 設定ファイルにて `/spotify/language` が `ja` 等に設定されている場合は、
  アーティスト名や曲名を日本語にする。
- 設定ファイルにて `/nowplaying/hashtag` が `true` に設定されている場合は、
  アーティスト名をハッシュタグにする。この場合、Mastodon本体から返されるtags配列も
  破棄するので、リスクも含め利用を検討すること。

## 他のハンドラとの関係
- [[AmazonAsinHandler]] より前の実行を推奨。

## 関連する設定項目
- /nowplaying/hashtag
- /spotify/client_id
- /spotify/client_secret
- /spotify/language
- /amazon/associate_tag
- /amazon/access_key
- /amazon/secret_key