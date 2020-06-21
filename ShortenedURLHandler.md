## 対象トゥート
- 短縮URLを含むトゥート。
- [[コマンドトゥート]]は対象外。

## 機能
- トゥート本文に書かれた短縮URLを元に戻す。
- リダイレクト先が下記サービスのいずれかに該当する限り、連続するリダイレクトを読み続ける。  
  例えば、Twitterにbit.lyの短縮URLを貼ってツイートした場合、これを開くとt.co→bit.ly→本来のURLという
  リダイレクトが発生するが、この場合にも最初のURLに戻すことが出来る。

## スーパークラス
[[URLHandler]]

## アンダースコア名
`shortened_url`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 関連する設定項目
- [[/shortened_url/domains|基本的な設定項目#shortened_urldomains]]

## 対象とする短縮URLサービス
[[/shortened_url/domains|基本的な設定項目#shortened_urldomains]] を設定することで、対象を変更できる。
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

