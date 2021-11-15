## 対象とする投稿

- 公開範囲が「公開」または「パブリック」である投稿。
- メディアファイルが添付された投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- [[TaggingHandler]]が有効なら、投稿に画像が添付されている場合は、[[/handler/media_tag/tags/image|メディアファイルに関する設定項目#handlermedia_tagtagsimage]]で設定したハッシュタグを追加。デフォルトは `#image` 。
- [[TaggingHandler]]が有効なら、投稿に画像が添付されている場合は、[[/handler/media_tag/tags/video|メディアファイルに関する設定項目#handlermedia_tagtagsvideo]]で設定したハッシュタグを追加。デフォルトは `#video` 。
- [[TaggingHandler]]が有効なら、投稿に画像が添付されている場合は、[[/handler/media_tag/tags/audio|メディアファイルに関する設定項目#handlermedia_tagtagsaudio]]で設定したハッシュタグを追加。デフォルトは `#audio` 。

## アンダースコア名

`media_tag`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/handler/media_tag/tags/image|メディアファイルに関する設定項目#handlermedia_tagtagsimage]]
- [[/handler/media_tag/tags/video|メディアファイルに関する設定項目#handlermedia_tagtagsvideo]]
- [[/handler/media_tag/tags/audio|メディアファイルに関する設定項目#handlermedia_tagtagsaudio]]
