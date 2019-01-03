## mulukhiya-toot-proxyとは？

Mastodonへのトゥートに対して、トゥート内容の更新等を行うプロキシ。  
通称「モロヘイヤ」。

トゥートをトリガーとして、順次[[ハンドラ]]群を実行する。

## 利用者向け
- [[amazon商品のリンクへの対応]]
- [[NowPlaying対応]]
- [[Wikiシステムとの連携]]
- [[Discordとの連携]]

## 管理者向け
- [[動作環境]]
- [[設置の手順]]
- [[設定ファイル]]
- [[Redis]]
- [[GROWI]]
- [[Sidekiq]]
- [[SQL]]
- [[ハンドラ]]
  - [[AdminNotificationHandler]]
  - [[AmazonASINHandler]]
  - [[AmazonImageHandler]]
  - [[AmazonNowplayingHandler]]
  - [[CanonicalHandler]]
  - [[DropboxClippingHandler]] 実験的機能
  - [[DropboxClippingCommandHandler]] 実験的機能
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
- [[操作]]
- [[API]]
- [[制約]]