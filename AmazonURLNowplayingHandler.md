## 対象とする投稿

- `#nowplaying Amazonのデジタルミュージックの商品URL\n` パターンを含む投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- Amazonでのトラック名、アーティスト名を追記。
- [[TaggingHandler]]が有効なら、アーティスト名のハッシュタグを追加。
- そのトラックが存在しない場合等は、`502`を返す。
- デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。

```yaml
handler:
  amazon_url_nowplaying:
    disable: false
```

## アンダースコア名

`amazon_url_nowplaying`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/amazon/associate_tag|Amazonの設定項目#amazonassociate_tag]]
- [[/amazon/access_key|Amazonの設定項目#amazonaccess_key]]
- [[/amazon/secret_key|Amazonの設定項目#amazonsecret_key]]
- [[/amazon/country|Amazonの設定項目#amazoncountry]]
