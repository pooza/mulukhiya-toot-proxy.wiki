## 対象トゥート
- [[コマンドトゥート]]を対象とする。

## 機能
- [[コマンドトゥート]]に記述された個人向けの設定を、[[Redis]]に保存する。
- 設定後、現在設定されている全ての個人向け設定をYAML形式でトゥートする。

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`user_config_command`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## ユーザー設定
- [[コマンドトゥート]]で動作を止める事はできない。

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
- [[/redis/dsn|設定ファイル#redisdsn]]