## 対象メディアファイル
- メディアタイプが`video`で始まる。
- 但し`video/mp4`（H.264）以外。

## 機能
- H.264に変換。
- 内部的にffmpegを実行している。この為、Mastodonで本来扱えないメディアタイプも変換され、扱えるようになる可能性あり。

## スーパークラス
[[MediaConvertHandler]]

## アンダースコア名
`video_resize`

## 対象イベント
- `post_upload`
