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

### /worker/announcement/local_clipping/enable
- デフォルトは`false`。
- `true`にすると、[[お知らせ]]対応が有効に。

### /worker/announcement/local_clipping/path
- [[お知らせ]]の下書きを保存するディレクトリを指定。
- [[Hexo]]の`_drafts`ディレクトリを指定するとよい。
- 先頭が`/`ではないパスは、モロヘイヤのインストール先を起点とした相対パスとする。デフォルトは`tmp/announcements`。
- `/`から始まっているパスは、絶対パスとする。

### /worker/announcement/local_clipping/category
- 投稿の対象とする[[Hexo]]カテゴリー。デフォルトは `お知らせ` 。
