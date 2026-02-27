## 設定例

```yaml
service:
  annict:
    oauth:
      client:
        id: 'hogehoge'
        secret: 'fugafuga'
    api:
      records:
        limit: 5
      reviewed_works:
        limit: 5
      reviews:
        limit: 10
sidekiq:
  schedule:
    annict_polling:
      every: 10m
```

> **Note:** 5.0で `annict:` から `service/annict` 配下に移動しました。

## 詳細

### /service/annict/oauth/client/id

- AnnictのクライアントIDを指定。
- 要、[アプリケーション登録](https://annict.com/oauth/applications)

### /service/annict/oauth/client/secret

- Annictのクライアントシークレットを指定。
- 要、[アプリケーション登録](https://annict.com/oauth/applications)

### /service/annict/api/records/limit

- ポーリング1回ごと、ユーザーごとのアクティビティの取得件数。デフォルトは`5`。
- ユーザーひとりが、ポーリング周期（通常5分間）ごとに送信できる単話の視聴記録上限。
  - おひとり様インスタンスでは`1`とか`2`でも問題ないぐらい。
- `GET /v1/activities`の`per_page`パラメータとして送信する。API本来のデフォルトは`25`。

### /service/annict/api/reviewed_works/limit

- ポーリング1回ごと、ユーザーごとの「レビュー済み作品」の取得件数。デフォルトは`5`。
- ユーザーひとりが、ポーリング周期（通常5分間）ごと送信できる作品全体のレビュー数上限。
  - おひとり様インスタンスでは`1`でも問題ない。
- `GET /v1/activities`の`per_page`パラメータとして送信する。API本来のデフォルトは`25`。

### /service/annict/api/reviews/limit

- ポーリング1回ごとの「レビュー」の取得件数。デフォルトは`10`。
- ポーリング周期（通常5分間）ごと、自分以外も含めAnnict全体で、特定作品に対する、作品全体へのレビュー数上限。
- ハルヒやまどマギといった話題作へのレビューを、番組最終回の放送直後にレビューするような用途では、少し大きくする必要があるかも。
- `GET /v1/reviews`の`per_page`パラメータとして送信する。API本来のデフォルトは`25`。

### /sidekiq/schedule/annict_polling/every

- Annictへのポーリング周期。
- デフォルトは`5m`。（5分）
  - 短くもできますが、先方に迷惑をかけぬよう程々に。
