## 対象メディアファイル
- メディアタイプが`image`で始まる。
- 長辺が[[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]で指定したピクセル（デフォルトは`1280`）より長い。

## 機能
- 長辺が[[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]で指定したピクセル（デフォルトは`1280`）になる様に縮小。
- 但し、`1280`より大きな値にする為には、本体改造も必要。

## スーパークラス
[[MediaConvertHandler]]

## アンダースコア名
`image_resize`

## 対象イベント
- `post_upload`

## 関連する設定項目
- [[/handler/image_resize/pixel|設定ファイル#handlerimageresizepixel]]
