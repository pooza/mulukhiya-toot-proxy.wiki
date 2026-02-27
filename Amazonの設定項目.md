## 注意

- 開発者は現在、アマゾンアソシエイトのアカウントを所有していない。
- 積極的な開発が行えない為、関連機能の大半は今後「実験的機能」扱い。

## 設定例

```yaml
service:
  amazon:
    associate_tag: hogefuga-22
    access_key: fugafuga
    secret_key: piyopiyo
    affiliate: true
```

> **Note:** 5.0で `amazon:` から `service/amazon` 配下に移動しました。

## 詳細

### /service/amazon/associate_tag

- Amazonのアソシエイトタグを指定。

### /service/amazon/access_key

- Amazonアソシエイトのアクセスキーを指定。

### /service/amazon/secret_key

- Amazonアソシエイトのシークレットキーを指定。

### /service/amazon/affiliate

- Amazonのアフィリエイトを使用する場合は `true` を指定。
- デフォルトは`false`、アフィリエイトを使用しない場合は指定不要。
- URLの末尾に `/service/amazon/associate_tag` で設定したタグが、上記の例で言えば `?tag=hogefuga-22` の形式で追加される。
