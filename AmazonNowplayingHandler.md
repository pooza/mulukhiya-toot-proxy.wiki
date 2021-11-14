## 対象とする投稿

- `#nowplaying アーティスト名 トラック名\n` パターンを含む投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- AmazonのCD商品へのリンクを挿入。
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]] [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]が未設定の場合は処理をスキップ。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## 実験的機能

デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。

```yaml
handler:
  amazon_nowplaying:
    disable: false
```

## アンダースコア名

`amazon_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
