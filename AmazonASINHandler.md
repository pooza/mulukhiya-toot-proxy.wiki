## 対象トゥート
- ドメイン名をドットで区切って、いずれかの要素が `amazon` 文字列であるURLを含んだトゥート。
  雑な判定だが、セキュリティ上の懸念があるわけでもないので、当面は変更の予定なし。

## 機能
- amazonの商品URLを正規化する。
- amazonの商品URLは、ブラウザには通常非常に長いものが表示されるが、
  ASINだけを残して不要な部分全てを削除する。
- [[/amazon/affiliate|設定ファイル#amazonaffiliate]]が `true` なら、
  [[/amazon/associate_tag|設定ファイル#amazonassociate_tag]]で設定された
  アソシエイトタグを末尾に加える。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`amazon_asin`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## ユーザー設定
- [[/amazon/affiliate|設定ファイル#amazonaffiliate]]が `true`の場合、[[コマンドトゥート]]で動作を止める事はできない。

## 関連する設定項目
- [[/amazon/associate_tag|設定ファイル#amazonassociate_tag]]
- [[/amazon/affiliate|設定ファイル#amazonaffiliate]]

## 対象とするパターン
amazonのURLのうち、以下のパターンが含まれるものを対象とする。
- /dp/__ASIN__
- /gp/product/__ASIN__
- /exec/obidos/ASIN/__ASIN__
- /o/ASIN/__ASIN__
- /gp/video/detail/__ASIN__
