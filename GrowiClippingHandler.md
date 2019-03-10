## 対象トゥート
- 本文中に `#growi` を含んだトゥート。

## 機能
- 本文中を[[GROWI]]に保存する。

## スーパークラス
[[Handler]]

## アンダースコア名
`growi_clipping`

## 他のハンドラとの関係
- 実際にトゥートされるのと極力同じ文面をクリップしたい。なるべく後ろのほうで実行。
- [[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```
