## 設定例

```yaml
misskey:
  url: https://misskey.example.com/
  status:
    label: キュア！
  oauth:
    callback:
      enable: false
```

## 詳細

### /misskey/url

- インスタンスのルートURLを記述。必須。

### /misskey/status/label

- 「ノート」を別の文言にしているインスタンスでは、要修正。

### /meisskey/oauth/callback/enable

- OAuth認証でコールバックURLを指定しない場合に `false`。
- デフォルトは `true`。
