## 対象トゥート
- 本文中にamazonの商品URLがあるトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- 商品画像を添付。使用する画像の優先順位は、`Large`→`Medium`→`Small`の順。
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]] [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]が設定されていない時等、最後に商品ページ上の画像を添付することを試みる。
- amazonが5回エラーを返してきたら、ユーザーには`502`を返す。

## コントローラーによる制約
- [[MisskeyController]]対応は未実装
- [[DolphinController]]対応は未実装

## スーパークラス
[[ImageHandler]]

## アンダースコア名
`amazon_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
