- `#notify` が含まれるトゥートを、インスタンス内の有効な全アカウントに通知。
- 管理者とモデレータだけが実行できる。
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
`admin_notification`

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]で、事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。

## 関連する設定項目
- [[/postgres/dsn|設定ファイル#postgresdsn]]