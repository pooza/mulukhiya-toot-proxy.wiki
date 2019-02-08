## mulukhiya-toot-proxyとは？

Mastodonへのトゥートに対して、トゥート内容の更新等を行うプロキシ。  
通称「モロヘイヤ」。

トゥートをトリガーとして、順次[[ハンドラ]]群を実行する。

## 利用者向け
- [[amazon商品のリンクへの対応]]
- [[NowPlaying対応]]
- [[Wikiシステムとの連携]]
- [[Discordとの連携]]
- [[2.1での変更点(利用者向け)]]

## 管理者向け
- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]
- [[Redis]]
- [[GROWI]]
- [[Sidekiq]]
- [[SQL]]
- [[Webhook]]
- [[ハンドラ]]
  - [[AdminNotificationHandler]]
  - [[AmazonASINHandler]]
  - [[AmazonImageHandler]]
  - [[AmazonNowplayingHandler]]
  - [[CanonicalHandler]]
  - [[DropboxClippingHandler]]
  - [[DropboxClippingCommandHandler]]
  - [[GrowiClippingHandler]]
  - [[GrowiClippingCommandHandler]]
  - [[ItunesImageHandler]]
  - [[ItunesNowplayingHandler]]
  - [[ItunesURLNowplayingHandler]]
  - [[MentionNotificationHandler]]
  - [[ShortenedURLHandler]]
  - [[SpotifyImageHandler]]
  - [[SpotifyNowplayingHandler]]
  - [[SpotifyURLNowplayingHandler]]
  - [[URLNormalizeHandler]]
  - [[UserConfigCommandHandler]]
  - [[TaggingHandler]]
  - [[WebhookURLCommandHandler]]
- [[操作]]
- [[API]]
- [[制約]]
- [[2.1での変更点(管理者向け)]]