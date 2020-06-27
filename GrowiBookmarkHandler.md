## 対象とする投稿
- Mastodon/Pleromaで「ブックマーク」、Misskey/Dolphinで「お気に入り」された投稿
- デフォルトではローカルの投稿のみ

## 機能
- 投稿をMarkdown形式で[[GROWI]]に保存する。
- 外部サーバの投稿は、デフォルトではURLのみ保存。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[BookmarkHandler]]

## アンダースコア名
`growi_bookmark`

## 対象イベント
- `post_bookmark`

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