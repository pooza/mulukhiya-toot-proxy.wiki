> **Note:** 5.0で未対応としましたが、5.43.0からAkkomaを対象に対応を再開しています。5.0.0〜5.42.xでは利用できません。対応している機能は[[PleromaController]]を参照。

## 設定例

```yaml
pleroma:
  url: https://akkoma.example.com/
  status:
    label: キュア！
  streaming:
    root_cert_file: /etc/ssl/cert.pem
    verify_peer: true
```

[設定ファイルのサンプル](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/pleroma/local.yaml)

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
