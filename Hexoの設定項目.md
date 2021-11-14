## 設定例

```yaml
handler:
  hexo_announce:
    path: /usr/local/hexo/source/_drafts
    category: ニュース
```

## 詳細

### /handler/hexo_announce/path

- [[お知らせ]]の下書きを保存するディレクトリを指定。
- [[Hexo]]の`_drafts`ディレクトリを指定するとよい。
- 先頭が`/`ではないパスは、モロヘイヤのインストール先を起点とした相対パスとする。
- `/`から始まっているパスは、絶対パスとする。

### /handler/hexo_announce/category

- 投稿の対象とする[[Hexo]]カテゴリー。デフォルトは `お知らせ` 。

### /handler/hexo_announce/comments

- Hexo側でエントリに対するコメントを有効にするか。デフォルトは `false` 。
