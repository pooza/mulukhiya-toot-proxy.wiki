# PieFedの設定項目

## 設定例

```yaml
service:
  piefed:
    api_version: alpha  # デフォルト値
    base_url: https://your-piefed-instance.social
    oauth:
      client:
        id: 'your_client_id'
        secret: 'your_client_secret'
```

> **Note:** 5.0で `piefed:` から `service/piefed` 配下に移動しました。

## 詳細

### /service/piefed/api_version

- PieFedのAPIバージョンを指定。
- デフォルトは`alpha`。
- 通常は変更不要です。

### /service/piefed/base_url

- PieFedインスタンスのベースURLを指定。
- 例: `https://piefed.social`

### /service/piefed/oauth/client/id

- PieFedのクライアントIDを指定。
- PieFedインスタンスでアプリケーション登録が必要です。

### /service/piefed/oauth/client/secret

- PieFedのクライアントシークレットを指定。
- PieFedインスタンスでアプリケーション登録が必要です。

## 関連項目

- [[PieFed]]
- [[PieFedBookmarkHandler]]
- [[PieFedClippingCommandHandler]]

## Lemmy対応からの移行について

モロヘイヤ v4.40.0以降、Lemmy対応は廃止されました。
Lemmyを使用していた場合は、PieFedへの移行を推奨します。

設定ファイルの`/lemmy`セクションを`/service/piefed`に置き換えることで、
同様の機能を利用できます。
