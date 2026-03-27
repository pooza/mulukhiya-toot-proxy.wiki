## 対象とする投稿

- 短縮URLを含む投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- 投稿本文に書かれた短縮URLを元に戻す。
- リダイレクト先が下記サービスのいずれかに該当する限り、連続するリダイレクトを読み続ける。
  例えば、Twitterにbit.lyの短縮URLを貼ってツイートした場合、これを開くとt.co→bit.ly→本来のURLという
  リダイレクトが発生するが、この場合にも最初のURLに戻すことが出来る。

## アンダースコア名

`shortened_url`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`

## 関連する設定項目

- [[/handler/shortened_url/domains|基本的な設定項目#handlershortened_urldomains]]

## 対象とする短縮URLサービス

[[/handler/shortened_url/domains|基本的な設定項目#handlershortened_urldomains]] を設定することで、対象を変更できる。

- goo.gl
- bit.ly
- ow.ly
- amzn.to
- amzn.asia
- git.io
- spoti.fi
- apple.co

### 特別扱いされるドメイン

- **t.co** — ホワイトリストの設定に関わらず、常に短縮URL展開の対象となる（5.12.0〜）。Twitterの短縮URLは非常に多く出回っており、設定漏れで展開されないことを防ぐため。
