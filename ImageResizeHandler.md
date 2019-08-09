## 対象メディアファイル
- メディアタイプが`image`で始まる。
- 長辺が[[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]（デフォルトは`1280`）より長い。
  - JPEG
  - GIF
  - アルファチャンネルを含むPNG

## 機能
- JPEGに変換。
- ピクセル数は[[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]（デフォルトは`1280`）に設定。

## スーパークラス
[[MediaConvertHandler]]

## アンダースコア名
`image_resize`

## 対象イベント
- `post_upload`

## 関連する設定項目
- [[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]
