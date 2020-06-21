## 対象トゥート
- `#nowplaying amazonのデジタルミュージック商品のURL\n` パターンを含むトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- amazonでの曲名、アーティスト名を追記。
- そのトラックが存在しない場合等は、`502`を返す。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
`amazon_url_nowplaying`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
