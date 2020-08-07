## 対象メディアファイル
- メディアタイプが `image` で始まる。
- 但し、以下を除く。
  - `image/jpeg`
  - `image/gif`
  - アルファチャンネルを含む画像
  - animated WebP等、アニメーションを含む画像
    - 但し、APNG対応は未実装。
- [[MastodonController]]では、動画のサムネイルも対象に含まれる。

## 機能
- JPEGに変換。
- 内部的にImageMagick（`convert`コマンド）を実行している。この為、インスタンスで本来扱えないメディアタイプも変換され、扱えるようになる。

## アンダースコア名
`image_format_convert`

## 対象イベント
- `pre_upload`
- `pre_thumbnail`
