## 対応API

- [POST /api/v1/statuses](https://docs.joinmastodon.org/methods/statuses#publish-new-status)
- [POST /api/v1/statuses/:id/favourite](https://docs.joinmastodon.org/methods/statuses#favourite)
- [POST /api/v1/statuses/:id/reblog](https://docs.joinmastodon.org/methods/statuses#boost)
- [POST /api/v1/statuses/:id/bookmark](https://docs.joinmastodon.org/methods/statuses#bookmark)
- [POST /api/v1/media](https://docs.joinmastodon.org/methods/statuses/media)
- [POST /api/v2/media](https://docs.joinmastodon.org/methods/statuses/media/)
- [PUT /api/v1/media/:id](https://docs.joinmastodon.org/methods/statuses/media)
- [PUT /api/v1/statuses/:id](https://docs.joinmastodon.org/methods/statuses/#edit)（投稿の編集。ALT 編集はこの経路）
- GET /api/v1/mulukhiya/diag（モロヘイヤ固有の診断）

## ハンドラへの制約

特になし

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_draft`
- `post_reaction`

## nginxの設定例

- [インスタンスと同一ホストに設置する設定例](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/mastodon/mulukhiya.nginx)

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/main/config/sample/mastodon/local.yaml
- [[Mastodonの設定項目]]

## 本体改造

### ファイルアップロード時の制約を回避

アップロード関連の[[ハンドラ]]を利用する場合は、
`app/javascript/mastodon/utils/resize_image.js` の既存コードを全て削除し、
代わりに以下のコードを貼り付け。
（「実質何もしない」様に書き換えている）

```javascript
export default inputFile => new Promise(resolve => {
  resolve(inputFile);
});
```

修正後はいつもの様に、 `RAILS_ENV=production bundle exec rails assets:precompile` を実行。

これを行うことにより、アップロードした全てのファイルにlibvipsや[[ffmpeg]]を通せる様になる。
