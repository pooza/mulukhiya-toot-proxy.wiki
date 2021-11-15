## 対象とする投稿

- Mastodon/Pleromaで「ブックマーク」、Misskey/めいすきーで「お気に入り」された投稿。
- 公開範囲が「公開」または「パブリック」である投稿。

## 機能

- 投稿を[[Lemmy]]に保存する。
- [[Sidekiq]]にて非同期処理を行う。

## アンダースコア名

`lemmy_bookmark`

## 対象イベント

- [[イベント]] `post_bookmark`

## ユーザー設定

- 各ユーザーは事前に、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から利用設定を行う必要がある。
