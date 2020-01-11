## 対象トゥート
- 「エージェント」宛のメンション

## 機能
- 対象トゥートの公開の範囲を「ダイレクト」に変更。

## スーパークラス
[[Handler]]

## アンダースコア名
`mention_visibility`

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