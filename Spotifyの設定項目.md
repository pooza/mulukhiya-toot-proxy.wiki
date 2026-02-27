## 設定例

```yaml
service:
  spotify:
    client:
      id: hoge
      secret: fuga
    language: ja,en-US;q=0.9,en;q=0.8
```

> **Note:** 5.0で `spotify:` から `service/spotify` 配下に移動しました。

## 詳細

### /service/spotify/client/id

- SpotifyのClient IDを指定。

### /service/spotify/client/secret

- SpotifyのClient Secretを指定。

### /service/spotify/language

- SpotifyのAPIにリクエストヘッダ `Accept-Language` として送信される値。
- デフォルトは`ja,en-US;q=0.9,en;q=0.8`。日本国内の通常の用途では指定不要。
