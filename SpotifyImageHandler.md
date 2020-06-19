## 対象トゥート
- 本文中にSpotifyの再生URLがあるトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- アルバム画像を添付。
- __デフォルトでは無効の為、明示的に有効にする必要あり。__

## コントローラーによる制約
- [[DolphinController]]対応は未実装
- [[MisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装

## 廃止予定機能機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```
handler:
  spotify_image:
    disable: false
```

## スーパークラス
[[ImageHandler]]

## アンダースコア名
`spotify_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/spotify/client_id|設定ファイル#spotifyclient_id]]
- [[/spotify/client_secret|設定ファイル#spotifyclient_secret]]
