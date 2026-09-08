# Amazonの設定項目

⚠⚠ **アフィリエイト（アソシエイト）関連の設定は廃止されました**（#4097 で実装ごと削除）。
かつてこのページにあった `associate_tag` / `access_key` / `secret_key` / `affiliate` は**もう存在しません**。
現在の [[AmazonURLHandler]] は **URL の正規化（短縮）だけ**を行います。

## 設定例

```yaml
service:
  amazon:
    urls:
      jp: https://www.amazon.co.jp/
    patterns:
      - pattern: /dp/([[:alnum:]]+)
        shortenable: true
      - pattern: /gp/product/([[:alnum:]]+)
        shortenable: true
```

> **Note:** 5.0で `amazon:` から `service/amazon` 配下に移動しました。

## 詳細

### /service/amazon/urls/jp

- 正規化後の URL の組み立てに使うベース URL。既定は `https://www.amazon.co.jp/`。

### /service/amazon/patterns

- 正規化の対象とする URL パターンの配列。`pattern`（ASIN を取り出す正規表現）と `shortenable`（短縮対象か）の組。
- 既定で対象になるパターンは [[AmazonURLHandler]] を参照。
