## 対象トゥート
- iTunes Store/Apple Musicの楽曲URLを含んだトゥート。

## 機能
- 楽曲URLの日本語部分を詰める。日本語部分は省略可能なので。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`itunes_url`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 他のハンドラとの関係
- [[CanonicalHandler]]の直後の実行を推奨。全ての楽曲ページが長いURLをcanonical指定している為。
