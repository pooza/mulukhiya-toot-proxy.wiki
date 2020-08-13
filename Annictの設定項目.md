## 設定例
```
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

## 詳細
### /annict/oauth/client/id

- AnnictのクライアントIDを指定。
- 要、[アプリケーション登録](https://annict.jp/oauth/applications)

### /annict/oauth/client/secret

- Annictのクライアントシークレットを指定。
- 要、[アプリケーション登録](https://annict.jp/oauth/applications)

### /sidekiq/schedule/annict_polling/every

- Annictへのポーリング周期。
- デフォルトは`5m`。（5分）
  - 短くもできますが、先方に迷惑をかけぬよう程々に。
