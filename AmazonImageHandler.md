## 対象とする投稿
- 本文中にAmazonの商品URLがある投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- 商品画像を添付。使用する画像の優先順位は、`Large`→`Medium`→`Small`の順。
- Amazonが5回エラーを返してきたら、ユーザーには`502`を返す。

## コントローラーによる制約
- [[MisskeyController]]対応は未実装
- [[DolphinController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## アンダースコア名
`amazon_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#Amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#Amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#Amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#Amazoncountry]]
