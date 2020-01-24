__3.4.0にて廃止の予定。__

## 対象トゥート
- 本文に `#notify` が含まれる。
- 管理者叉はモデレータからのトゥートである。
- トゥートの公開の範囲が、「フォロワー限定」「ダイレクト」ではない。

## コントローラーによる制約
- [[DolphinController]]対応は未実装

## 機能
- インスタンス内の有効なアカウントのうち、Discordのwebhookを設定している者に通知。
- 送信者に対してブロックやミュートを行っているアカウントには通知しない。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[NotificationHandler]]

## アンダースコア名
`admin_notification`

## 対象イベント
- `post_toot`
- `post_webhook`

## ユーザー設定
- Discord通知の受信を希望するユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```
- ユーザー側から[[ハンドラの動作を止める]]事はできない。但し、受信側がSlack互換webhookを設定していなければ、通知は送信されない。