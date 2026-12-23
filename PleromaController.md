> **5.43.0〜:** 5.0で未対応としたPleroma系への対応を、Akkomaを対象に、コントローラ `pleroma` として再開しています（#4566）。5.0.0〜5.42.xでは利用できません。Akkoma以外のPleroma系サーバーでは動作を確認していません。

> いまできるのは、起動・health・トークンからのアカウントの解決・投稿のパイプライン・絵文字リアクションの中継、5.45.0 からの webhook・タグのフィード・お気に入りタグ、5.46.0 からの添付の参照と、絵文字リアクションの `post_reaction`（[[ReplyReactionHandler]] など）、5.47.0 からの残りのハンドラ・[[お知らせ]]・自分の投稿の一覧・[[メディアカタログ]]・ストリーミング（listener）、5.49.0 からの Annict の連携、5.50.0 からの投稿へのタグの追加・ナウプレの整理と、投稿済みの添付の ALT の編集（opt-in。[[公開API]]の `config.features.media_update`）です。開発元の本番サーバーでは使っていませんが、リリースごとに検証環境のAkkomaで動作を確認しています。

以下は4.xでの情報です。

## 対応API

- POST /api/v1/statuses
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v1/pleroma/chats/:chat_id/messages

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[SpotifyImageHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`
- `post_search`
- `announce`
- `follow`

## その他の制約

- [[お知らせ]]には非対応。

## 設定ファイルのサンプル

- [[Pleromaの設定項目]]
