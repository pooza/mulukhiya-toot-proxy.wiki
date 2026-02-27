> **Note:** Pleroma対応は5.0で未対応となりました。v4ブランチでは引き続き利用できます。

## 設定例

```yaml
pleroma:
  url: https://pleroma.example.com/
  status:
    label: キュア！
  streaming:
    root_cert_file: /etc/ssl/cert.pem
    verify_peer: true
```

## 詳細

### /pleroma/url

- インスタンスのルートURLを記述。

### /pleroma/status/label

- 「ステータス」を別の文言にしているインスタンスでは、要修正。

### /pleroma/streaming/root_cert_file

- [[リスナー]]が接続に使用するルート証明書。通常は設定不要。

### /pleroma/streaming/verify_peer

- [[リスナー]]が接続の際に、証明書の検証を行うかどうか。デフォルトは`true`。
- やむを得ない場合にのみ`false`に。通常は`root_cert_file`を修正してがんばってください。
