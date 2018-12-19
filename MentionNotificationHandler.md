- `@` トゥートを、その宛先アカウントがDiscordのwebhookを設定していたら、そのwebhookに通知。
- ブロックやミュートを行っているアカウントには通知しない。
- 受信を希望する者は、事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。

```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```

## スーパークラス
[[SidekiqHandler]]

## アンダースコア名
`mention_notification`

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]で、事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。

## 関連する設定項目
- [[/postgres/dsn|設定ファイル#postgresdsn]]