## 設定例

```
worker:
  announcement:
    local_clipping:
      enable: true
      path: /usr/local/hexo/source/_drafts
      category: ニュース
```

## 詳細

### /handler/hexo_announcement/path
- [[お知らせ]]の下書きを保存するディレクトリを指定。
- [[Hexo]]の`_drafts`ディレクトリを指定するとよい。
- 先頭が`/`ではないパスは、モロヘイヤのインストール先を起点とした相対パスとする。デフォルトは`tmp/announcements`。
- `/`から始まっているパスは、絶対パスとする。

### /handler/hexo_announcement/category
- 投稿の対象とする[[Hexo]]カテゴリー。デフォルトは `お知らせ` 。
