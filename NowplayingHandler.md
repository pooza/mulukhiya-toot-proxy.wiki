- 複数の `#nowplaying` がある場合は、その先頭のもののみ処理する。
- ハッシュタグの大文字小文字を区別しない為、実際には `#NowPlaying` でも可。
- 設定ファイルにて[[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]が `true` に設定されている場合は、
  アーティスト名をハッシュタグにする。この場合、Mastodon本体から返されるtags配列も
  破棄するので、リスクも含め利用を検討すること。
