## 対象とする投稿
- 公開範囲が「公開」または「パブリック」である投稿。
- ブースト/リノート/リピートではない。
- メンションではない。
- [[webhook]]への投稿ではない。
- [[コマンドトゥート]]ではない。

## 機能
- 投稿の内容がTwitterにツイートされる。
- ツイートの字数に収まる様に、エリプサイズが行われる。
- 末尾に[[/twitter/status/default_tags|Twitterの設定項目#twitterstatusdefault_tags]]で指定したタグが加えられる。
- [[ユーザー任意の固定タグ|TaggingHandler#ユーザー設定]]の中に `#実況` が（正確には、 [[/twitter/status/appendable_tags|Twitterの設定項目#twitterstatusappendable_tags]]の内容が）含まれる場合は、それを追加。
- 末尾にその投稿へのリンクが加えられる。
- ツイートは[[Sidekiq]]で非同期に実行する。失敗しても、何度かはリトライする。
  - ツイート失敗の原因が、アカウント凍結のような長期にわたるものである場合、投稿は単に破棄され、ツイートされない。

## コントローラーによる制約
- [[DolphinController]]対応は未実装

## 実験的機能
デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。
```
handler:
  tweet:
    disable: false
```

## アンダースコア名
`tweet`

## 対象イベント
- `pre_toot`
- `post_toot`

## ユーザー設定
- 各ユーザーは事前に、[[モロヘイヤHOME]]から利用設定を行う必要がある。

## 他のハンドラとの関係
- [[TaggingHandler]]の手前で実行している為、ツイートに対しては[[/twitter/status/tags|Twitterの設定項目#twitterstatustags]]で設定した独自のタグが付加される

## 関連する設定項目
- [[/twitter/consumer/key|Twitterの設定項目#twitterconsumerkey]]
- [[/twitter/consumer/secret|Twitterの設定項目#twitterconsumersecret]]
- [[/twitter/status/tags|Twitterの設定項目#twitterstatustags]]
