## 設定例

```yaml
mastodon:
  url: https://mstdn.example.com/
  status:
    max_length: 600
    label: キュア！
  search:
    limit: 100
```

## 詳細

### /mastodon/url

- インスタンスのルートURLを記述。

### /mastodon/status/max_length

- トゥートの最大文字長。デフォルトは`500`。
- インスタンスを改造し、`500`より大きな数値にしている場合は要修正。

### /mastodon/status/label

- 「トゥート」を別の文言にしているインスタンスでは、要修正。

### /mastodon/search/limit

- 検索APIの件数上限。
- デフォルトは`40`。（Mastodon本来のデフォルトは`20`）
