## 対象メディアファイル

- メディアタイプが `image` で始まる。
- 但し、以下を除く。
  - `image/gif`
  - アニメーションを含む画像
  - 変換後と同一のメディアタイプ
- [[MastodonController]]では、動画のサムネイルも対象に含まれる。
- 対象メディアファイルであっても、同一のメディアファイルへの変換は行わない。

## 機能

- [[/:controller/attachment/types/image|メディアファイルに関する設定項目#controllerattachmenttypesimage]]で設定したメディアタイプに変換。**デフォルトは `image/webp`**（[[MastodonController]] / [[MisskeyController]] とも）。
- ⚠ **アルファチャンネルの有無は判定していません。**かつて `/handler/image_format_convert/alpha` という設定がありましたが、判定ごと廃止されています。
- 内部的にlibvipsを使用して変換している。この為、インスタンスで本来扱えないメディアタイプも変換され、扱えるようになる。

## アンダースコア名

`image_format_convert`

## 対象イベント

- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目

- [[/:controller/attachment/types/image|メディアファイルに関する設定項目#controllerattachmenttypesimage]]
