## 対象トゥート
- 短縮URLを含むトゥート。

## 機能
- トゥート本文に書かれた短縮URLを元に戻す。
- リダイレクト先が下記サービスのいずれかに該当する限り、連続するリダイレクトを読み続ける。  
  例えば、Twitterにbit.lyの短縮URLを貼ってツイートした場合、t.co→bit.ly→本来のURLという
  リダイレクトが発生するが、この場合にも元のURLに戻すことが出来る。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`shortened_url`

## 他のハンドラとの関係
- なるべく早い実行を推奨。

## 対象とする短縮URLサービス
- t.co
- goo.gl
- bit.ly
- ow.ly
- amzn.to
- amzn.asia
- youtu.be
- git.io
- spoti.fi
- apple.co

