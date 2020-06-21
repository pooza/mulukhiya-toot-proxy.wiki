## 対象トゥート
- 公開範囲が「公開」であるトゥート/ノート。
- ブースト/リノート/リピートではない。
- メンションではない。
- [[webhook]]への投稿ではない。
- コマンドトゥートではない。

## 機能
- トゥート/ノートの内容がTwitterにツイートされる。
- ツイートの字数に収まる様に、エリプサイズが行われる。
- 末尾に[[/twitter/status/tags|Twitterの設定項目#twitterstatustags]]で指定したタグが加えられる。
- 末尾にそのトゥート/ノートへのリンクが加えられる。
- ツイートは[[Sidekiq]]で非同期に実行する。失敗しても、何度かはリトライする。
  - ツイート失敗の原因が、アカウント凍結のような長期にわたるものである場合、トゥート/ノートは単に破棄され、ツイートされない。

## コントローラーによる制約
- [[DolphinController]]対応は未実装

## 実験的機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```
handler:
  tweet:
    disable: false
```

## スーパークラス
[[Handler]]

## アンダースコア名
`tweet`

## 対象イベント
- `pre_toot`
- `post_toot`

## 他のハンドラとの関係
- [[TaggingHandler]]の手前で実行している為、ツイートに対しては[[/twitter/status/tags|Twitterの設定項目#twitterstatustags]]で設定した独自のタグが付加される

## 関連する設定項目
- [[/twitter/consumer/key|Twitterの設定項目#twitterconsumerkey]]
- [[/twitter/consumer/secret|Twitterの設定項目#twitterconsumersecret]]
- [[/twitter/status/tags|Twitterの設定項目#twitterstatustags]]
