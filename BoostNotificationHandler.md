__このハンドラは、3.3にて廃止予定。__

## 対象トゥート
- 同じインスタンスの中のトゥート

## 機能
- ブースト対象が同じインスタンス内のトゥートである場合、そのトゥート主にDiscord通知を送信。
- 送信者に対してブロックやミュートを行っているアカウントには通知しない。（未実装）
- [[Sidekiq]]にて非同期処理を行う。
- デフォルトでは無効な為、もし利用するなら、設定ファイルに下記記述。
```
handlers:
  boost_notification:
    disable: false
```

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`boost_notification`

## 対象イベント
- `post_boost`

## ユーザー設定
- Discord通知の受信を希望するユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```
- ユーザー側から[[ハンドラの動作を止める]]事はできない。但し、受信側がSlack互換webhookを設定していなければ、通知は送信されない。