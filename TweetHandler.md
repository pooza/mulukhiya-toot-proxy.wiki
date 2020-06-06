## 対象トゥート
- 公開範囲が「公開」であるトゥート。
- ブーストではない。
- メンションではない。
- [[webhook]]への投稿は含まない。
- コマンドトゥートは含まない。

## 機能
- トゥートの内容がTwitterにツイートされる。
- ツイートの字数に収まる様に、エリプサイズが行われる。
- 末尾に[[/twitter/status/tags|設定ファイル#twitterstatustags]]で指定したタグが加えられる。
- 末尾にそのトゥートへのリンクが加えられる。

## コントローラーによる制約
- [[DolphinController]]対応は未実装

## スーパークラス
[[Handler]]

## アンダースコア名
`tweet`

## 対象イベント
- `pre_toot`
- `post_toot`

## 他のハンドラとの関係
- [[TaggingHandler]]の手前で実行している為、このハンドラの影響を受けない。ツイートに対しては、[[/twitter/status/tags|設定ファイル#twitterstatustags]]で設定した独自のタグが付加される

## 関連する設定項目
- [[/twitter/consumer/key|設定ファイル#twitterconsumerkey]]
- [[/twitter/consumer/secret|設定ファイル#twitterconsumersecret]]
- [[/twitter/status/tags|設定ファイル#twitterstatustags]]
