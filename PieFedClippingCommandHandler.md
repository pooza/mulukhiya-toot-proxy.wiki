## 対象とする投稿

- [[コマンドトゥート]]として `clip` コマンドを含む投稿。

## 機能

- 対象となる投稿を[[PieFed]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## アンダースコア名

`piefed_clipping_command`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `post_toot`

## コマンド形式

```
@bot clip [コメント]
```

または

```
@bot clip
対象投稿へのリプライとして
```

## ユーザー設定

- 各ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。

## 関連項目

- [[PieFed]]
- [[PieFedの設定項目]]
- [[PieFedBookmarkHandler]]
- [[コマンドトゥート]]
