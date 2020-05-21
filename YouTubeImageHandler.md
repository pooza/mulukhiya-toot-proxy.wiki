## 対象トゥート
- 本文中にYouTube Musicの楽曲URLがあるトゥート。
- 現状は楽曲のみ対象。通常動画は対象に含まない。
  - 通常動画に対しては、適切なプレビューカードが表示される為。
- [[コマンドトゥート]]は対象外。

## 機能
- トラック画像を添付。

## コントローラーによる制約
- [[DolphinController]]対応は未実装

## スーパークラス
[[ImageHandler]]

## アンダースコア名
`you_tube_image`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]