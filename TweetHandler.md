## 対象トゥート
- 公開範囲が「公開」であるトゥート。

## 機能

## スーパークラス
[[Handler]]

## アンダースコア名
`tweet`

## 対象イベント
- `pre_toot`
- `post_toot`

## 他のハンドラとの関係
- [[TaggingHandler]]の手前で実行している為、実行されない。ツイートに対しては独自のタグが付加される

## 関連する設定項目
- [[/twitter/consumer/key|設定ファイル#twitterconsumerkey]]
- [[/twitter/consumer/secret|設定ファイル#twitterconsumersecret]]
- [[/twitter/status/tags|設定ファイル#twitterstatustags]]
