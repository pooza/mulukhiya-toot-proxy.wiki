## 対象ハンドラ
- [[GrowiBookmarkHandler]]
- [[GrowiClippingCommandHandler]]

## サーバを用意する
- [GROWI.cloud](https://growi.cloud/)で、安価なGROWIサーバを借りることができる様になった。
- クラウド版の利用を強くお勧めしたい。

## 通知設定

GROWIに以下の通知設定を行うと、GROWIからの通知をモロヘイヤで受け取ることができる。

### Slack configurationタブ
- `Webhook URL` に、モロヘイヤの[[webhook]] URLを設定。
  - リンク表記がMarkdown形式なので、Misskeyかめいすきー推奨。
- `Slack アプリより Incoming Webhook を優先する` は、恐らくチェックしたほうがよい。

### Global notificationタブ
- 通知設定を以下の設定で追加。
  - `トリガーパス` は `/mulukhiya/*` か `/mulukhiya/your_account/*` で。
  - `通知先` は `Slack`。
  - チャンネル名は適当に `test` とでも。（モロヘイヤはチャンネル設定を無視するので）
  - `トリガーイベント` はお好みに合わせて。

## 利用上の注意
- 現状、設定値 __Line Breakを有効にする__ をオンで運用する想定。
- [GROWI.cloud](https://growi.cloud/)以外の環境で再現しない不具合への対応は、難しい場合がある。
- 開発者自身は、もうGROWIの運用を行っていない。
