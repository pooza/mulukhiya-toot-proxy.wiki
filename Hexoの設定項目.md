## 設定例
具体的な設定については、[[公開されている辞書]]にもサンプルあり。

```
worker:
  announcement:
    local_clipping:
      enable: true
      path: /usr/local/hexo/source/_drafts
      category: ニュース
```

## 詳細

### /worker/announcement/local_clipping/enable
- デフォルトは`false`。
- `true`にすると、[[お知らせ]]対応を行う。

### /worker/announcement/local_clipping/path
- パス名を記述すると、[[お知らせ]]の下書きが保存される。
- [[Hexo]]の`_drafts`フォルダを指定するとよい。
- 先頭が`/`ではないパスは、モロヘイヤのインストール先を起点とした相対パスとする。デフォルトは`tmp/announcements`。
- `/`から始まっているパスは、絶対パスとする。

### /worker/announcement/local_clipping/category
- 投稿の対象とする[[Hexo]]カテゴリー。デフォルトは `お知らせ` 。
