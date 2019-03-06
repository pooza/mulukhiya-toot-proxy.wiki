- `@` トゥートである場合、宛先アカウントがDiscordのwebhookを設定済みだったら、そのwebhookに通知を行う。
- 宛先アカウントがブロックやミュートを行っている場合は通知しない。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`mention_notification`

## 他のハンドラとの関係
- 他のハンドラ群がハッシュタグの追加を終えてから実行する。
  トゥート本文に手を加えるハンドラの中では最後か、それに準ずる順位で実行。

## 他のハンドラとの関係
- 実際にトゥートされるのと極力同じ文面を通知したい。なるべく後ろのほうで実行。
- [[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```

## 関連する設定項目
- [[/postgres/dsn|設定ファイル#postgresdsn]]
- [[/sidekiq/redis/dsn|設定ファイル#sidekiqredisdsn]]