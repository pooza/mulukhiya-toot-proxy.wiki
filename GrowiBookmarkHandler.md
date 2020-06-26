## 対象トゥート
- Mastodonで「ブックマーク」、Misskey/Dolphinで「お気に入り」されたトゥート
- デフォルトではローカルの投稿のみ

## 機能
- トゥートを[[GROWI]]に保存する。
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