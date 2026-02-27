## 対象とする投稿

- `#nowplaying PeerTubeの動画URL\n` パターンを含んだ投稿。
- そのPeerTubeインスタンスが、[[/service/peer_tube/hosts|PeerTubeの設定項目#servicepeer_tubehosts]]に含まれること。
  - デフォルトでは、[FediMovie](https://fedimovie.com/)のみ対象。

- [[コマンドトゥート]]は対象外。

## 機能

- PeerTubeでの動画タイトル、チャンネル名を追記。
- [[TaggingHandler]]が有効なら、チャンネル名のハッシュタグを追加。

## アンダースコア名

`peer_tube_url_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/service/peer_tube/hosts|PeerTubeの設定項目#servicepeer_tubehosts]]
