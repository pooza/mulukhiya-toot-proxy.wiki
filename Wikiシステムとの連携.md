 [GROWI](https://growi.org/)と連携し、トゥートやツイートを残せるようになります。  
Twitterで言う[トゥギャッター](https://togetter.com/)のような、Mastodonからまとめ記事を作る試みの一環として。

## 利用までの流れ

- [GROWIにアカウントを作成](#GROWIにアカウントを作成)
- [Mastodonに設定コマンドをトゥート](#Mastodonに設定コマンドをトゥート)
- 以下のいずれかの方法で貼り付けを実行。
  - [ハッシュタグを含めたトゥート](#ハッシュタグを含めたトゥート)
  - [コマンドトゥート](#コマンドトゥート)

## GROWIにアカウントを作成

現在稼働中のGROWI、例えば手前味噌ですが[美食丼GROWI](https://growi.b-shock.org/)等でアカウントを取ってください。  
（以下、この美食丼GROWIを利用するものとして進めます）

[ログイン画面](https://growi.b-shock.org/login)に「新規登録はこちら」のリンクがあるのでこれをクリック。画面上の項目を埋めてください。  
私が承認したら、その旨メールが戻ってきますので、以降利用できる様になるでしょう。

ユーザー設定画面に __現在のAPI Token__ という値が表示されているので、これをお手元のメモアプリ等に控えてください。

## Mastodonに設定コマンドをトゥート

以下の様な[[コマンドトゥート]]を、Mastodonから行います。

```
command: user_config
growi:
  url: https://growi.b-shock.org/
  token: (「現在のAPI Token」の値)
```
こうしたトゥートを行うことで、接続先のGROWIとアクセストークンがMastodonインスタンスに保存されます。  
下2行にある行頭の空白は、 __半角スペース2文字__ であることに注意してください。

## ハッシュタグを含めたトゥート

設定が終われば、トゥートに `#growi` のハッシュタグを含めるだけでGROWIに保存できます。  
GROWIはMarkdown書式に対応しており、Markdown書式で記述したトゥートをそのまま解釈します。  
ここでMarkdownの詳細は説明しませんが、ご興味の向きはググってください。

## コマンドトゥート

または、Mastodonから以下の様な[[コマンドトゥート]]を実行してください。

```
command: growi_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```

URLで指定したページを、そのままGROWIに貼り付けられます。  
GROWIへの貼り付けができるURLは、今のところ以下の形式に対応。

- Mastodonのトゥート  
  例) https://mstdn.b-shock.org/web/statuses/101174949514000317
- Twitterのツイート  
  例) https://twitter.com/pooza/status/1069433490884755459

こうした[[コマンドトゥート]]の手入力を頻繁に行うのは煩わしいので、これを自動化するChrome機能拡張の提供も予定しています。