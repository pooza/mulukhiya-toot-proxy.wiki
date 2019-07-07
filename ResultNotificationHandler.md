## 対象トゥート
- 他のハンドラで、何かしらの処理が行われたトゥート

## 機能
- 全てのハンドラの実行結果をまとめ、Discordに送信。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`result_notification`

## 対象イベント
- `post_toot`
- `post_webhook`

## ユーザー設定
- 動作オフがデフォルト。
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
handler:
  result_notification:
    disable: false
```