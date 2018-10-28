- 日本語等が含まれるURLを正規化する。
- 国際化ドメイン（IDN）をPunycode化。
- クエリー文字列をURLエンコード。
- 今まで、各種MastodonクライアントでクリックできなかったURLが、クリックできるようになる可能性あり。

## スーパークラス
[[UrlHandler]]

## アンダースコア名
`url_normalize`

## 他のハンドラとの関係
- [[ShortenedUrlHandler]] の実行後、なるべく早い実行を推奨。