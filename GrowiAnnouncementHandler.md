## 対象とするお知らせ
- 全て

## 機能
- [[お知らせボット|エージェントボット#お知らせボット]]に[[GROWI]]の設定がされていたら、お知らせを[[GROWI]]に下書きとして保存する。

## アンダースコア名
`growi_announcement`

## 対象イベント
- `announce`

## ユーザー設定
- 各ユーザーは事前に、[[モロヘイヤHOME]]から利用設定を行う必要がある。
- 以下の様な[[コマンドトゥート]]を実行するのでも可。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```

## 関連する設定項目
- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]