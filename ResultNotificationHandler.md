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

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```