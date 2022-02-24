## 対応API

- [POST /api/v1/statuses](https://docs.joinmastodon.org/methods/statuses#publish-new-status)
- [POST /api/v1/statuses/:id/favourite](https://docs.joinmastodon.org/methods/statuses#favourite)
- [POST /api/v1/statuses/:id/reblog](https://docs.joinmastodon.org/methods/statuses#boost)
- [POST /api/v1/statuses/:id/bookmark](https://docs.joinmastodon.org/methods/statuses#bookmark)
- [POST /api/v1/media](https://docs.joinmastodon.org/methods/statuses/media)
- [POST /api/v2/media](https://docs.joinmastodon.org/methods/statuses/media/)
- [PUT /api/v1/media/:id](https://docs.joinmastodon.org/methods/statuses/media)
- [GET /api/v2/search](https://docs.joinmastodon.org/methods/search/)

## ハンドラへの制約

特になし

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_chat`
- `post_chat`
- `post_reaction`

## nginxの設定例

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/nginx/mastodon.nginx
- [Mastodon公式](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md)
に載っている手順通りにnginxを設定し、同一ホストにモロヘイヤを設置する想定。

## 設定ファイルのサンプル

- https://github.com/pooza/mulukhiya-toot-proxy/blob/master/config/sample/local/local-mastodon.yaml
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

これを行うことにより、アップロードした全てのファイルに[[ImageMagick]]や[[ffmpeg]]を通せる様になる。
