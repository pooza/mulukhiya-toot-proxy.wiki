- 本文中に `#nowplaying アーティスト名 曲名\n` パターンを含んだトゥートに対して、
  amazonのCD商品へのリンクを挿入。
- 複数の `#nowplaying` がある場合は、その先頭のもののみ処理する。
- ハッシュタグの大文字小文字を区別しない為、実際には `#NowPlaying` でも可。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
amazon_nowplaying

## 他のハンドラとの関係
- [[AmazonAsinHandler]] より前の実行を推奨。

## 関連する設定項目
- [[/amazon/associate_tag|設定ファイル#amazonassociate_tag]]
- [[/amazon/access_key|設定ファイル#amazonaccess_key]]
- [[/amazon/secret_key|設定ファイル#amazonsecret_key]]
- [[/amazon/country|設定ファイル#amazoncountry]]
