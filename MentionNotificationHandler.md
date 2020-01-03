このハンドラは、3.3にて廃止予定。

## 対象トゥート
- `@` から始まる宛先を含むトゥート。

## 機能
- __このハンドラは廃止の予定。__
- 宛先アカウントがDiscord受信を設定済みだったら、そのwebhookに通知を行う。
- 宛先アカウントがブロックやミュートを行っている場合は通知を行わない。
- [[Sidekiq]]にて非同期処理を行う。
- デフォルトでは無効な為、もし利用するなら、設定ファイルに下記記述。
```
handlers:
  mention_notification:
    disable: false
```

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`mention_notification`

## 対象イベント
- `post_toot`
- `post_webhook`

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```
- ユーザー側から[[ハンドラの動作を止める]]事はできない。但し、受信側がSlack互換webhookを設定していなければ、通知は送信されない。