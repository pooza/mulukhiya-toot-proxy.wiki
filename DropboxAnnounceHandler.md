## 対象とするお知らせ

- 全て

## 機能

- [[お知らせボット|エージェントボット#お知らせボット]]にDropboxの設定がされていたら、お知らせをDropboxに保存する。
- 新しい[[お知らせ]]の検知は、通常2分ごとに行う。

## アンダースコア名

`dropbox_announce`

## 対象イベント

- [[イベント]] `announce`

## ユーザー設定

- [[お知らせボット|エージェントボット#お知らせボット]]ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。

```yaml
command: user_config
dropbox:
  token: aaaaaaa
```

## 関連する設定項目

- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]
