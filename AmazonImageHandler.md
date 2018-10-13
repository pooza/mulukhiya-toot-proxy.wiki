- 本文中にamazonの商品URLがある場合は、商品画像を添付。
- 使用する画像の優先順位は、Large→Medium→Smallの順。
- 複数の商品URLがある場合は、その先頭のもののみ処理する。
- 画像や動画が既に4つ貼られたトゥートに対して添付画像を加えることは出来ない為、422を返す。
- amazonが5回エラー返してきたら、ユーザーには503を返す。

## アンダースコア名
amazon_image

## 他のハンドラとの関係
- amazonと関連した一連のハンドラの中で、最後の実行を推奨。

## 関連する設定項目
- [[/amazon/associate_tag|設定ファイル#amazonassociate_tag]]
- [[/amazon/access_key|設定ファイル#amazonaccess_key]]
- [[/amazon/secret_key|設定ファイル#amazonsecret_key]]
- [[/amazon/country|設定ファイル#amazoncountry]]
