## 設定例

```yaml
misskey:
  url: https://misskey.example.com/
  status:
    label: キュア！
  streaming:
    root_cert_file: /etc/ssl/cert.pem
    verify_peer: true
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
