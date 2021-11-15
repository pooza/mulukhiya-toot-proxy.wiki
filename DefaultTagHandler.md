## 対象とする投稿

- 公開範囲が「公開」または「パブリック」である投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- [[TaggingHandler]]が有効なら、投稿に[[/handler/default_tag/tags|タグ付けに関する設定項目#handlerdefault_tagtags]]で設定したハッシュタグを追加する。

## アンダースコア名

`default_tag`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/handler/default_tag/tags|タグ付けに関する設定項目#handlerdefault_tagtags]]
