# PieFedの設定項目

## 設定例

```yaml
piefed:
  api_version: alpha  # デフォルト値
  base_url: https://your-piefed-instance.social
  oauth:
    client:
      id: 'your_client_id'
      secret: 'your_client_secret'
```

## 詳細

### /piefed/api_version

- PieFedのAPIバージョンを指定。
- デフォルトは`alpha`。
- 通常は変更不要です。

### /piefed/base_url

- PieFedインスタンスのベースURLを指定。
- 例: `https://piefed.social`

### /piefed/oauth/client/id

- PieFedのクライアントIDを指定。
- PieFedインスタンスでアプリケーション登録が必要です。

### /piefed/oauth/client/secret

- PieFedのクライアントシークレットを指定。
- PieFedインスタンスでアプリケーション登録が必要です。

## 関連項目

- [[PieFed]]
- [[PieFedBookmarkHandler]]
- [[PieFedClippingCommandHandler]]

## Lemmy対応からの移行について

モロヘイヤ v4.40.0以降、Lemmy対応は廃止されました。
Lemmyを使用していた場合は、PieFedへの移行を推奨します。

設定ファイルの`/lemmy`セクションを`/piefed`に置き換えることで、
同様の機能を利用できます。
