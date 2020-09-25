## 対象とするお知らせ
- 全て

## 機能
- [[お知らせボット|エージェントボット#お知らせボット]]にDropboxの設定がされていたら、お知らせをDropboxに保存する。

## アンダースコア名
`dropbox_announcement`

## 対象イベント
- `announce`

## ユーザー設定
- 各ユーザーは事前に、[[モロヘイヤHOME]]から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。
```
command: user_config
dropbox:
  token: aaaaaaa
```

## 関連する設定項目
- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]