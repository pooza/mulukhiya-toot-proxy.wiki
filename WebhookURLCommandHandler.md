## 対象トゥート
- [[コマンドトゥート]]を対象とする。

## 機能
- そのアカウントが持つ[[webhook]]のURL（`https://mstdn.example.com/mulukhiya/webhook/xxxx`形式）を表示する。
  （各アカウントは[[webhook]]をひとつしか持てない）

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`webhook_url_command`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## コマンドトゥートの例
```
command: webhook_url
```