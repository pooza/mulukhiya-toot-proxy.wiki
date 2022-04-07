## 対象メディアファイル

- メディアタイプが `image` で始まる。
- 但し、以下を除く。
  - `image/gif`
  - アルファチャンネルを含む画像
  - アニメーションを含む画像
- [[MastodonController]]では、動画のサムネイルも対象に含まれる。
- 対象メディアファイルであっても、同一のメディアファイルへの変換は行わない。

## 機能

- [[/:controller/attachment/type/image|メディアファイルに関する設定項目#controllerattachmenttypeimage]]で設定したメディアタイプに変換。（デフォルトは `image/webp`、但し[[MastodonController]]では`image/jpeg`）
- [[/handler/image_format_convert/alpha|メディアファイルに関する設定項目#handlerimage_format_convertalpha]]の設定次第では、アルファチャンネルを含む画像も変換を行う。
- 内部的にImageMagick（`convert`コマンド）を実行している。この為、インスタンスで本来扱えないメディアタイプも変換され、扱えるようになる。

## アンダースコア名

`image_format_convert`

## 対象イベント

- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目

- [[/:controller/attachment/type/image|メディアファイルに関する設定項目#controllerattachmenttypeimage]]
