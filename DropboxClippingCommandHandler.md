## 対象とする投稿

- [[コマンドトゥート]]を対象とする。

## 機能

- [[コマンドトゥート]]に記述された公開投稿を、Markdown形式で[[Dropbox]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## アンダースコア名

`dropbox_clipping_command`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `post_toot`

## ユーザー設定

- 各ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。

```yaml
command: user_config
dropbox:
  token: aaaaaaa
```

## コマンドトゥートの例

- Google Chromeをお使いなら、[mulukhiya-clipper](https://chrome.google.com/webstore/detail/mulukhiya-clipper/oepceckbkjbgobijplfknnoecefdiggm/related?hl=ja&authuser=0)でコマンドトゥートを作成可能。

```yaml
command: dropbox_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```

## 関連する設定項目

- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]
