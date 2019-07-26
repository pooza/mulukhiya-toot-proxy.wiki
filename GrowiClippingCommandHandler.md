## 対象トゥート
- [[コマンドトゥート]]を対象とする。

## 機能
- [[コマンドトゥート]]に記述されたトゥートやツイート等を、[[GROWI]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[ClippingCommandHandler]]

## アンダースコア名
`growi_clipping_command`

## 対象イベント
- `post_toot`
- `post_webhook`

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```

## コマンドトゥートの例
- Google Chromeをお使いなら、[mulukhiya-clipper](https://chrome.google.com/webstore/detail/mulukhiya-clipper/oepceckbkjbgobijplfknnoecefdiggm/related?hl=ja&authuser=0)で[[コマンドトゥート]]を作成可能。

```
command: growi_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```
```
command: growi_clipping
url: https://twitter.com/pooza/status/1069433490884755459
```

## 関連する設定項目
- [[/twitter/consumer_key|設定ファイル#twitter]]
- [[/twitter/consumer_secret|設定ファイル#twitter]]
- [[/twitter/access_token|設定ファイル#twitter]]
- [[/twitter/access_token_secret|設定ファイル#twitter]]
- [[/sidekiq/redis/dsn|設定ファイル#sidekiqredisdsn]]