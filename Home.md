## mulukhiya-toot-proxyとは？

[Mastodon](https://github.com/tootsuite/mastodon) /
[Misskey](https://github.com/syuilo/misskey) /
[Dolphin](https://github.com/syuilo/dolphin) /
[Pleroma](https://git.pleroma.social/pleroma/pleroma) /
[めいすきー](https://github.com/mei23/misskey)の投稿に対して、内容の更新等を行うプロキシ。  
通称「モロヘイヤ」。

投稿送信等のAPIの実行をトリガーとして、順次[[ハンドラ]]群を実行する。

## 利用者向け
開発者が管理しているMastodonインスタンス、[キュアスタ！](https://precure.ml)の[利用者向けの説明](https://growi.b-shock.org/curesta/%E7%8B%AC%E8%87%AA%E4%BB%95%E6%A7%98/%E3%83%A2%E3%83%AD%E3%83%98%E3%82%A4%E3%83%A4)をご覧ください。  
（本文中の「キュア！」は、「トゥート」と読み替えてください）

- [[モロヘイヤHOME]]
- [[ハンドラの動作を止める]]

## 管理者向け
### セットアップ
- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]
  - [[基本的な設定項目]]
  - [[Sidekiqの設定項目]]
  - [[Slackの設定項目]]
  - [[Amazonの設定項目]]
  - [[Spotifyの設定項目]]
  - [[iTunesの設定項目]]
  - [[YouTubeの設定項目]]
  - [[Twitterの設定項目]]
  - [[Annictの設定項目]]
  - [[Mastodonの設定項目]]
  - [[Misskeyの設定項目]]
  - [[Dolphinの設定項目]]
  - [[Pleromaの設定項目]]
  - [[めいすきーの設定項目]]
  - [[タグ付けに関する設定項目]]
  - [[Hexoの設定項目]]
  - [[実況に関する設定項目]]
  - [[メディアファイルに関する設定項目]]
- [[エージェントボット]]
- [[ハッシュタグ辞書]]
  - [[公開されている辞書]]
- [[番組表]]
### 外部ツール
- [[Redis]]
- [[GROWI]]
- [[ImageMagick]]
- [[ffmpeg]]
- [[Sidekiq]]
- [[Hexo]]
### 機能
- [[コマンドトゥート]]
- [[コントローラー]]
  - [[MastodonController]]
  - [[MisskeyController]]
  - [[DolphinController]]
  - [[PleromaController]]
  - [[MeisskeyController]]
- [[ハンドラ]]
  - [[AmazonImageHandler]]
  - [[AmazonNowplayingHandler]]
  - [[AmazonURLHandler]]
  - [[AmazonURLNowplayingHandler]]
  - [[AudioFormatConvertHandler]]
  - [[CanonicalURLHandler]]
  - [[DropboxBookmarkHandler]]
  - [[DropboxClippingCommandHandler]]
  - [[FilterCommandHandler]]
  - [[GrowiBookmarkHandler]]
  - [[GrowiClippingCommandHandler]]
  - [[ImageFormatConvertHandler]]
  - [[ImageResizeHandler]]
  - [[ItunesImageHandler]]
  - [[ItunesNowplayingHandler]]
  - [[ItunesURLHandler]]
  - [[ItunesURLNowplayingHandler]]
  - [[MentionVisibilityHandler]]
  - [[ResultNotificationHandler]]
  - [[ShortenedURLHandler]]
  - [[SpotifyNowplayingHandler]]
  - [[SpotifyURLNowplayingHandler]]
  - [[TaggingHandler]]
  - [[URLNormalizeHandler]]
  - [[UserConfigCommandHandler]]
  - [[VideoFormatConvertHandler]]
  - [[WebhookImageHandler]]
  - [[YouTubeImageHandler]]
  - [[YouTubeURLNowplayingHandler]]
- [[お知らせ]]
- [[Annict対応]]
- [[webhook]]
- [[タグフィード]]
- [[操作]]
- [[エンドポイント]]

## その他
- [[開発者連絡先]]
- [[リリースを追う]]