## 対象とする投稿

- ドメイン名をドットで区切って、いずれかの要素が `amazon` 文字列であるURLを含んだ投稿。
  - 雑な判定だが、セキュリティ上の懸念があるわけでもないので、当面は変更の予定なし。
- [[コマンドトゥート]]は対象外。

## 機能

- Amazonの商品URLを正規化する。
  - Amazonの商品URLは、ブラウザには通常非常に長いものが表示されるが、ASINだけを残して不要な部分全てを削除する。
- [[/service/amazon/affiliate|Amazonの設定項目#serviceamazonaffiliate]]が `true` なら、
  [[/service/amazon/associate_tag|Amazonの設定項目#serviceamazonassociate_tag]]で設定された
  アソシエイトタグを末尾に加える。
- 次回貼り付け分のURLに対し、一度だけ、アソシエイトタグの付加をキャンセルすることができる。
  直前に、以下のコマンドトゥートを送信。

```yaml
command: user_config
amazon:
  affiliate: false
```

## アンダースコア名

`amazon_url`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/service/amazon/associate_tag|Amazonの設定項目#serviceamazonassociate_tag]]
- [[/service/amazon/affiliate|Amazonの設定項目#serviceamazonaffiliate]]

## 対象とするパターン

AmazonのURLのうち、以下のパターンが含まれるものを対象とする。

- /dp/__ASIN__
- /gp/product/__ASIN__
- /exec/obidos/ASIN/__ASIN__
- /o/ASIN/__ASIN__
- /gp/video/detail/__ASIN__
