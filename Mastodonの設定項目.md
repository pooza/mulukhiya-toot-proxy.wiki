## 設定例

```yaml
mastodon:
  url: https://mstdn.example.com/
  status:
    label: キュア！
  search:
    limit: 100
  streaming:
    root_cert_file: /etc/ssl/cert.pem
    verify_peer: true
```

## 詳細

### /mastodon/url

- インスタンスのルートURLを記述。

### /mastodon/status/label

- 「トゥート」を別の文言にしているインスタンスでは、要修正。

### /mastodon/search/limit

- 検索APIの件数上限。
- デフォルトは`40`。（Mastodon本来のデフォルトは`20`）

### /mastodon/attachment/base_url

- S3互換ストレージ（`S3_ALIAS_HOST`）を使用している環境で、メディアファイルのベースURLを指定する。（5.16.0〜）
- 未設定の場合はインスタンス本体ドメインからURLを生成する（従来動作）。

```yaml
mastodon:
  attachment:
    base_url: https://media.example.com
```

### /mastodon/streaming/root_cert_file

- [[リスナー]]が接続に使用するルート証明書。通常は設定不要。

### /mastodon/streaming/verify_peer

- [[リスナー]]が接続の際に、証明書の検証を行うかどうか。デフォルトは`true`。
- やむを得ない場合にのみ`false`に。通常は`root_cert_file`を修正してがんばってください。
