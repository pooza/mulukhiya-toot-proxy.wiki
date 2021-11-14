## 概要

- 静的ブログジェネレータ[Hexo](/hexojs/hexo)との連携機能をもつ。
- [[Hexoの設定項目]]も参照。

## サーバモード

- サーバモード（`hexo server`で起動）での運用を推奨。
  - サーバモードは、本来ステージング環境での利用を目的とした機能と思われるが、本番での利用も相性がいい。

## テーマ

- 開発者が[キュアスタ！](https://precure.ml)で使用しているのは、公式の[light](//hexojs/hexo-theme-light)テーマからの[フォーク](/pooza/hexo-theme-light)。

## プラグイン

- RSSフィードの生成を[hexo-generator-feed](/hexojs/hexo-generator-feed)で行い、拙作[tomato-shrieker](/pooza/tomato-shrieker)等を併用し、[[お知らせボット|エージェントボット#お知らせボット]]から投稿させる設定を推奨。
