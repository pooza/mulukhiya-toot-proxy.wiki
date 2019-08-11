## 対象メディアファイル
- メディアタイプが `image` で始まる。
- 但し、以下を除く。
  - `image/jpeg`
  - `image/gif`
  - `image/webp`
  - アルファチャンネルを含む画像
    - 但し、Windows Icon（*.ico）は除く

## 機能
- JPEGに変換。
- 内部的にImageMagick（`convert`コマンド）を実行している。この為、Mastodonで本来扱えないメディアタイプも変換され、扱えるようになる可能性あり。

## スーパークラス
[[MediaConvertHandler]]

## アンダースコア名
`image_format_convert`

## 対象イベント
- `pre_upload`
