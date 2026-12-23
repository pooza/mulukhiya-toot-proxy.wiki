## 概要

- Akkoma向けのコントローラー。設定値 [[/controller|基本的な設定項目#controller]] に `pleroma` を指定する。
- 5.0で未対応としたPleroma系への対応を、5.43.0からAkkomaを対象に再開している。5.0.0〜5.42.xでは利用できない。主な機能がそろうのは5.50.0以降。
- 開発元の本番サーバーでは使っていないが、リリースごとに検証環境のAkkomaで動作を確認している。
- Akkoma以外のPleroma系サーバーでは動作を確認していない。

## 対応API

- POST /api/v1/statuses
- POST /api/v1/statuses/:id/favourite
- POST /api/v1/statuses/:id/reblog
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v2/media
- PUT /api/v1/media/:id
- PUT /api/v1/statuses/:id（投稿の編集。ALT 編集はこの経路）
- PUT /api/v1/pleroma/statuses/:id/reactions/:emoji
- DELETE /api/v1/pleroma/statuses/:id/reactions/:emoji
- GET /api/v1/mulukhiya/diag（モロヘイヤ固有の診断）

## 対応している機能

| 機能 | 対応した版 |
| --- | --- |
| 投稿の加工（[[ハンドラ]]）・絵文字リアクションの中継 | 5.43.0 |
| [[webhook]]・[[タグフィード]]・お気に入りタグ | 5.45.0 |
| 添付の参照・リアクション後の[[ハンドラ]]（[[ReplyReactionHandler]]など） | 5.46.0 |
| [[お知らせ]]・[[メディアカタログ]]・[[リスナー]]・自分の投稿の一覧 | 5.47.0 |
| [[Annict対応]] | 5.49.0 |
| 投稿へのタグの追加・ナウプレの整理・投稿済みの添付のALTの編集 | 5.50.0 |

- 投稿済みの添付のALTの編集は、既定では無効。有効にする方法は[[公開API]]の `config.features.media_update` を参照。

以下には対応していない。

- 注目のタグ（AkkomaのAPIが未実装）
- アバターデコレーション（Misskeyだけの機能）
- お知らせのプッシュ通知

## ハンドラへの制約

特になし

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_draft`

## nginxの設定例

- [インスタンスと同一ホストに設置する設定例](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/pleroma/mulukhiya.nginx)
- この設定例がモロヘイヤへ回すのは、投稿・メディアのアップロード・絵文字リアクションと `/mulukhiya` だけ。お気に入り・リピート・ブックマーク・投稿の編集などもモロヘイヤを通すなら、[Mastodonの設定例](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/mastodon/mulukhiya.nginx)を参考に `location` を足す。
  - ⚠ Akkomaの投稿やメディアのIDは数字だけとは限らない。Mastodonの設定例の `[0-9]+` は `[^/]+` に読み替える。

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/pleroma/local.yaml
- [[Pleromaの設定項目]]
