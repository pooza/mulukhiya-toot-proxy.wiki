## 対象とする投稿
- 本文中に `#nowplaying アーティスト名 トラック名\n` パターンを含んだ投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- SpotifyのトラックURLを挿入。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## アンダースコア名
`spotify_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|Spotifyの設定項目#spotifyclient_id]]
- [[/spotify/client_secret|Spotifyの設定項目#spotifyclient_secret]]
