## 対象とする投稿

- [[コマンドトゥート]]を対象とする。

## 機能

- [[コマンドトゥート]]に記述された公開投稿を、Markdown形式で[[Nextcloud]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## アンダースコア名

`nextcloud_clipping_command`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `post_toot`

## ユーザー設定

- 各ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。

## コマンドトゥートの例

```yaml
command: nextcloud_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```
