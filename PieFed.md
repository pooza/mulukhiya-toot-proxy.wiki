## PieFedとは

[PieFed](https://join.piefed.social)は、Lemmyの代替となるオープンソースのリンクアグリゲーター・ディスカッションプラットフォームです。ActivityPubプロトコルに対応しており、Fediverseの一部として動作します。

## Lemmy対応からの移行

モロヘイヤのバージョン5.6.0でLemmy対応のコードは完全に削除されました。リンクアグリゲーターとの連携にはPieFedを利用してください。

## モロヘイヤでの利用

モロヘイヤでは、以下のPieFed連携機能を利用できます：

- [[PieFedBookmarkHandler]] - ブックマークされた投稿をPieFedに保存
- [[PieFedClippingCommandHandler]] - コマンドトゥートでPieFedに保存

## 設定

PieFedとの連携には、事前に設定が必要です。詳細は[[PieFedの設定項目]]を参照してください。

## APIバージョンの設定

PieFedのAPIバージョンは設定ファイルで指定できます：

```yaml
piefed:
  api:
    version: alpha
```

⚠⚠ **`service:` 配下ではなくトップレベルの `piefed:`。**5.0 で他のサービスが `service/` 配下へ移った際も PieFed は移動していません。

通常はデフォルトのまま変更不要です。
