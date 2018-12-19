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
  - [[AmazonAsinHandler]]
  - [[AmazonImageHandler]]
  - [[AmazonNowplayingHandler]]
  - [[CanonicalHandler]]
  - [[ItunesImageHandler]]
  - [[ItunesNowplayingHandler]]
  - [[ItunesUrlNowplayingHandler]]
  - [[ShortenedUrlHandler]]
  - [[SpotifyImageHandler]]
  - [[SpotifyNowplayingHandler]]
  - [[SpotifyUrlNowplayingHandler]]
  - [[UrlNormalizeHandler]]
- [[操作]]
- [[API]]
- [[制約]]
- [[2.0へのアップグレード手順]]