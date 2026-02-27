## 対象とする投稿

- 本文中に `#nowplaying アーティスト名 トラック名\n` パターンを含んだ投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- SpotifyのトラックURLを挿入。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## アンダースコア名

`spotify_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/service/spotify/client/id|Spotifyの設定項目#servicespotifyclientid]]
- [[/service/spotify/client/secret|Spotifyの設定項目#servicespotifyclientsecret]]
