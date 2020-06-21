## 対象トゥート
- 本文中にYouTube Musicの楽曲URLがあるトゥート。
- 現状は楽曲のみ対象。通常動画は対象に含まない。
  - 通常動画に対しては、適切なプレビューカードが表示される為。
- [[コマンドトゥート]]は対象外。

## 機能
- サムネイルを添付。4サイズあるうち、大きなものから順に添付可能かを試す。

## コントローラーによる制約
- [[MisskeyController]],[[DolphinController]]対応は未実装

## スーパークラス
[[ImageHandler]]

## アンダースコア名
`you_tube_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/google/api/key|YouTubeに関する設定項目|googleapikey]]