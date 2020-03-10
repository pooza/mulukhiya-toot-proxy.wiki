## 対象トゥート
- URLが書かれているトゥート。
- かつ、リンク先ページに以下のような、canonicalの記述があるトゥート。  
```
<link rel="canonical" href="https://example.com/hoge">
```
- canonicalに書かれたURLが完全なものではない場合、例えば `href="/login"` 等の省略表記である場合は対象外。
- canonicalに書かれたURLのパスが `/` である場合（いわゆる「トップページ」のURL）は対象外。
- 置き換え前URLがクエリー文字列（`?var=value`）を含む場合は対象外。
- 置き換え前URLのパスが `/` である場合（いわゆるトップページのURL）は対象外。
- [[コマンドトゥート]]は対象外。

## 機能
- 本文中のリンクを、hrefが指すURLに置き換える。  
- デフォルトのタイムアウトは5秒。5秒以内にcanonicalのURLを取得できなかったら、処理を中断する。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`canonical`

## 対象イベント
- `pre_toot`
- `pre_webhook`
