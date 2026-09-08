## 設定例

```yaml
service:
  annict:
    oauth:
      client:
        id: 'hogehoge'
        secret: 'fugafuga'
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




### /sidekiq/schedule/annict_polling/every

- Annictへのポーリング周期。
- Annictへのポーリング周期。⚠ **デフォルトは `1m`（毎分）。**
  - 短くもできますが、先方に迷惑をかけぬよう程々に。
