 [GROWI](https://growi.org/)と連携し、トゥートやツイートを残せるようになります。  
Twitterで言う[トゥギャッター](https://togetter.com/)のような、Mastodonからまとめ記事を作る試みの一環として。

GWORIへの貼り付けは、以下のいずれかの方法で行います。

- ハッシュタグ `#growi` をトゥートに含める。
- 「コマンドトゥート」を使用。（以下の例のようなトゥートをMastodonから行う）

```
command: growi_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```
このコマンドトゥートはモロヘイヤへの指示であるとみなされ、トゥートの公開の範囲が自動的に
「ダイレクト」に切り替わります。（これにより、本人以外からは見えなくなります）

クリップできるURLは、今のところ単トゥートと単ツイートに対応。（以下）

- https://mstdn.b-shock.org/web/statuses/101174949514000317
- https://twitter.com/pooza/status/1069433490884755459

こうしたトゥートをMastodonから行うのは少々わずらわしいので、入力補佐を目的とした
Chromeプラグインかブックマークレットも、後日提供の予定。