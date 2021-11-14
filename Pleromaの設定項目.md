## 設定例

```yaml
pleroma:
  url: https://pleroma.example.com/
  status:
    max_length: 6000
    label: キュア！
```

## 詳細

### /pleroma/url

- インスタンスのルートURLを記述。

### /pleroma/status/max_length

- ステータスの最大文字長。デフォルトは`5000`。
- インスタンスの設定と一致させる。

### /pleroma/status/label

- 「ステータス」を別の文言にしているインスタンスでは、要修正。
