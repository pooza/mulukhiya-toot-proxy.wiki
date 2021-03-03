## 対象とする投稿
- 本文中にSpotifyのトラックURLがある投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- アルバム画像を添付。

## コントローラーによる制約
- [[MisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## 実験的機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```yaml
handler:
  amazon_image:
    disable: false
```

## アンダースコア名
`spotify_image`

## 対象イベント
- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目
- [[/spotify/client/id|Spotifyの設定項目#spotifyclientid]]
- [[/spotify/client/secret|Spotifyの設定項目#spotifyclientsecret]]
