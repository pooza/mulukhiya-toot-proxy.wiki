## 対象とする投稿
- [[コマンドトゥート]]を対象とする。

## 機能
- [[コマンドトゥート]]に記述された投稿を、Markdown形式で[[GROWI]]に保存する。
- 外部サーバの投稿は、デフォルトではURLのみ保存。
- 対象がローカルの投稿ではない場合は、単にURLのみを保存する。
- [[Sidekiq]]にて非同期処理を行う。

## コントローラーによる制約
- [[DolphinController]]対応は未実装
- [[MisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`growi_clipping_command`

## 対象イベント
- `post_toot`
- `post_toot`

## ユーザー設定
- 各ユーザーは事前に、[[モロヘイヤHOME]]から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。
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

## 関連する設定項目
- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]