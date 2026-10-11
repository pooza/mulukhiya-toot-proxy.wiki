## 設定例

```yaml
service:
  annict:
    oauth:
      client:
        id: 'hogehoge'
        secret: 'fugafuga'
    dictionary:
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
