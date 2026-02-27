## 設定例

```yaml
service:
  itunes:
    country: jp
    lang: ja_jp
```

> **Note:** 5.0で `itunes:` から `service/itunes` 配下に移動しました。

## 詳細

### /service/itunes/country

- iTunes Search APIを利用する際のパラメータ。
- デフォルトは`ja`、日本国内の通常の用途では指定不要。

### /service/itunes/lang

- iTunes Search APIを利用する際のパラメータ。
- デフォルトは`ja_jp`、日本国内の通常の用途では指定不要。
