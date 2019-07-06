## 対象トゥート
- `#notify` が含まれる。
- 管理者とモデレータだけが実行できる。
- `#notify` が含まれてはいるものの、「フォロワー限定」「ダイレクト」であるトゥートは通知しない。

## 機能
- インスタンス内の有効な全アカウントのうち、Discordのwebhookを設定している者に通知。
- 送信者に対してブロックやミュートを行っているアカウントには通知しない。
- [[/handler/admin_notifiation/update_timeline|設定ファイル#handleradmin_notifiationupdate_timeline]]が`true`である場合、トゥートを通知TLに「返信」扱いで反映させる。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`admin_notification`

## 対象イベント
- `post_toot`
- `post_webhook`

## 他のハンドラとの関係
- 受信を希望する者は、[[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```

## 関連する設定項目
- [[/handler/admin_notifiation/update_timeline|設定ファイル#handleradmin_notifiationupdate_timeline]]