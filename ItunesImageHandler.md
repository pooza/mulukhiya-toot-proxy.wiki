- 本文中にiTunes Store内の購入URLがある場合は、トラック画像を添付。
- iTunes Store/Apple Musicは、3種類の画像を持つが、大きなものから順に添付を試す。
- 画像や動画が既に貼られたトゥートに対しては処理を行わない。

## アンダースコア名
itunes_image

## スーパークラス
[[ImageHandler]]

## 他のハンドラとの関係
- [[ItunesNowplayingHandler]]よりあとの実行を推奨。このハンドラがリンクを追加した結果に対して処理したほうがよい。
- [[AmazonImageHandler]]や[[SpotifyImageHandler]]よりあとの実行を推奨。iTunes Storeの画像は小さく、優先順位を低くしたほうがよい。

## 関連する設定項目
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]