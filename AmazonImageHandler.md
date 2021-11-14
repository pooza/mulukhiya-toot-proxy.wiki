## 対象とする投稿

- 本文中にAmazonの商品URLがある投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- 商品画像を添付。大きなものから順に、添付できるかどうかを試していく。
- Amazonが5回エラーを返してきたら、ユーザーには`502`を返す。

## 実験的機能

デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```yaml
handler:
  amazon_image:
    disable: false
```

## コントローラーによる制約

- [[MisskeyController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## アンダースコア名

`amazon_image`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
