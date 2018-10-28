- 本文中に `#nowplaying アーティスト名 曲名\n` パターンを含んだトゥートに対して、
  Spotifyの再生リンクを挿入。
- ハッシュタグの大文字小文字を区別しない為、実際には `#NowPlaying` でも可。
- 複数の `#nowplaying` がある場合は、その先頭のもののみ処理する。
- アーティスト名は省略できるが、検索の精度が落ちる。可能な限り省略しないことを推奨。

## スーパークラス
[[NowplayingHandler]]

## アンダースコア名
spotify_nowplaying

## 関連する設定項目
- [[/spotify/client_id|設定ファイル#spotifyclient_id]]
- [[/spotify/client_secret|設定ファイル#spotifyclient_secret]]
