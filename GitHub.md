## 概要

- モロヘイヤの[[webhook]]を、GitHubのリポジトリに宛先として設定することもできる。（実験的機能）
- コミットをfediverseに引用する目的で、ボットの構築が可能。

## 設定

- Payload URLには、モロヘイヤの[[webhook]]URLを設定。
- Content Typeは`application/json`に切り替え。
- 送信対象を`Send me everything`に切り替え。

## ボットの例

- 手前味噌だが、[開発者自身のボット](https://mstdn.b-shock.org/@pooza_commit_bot)
