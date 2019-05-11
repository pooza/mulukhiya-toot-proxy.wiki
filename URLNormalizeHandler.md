## 対象トゥート
- 日本語等が含まれるURLを本文中に含むトゥート。

## 機能
- 国際化ドメイン（IDN）をPunycode化。
- クエリー文字列をURLエンコード。
- 今まで、各種MastodonクライアントでクリックできなかったURLが、クリックできるようになる可能性あり。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`url_normalize`

## 対象イベント
- `pre_toot`
- `pre_webhook`
