## 対象とするお知らせ

- 全て

## 機能

- お知らせを[[Hexo]]に下書きとして保存する。
- エントリに対するコメント欄は、通常は無効。
- 新しい[[お知らせ]]の検知は、通常1分ごとに行う。
- [[/handler/hexo_announce/dir|Hexoの設定項目#handlerhexo_announcedir]]と[[/handler/hexo_announce/category|Hexoの設定項目#handlerhexo_announcecategory]]の設定が必要。
- Hexoのエントリは、コメント無効で作成。
- 本文中に[[ハッシュタグ辞書]]に含まれるワードがあったら、Hexoのタグとして加える。

## アンダースコア名

`hexo_announce`

## 対象イベント

- [[イベント]] `announce`

## 関連する設定項目

- [[/handler/hexo_announce/dir|Hexoの設定項目#handlerhexo_announcedir]]
- [[/handler/hexo_announce/category|Hexoの設定項目#handlerhexo_announcecategory]]
- [[/handler/hexo_announce/comments|Hexoの設定項目#handlerhexo_announcomments]]
