## 対象トゥート
- 他のハンドラで、何かしらの処理が行われたトゥート

## 機能
- 全てのハンドラの実行結果をまとめ、Discordに送信。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`result_notification`

## 対象イベント
全てのイベント

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
handler:
  result_notification:
    disable: false
```
- [[コマンドトゥート]]で動作を止める事はできない。但し、受信側がSlack互換webhookを設定しなければ、通知を受信することはない。
