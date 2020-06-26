## 対象とする投稿
- `#nowplaying Amazonのデジタルミュージック商品のURL\n` パターンを含む投稿。
- [[コマンドトゥート]]は対象外。

## 機能
- Amazonでの曲名、アーティスト名を追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`amazon_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#Amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#Amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#Amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#Amazoncountry]]
