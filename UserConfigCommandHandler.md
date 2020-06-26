## 対象とする投稿
- [[コマンドトゥート]]を対象とする。

## 機能
- [[コマンドトゥート]]に記述された個人向けの設定を、[[Redis]]に保存する。

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`user_config_command`

## 対象イベント
- `pre_toot`
- `post_toot`

## ユーザー設定
- [[ハンドラの動作を止める]]事はできない。

## コマンドトゥートの例
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
slack:
  webhook: https://discordapp.com/api/webhooks/xxxxx/slack
```
## 関連する設定項目
- [[/user_config/redis/dsn|基本的な設定項目#userconfigredisdsn]]