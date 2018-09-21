- 日本語等が含まれるURLを正規化する。
- アンダースコア名 url_normalize
- 国際化ドメイン（IDN）をPunycode化。
- クエリー文字列をURLエンコード。
- 今まで、各種MastodonクライアントでクリックできなかったURLが、クリックできるようになる可能性あり。

## 他のハンドラとの関係
- [[ShortenedUrlHandler]] の後、なるべく早い実行を推奨。