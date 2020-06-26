## 対象とする投稿
- Mastodonで「ブックマーク」、Misskey/Dolphinで「お気に入り」された投稿
- デフォルトではローカルの投稿のみ

## 機能
- 投稿を[[GROWI]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## コントローラーによる制約
- [[PleromaController]]対応は未実装

## スーパークラス
[[BookmarkHandler]]

## アンダースコア名
`growi_bookmark`

## 対象イベント
- `post_bookmark`

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```

## 関連する設定項目
- [[/sidekiq/redis/dsn|Sidekiqの設定項目#sidekiqredisdsn]]