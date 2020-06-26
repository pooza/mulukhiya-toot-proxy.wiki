## 対象とする投稿
- `#nowplaying アーティスト名 曲名\n` パターンを含む投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- AmazonのCD商品へのリンクを挿入。
- [[/amazon/access_key|Amazonの設定項目#Amazonaccess_key]] [[/amazon/secret_key|Amazonの設定項目#Amazonsecret_key]]が未設定の場合は処理をスキップ。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`amazon_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#Amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#Amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#Amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#Amazoncountry]]
