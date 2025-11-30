## PieFedとは

[PieFed](https://join.piefed.social)は、Lemmyの代替となるオープンソースのリンクアグリゲーター・ディスカッションプラットフォームです。ActivityPubプロトコルに対応しており、Fediverseの一部として動作します。

## Lemmy対応からの移行

モロヘイヤのバージョン4.40.0以降、Lemmy対応は廃止されました。今後はPieFedの利用を推奨します。

PieFedは、Lemmyと同様の機能を提供しつつ、より軽量で効率的な実装となっています。

## モロヘイヤでの利用

モロヘイヤでは、以下のPieFed連携機能を利用できます：

- [[PieFedBookmarkHandler]] - ブックマークされた投稿をPieFedに保存
- [[PieFedClippingCommandHandler]] - コマンドトゥートでPieFedに保存
- [[PieFedAnnounceHandler]] - 新着お知らせをPieFedに投稿

## 設定

PieFedとの連携には、事前に設定が必要です。詳細は[[PieFedの設定項目]]を参照してください。

## APIバージョンの設定

PieFedのAPIバージョンは設定ファイルで指定できます：

```yaml
piefed:
  api_version: alpha  # 既定値はalpha
```

通常はデフォルトのまま変更不要です。
