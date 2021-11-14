## 対象とする投稿

- URLが書かれている投稿。
- かつ、リンク先ページに以下のような、canonicalの記述がある投稿。

```html
<link rel="canonical" href="https://example.com/hoge">
```

- canonicalに書かれたURLが完全なものではない場合、例えば `href="/login"` 等の省略表記である場合は対象外。
- canonicalに書かれたURLのパスが `/` である場合（いわゆる「トップページ」のURL）は対象外。
- 置き換え前URLがクエリー文字列（`?var=value`）を含む場合は対象外。
- `instagram.com` `facebook.com` 等、事前に登録されたいくつかのドメインは対象外。
- 置き換え前URLのパスが `/` である場合（いわゆる「トップページ」のURL）は対象外。

- [[コマンドトゥート]]は対象外。

## 機能

- 本文中のリンクを、hrefが指すURLに置き換える。

## アンダースコア名

`canonical_url`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`
