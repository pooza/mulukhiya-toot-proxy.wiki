## 対象とする例外

- 全て

## 機能

- 発生した例外をメールで送信する。
- 宛先はSNSインスタンスの管理者のメールアドレス。nodeinfo等から取得する。
- 宛先を[[/handler/alert_mail/to|例外通知に関する設定項目#handleralert_mailto]]から上書きすることもできる。

## アンダースコア名

`slack_alert`

## 対象イベント

- [[イベント]] `alert`

## 関連する設定項目

- [[/handler/alert_mail/to|例外通知に関する設定項目#handleralert_mailto]]
