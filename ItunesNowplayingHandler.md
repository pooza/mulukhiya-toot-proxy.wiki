- 本文中に `#nowplaying アーティスト名 曲名\n` パターンを含んだトゥートに対して、
  iTunes Store内購入ページへのリンクを挿入。
- 複数の `#nowplaying` がある場合は、その先頭のもののみ処理する。
- ハッシュタグの大文字小文字を区別しない為、実際には `#NowPlaying` でも可。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
itunes_nowplaying

## 関連する設定項目
- [[/itunes/country|設定ファイル#itunescountry]]
- [[/itunes/lang|設定ファイル#ituneslang]]