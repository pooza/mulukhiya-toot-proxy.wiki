## mulukhiya-toot-proxyとは？

Mastodon / Misskey / Dolphin / Pleromaの投稿に対して、内容の更新等を行うプロキシ。  
通称「モロヘイヤ」。

トゥート等のAPIの実行をトリガーとして、順次[[ハンドラ]]群を実行する。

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
- [[ハッシュタグ辞書]]
  - [[公開されている辞書]]
- [[番組表]]
### 外部ツール
- [[Redis]]
- [[GROWI]]
- [[ImageMagick]]
- [[ffmpeg]]
- [[Sidekiq]]
### 機能
- [[コマンドトゥート]]
- [[コントローラー]]
  - [[MastodonController]]
  - [[MisskeyController]]
  - [[DolphinController]]
  - [[PleromaController]]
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
- [[webhook]]
- [[操作]]
- [[エンドポイント]]
- [[制約]]

## その他
- [[開発者連絡先]]
- [[リリースを追う]]