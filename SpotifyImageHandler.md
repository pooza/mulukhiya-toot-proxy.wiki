## 対象とする投稿
- 本文中にSpotifyのトラックURLがある投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- アルバム画像を添付。

## コントローラーによる制約
- [[DolphinController]]対応は未実装
- [[MisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## 廃止予定機能機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```
handler:
  spotify_image:
    disable: false
```

## アンダースコア名
`spotify_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|Spotifyの設定項目#spotifyclient_id]]
- [[/spotify/client_secret|Spotifyの設定項目#spotifyclient_secret]]
