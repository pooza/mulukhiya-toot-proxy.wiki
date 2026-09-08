## 設定例

```yaml
misskey:
  url: https://misskey.example.com/
  redis:
    dsn: redis://127.0.0.1:6379/0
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

### /misskey/redis/dsn

- Misskey 本体が使用する Redis への接続 DSN。5.19.0 で追加。
- デフォルトは `redis://127.0.0.1:6379/0`。
- Web Push 登録プロキシ API (`/mulukhiya/api/sw/register`) でキャッシュ `kvcache:userSwSubscriptions:{userId}` を無効化する際に使用する。
- Misskey 本体の `.config/default.yml` で `redis.db` や `redis.host` を変更しているサーバーは、この設定を合わせて上書きする。

### /misskey/redis/prefix

- Misskey Redis キャッシュキーの prefix。5.19.0 で追加。
- 未設定の場合、`/misskey/url` のホスト名から自動導出される（Misskey 本家の既定挙動と一致）。
- Misskey の `.config/default.yml` で `redis.prefix` を明示設定している場合のみ、この設定を上書きする必要がある。

### /misskey/status/label

- 「ノート」を別の文言にしているインスタンスでは、要修正。

### /misskey/streaming/root_cert_file

- [[リスナー]]が接続に使用するルート証明書。通常は設定不要。

### /misskey/streaming/verify_peer

- [[リスナー]]が接続の際に、証明書の検証を行うかどうか。デフォルトは`true`。
- やむを得ない場合にのみ`false`に。通常は`root_cert_file`を修正してがんばってください。

### /misskey/sw_subscription/allowed_hosts

- Web Push 登録プロキシ API (`/mulukhiya/api/sw/register`) で受け付ける `endpoint` のホスト allowlist。5.20.0 で追加。
- 配列で記述し、リスト外のホストは `422` で拒否される。空配列（既定）＝制限なし（allow-all）。
- capsicum 等の特定リレーサーバーに固定する運用で SSRF 攻撃面を限定する用途。
- 5.22.0 から、ホスト名は **DNS 解決後の IP がプライベートレンジ / loopback でないこと** も検証される。IDN（国際化ドメイン名）の punycode 正規化も適用。

### /misskey/sw_subscription/rate_limit/max

- `/mulukhiya/api/sw/register` のユーザー単位レート制限の上限回数。5.20.0 で追加。デフォルトは `30`。

### /misskey/sw_subscription/rate_limit/window

- レート制限のウィンドウ秒数。5.20.0 で追加。デフォルトは `3600`（1 時間）。
- ウィンドウ内に `max` を超える登録要求は `429 Too Many Requests` を返す。

### /handler/channel_notification/disable

- チャンネル投稿時の管理人通知機能の有効/無効を設定。⚠ **デフォルトは `true`（＝この機能は既定で無効）。**
- 使うには `false` を明示すること（上の設定例のとおり）。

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
