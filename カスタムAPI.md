## 廃止（5.9.0〜）

カスタムAPI機能は5.9.0で廃止されました。

Bundler二重管理・`Open3.capture3`の不安定さを解消するため、独立デーモンに移行しました。詳細は[設計書](https://github.com/pooza/mulukhiya-toot-proxy/blob/main/docs/custom-api-redesign.md)を参照してください。

キュアスタ！で使用していたプリキュアAPIは、[cure-api](https://github.com/pooza/cure-api)（旧mulukhiya-rubicure）として独立したHTTPサーバーで動作しています。
