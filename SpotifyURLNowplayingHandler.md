## 対象とする投稿

- `#nowplaying Spotifyのトラック（またはアルバム）URL\n` パターンを含む投稿。
- [[ShortenedURLHandler]]が有効ならば、`spoti.fi`の短縮URLでも可。
- [[コマンドトゥート]]は対象外。

## 機能

- Spotifyのトラック（またはアルバム）名、アーティスト名を追記。
- [[TaggingHandler]]が有効なら、アーティスト名のハッシュタグを追加。
- そのトラックやアルバムが存在しない場合等は、`502`を返す。

## アンダースコア名

`spotify_url_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/service/spotify/client/id|Spotifyの設定項目#servicespotifyclientid]]
- [[/service/spotify/client/secret|Spotifyの設定項目#servicespotifyclientsecret]]
- [[/service/spotify/language|Spotifyの設定項目#servicespotifylanguage]]
