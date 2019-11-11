## 対象トゥート
- 「お気に入り」されたトゥート

## 機能
- トゥートを[[Dropbox]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。
- デフォルトでは無効な為、もし利用するなら、設定ファイルに下記記述。
```
handlers:
  fav_dropbox_clipping:
    disable: false
```

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`fav_dropbox_clipping`

## 対象イベント
- `post_fav`

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
dropbox:
  token: aaaaaaa
```

## 関連する設定項目
- [[/sidekiq/redis/dsn|設定ファイル#sidekiqredisdsn]]