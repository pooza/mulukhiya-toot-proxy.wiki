## 対象トゥート
- URLが書かれている。
- リンク先ページに以下のような、canonicalの記述がある。  
```
<link rel="canonical" href="https://example.com/hoge">
```
- canonicalに書かれたURLが完全なものではない場合（`href="/login"` 等）は無視する。
- canonicalに書かれたURLがパスを含まない場合（いわゆるトップページ）は無視する。
- 置き換え前のURLがクエリー文字列（`?var=value`）を含む場合、処理の対象に含めない。
- 置き換え前のURLがパスを含まない場合（いわゆるトップページ）、処理の対象に含めない。

## 機能
- 本文中のリンクを、hrefが指すURLに置き換える。  

## スーパークラス
[[URLHandler]]

## アンダースコア名
`canonical`

## 対象イベント
- `pre_toot`
- `pre_webhook`
