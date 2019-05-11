## 対象トゥート
- `@` から始まる宛先を含むトゥート。

## 機能
- 宛先アカウントがDiscord受信を設定済みだったら、そのwebhookに通知を行う。
- 宛先アカウントがブロックやミュートを行っている場合は通知を行わない。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`mention_notification`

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

## 関連する設定項目
- [[/postgres/dsn|設定ファイル#postgresdsn]]
- [[/sidekiq/redis/dsn|設定ファイル#sidekiqredisdsn]]