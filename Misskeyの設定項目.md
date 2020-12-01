## 設定例
```yaml
misskey:
  url: https://misskey.example.com/
  status:
    max_length: 600
    label: キュア！
```
## 詳細
### /misskey/url

- インスタンスのルートURLを記述。必須。

### /misskey/status/max_length

- ノートの最大文字長。デフォルトは`500`。
- インスタンスの設定と一致させる。

### /misskey/status/label

- 「ノート」を別の文言にしているインスタンスでは、要修正。
