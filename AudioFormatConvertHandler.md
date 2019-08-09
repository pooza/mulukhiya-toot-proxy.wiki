## 対象メディアファイル
- メディアタイプが `audio` で始まる。
- 但し`audio/mpeg`（MP3）以外。

## 機能
- MP3に変換。
- 内部的にffmpegを実行している。この為、Mastodonで本来扱えないメディアタイプも変換され、扱えるようになる可能性あり。

## スーパークラス
[[MediaConvertHandler]]

## アンダースコア名
`audio_format_convert`

## 対象イベント
- `post_upload`
