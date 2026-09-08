## 対象とする投稿

- [[コマンドトゥート]]を対象とする。

## 機能

- [[コマンドトゥート]]に記述された個人向けの設定を、[[Redis]]に保存する。
- `token` `password` `secret` で終わる項目は暗号化して保存。

## アンダースコア名

`user_config_command`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `post_toot`

## ユーザー設定

- [[ハンドラの動作を止める]]事はできない。

## コマンドトゥートの例

```yaml
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```

## 関連する設定項目

- [[/user_config/redis/dsn|基本的な設定項目#user_configredisdsn]]
