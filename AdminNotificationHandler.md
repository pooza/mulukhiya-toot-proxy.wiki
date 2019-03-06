- `#notify` が含まれるトゥートを、インスタンス内の有効な全アカウントのうち、
  DiscordのWebhookを設定している者に通知。
- 管理者とモデレータだけが実行できる。
- `#notify` が含まれてはいるものの、「フォロワー限定」「ダイレクト」である
  （矛盾した）トゥートは通知しない。
- 送信者に対してブロックやミュートを行っているアカウントには通知しない。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`admin_notification`

## 他のハンドラとの関係
- 実際にトゥートされるのと極力同じ文面を通知したい。なるべく後ろのほうで実行。
- 受信を希望する者は、[[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```

## 関連する設定項目
- [[/postgres/dsn|設定ファイル#postgresdsn]]
- [[/sidekiq/redis/dsn|設定ファイル#sidekiqredisdsn]]