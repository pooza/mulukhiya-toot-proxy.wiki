## 設定例

```yaml
misskey:
  url: https://misskey.example.com/
  status:
    label: キュア！
  streaming:
    root_cert_file: /etc/ssl/cert.pem
    verify_peer: true
handler:
  channel_notification:
    disable: false
    channels:
      - name: 絵文字提案所
        notify_to: '@admin'
      - name: 不具合報告
        notify_to: '@admin'
```

## 詳細

### /misskey/url

- インスタンスのルートURLを記述。必須。

### /misskey/status/label

- 「ノート」を別の文言にしているインスタンスでは、要修正。

### /misskey/streaming/root_cert_file

- [[リスナー]]が接続に使用するルート証明書。通常は設定不要。

### /misskey/streaming/verify_peer

- [[リスナー]]が接続の際に、証明書の検証を行うかどうか。デフォルトは`true`。
- やむを得ない場合にのみ`false`に。通常は`root_cert_file`を修正してがんばってください。

### /handler/channel_notification/disable

- チャンネル投稿時の管理人通知機能の有効/無効を設定。デフォルトは`false`（有効）。
- `true`にすると、この機能を無効化できます。

### /handler/channel_notification/channels

- 通知対象のチャンネルを配列で設定。
- 各チャンネルには以下の項目を指定：
  - `name`: チャンネル名
  - `notify_to`: 通知先のユーザー（`@username`形式）

チャンネルへの投稿があった際、指定した管理者に通知が送られます。

## Misskeyの新機能（v4.40.0以降）

### 予約投稿・下書き投稿へのタグ付け

Misskeyの予約投稿や下書き投稿にも、通常の投稿と同様にハッシュタグを自動付与できるようになりました。

### チャンネル投稿時の管理人通知

特定のチャンネルへの投稿があった際に、管理者に自動で通知を送ることができます。
コミュニティの運営や、重要なチャンネルの監視に便利です。
