## サーバを用意する
- クラウド版の[GROWI.cloud](https://growi.cloud/)を利用する。
- 自分でサーバを立てることも出来るが、非推奨。原則的にサポート対象外。

## 通知設定

GROWIに以下の通知設定を行うと、GROWIからの通知をモロヘイヤで受け取ることができる。

### Slack configurationタブ
- `Webhook URL` に、モロヘイヤの[[webhook]] URLを設定。
  - リンク表記がMarkdown形式なので、Misskeyかめいすきー推奨。
- `Slack アプリより Incoming Webhook を優先する` は、恐らくチェックしたほうがよい。

### Global notificationタブ
- `'自分のみ'に閲覧制限をしているページに変更を加えた際に通知する`をお好みに合わせチェック。
- `'特定グループにのみ'に閲覧制限をしているページに変更を加えた際に通知する`も同様。
- 通知設定を以下の内容で追加。
  - `トリガーパス` は `/mulukhiya/*` か `/mulukhiya/your_account/*` で。
  - `通知先` は `Slack`。
  - チャンネル名は適当に `test` とでも。（モロヘイヤはチャンネル設定を無視するので）
  - `トリガーイベント` はお好みに合わせて。

## 利用上の注意
- 設定値 __Line Breakを有効にする__ をオンで運用する。
- GROWI APIv3で、投稿APIのエンドポイントが変更されている。[APIドキュメント](https://docs.growi.org/en/api/rest-v3.html)によれば `POST /_api/v3/pages/create` が正しいエンドポイントだが、実際には以下のように変更しなければ動作しない。仕様か実装か、いずれかが訂正されるまでは以下の設定を。
```yaml
growi:
  urls:
    create_page: /_api/v3/pages
```
