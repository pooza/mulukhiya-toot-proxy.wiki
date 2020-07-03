## 対象とする投稿
- Mastodon/Pleromaで「ブックマーク」、Misskey/Dolphin/めいすきーで「お気に入り」された投稿。
- 公開範囲が「公開」または「パブリック」である。

## 機能
- 投稿をMarkdown形式で[[GROWI]]に保存する。
- デフォルトでは、外部インスタンスの投稿はURLのみ保存。
- [[Sidekiq]]にて非同期処理を行う。

## コントローラーによる制約
- [[MeisskeyController]]では、メディアファイルの扱いが未実装。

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