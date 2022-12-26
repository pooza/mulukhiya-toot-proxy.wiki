__少しだけ内容が古くなっています。お正月にでも更新します。__

## mulukhiya-toot-proxyとは？

[Mastodon](https://github.com/tootsuite/mastodon) /
[Misskey](https://github.com/syuilo/misskey) /
[Pleroma](https://git.pleroma.social/pleroma/pleroma) /
[めいすきー](https://github.com/mei23/misskey)の投稿に対して、内容の更新等を行うプロキシ。
通称「モロヘイヤ」。

投稿送信等のAPIの実行をトリガーとして、順次[[ハンドラ]]群を実行する。

## 利用者向け

手前味噌ですが、開発者が運営しているMastodonインスタンス[キュアスタ！](https://precure.ml)のユーザー向けの記事が含まれます。
本文中の「キュア！」は、「トゥート」と読み替えてください。

- [[モロヘイヤHOME]]
  - [[メディアカタログ]]
- [[ユーザー設定]]
- [URL置換](https://blog.precure.ml/articles/URL%E7%BD%AE%E6%8F%9B/)
- [自動的に挿入されるハッシュタグ](https://blog.precure.ml/articles/%E8%87%AA%E5%8B%95%E7%9A%84%E3%81%AB%E6%8C%BF%E5%85%A5%E3%81%95%E3%82%8C%E3%82%8B%E3%83%8F%E3%83%83%E3%82%B7%E3%83%A5%E3%82%BF%E3%82%B0/)
- [メディアファイル置換](https://blog.precure.ml/articles/%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E7%BD%AE%E6%8F%9B/)
- [Annict対応](https://blog.precure.ml/articles/Annict%E5%AF%BE%E5%BF%9C/)
- [クリッピング](https://blog.precure.ml/articles/%E3%82%AF%E3%83%AA%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0/)
- [NowPlaying対応](https://blog.precure.ml/articles/NowPlaying/)
- [Slack互換webhook](https://blog.precure.ml/articles/Slack%E4%BA%92%E6%8F%9Bwebhook/)

## 管理者向け

### セットアップ

- [[最速の設置手順]]

- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]
  - [[基本的な設定項目]]
  - [[PostgreSQLの設定項目]]
  - [[MongoDBの設定項目]]
  - [[bundlerに関する設定項目]]
  - [[pumaに関する設定項目]]
  - [[Sidekiqの設定項目]]
  - [[Amazonの設定項目]]
  - [[Spotifyの設定項目]]
  - [[iTunesの設定項目]]
  - [[YouTubeの設定項目]]
  - [[PeerTubeの設定項目]]
  - [[Annictの設定項目]]
  - [[Mastodonの設定項目]]
  - [[Misskeyの設定項目]]
  - [[Pleromaの設定項目]]
  - [[めいすきーの設定項目]]
  - [[タグ付けに関する設定項目]]
  - [[Hexoの設定項目]]
  - [[実況に関する設定項目]]
  - [[ネタバレに関する設定項目]]
  - [[メディアファイルに関する設定項目]]
  - [[例外通知に関する設定項目]]
- [[エージェントボット]]
- [[ハッシュタグ辞書]]
  - [[公開されている辞書]]
- [[カスタムフィード]]
- [[カスタムAPI]]
- [[番組表]]

### 外部ツール/サービス

- [[Redis]]
- [[GROWI]]
- [[ImageMagick]]
- [[ffmpeg]]
- [[Sidekiq]]
- [[Hexo]]
- [[Lemmy]]
- [[Nextcloud]]
- [[GitHub]]

### 機能

- [[ハッシュタグの概要]]

- [[コマンドトゥート]]
- [[コントローラー]]
  - [[MastodonController]]
  - [[MisskeyController]]
  - [[PleromaController]]
  - [[MeisskeyController]]
- [[ハンドラ]]
  - [[AmazonURLHandler]]
  - [[AnnouncementMentionHandler]]
  - [[AudioFormatConvertHandler]]
  - [[CanonicalURLHandler]]
  - [[DefaultTagHandler]]
  - [[DictionaryTagHandler]]
  - [[FilterCommandHandler]]
  - [[GrowiAnnounceHandler]]
  - [[GrowiBookmarkHandler]]
  - [[GrowiClippingCommandHandler]]
  - [[HexoAnnounceHandler]]
  - [[ImageCopyrightHandler]]
  - [[ImageFormatConvertHandler]]
  - [[ImageResizeHandler]]
  - [[ItunesNowplayingHandler]]
  - [[ItunesURLHandler]]
  - [[ItunesURLNowplayingHandler]]
  - [[LemmyBookmarkHandler]]
  - [[LemmyClippingCommandHandler]]
  - [[LineAlertHandler]]
  - [[MailAlertHandler]]
  - [[MediaTagHandler]]
  - [[MentionVisibilityHandler]]
  - [[NextcloudBookmarkHandler]]
  - [[NextcloudClippingCommandHandler]]
  - [[PeerTubeURLNowplayingHandler]]
  - [[PostAnnounceHandler]]
  - [[RemoteTagHandler]]
  - [[ResultNotificationHandler]]
  - [[ShortenedURLHandler]]
  - [[SlackAlertHandler]]
  - [[SongwhipNowplayingHandler]]
  - [[SpoilerHandler]]
  - [[SpotifyNowplayingHandler]]
  - [[SpotifyURLNowplayingHandler]]
  - [[TaggingHandler]]
  - [[URLNormalizeHandler]]
  - [[UserConfigCommandHandler]]
  - [[UserTagHandler]]
  - [[VideoFormatConvertHandler]]
  - [[WebhookImageHandler]]
  - [[WelcomeMentionHandler]]
  - [[YouTubeURLNowplayingHandler]]
- [[公開API]]
- [[お知らせ]]
- [[ウェルカムメッセージ]]
- [[Annict対応]]
- [[webhook]]
- [[タグフィード]]
- [[タスク]]
- [[コマンドラインツール]]
- [[リスナー]]
- [[イベント]]

## その他

- [[開発者連絡先]]
- [[リリースを追う]]
