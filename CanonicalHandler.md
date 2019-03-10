## 対象トゥート
- URLが書かれている。
- リンク先ページに以下のような記述があるトゥート。  
```
<link rel="canonical" href="https://example.com/hoge">
```
- 但し、hrefに書かれたURLが完全なものではない場合（`href="/login"` 等）は無視する。
- リンクがクエリー文字列（`?var=value`）を含む場合も、処理の対象に含めない。

## 機能
- 本文中のリンクを、hrefが指すURLに置き換える。  
```
<link rel="canonical" href="https://example.com/hoge">
```

## スーパークラス
[[URLHandler]]

## アンダースコア名
`canonical`

## 他のハンドラとの関係
- URLを書き換えるハンドラの中では最後（但し[[AmazonASINHandler]]よりは前）に実行することを推奨。
