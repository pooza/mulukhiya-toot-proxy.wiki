## 対象トゥート
- `#nowplaying アーティスト名 曲名\n` パターンを含んだトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- amazonのCD商品へのリンクを挿入。
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]] [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]が未設定の場合は処理をスキップ。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`amazon_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
