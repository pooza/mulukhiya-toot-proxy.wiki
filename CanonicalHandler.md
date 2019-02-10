- リンク先ページに以下のような記述があった場合、本文中のリンクをhrefが指すURLに置き換える。  

```
<link rel="canonical" href="https://example.com/hoge">
```
- 但し、hrefに書かれたURLが完全なものではない場合（`href="/login"` 等）は無視する。
- リンクがクエリー文字列（`?var=value`）を含む場合は、処理の対象に含めない。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`canonical`

## 他のハンドラとの関係
- URLを書き換えるハンドラの中では最後（但し[[AmazonASINHandler]]よりは前）に実行することを推奨。
