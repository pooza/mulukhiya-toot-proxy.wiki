## 対象トゥート
- 本文中に `#dropbox` を含んだトゥート。

## 機能
- トゥート本文を[[Dropbox]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## スーパークラス
[[Handler]]

## アンダースコア名
`dropbox_clipping`

## 対象イベント
- `post_toot`
- `post_webhook`

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
dropbox:
  token: aaaaaaa
```
