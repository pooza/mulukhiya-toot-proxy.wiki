## 設定例

```yaml
service:
  annict:
    oauth:
      client:
        id: 'hogehoge'
        secret: 'fugafuga'
    dictionary:
      keys:
        - 'ランダムな 16 文字以上の文字列'
      cache:
        fresh: 600
        alert: 21600
        ttl: 604800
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




### /service/annict/dictionary/keys（5.44.0〜）

Annict のエピソード辞書（`/mulukhiya/api/tagging/dic/annict/episodes`）を取りに来てよい相手の鍵。取りに来る側は、辞書の URL に `?key=<鍵>` を付ける。

- 鍵が無い・違う・**16 文字未満**の要求は 403。16 文字未満の鍵は、ここに書いても無視される
- ⚠ **既定は空。空のままだと誰も辞書を取れない。**自サーバーのタグ付けがこの口を引いているなら、自分用の鍵も要る
- 鍵は取りに来る相手ごとに 1 本ずつ発行すると、1 台だけ止めたいときに外せる
- 鍵はリクエストログでは伏せられる（`[FILTERED]`）

#### なぜ鍵が要るのか

[Annict の API 利用規約](https://annict.com/terms/api)（2026-11-25 施行）は、API で得たデータを画面に表示することは認めているが、誰でも取得できる形で再提供することは認めていない。
エピソード辞書はお知らせボットの Annict トークンで引いたサブタイトルの一覧なので、5.43.0 までのように誰でも取れる状態は規約に合わない。

#### 5.43.0 以前から上げるとき

⚠ **順番を守らないと、取りに来る側のタグ付けからエピソードの語が抜ける。**

1. 配る側の `config/local.yaml` に鍵を書く（5.43.0 のままでよい。読まれないだけで害は無い）
2. 取りに来る側の辞書の URL に `?key=<鍵>` を足す。5.43.0 以前の配る側は `?key=` を読み飛ばすので、この時点では途切れない
3. 配る側を 5.44.0 へ上げる
4. 取りに来る側の syslog で、次の辞書の更新が成功したこと（`tagging dictionary refreshed` の `empty_sources` が 0）を確かめる

鍵が合わないと、取りに来る側は前回取れた辞書で最大 24 時間しのぎ、そのあとエピソードの語がタグ付けから抜ける。syslog には `Bad response 403` が出るが、Sentry には出ない。

### /service/annict/dictionary/cache（5.40.0〜）

Annict のエピソード辞書（`/mulukhiya/api/tagging/dic/annict/episodes`）は、直近の成功結果を Redis に持つ。
Annict が遅い・落ちているときは、その結果を返す（5.39.x までは 502 になり、取得のたびにアラートが出ていた）。
既定値のままでよい。

- `fresh`（既定 600 秒）: これより新しい結果があれば、Annict を引かずにそれを返す。
- `alert`（既定 21600 秒＝ 6 時間）: Annict の失敗が続き、返している結果がこれより古くなったら、管理者へアラートを出す。
- `ttl`（既定 604800 秒＝ 7 日）: 結果を持っておく期間。これを過ぎると、Annict が失敗したときに返すものが無くなる（502）。

### /sidekiq/schedule/annict_polling/every

- Annictへのポーリング周期。
- Annictへのポーリング周期。⚠ **デフォルトは `1m`（毎分）。**
  - 短くもできますが、先方に迷惑をかけぬよう程々に。
